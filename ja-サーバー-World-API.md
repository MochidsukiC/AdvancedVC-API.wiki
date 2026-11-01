# サーバー World API

パッケージ `jp.houlab.mochidsuki.advancedvc2_0.api.world`。スピーカー・トランシーバー購読・ブロックの防音レベルの照会と、これらとボイスレコーダー録音の変化の購読です。API 世代 2 (`AvcApi.VERSION >= 2`) で追加されました。

## 取得

```java
AvcWorldApi world = AvcWorldApi.get();
```

`addListener` / `removeListener` 以外はサーバースレッド専用で、違反すると `IllegalStateException` です ([[ja-スレッドとライフサイクル]])。

## AvcWorldApi

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `speakers(ServerLevel level)` | `List<SpeakerInfo>` | ロード済みのスピーカーすべて (電源 OFF 含む)。順序は不定 |
| `speakersOnChannel(ServerLevel level, int channel)` | `List<SpeakerInfo>` | 指定チャンネルを流している **電源 ON のものだけ** (ロード済みのみ)。順序は不定 |
| `frequenciesOf(UUID player)` | `Set<Integer>` | プレイヤーが購読している周波数 (電源 ON のトランシーバーを持っているもの)。不変の集合 |
| `listenersOn(int frequency)` | `Set<UUID>` | その周波数を購読しているプレイヤー。不変の集合 |
| `soundproofingLevel(ServerLevel level, BlockPos pos)` | `int` | ブロックの防音レベル。未設定は 0 |
| `addListener(WorldListener)` | `void` | 登録。N 回登録すると N 回呼ばれる。任意スレッド |
| `removeListener(WorldListener)` | `void` | 解除。未登録なら何もしない。任意スレッド |

`frequenciesOf` / `listenersOn` は、購読が無い場合のほか、リレーとの IPC が未起動・停止後も空集合を返します。「購読なし」と「リレー未接続」は区別できません。

### SpeakerInfo

`record SpeakerInfo(BlockPos pos, int channel, boolean powered, double referenceDistance, double broadcastRange)`

| 要素 | 意味 |
|---|---|
| `pos` | スピーカーの位置 |
| `channel` | 流しているチャンネル |
| `powered` | 電源が入っているか (レッドストーン入力あり) |
| `referenceDistance` | 基準距離 (ブロック)。この距離で音量が基準になる |
| `broadcastRange` | 音の届く最大距離 (ブロック)。基準距離の 3 倍 |

取得時点のスナップショットです。

### SpeakerChange

`ADDED` (サーバーが認識した: 設置またはチャンクロード) / `REMOVED` (手放した: 破壊またはチャンクアンロード) / `UPDATED` (チャンネルや音量などの設定変更) / `POWER` (電源の入り切り)

### RecordingMode

`MIC_ONLY` (持ち主のマイクだけ) / `MIC_AND_OUTPUT` (持ち主のマイクと、持ち主に聞こえている音声出力)

## WorldListener

全メソッドが `default` 実装で、すべてサーバースレッドで呼ばれます。

| メソッド | 発火条件 |
|---|---|
| `onSpeakerChanged(ServerLevel level, SpeakerInfo speaker, SpeakerChange change)` | `ADDED` / `REMOVED` は設置・破壊に加え、チャンクのロード・アンロードでも発火する。電源の入り切りは `POWER`、設定変更は `UPDATED`。`speaker` は変化 **後** の値 (`REMOVED` は手放す直前の値) |
| `onFrequenciesChanged(UUID player, Set<Integer> before, Set<Integer> after)` | 購読周波数が実際に変わったときだけ。プレイヤー退出による全解除でも発火 (`after` は空) |
| `onSoundproofingChanged(ServerLevel level, BlockPos pos, int oldLevel, int newLevel)` | 値が実際に変わったときだけ。スプレー・コマンドなど変更経路を問わない。同値の再設定では呼ばれない |
| `onRecordingStarted(UUID holder, RecordingMode mode)` | ボイスレコーダーが録音状態になった時点 (サーバーが録音セッションを確立した時点) |
| `onRecordingStopped(UUID holder)` | 録音が実際に外れたとき (停止操作・持ち替え・退出・エラーなど理由を問わない)。サーバー停止による終了では呼ばれない |

両手に持って同時に録音する場合、録音イベントはスロットごとに発火します。

> **録音される側の同意の仕組みは AdvancedVC に存在しません。** `onRecordingStarted` / `onRecordingStopped` は開始・終了を知らせる通知であり、承認や拒否の手段ではありません。

## 検証状況

実機で動作を確認した範囲と、未確認の範囲を区別して記載します。

- 確認済み: スピーカーの `ADDED`、周波数の接続時 (`[]` から `[2]`) と退出時 (`[2]` から `[]`) の発火、防音レベルの変化 (0 から 2 で 1 回、同値の再設定で 0 回、2 から 0 で 1 回)、すべてサーバースレッドでの配送。
- **未検証**: 録音イベント (`onRecordingStarted` / `onRecordingStopped`)、スピーカーの `POWER` / `REMOVED`。仕様どおり実装されていますが、実機での確認は済んでいません。これらに依存する場合は、ご自身の環境で動作を確かめてください。

## 例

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
        // after が空なら全解除 (退出を含む)
    }

    @Override
    public void onSoundproofingChanged(ServerLevel level, BlockPos pos, int oldLevel, int newLevel) {
        // oldLevel != newLevel が保証される
    }
});

// サーバースレッドで照会
ServerTickEvents.END_SERVER_TICK.register(server -> {
    ServerLevel overworld = server.overworld();
    int on = AvcWorldApi.get().speakersOnChannel(overworld, 1).size();
});
```

## 注意

- `speakers` / `speakersOnChannel` はロード済みチャンクのものだけです。アンロードされたスピーカーは含まれず、チャンクの出入りで `ADDED` / `REMOVED` が発火します。「ブロックの設置・破壊」と混同しないでください。
