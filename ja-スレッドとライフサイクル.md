# スレッドとライフサイクル

## 早見表

| API | 呼べるスレッド | 違反時 |
|---|---|---|
| `AvcVoiceApi` の `addListener` / `removeListener` | 任意 (Mod 初期化時も可) | - |
| `AvcVoiceApi` のそれ以外 | サーバースレッドのみ | `IllegalStateException` |
| `AvcWorldApi` の `addListener` / `removeListener` | 任意 | - |
| `AvcWorldApi` のそれ以外 | サーバースレッドのみ | `IllegalStateException` |
| `LivePlaybackApi.addPlaybackListener` | 任意 | - |
| `LivePlaybackApi` のそれ以外 | サーバースレッドのみ | `IllegalStateException` |
| `AvcClientVoice` / `AvcClientAcoustics` | 任意 (MC のクライアント初期化後) | - |
| `LocalMediaPreview` / `LiveListeningDelay` | 任意 | - |

`AvcVoiceApi` はサーバーの起動前・停止後に呼んでも `IllegalStateException` です。

## リスナー

- `VoiceListener` / `WorldListener` / `PlaybackListener` のコールバックは **必ずサーバースレッド** で呼ばれます。
- コールバックは全メソッドが `default` 実装です。必要なものだけ上書きします。
- 重い処理 (ブロッキング I/O など) を書かないでください。サーバー tick が止まります。
- リスナーが例外を投げてもエラーログに記録されるだけで、他のリスナーと AdvancedVC 本体の処理は続行します。
- 同じインスタンスを複数回 `addListener` すると、その回数だけ呼ばれます。`removeListener` は登録されていなければ何もしません (Voice / World)。
- `PlaybackListener` には削除メソッドがありません。登録は Mod の生存期間全体で有効と考えてください。

## 登録のタイミング

登録は `ModInitializer#onInitialize` で行えます。サーバースレッドでなくても構いません。

```java
@Override
public void onInitialize() {
    AvcWorldApi.get().addListener(new WorldListener() {
        @Override
        public void onSoundproofingChanged(ServerLevel level, BlockPos pos, int oldLevel, int newLevel) {
            // サーバースレッド
        }
    });
}
```

照会系メソッドは、サーバーが動いている間にサーバースレッドから呼びます。

```java
ServerTickEvents.END_SERVER_TICK.register(server -> {
    for (ServerPlayer p : server.getPlayerList().getPlayers()) {
        if (AvcVoiceApi.get().state(p.getUUID()) == VoiceState.SPEAKING) {
            // ...
        }
    }
});
```

別スレッドから値が必要なら、`server.execute(...)` でサーバースレッドへ寄せて呼びます。

## スナップショット

`SpeakerInfo`、`PlaybackStatus`、`MediaPlayerRef`、`AcousticSnapshot` は取得時点のスナップショットで、後から更新されません。`frequenciesOf` / `listenersOn` / `speakingPlayers` が返す集合は不変です。

## 時刻

ライブ再生 API の時刻はサーバーの `System.currentTimeMillis()` (ms) です。

## サーバー停止時

`onCallEnded` と `onRecordingStopped` は、サーバー停止 (shutdown) による終了では呼ばれません。停止処理の後始末はこれらに頼らないでください。
