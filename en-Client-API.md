# Client API

Fabric client-side APIs. They may be called from any thread, but only after the Minecraft client has been initialised. Added in API generation 2 (`AvcApi.VERSION >= 2`). These classes do not exist on a dedicated server, so do not reference them from server-side code (keep them in client-only entrypoints/classes).

For the live-playback client APIs (`LocalMediaPreview`, `LiveListeningDelay`) see [[en-Live-Playback-API]].

## AvcClientVoice

Package `jp.houlab.mochidsuki.advancedvc2_0.api.voice.client`. Static methods only.

| Method | Returns | Description |
|---|---|---|
| `selfState()` | `VoiceState` | Your own speaking state (same as the icon above your head). `IDLE` while the voice client is not running |
| `isSelfMuted()` | `boolean` | Whether you are muted |
| `stateOf(UUID player)` | `VoiceState` | Another player's self-reported state. `IDLE` if nothing was reported or the last report is 5 s or more old |
| `isSpeaking(UUID player)` | `boolean` | Whether the player reports speaking (`SPEAKING` / `TRANSCEIVER` / `MICROPHONE`) |
| `speakingPlayers()` | `Set<UUID>` | All players reporting speaking; an immutable copy taken at call time |

See [[en-Server-Voice-API]] for `VoiceState`.

### Caveats

- Values for other players are the **self-reports of players in the same dimension, relayed by the server**. They do not guarantee that you can actually hear the player (distance and occlusion are not considered).
- They do not depend on the native audio engine configuration.
- You are not included in `stateOf` / `isSpeaking` / `speakingPlayers`; use `selfState()` for yourself.
- Other players' speech reporting has not been verified in live testing (it cannot be reproduced with a single client).

## AvcClientAcoustics

Package `jp.houlab.mochidsuki.advancedvc2_0.api.acoustics.client`.

| Method | Returns | Description |
|---|---|---|
| `snapshot()` | `AcousticSnapshot` | Acoustics at the listener's position |

`record AcousticSnapshot(boolean valid, double rt60LowSec, double rt60MidSec, double rt60HighSec, double openness)`

| Component | Meaning |
|---|---|
| `valid` | Whether the measurement is valid |
| `rt60LowSec` / `rt60MidSec` / `rt60HighSec` | Reverberation time RT60 for low / mid / high bands, in seconds |
| `openness` | 0 = enclosed, 1 = open |

- While `valid == false` (audio engine not running, or reverb not measured yet) the other values are meaningless: RT60 is 0 and `openness` is 1. Always check `valid` first.
- The three RT60 values and `openness` are read separately, so at the instant of an update you may see a mix of old and new values (all are continuous quantities).
- Live testing produced `valid = true` with RT60 of about 0.55 s.

## Example

```java
@Environment(EnvType.CLIENT)
public final class MyClientMod implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        ClientTickEvents.END_CLIENT_TICK.register(client -> {
            if (client.player == null) return;

            VoiceState self = AvcClientVoice.selfState();
            boolean muted = AvcClientVoice.isSelfMuted();

            for (UUID id : AvcClientVoice.speakingPlayers()) {
                // e.g. show speaking players in a HUD
            }

            AcousticSnapshot s = AvcClientAcoustics.snapshot();
            if (s.valid()) {
                double rt60Mid = s.rt60MidSec();
                double openness = s.openness();
            }
        });
    }
}
```
