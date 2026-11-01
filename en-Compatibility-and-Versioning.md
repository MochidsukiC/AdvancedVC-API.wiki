# Compatibility and Versioning

## Two version numbers

| Version | Current value | Meaning |
|---|---|---|
| Released jar version | `2.3.0` (`avc-api-2.3.0.jar`) | Release number of the artifact |
| `AvcApi.VERSION` | `2` | Public API generation (feature-set version) |

`AvcApi.VERSION` is an integer that increases whenever features are added to the API. The policy is not to make changes that break existing features. You can check at runtime whether the generation that introduced the feature you want is present. It is unrelated to the jar's version number.

```java
if (AvcApi.VERSION >= 2) {
    // AvcWorldApi / AvcClientVoice / AvcClientAcoustics are available
}
```

## Features by generation

| Generation | Features |
|---|---|
| 1 | `api.voice` (server-side voice state, loudness setting, events). `api.live` / `api.live.client` are also part of the public API; `AvcApi.VERSION` does not distinguish them by generation |
| 2 | `api.world` (speakers, transceiver subscriptions, soundproofing, recording), client-side `api.voice.client` and `api.acoustics.client` |

## Compatibility promise

- Only the `jp.houlab.mochidsuki.advancedvc2_0.api` package and below is covered.
- The two static methods of `LiveListeningDelay` and the four methods of `LocalMediaPreview` have fixed signatures because some mods call them by reflection.
- Internal packages (`fabric`, `client`, ...) may change without notice and are obfuscated in AdvancedVC releases.

## Supported environment

- Fabric only (Forge / NeoForge not supported)
- Minecraft 26.2
- AdvancedVC 2.x

## If you obfuscate your own mod

Keep all class and member names under `jp.houlab.mochidsuki.advancedvc2_0.api.**` unrenamed. A mod that calls the AdvancedVC API by reflection breaks if those names change.

## Unverified behaviour

Recording events, speaker `POWER` / `REMOVED`, and other players' speaking state have not been confirmed in live testing ([[en-Server-World-API]], [[en-Client-API]]).
