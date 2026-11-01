# Live Playback API

Packages `jp.houlab.mochidsuki.advancedvc2_0.api.live` (server) and `api.live.client` (client). For live shows: control backing-track playback, preview media locally, and read the client's listening delay. Intended for mods that sync effects (e.g. lighting) to the audio.

> **Runtime requirement**: backing-track playback (`LivePlaybackApi`) uses AdvancedVC's PA console (mixing console) and AOO session features. For `schedulePlayback` to succeed, the media player must be linked to a PA console whose session is ACTIVE. Whether those features are available to you depends on AdvancedVC's own terms of provision (this API is MIT-licensed, but use of the AdvancedVC mod and its features is governed separately; see [[en-License]]). Where the features are unavailable, calls return statuses such as `NOT_LINKED` / `SESSION_NOT_ACTIVE`. `LocalMediaPreview` is independent of the PA console and AOO sessions.

## How it works

The relay feeds the backing track into the PA console's session as a single AOO client. Performers hear it over AOO; the audience (speaker line) hears it later by `alignmentDelayMs` (H) so that it lines up with all performers. The server asks the relay: "emit song position `fromMs` at server time T0".

## LivePlaybackApi (server)

```java
LivePlaybackApi live = LivePlaybackApi.get();
```

Everything except `addPlaybackListener` is server-thread only and throws `IllegalStateException` from other threads. Times are the server's `System.currentTimeMillis()` in ms.

| Method | Returns | Description |
|---|---|---|
| `mediaPlayers(MinecraftServer server)` | `List<MediaPlayerRef>` | Media-player blocks in all dimensions. **Loaded chunks only** |
| `schedulePlayback(ServerLevel level, BlockPos mediaPlayer, long startAtServerMs, long fromMs)` | `PlaybackResult` | Schedule the relay to emit song position `fromMs` at server time `startAtServerMs`. Reschedules if already playing |
| `stop(ServerLevel level, BlockPos mediaPlayer)` | `PlaybackResult` | Stop. Idempotent (`APPLIED` even if already stopped); `RELAY_UNAVAILABLE` if the request cannot reach the relay |
| `status(ServerLevel level, BlockPos mediaPlayer)` | `Optional<PlaybackStatus>` | Playback state; empty if the chunk is not loaded or the block is not a media player |
| `addPlaybackListener(PlaybackListener)` | `void` | Register a listener. Any thread. There is no removal method |

### Preconditions of schedulePlayback

The request is sent only if all of these hold:

- the media player has a URL
- a PA console is linked and its session is ACTIVE
- the track is Ready (loaded by the relay)
- the relay is connected over IPC
- `startAtServerMs` is **at least 500 ms and at most 3,600,000 ms (1 hour)** in the future
- `fromMs` is 0 or more and less than the track length

If they pass, `APPLIED` is returned. `APPLIED` means **"the request was sent to the relay", not "accepted"**. Acceptance or rejection arrives asynchronously via `PlaybackListener` (the relay also checks the range against the track length and rejects out-of-range requests with a reason).

### PlaybackResult

`record PlaybackResult(Status status, String message)`. `message` is human-readable; its format is not guaranteed.

| Status | Meaning |
|---|---|
| `APPLIED` | Preconditions passed and the request was sent to the relay |
| `NOT_LOADED` | The block's chunk is not loaded |
| `NOT_A_MEDIA_PLAYER` | The block at that position is not a media player |
| `NO_URL` | No URL is set |
| `NOT_LINKED` | No PA console is linked, or the linked console is not loaded |
| `SESSION_NOT_ACTIVE` | The linked console's AOO session is not running (ACTIVE) |
| `NOT_READY` | The relay has not finished loading the track |
| `RELAY_UNAVAILABLE` | No IPC connection to the relay |
| `INVALID_ARGUMENT` | Start time in the past / too soon / too far, negative position, etc. |

### MediaPlayerRef

`record MediaPlayerRef(ResourceKey<Level> dimension, BlockPos pos, String url, Optional<GlobalPos> linkedConsole)`. A snapshot. `url` is an empty string if unset; `linkedConsole` is empty if unset.

### PlaybackStatus

`record PlaybackStatus(...)`. A snapshot. Load/playback values come from the relay's latest status report.

| Component | Type | Meaning |
|---|---|---|
| `url` | `String` | Track URL (empty string if unset) |
| `statusKnown` | `boolean` | Whether a status has ever been received from the relay. If false, load/playback values are defaults |
| `ready` / `loading` | `boolean` | Loaded / loading |
| `durationMs` | `long` | Track length in ms; 0 if not loaded |
| `playing` | `boolean` | Playing; also true while a scheduled start is pending |
| `startAtServerMs` | `long` | Start server time T0; 0 while stopped |
| `fromMs` | `long` | Song position at T0 (ms) |
| `positionMs` | `long` | Playback position last reported by the relay (ms) |
| `alignmentDelayMs` | `double` | Speaker-line delay H (ms): the current value of the linked console's session regardless of playback state. 0 when the session is not ACTIVE (tell the cases apart with `sessionActive`) |
| `clockDeltaMs` | `int` | Relay wall clock minus server wall clock (ms), as of the latest playback request |
| `failureReason` | `String` | Load/playback failure reason (empty string if none) |
| `linkedConsole` | `Optional<GlobalPos>` | Linked PA console |
| `sessionActive` | `boolean` | Whether the linked console's AOO session is ACTIVE |
| `songStartMs` | `double` | Effective song-start time (ms): `detectedSongStartMs` when `songStartMode` is AUTO, the manually entered value when MANUAL |
| `detectedSongStartMs` | `double` | Song start estimated by the relay on load (ms); 0 if not Ready or no status received |
| `songStartConfidence` | `float` | Confidence of that estimate (0 to 1); 0 if not Ready |
| `songStartMode` | `SongStartMode` | `AUTO` (estimate, default) / `MANUAL` (entered by hand) |

The song-start time is where the music actually begins inside the audio file, used to map to a lighting "song head" flag. It does not affect what the relay plays.

#### Lighting anchor

A source position p sounds at server time `T0 + (p - fromMs)`, so the start of the song sounds at server time `startAtServerMs + songStartMs - fromMs`. Place your lighting song-head flag there. Do not add H (`alignmentDelayMs`) or any audience delay to the anchor; each client adds its own `LiveListeningDelay` when drawing.

### PlaybackListener

All methods have `default` implementations and run on the server thread. They fire not only for calls made through the API but also for the in-game GUI's solo test and for relay-side endings (end of track, PA console session stopping). Exceptions are logged and processing continues.

| Method | Fires when |
|---|---|
| `onPlaybackScheduled(MediaPlayerRef mediaPlayer, long startAtServerMs, long fromMs)` | The relay accepted a schedule. Also on rescheduling while playing |
| `onPlaybackStopped(MediaPlayerRef mediaPlayer)` | Playback stopped (a stop request was accepted, or the relay's state is no longer playing) |
| `onPlaybackRejected(MediaPlayerRef mediaPlayer, String reason)` | The relay rejected a schedule (session not ACTIVE, track not ready, start time out of range, ...) or it never arrived. `reason` is for humans; its format is not guaranteed |

### Example

```java
public final class ShowController implements ModInitializer {
    @Override
    public void onInitialize() {
        LivePlaybackApi.get().addPlaybackListener(new PlaybackListener() {
            @Override
            public void onPlaybackScheduled(MediaPlayerRef ref, long startAtServerMs, long fromMs) {
                // accepted: finalise the lighting anchor here
            }

            @Override
            public void onPlaybackRejected(MediaPlayerRef ref, String reason) {
                MyMod.LOGGER.warn("playback rejected at {}: {}", ref.pos(), reason);
            }
        });
    }

    /** Call on the server thread. Starts from the beginning in 3 seconds. */
    public static void start(ServerLevel level, BlockPos pos) {
        long t0 = System.currentTimeMillis() + 3000;
        long fromMs = 0;
        PlaybackResult r = LivePlaybackApi.get().schedulePlayback(level, pos, t0, fromMs);
        if (r.status() != PlaybackResult.Status.APPLIED) {
            MyMod.LOGGER.warn("not scheduled: {} {}", r.status(), r.message());
            return;
        }
        LivePlaybackApi.get().status(level, pos).ifPresent(st -> {
            long songHeadServerMs = t0 + (long) st.songStartMs() - fromMs;
            // place the lighting song-head flag at songHeadServerMs
        });
    }
}
```

## LocalMediaPreview (client)

Package `api.live.client`. Plays media only in your own headphones, for checking a track while editing a show. It is unrelated to media players, the PA console and AOO sessions, and is not part of the transmitted mix. Callable from any thread. Stops when you disconnect from the server.

| Method | Returns | Description |
|---|---|---|
| `isAvailable()` | `boolean` | Whether the native audio engine is running. If not, `play` cannot produce sound |
| `play(String url, long fromMs, long startDelayMs)` | `void` | Play so that song position `fromMs` is heard `startDelayMs` from now. Replaces any current preview |
| `stop()` | `void` | Stop; no-op if nothing is playing |
| `playoutPositionMs()` | `long` | Song position currently heard (ms); -1 if nothing is playing |

Exceptions from `play`:

- `IllegalArgumentException`: empty URL, scheme other than http/https, missing host, negative `fromMs`, or `startDelayMs` outside 0..3,600,000 (1 hour).
- `IllegalStateException`: the native audio engine is not running.

If the download is not ready by the start time, the late portion is discarded to stay on the timeline (nothing plays if that is past the end of the track).

### Destination restrictions

- Only http/https URLs.
- The host is resolved via DNS before download; if it resolves to loopback / link-local / private (site-local) / unique-local (fc00::/7) / any-local / multicast / 0.0.0.0/8 / 100.64.0.0/10 (CGNAT), the fetch is refused.
- Redirects are not followed automatically; each `Location` is validated the same way and followed manually (at most 5).
- Bad scheme and missing host are rejected synchronously by `play`. **Rejections after DNS resolution (non-public address, redirect target, resolution failure) happen asynchronously and do not throw.** The reason is logged, playback is withdrawn, and `playoutPositionMs()` stays -1.
- Because validation and connection resolve the name separately, DNS rebinding (swapping the answer after validation) is not prevented. Do not pass untrusted URLs.

```java
if (LocalMediaPreview.isAvailable()) {
    LocalMediaPreview.play("https://example.com/song.ogg", 30_000, 500);
}
// use the heard position as an editor playhead
long pos = LocalMediaPreview.playoutPositionMs(); // -1 when nothing is playing
```

## LiveListeningDelay (client)

Package `api.live.client`. This client's listening delay. Callable from any thread. **The signatures are fixed**, because lighting mods call them by reflection.

| Method | Returns | Description |
|---|---|---|
| `static double listeningDelayMs()` | `double` | Delay (ms) from the moment the relay emits the backing track at song time t to the moment it reaches this client's ears. -1 if unknown |
| `static String listeningPath()` | `String` | Listening path |

Values of `listeningPath()`:

- `"PERFORMER"`: in an AOO session (in-ear monitor)
- `"AUDIENCE"`: hearing a speaker that plays the session's channel
- `"NONE"`: neither

`listeningDelayMs()` is -1 when the path is `"NONE"`, when a path exists but some component is not measured yet, and while the client tick has been stalled for 1 second or more (native audio engine stopped, not in a world, ...). In the stalled case `listeningPath()` is also `"NONE"`. The value is smoothed with a 250 ms moving median, and sudden changes are blended in over 1 second.

Adding this delay to the lighting anchor (above) makes the lighting match what each player actually hears. Different timing per person is the correct behaviour.

An audience member listening only through a transceiver reports `"NONE"` / -1 (the path cannot be determined), so keep your own fallback delay value.

```java
double d = LiveListeningDelay.listeningDelayMs();
long drawAtServerMs = anchorServerMs + (d >= 0 ? (long) d : FALLBACK_DELAY_MS);
```
