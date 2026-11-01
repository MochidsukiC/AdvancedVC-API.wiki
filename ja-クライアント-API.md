# クライアント API

Fabric クライアント側の API です。いずれもどのスレッドから呼んでもかまいませんが、Minecraft のクライアント初期化後に呼んでください。API 世代 2 (`AvcApi.VERSION >= 2`) で追加されました。専用サーバーには存在しないクラスなので、サーバー側のコードから参照しないでください (クライアント専用のエントリポイントやクラスに分けます)。

ライブ再生のクライアント API (`LocalMediaPreview`、`LiveListeningDelay`) は [[ja-ライブ再生-API]] を参照。

## AvcClientVoice

パッケージ `jp.houlab.mochidsuki.advancedvc2_0.api.voice.client`。静的メソッドのみ。

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `selfState()` | `VoiceState` | 自分の発話状態 (頭上アイコンと同じ)。音声クライアントが動いていない間は `IDLE` |
| `isSelfMuted()` | `boolean` | 自分がミュート中か |
| `stateOf(UUID player)` | `VoiceState` | 他プレイヤーの自己申告の状態。申告が無い、または 5 秒以上途絶えた場合は `IDLE` |
| `isSpeaking(UUID player)` | `boolean` | 話していると申告しているか (`SPEAKING` / `TRANSCEIVER` / `MICROPHONE`) |
| `speakingPlayers()` | `Set<UUID>` | 話していると申告しているプレイヤー全員。取得時点の不変のコピー |

`VoiceState` は [[ja-サーバー-Voice-API]] を参照。

### 注意

- 他プレイヤーの値は、サーバーが中継する **同じディメンションのプレイヤーの自己申告** です。実際に声が聞こえているか (距離・遮蔽) は保証しません。
- ネイティブ音声エンジンの構成には依存しません。
- 自分自身は `stateOf` / `isSpeaking` / `speakingPlayers` に含まれません。自分には `selfState()` を使います。
- 他プレイヤーの発話の取得は、実機での確認が済んでいません (1 台のクライアントでは再現できないため)。

## AvcClientAcoustics

パッケージ `jp.houlab.mochidsuki.advancedvc2_0.api.acoustics.client`。

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `snapshot()` | `AcousticSnapshot` | 聞き手の位置の音響 |

`record AcousticSnapshot(boolean valid, double rt60LowSec, double rt60MidSec, double rt60HighSec, double openness)`

| 要素 | 意味 |
|---|---|
| `valid` | 測定値が有効か |
| `rt60LowSec` / `rt60MidSec` / `rt60HighSec` | 低・中・高音域の残響時間 RT60 (秒) |
| `openness` | 開放度。0 = 閉鎖空間、1 = 開放空間 |

- `valid == false` の間 (音声エンジンが動いていない、または反響をまだ測れていない) は他の値は無意味で、RT60 は 0、`openness` は 1 になります。必ず `valid` を先に確認してください。
- 3 つの RT60 と `openness` は別々に読まれるため、更新の瞬間には新旧が混じりえます (いずれも連続量です)。
- 実機で `valid = true`、RT60 ≒ 0.55 秒の値が得られることを確認しています。

## 例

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
                // 話しているプレイヤーを HUD に表示するなど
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
