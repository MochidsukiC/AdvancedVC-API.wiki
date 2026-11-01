# Server Voice API

Package `jp.houlab.mochidsuki.advancedvc2_0.api.voice`. On the server, query players' voice connection, loudness, speaking state and calls, set loudness, and subscribe to changes. Available since API generation 1.

## Obtaining the instance

```java
AvcVoiceApi voice = AvcVoiceApi.get();
```

See [[en-Threading-and-Lifecycle]]. Everything except `addListener` / `removeListener` is server-thread only; calling from another thread, or before server start / after server stop, throws `IllegalStateException`.

## AvcVoiceApi

| Method | Returns | Description |
|---|---|---|
| `isConnected(UUID player)` | `boolean` | Whether the player has an AVC voice session (client connected) |
| `loudness(UUID player)` | `Optional<VoiceLoudness>` | Loudness; empty if there is no session |
| `state(UUID player)` | `VoiceState` | Speaking state; `IDLE` if unknown (not connected / nothing reported yet) |
| `isInCall(UUID player)` | `boolean` | Whether the player is a party to an established call. Outgoing/incoming (ringing) calls do not count |
| `setLoudness(ServerPlayer player, VoiceLoudness loudness)` | `void` | Sets loudness, treated like a switch made on the client: it is propagated to the relay and nearby players, and `onLoudnessChanged` fires if the value changed. Does nothing for players without a session |
| `addListener(VoiceListener)` | `void` | Register. Adding the same instance N times calls it N times. Any thread |
| `removeListener(VoiceListener)` | `void` | Unregister; no-op if not registered. Any thread |

## VoiceLoudness

Ordered from quietest to loudest; louder voices carry further.

| Value | Meaning |
|---|---|
| `WHISPER` | whisper |
| `QUIET` | quiet voice |
| `NORMAL` | conversation (default) |
| `SPEAK` | addressing a group |
| `SHOUT` | shouting |

## VoiceState

Self-reported by the speaker's client, the same state as the icon above the head. It is for diagnostics and display only and **does not affect audio routing or volume**.

`IDLE` (nothing; also unreported / not connected) / `SPEAKING` (proximity voice) / `TRANSCEIVER` / `MICROPHONE` (microphone item or block) / `MUTED` / `DISCONNECTED` (voice link down)

## VoiceListener

All methods have `default` implementations and are invoked on the server thread.

| Method | Fires when |
|---|---|
| `onConnected(UUID player)` | A new voice session is established. Not on a re-handshake of the same connection |
| `onDisconnected(UUID player)` | The voice session ends (disconnect / leaving) |
| `onLoudnessChanged(UUID player, VoiceLoudness loudness)` | Only when the value differs from the previous one |
| `onStateChanged(UUID player, VoiceState state)` | Only when the value differs from the previous one. The first report after reconnecting is compared against `IDLE` |
| `onCallStarted(UUID caller, UUID callee)` | A call is established (answered and connected). Not on ringing |
| `onCallEnded(UUID a, UUID b)` | A call ends (hang-up by either side, or disconnect). Not fired on server shutdown |

Disconnects are detected on a network thread, but AdvancedVC hands them over to the server thread before calling your listener.

## Example

```java
public final class VoiceExample implements ModInitializer {
    @Override
    public void onInitialize() {
        AvcVoiceApi.get().addListener(new VoiceListener() {
            @Override
            public void onLoudnessChanged(UUID player, VoiceLoudness loudness) {
                if (loudness == VoiceLoudness.SHOUT) {
                    // light work only
                }
            }

            @Override
            public void onCallStarted(UUID caller, UUID callee) {
                // call established
            }
        });

        // Example: do not let players in a call shout
        ServerTickEvents.END_SERVER_TICK.register(server -> {
            AvcVoiceApi api = AvcVoiceApi.get();
            for (ServerPlayer p : server.getPlayerList().getPlayers()) {
                if (api.isInCall(p.getUUID())
                        && api.loudness(p.getUUID()).orElse(VoiceLoudness.NORMAL) == VoiceLoudness.SHOUT) {
                    api.setLoudness(p, VoiceLoudness.NORMAL);
                }
            }
        });
    }
}
```

## Caveats

- `state()` is self-reported; it does not tell you whether anyone actually hears the player.
- `setLoudness` is handled like the player's own switch, so the player can override it right afterwards.
