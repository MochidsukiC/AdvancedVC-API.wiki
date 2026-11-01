# はじめに

AdvancedVC API は、他の Fabric Mod から AdvancedVC (AVC) の音声状態・ワールド環境・音響を参照し、変化を受け取るための API です。対象は Fabric (Minecraft 26.2) のみです。

## 仕組み

- `avc-api-2.3.0.jar` は **コンパイル専用** です。api パッケージのクラスと `META-INF/LICENSE` だけを含み、単体ではロードできません。
- 実行時は **AdvancedVC 本体 (2.x) の導入が必須** です。`AvcVoiceApi.get()` などが返す実装は本体が提供します。
- 互換が保証されるのは `jp.houlab.mochidsuki.advancedvc2_0.api` 以下だけです。それ以外 (`fabric`、`client` など) は内部実装で、予告なく変わり、配布物では難読化されます。使わないでください。

## jar の入手

- [GitHub Releases](https://github.com/MochidsukiC/AdvancedVC-API/releases) から `avc-api-2.3.0.jar` をダウンロードする。
- または、リポジトリを clone して `./gradlew build` で jar を作る。
- Maven リポジトリでの公開は、現時点ではありません。

## Gradle (Fabric Loom)

jar をプロジェクトの `libs/` などに置き、コンパイル専用で参照します。

```groovy
dependencies {
    modCompileOnly files("libs/avc-api-2.3.0.jar")
    // Loom の設定によっては compileOnly files(...) でも可
}
```

jar を自分の Mod に同梱 (`include`) してはいけません。実装は AdvancedVC 本体が持つため、同梱しても動作しません。

## fabric.mod.json

Mod ID は `advancedvc2_0` です。

AVC が必須の場合:

```json
"depends": {
  "advancedvc2_0": "*"
}
```

AVC なしでも動く任意連携の場合は `depends` ではなく `suggests` に書きます。

```json
"suggests": {
  "advancedvc2_0": "*"
}
```

## 実行時の存在確認

任意連携では、API クラスに触れる前に AVC のロードを確認します。API クラスを直接参照するコードは別クラスに分け、確認が通った時だけ呼びます (AVC が無い環境で `NoClassDefFoundError` を避けるため)。

```java
public final class MyMod implements ModInitializer {
    @Override
    public void onInitialize() {
        if (FabricLoader.getInstance().isModLoaded("advancedvc2_0")) {
            AvcIntegration.init(); // AVC の API を参照するクラス
        }
    }
}

final class AvcIntegration {
    static void init() {
        if (AvcApi.VERSION < 2) return; // 使いたい機能の版を確認
        AvcVoiceApi.get().addListener(new VoiceListener() {
            @Override
            public void onConnected(UUID player) {
                // サーバースレッドで呼ばれる
            }
        });
    }
}
```

## 次に読むもの

- [[ja-スレッドとライフサイクル]] — どのスレッドから呼べるか
- [[ja-サーバー-Voice-API]], [[ja-サーバー-World-API]], [[ja-クライアント-API]], [[ja-ライブ再生-API]]
