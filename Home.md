# AdvancedVC API

**日本語** / **English**

AdvancedVC API は、Fabric 向け Minecraft Mod「AdvancedVC」(AVC) を他の Mod から利用するための公開 API です。
The AdvancedVC API lets other Fabric mods read and react to AdvancedVC (AVC) state.

- リポジトリ / Repository: https://github.com/MochidsukiC/AdvancedVC-API
- 配布物 / Artifact: `avc-api-2.3.0.jar` (コンパイル専用 / compile-time only)
- 実行時は AdvancedVC 2.x (Fabric, Minecraft 26.2) が実装を提供します。 / At runtime, AdvancedVC 2.x (Fabric, Minecraft 26.2) provides the implementation.
- Mod ID: `advancedvc2_0`
- ライセンス / License: MIT (api パッケージのみ / `api` package only)

## 日本語

1. [[ja-はじめに]]
2. [[ja-スレッドとライフサイクル]]
3. [[ja-サーバー-Voice-API]]
4. [[ja-サーバー-World-API]]
5. [[ja-クライアント-API]]
6. [[ja-ライブ再生-API]]
7. [[ja-互換性とバージョン]]
8. [[ja-ライセンス]]

## English

1. [[en-Getting-Started]]
2. [[en-Threading-and-Lifecycle]]
3. [[en-Server-Voice-API]]
4. [[en-Server-World-API]]
5. [[en-Client-API]]
6. [[en-Live-Playback-API]]
7. [[en-Compatibility-and-Versioning]]
8. [[en-License]]

## 版 / Versions

| 項目 / Item | 値 / Value |
|---|---|
| 配布 jar / Artifact | `avc-api-2.3.0.jar` |
| `AvcApi.VERSION` (API 世代 / API generation) | `2` |
| 対象 / Target | Fabric, Minecraft 26.2, AdvancedVC 2.x |

jar の版数と `AvcApi.VERSION` は別物です。詳しくは [[ja-互換性とバージョン]] / [[en-Compatibility-and-Versioning]]。
The jar version and `AvcApi.VERSION` are different numbers; see the compatibility pages.

## 機能の対応 / Feature map

| パッケージ / Package | 側 / Side | ページ / Page |
|---|---|---|
| `api.voice` | Server | [[ja-サーバー-Voice-API]] / [[en-Server-Voice-API]] |
| `api.world` | Server | [[ja-サーバー-World-API]] / [[en-Server-World-API]] |
| `api.voice.client`, `api.acoustics.client` | Client | [[ja-クライアント-API]] / [[en-Client-API]] |
| `api.live`, `api.live.client` | Server + Client | [[ja-ライブ再生-API]] / [[en-Live-Playback-API]] |
