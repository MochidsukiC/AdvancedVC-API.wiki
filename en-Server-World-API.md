# Server World API

Package `jp.houlab.mochidsuki.advancedvc2_0.api.world`. Query speakers, transceiver subscriptions and block soundproofing levels, and subscribe to changes in these plus voice-recorder recording. Added in API generation 2 (`AvcApi.VERSION >= 2`).

## Obtaining the instance

```java
AvcWorldApi world = AvcWorldApi.get();
```

Everything except `addListener` / `removeListener` is server-thread only and throws `IllegalStateException` otherwise ([[en-Threading-and-Lifecycle]]).

## AvcWorldApi

| Method | Returns | Description |
|---|---|---|
| `speakers(ServerLevel level)` | `List<SpeakerInfo>` | All loaded speakers, including unpowered ones. Order unspecified |
| `speakersOnChannel(ServerLevel level, int channel)` | `List<SpeakerInfo>` | Only **powered** speakers playing that channel (loaded only). Order unspecified |
| `frequenciesOf(UUID player)` | `Set<Integer>` | Frequencies the player is subscribed to (i.e. holds a powered-on transceiver for). Immutable |
| `listenersOn(int frequency)` | `Set<UUID>` | Players subscribed to that frequency. Immutable |
| `soundproofingLevel(ServerLevel level, BlockPos pos)` | `int` | Soundproofing level of the block; 0 if unset |
| `addListener(WorldListener)` | `void` | Register. N registrations means N calls. Any thread |
| `removeListener(WorldListener)` | `void` | Unregister; no-op if absent. Any thread |

`frequenciesOf` / `listenersOn` return an empty set not only when there are no subscriptions but also when the IPC link to the relay has not started or has stopped; the two cases cannot be told apart.

### SpeakerInfo

`record SpeakerInfo(BlockPos pos, int channel, boolean powered, double referenceDistance, double broadcastRange)`

| Component | Meaning |
|---|---|
| `pos` | Speaker position |
| `channel` | Channel being played |
| `powered` | Whether it is powered (redstone input present) |
| `referenceDistance` | Reference distance in blocks, at which volume is the reference level |
| `broadcastRange` | Maximum audible distance in blocks (3x the reference distance) |

A point-in-time snapshot.

### SpeakerChange

`ADDED` (server became aware of it: placed or chunk loaded) / `REMOVED` (server dropped it: broken or chunk unloaded) / `UPDATED` (settings such as channel or volume changed) / `POWER` (power toggled)

### RecordingMode

`MIC_ONLY` (owner's microphone only) / `MIC_AND_OUTPUT` (owner's microphone plus the audio output the owner hears)

## WorldListener

All methods have `default` implementations and run on the server thread.

| Method | Fires when |
|---|---|
| `onSpeakerChanged(ServerLevel level, SpeakerInfo speaker, SpeakerChange change)` | `ADDED` / `REMOVED` fire on placement and breaking and also on chunk load / unload. Power toggles are `POWER`, setting changes are `UPDATED`. `speaker` is the value **after** the change (for `REMOVED`, the value just before it was dropped) |
| `onFrequenciesChanged(UUID player, Set<Integer> before, Set<Integer> after)` | Only when the subscribed set actually changed. Also fires when everything is cleared because the player left (`after` is empty) |
| `onSoundproofingChanged(ServerLevel level, BlockPos pos, int oldLevel, int newLevel)` | Only when the value actually changed, regardless of how (spray, command, ...). Not fired when set to the same value |
| `onRecordingStarted(UUID holder, RecordingMode mode)` | The voice recorder entered the RECORDING state (the server established the recording session) |
| `onRecordingStopped(UUID holder)` | Recording actually ended, for any reason (user stop, switching items, leaving, error...). Not fired when the end is caused by server shutdown |

If a player records with both hands at once, recording events fire per slot.

> **AdvancedVC has no consent mechanism for the person being recorded.** `onRecordingStarted` / `onRecordingStopped` are notifications that recording began or ended; they are not a way to approve or deny it.

## Verification status

What has been observed on a real client/server versus what has not:

- Verified: speaker `ADDED`; frequency changes on join (`[]` to `[2]`) and on leave (`[2]` to `[]`); soundproofing changes (0 to 2 fires once, setting the same value fires zero times, 2 to 0 fires once); all deliveries on the server thread.
- **Not verified**: recording events (`onRecordingStarted` / `onRecordingStopped`), and speaker `POWER` / `REMOVED`. They are implemented as documented but have not been exercised in live testing. If you depend on them, test in your own environment.

## Example

```java
AvcWorldApi.get().addListener(new WorldListener() {
    @Override
    public void onSpeakerChanged(ServerLevel level, SpeakerInfo speaker, SpeakerChange change) {
        if (change == SpeakerChange.ADDED) {
            MyMod.LOGGER.info("speaker {} ch{} range {}", speaker.pos(), speaker.channel(), speaker.broadcastRange());
        }
    }

    @Override
    public void onFrequenciesChanged(UUID player, Set<Integer> before, Set<Integer> after) {
        // an empty "after" means everything was cleared (including leaving)
    }

    @Override
    public void onSoundproofingChanged(ServerLevel level, BlockPos pos, int oldLevel, int newLevel) {
        // oldLevel != newLevel is guaranteed
    }
});

// Query on the server thread
ServerTickEvents.END_SERVER_TICK.register(server -> {
    ServerLevel overworld = server.overworld();
    int on = AvcWorldApi.get().speakersOnChannel(overworld, 1).size();
});
```

## Caveats

- `speakers` / `speakersOnChannel` only cover loaded chunks. Unloaded speakers are absent, and `ADDED` / `REMOVED` fire on chunk load / unload, so do not equate them with block placement / breaking.
