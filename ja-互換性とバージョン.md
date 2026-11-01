# 互換性とバージョン

## 2 つの版数

| 版数 | 現在の値 | 意味 |
|---|---|---|
| 配布 jar の版 | `2.3.0` (`avc-api-2.3.0.jar`) | 配布物のリリース番号 |
| `AvcApi.VERSION` | `2` | 公開 API の世代 (機能セットの版) |

`AvcApi.VERSION` は API に機能が追加されるたびに増える整数です。既存機能の互換を壊す変更は行わない方針です。使いたい機能が入った世代以上かどうかを実行時に確認できます。jar の版数とは別物です。

```java
if (AvcApi.VERSION >= 2) {
    // AvcWorldApi / AvcClientVoice / AvcClientAcoustics が使える
}
```

## 世代ごとの機能

| 世代 | 機能 |
|---|---|
| 1 | `api.voice` (サーバー側の音声状態の参照・声量の設定・イベント)。`api.live` / `api.live.client` も公開 API に含まれ、`AvcApi.VERSION` による世代の区別はない |
| 2 | `api.world` (スピーカー・トランシーバー購読・防音・録音)、クライアントの `api.voice.client` と `api.acoustics.client` |

## 互換性の約束

- 互換を保証するのは `jp.houlab.mochidsuki.advancedvc2_0.api` パッケージ以下のみです。
- `LiveListeningDelay` の 2 つの静的メソッドと `LocalMediaPreview` の 4 つのメソッドは、リフレクションで呼ぶ Mod があるためシグネチャが固定されています。
- 内部パッケージ (`fabric`、`client` など) は予告なく変わり、AdvancedVC の配布物では難読化されます。

## 対象環境

- Fabric のみ (Forge / NeoForge は非対象)
- Minecraft 26.2
- AdvancedVC 2.x

## 難読化する Mod 向け

自分の Mod に難読化ツールを使う場合は、`jp.houlab.mochidsuki.advancedvc2_0.api.**` の全クラス・全メンバー名を保持 (rename 禁止) してください。AdvancedVC の API をリフレクションで呼ぶ Mod は、名前が変わると動かなくなります。

## 未検証の挙動

録音イベント、スピーカーの `POWER` / `REMOVED`、他プレイヤーの発話状態の取得は、実機での確認が済んでいません ([[ja-サーバー-World-API]]、[[ja-クライアント-API]])。
