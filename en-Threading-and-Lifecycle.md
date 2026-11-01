# Threading and Lifecycle

## Quick reference

| API | Allowed threads | On violation |
|---|---|---|
| `AvcVoiceApi.addListener` / `removeListener` | any (including mod init) | - |
| other `AvcVoiceApi` methods | server thread only | `IllegalStateException` |
| `AvcWorldApi.addListener` / `removeListener` | any | - |
| other `AvcWorldApi` methods | server thread only | `IllegalStateException` |
| `LivePlaybackApi.addPlaybackListener` | any | - |
| other `LivePlaybackApi` methods | server thread only | `IllegalStateException` |
| `AvcClientVoice` / `AvcClientAcoustics` | any (after the MC client is initialised) | - |
| `LocalMediaPreview` / `LiveListeningDelay` | any | - |

`AvcVoiceApi` also throws `IllegalStateException` when called before the server has started or after it has stopped.

## Listeners

- Callbacks of `VoiceListener`, `WorldListener` and `PlaybackListener` are **always invoked on the server thread**.
- Every callback has a `default` implementation; override only what you need.
- Do not block or do heavy work in callbacks: it stalls the server tick.
- An exception thrown by a listener is logged and otherwise ignored; other listeners and AdvancedVC itself keep running.
- Registering the same instance N times means it is called N times. `removeListener` (Voice / World) does nothing if the listener is not registered.
- `PlaybackListener` has no removal method. Treat registration as lasting for the lifetime of your mod.

## When to register

Registering in `ModInitializer#onInitialize` is fine, from any thread.

```java
@Override
public void onInitialize() {
    AvcWorldApi.get().addListener(new WorldListener() {
        @Override
        public void onSoundproofingChanged(ServerLevel level, BlockPos pos, int oldLevel, int newLevel) {
            // server thread
        }
    });
}
```

Query methods are called from the server thread while the server is running:

```java
ServerTickEvents.END_SERVER_TICK.register(server -> {
    for (ServerPlayer p : server.getPlayerList().getPlayers()) {
        if (AvcVoiceApi.get().state(p.getUUID()) == VoiceState.SPEAKING) {
            // ...
        }
    }
});
```

If you need a value from another thread, hop to the server thread with `server.execute(...)` first.

## Snapshots

`SpeakerInfo`, `PlaybackStatus`, `MediaPlayerRef` and `AcousticSnapshot` are point-in-time snapshots and never change afterwards. Sets returned by `frequenciesOf`, `listenersOn` and `speakingPlayers` are immutable.

## Time

Times in the live playback API are the server's `System.currentTimeMillis()` in milliseconds.

## Server shutdown

`onCallEnded` and `onRecordingStopped` are not fired when the end is caused by the server shutting down. Do not rely on them for shutdown cleanup.
