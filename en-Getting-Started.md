# Getting Started

The AdvancedVC API lets other Fabric mods read AdvancedVC (AVC) voice state, world environment and acoustics, and subscribe to changes. It targets Fabric on Minecraft 26.2 only.

## How it works

- `avc-api-2.3.0.jar` is **compile-time only**. It contains the `api` package classes and `META-INF/LICENSE`, and cannot be loaded on its own.
- At runtime **AdvancedVC 2.x must be installed**. The implementations returned by `AvcVoiceApi.get()` and friends are provided by the AVC mod.
- Only the `jp.houlab.mochidsuki.advancedvc2_0.api` package and below is covered by compatibility promises. Everything else (`fabric`, `client`, ...) is internal, may change without notice and is obfuscated in releases. Do not use it.

## Getting the jar

- Download `avc-api-2.3.0.jar` from [GitHub Releases](https://github.com/MochidsukiC/AdvancedVC-API/releases).
- Or clone the repository and run `./gradlew build`.
- There is no Maven repository yet.

## Gradle (Fabric Loom)

Put the jar in e.g. `libs/` and reference it as compile-only:

```groovy
dependencies {
    modCompileOnly files("libs/avc-api-2.3.0.jar")
    // compileOnly files(...) also works depending on your Loom setup
}
```

Do not bundle (`include`) the jar in your mod: the implementation lives in AdvancedVC, so a bundled copy would not work.

## fabric.mod.json

The mod ID is `advancedvc2_0`.

If AVC is required:

```json
"depends": {
  "advancedvc2_0": "*"
}
```

If your mod works without AVC, use `suggests` instead:

```json
"suggests": {
  "advancedvc2_0": "*"
}
```

## Checking for AVC at runtime

For optional integration, check that AVC is loaded before touching any API class. Keep code that references API classes in a separate class and call it only after the check (this avoids `NoClassDefFoundError` when AVC is absent).

```java
public final class MyMod implements ModInitializer {
    @Override
    public void onInitialize() {
        if (FabricLoader.getInstance().isModLoaded("advancedvc2_0")) {
            AvcIntegration.init(); // class that references the AVC API
        }
    }
}

final class AvcIntegration {
    static void init() {
        if (AvcApi.VERSION < 2) return; // check the generation you need
        AvcVoiceApi.get().addListener(new VoiceListener() {
            @Override
            public void onConnected(UUID player) {
                // called on the server thread
            }
        });
    }
}
```

## Next

- [[en-Threading-and-Lifecycle]] - which thread may call what
- [[en-Server-Voice-API]], [[en-Server-World-API]], [[en-Client-API]], [[en-Live-Playback-API]]
