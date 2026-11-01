# サーバー Voice API

パッケージ `jp.houlab.mochidsuki.advancedvc2_0.api.voice`。サーバー側で、プレイヤーの音声接続・声量・発話状態・通話を参照し、声量を設定し、変化を購読します。第 1 版から利用できます。

## 取得

```java
AvcVoiceApi voice = AvcVoiceApi.get();
```

スレッド規則は [[ja-スレッドとライフサイクル]] を参照。`addListener` / `removeListener` 以外はサーバースレッド専用で、違反や起動前・停止後の呼び出しは `IllegalStateException` です。

## AvcVoiceApi

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `isConnected(UUID player)` | `boolean` | AVC の音声セッションを持つか (クライアントが接続済みか) |
| `loudness(UUID player)` | `Optional<VoiceLoudness>` | 声量。セッションが無ければ空 |
| `state(UUID player)` | `VoiceState` | 発話状態。不明 (未接続・未申告) なら `IDLE` |
| `isInCall(UUID player)` | `boolean` | 成立した通話の当事者か。発信中・着信中は含まない |
| `setLoudness(ServerPlayer player, VoiceLoudness loudness)` | `void` | 声量を設定する。クライアントでの切り替えと同じ扱いで、リレーと周囲のプレイヤーへ配信され、値が変わったときは `onLoudnessChanged` が呼ばれる。セッションが無いプレイヤーには何も起きない |
| `addListener(VoiceListener)` | `void` | 登録。同じインスタンスを N 回登録すると N 回呼ばれる。任意スレッド |
| `removeListener(VoiceListener)` | `void` | 解除。未登録なら何もしない。任意スレッド |

## VoiceLoudness

小さい順に並びます。大きいほど声が遠くまで届きます。

| 値 | 意味 |
|---|---|
| `WHISPER` | 小声 |
| `QUIET` | 静かな声 |
| `NORMAL` | 会話。既定 |
| `SPEAK` | 演説 |
| `SHOUT` | 叫び |

## VoiceState

話し手のクライアントが自己申告する、頭上アイコンと同じ状態です。診断・表示用で、**音声の経路や音量には影響しません**。

`IDLE` (何もしていない・未申告・未接続を含む) / `SPEAKING` (近接音声) / `TRANSCEIVER` (トランシーバー) / `MICROPHONE` (マイクアイテム・マイクブロック) / `MUTED` / `DISCONNECTED` (音声回線が切断)

## VoiceListener

全メソッドが `default` 実装で、すべてサーバースレッドで呼ばれます。

| メソッド | 発火条件 |
|---|---|
| `onConnected(UUID player)` | 新規に音声セッションを確立したときのみ。同じ接続での再ハンドシェイクでは呼ばれない |
| `onDisconnected(UUID player)` | 音声セッションが終わったとき (切断・退出) |
| `onLoudnessChanged(UUID player, VoiceLoudness loudness)` | 前回値と異なるときのみ。同じ値の設定では呼ばれない |
| `onStateChanged(UUID player, VoiceState state)` | 前回値と異なるときのみ。再接続後の最初の申告は `IDLE` と比較される |
| `onCallStarted(UUID caller, UUID callee)` | 通話が成立したとき (応答されて接続した時点)。発信・着信の通知では呼ばれない |
| `onCallEnded(UUID a, UUID b)` | 通話が終わったとき (どちらかが切る、または切断)。サーバー停止では発火しない |

切断はネットワークスレッドで検知されますが、リスナーは本体がサーバースレッドへ寄せてから呼びます。

## 例

```java
public final class VoiceLogger implements ModInitializer {
    @Override
    public void onInitialize() {
        AvcVoiceApi.get().addListener(new VoiceListener() {
            @Override
            public void onLoudnessChanged(UUID player, VoiceLoudness loudness) {
                if (loudness == VoiceLoudness.SHOUT) {
                    // 叫んだ時の演出など (軽い処理だけ)
                }
            }

            @Override
            public void onCallStarted(UUID caller, UUID callee) {
                // 通話成立
            }
        });

        // 例: 通話中のプレイヤーは SHOUT にさせない
        ServerTickEvents.END_SERVER_TICK.register(server -> {
            for (ServerPlayer p : server.getPlayerList().getPlayers()) {
                AvcVoiceApi api = AvcVoiceApi.get();
                if (api.isInCall(p.getUUID())
                        && api.loudness(p.getUUID()).orElse(VoiceLoudness.NORMAL) == VoiceLoudness.SHOUT) {
                    api.setLoudness(p, VoiceLoudness.NORMAL);
                }
            }
        });
    }
}
```

## 注意

- `state()` は自己申告の値で、実際に声が聞こえているかを表しません。
- `setLoudness` はプレイヤー自身の切り替えと同じ扱いなので、設定直後にプレイヤーが再度切り替えれば上書きされます。
