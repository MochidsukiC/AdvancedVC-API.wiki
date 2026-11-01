# ライブ再生 API

パッケージ `jp.houlab.mochidsuki.advancedvc2_0.api.live` (サーバー) と `api.live.client` (クライアント)。ライブ演出向けに、伴奏の再生制御・ローカルプレビュー・聴取遅延を提供します。照明など、音に合わせた演出をする Mod を想定しています。

> **実行時の前提**: 伴奏の再生 (`LivePlaybackApi`) は、AdvancedVC の PA 卓 (ミキシングコンソール) と AOO セッションの機能を使います。`schedulePlayback` が成功するには、伴奏装置に PA 卓がつながっていて、そのセッションが ACTIVE である必要があります。これらの機能を利用できるかは AdvancedVC 本体側の提供条件に従います (この API 自体は MIT ですが、本体の機能の利用条件は別です。[[ja-ライセンス]] 参照)。API を呼べても、機能が使えない環境では `NOT_LINKED` / `SESSION_NOT_ACTIVE` などが返ります。`LocalMediaPreview` は PA 卓・AOO セッションとは無関係です。

## 仕組み

伴奏はリレーが 1 台の AOO クライアントとして PA 卓のセッションへ流します。演者は AOO で聴き、観客 (スピーカーライン) は全演者と揃えた位置で `alignmentDelayMs` (H) だけ遅れて聴きます。サーバーはリレーへ「サーバー時刻 T0 に曲内位置 `fromMs` を送出せよ」と要求します。

## LivePlaybackApi (サーバー)

```java
LivePlaybackApi live = LivePlaybackApi.get();
```

`addPlaybackListener` 以外はサーバースレッド専用で、他スレッドからは `IllegalStateException` です。時刻はサーバーの `System.currentTimeMillis()` (ms)。

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `mediaPlayers(MinecraftServer server)` | `List<MediaPlayerRef>` | 全ディメンションの伴奏装置 (メディアプレイヤーブロック)。**ロード済みチャンクのものだけ** |
| `schedulePlayback(ServerLevel level, BlockPos mediaPlayer, long startAtServerMs, long fromMs)` | `PlaybackResult` | サーバー時刻 `startAtServerMs` に曲内位置 `fromMs` を送出するよう予約する。再生中なら予約し直す |
| `stop(ServerLevel level, BlockPos mediaPlayer)` | `PlaybackResult` | 停止。冪等 (停止中でも `APPLIED`)。リレーに届かなければ `RELAY_UNAVAILABLE` |
| `status(ServerLevel level, BlockPos mediaPlayer)` | `Optional<PlaybackStatus>` | 再生状態。チャンク未ロード、または伴奏装置でなければ空 |
| `addPlaybackListener(PlaybackListener)` | `void` | リスナー登録。任意スレッド。削除メソッドは無い |

### schedulePlayback の事前確認

次を満たさないと要求は送られません。

- 伴奏装置に URL が設定されている
- PA 卓がつながっていて、そのセッションが ACTIVE
- 曲が Ready (リレーが読み込み完了)
- リレーと IPC でつながっている
- `startAtServerMs` が現在より **500ms 以上、3600000ms (1 時間) 以内** の先
- `fromMs` が 0 以上、曲の長さ未満

通ると `APPLIED` を返します。`APPLIED` は **「リレーへ要求を送った」という意味で、受理ではありません**。リレーの受理・拒否は `PlaybackListener` に非同期で届きます (リレーも曲長で範囲を検査し、範囲外は理由つきで拒否します)。

### PlaybackResult

`record PlaybackResult(Status status, String message)`。`message` は人が読むための説明で、書式は保証されません。

| Status | 意味 |
|---|---|
| `APPLIED` | 事前確認を通り、リレーへ要求を送った |
| `NOT_LOADED` | ブロックのあるチャンクがロードされていない |
| `NOT_A_MEDIA_PLAYER` | 指定座標が伴奏装置ではない |
| `NO_URL` | URL が設定されていない |
| `NOT_LINKED` | PA 卓がつながっていない、またはつないだ PA 卓がロードされていない |
| `SESSION_NOT_ACTIVE` | つないだ PA 卓の AOO セッションが稼働中 (ACTIVE) でない |
| `NOT_READY` | リレーが曲を読み込み終えていない |
| `RELAY_UNAVAILABLE` | リレーとの IPC がつながっていない |
| `INVALID_ARGUMENT` | 開始時刻が過去・近すぎる・遠すぎる、曲内位置が負など |

### MediaPlayerRef

`record MediaPlayerRef(ResourceKey<Level> dimension, BlockPos pos, String url, Optional<GlobalPos> linkedConsole)`。取得時点のスナップショット。`url` は未設定なら空文字、`linkedConsole` は未設定なら空。

### PlaybackStatus

`record PlaybackStatus(...)`。取得時点のスナップショット。読み込み・再生の値はリレーの最新の状態報告によります。

| 要素 | 型 | 意味 |
|---|---|---|
| `url` | `String` | 曲の URL (未設定なら空文字) |
| `statusKnown` | `boolean` | リレーから状態を受けたことがあるか。false なら読み込み・再生の値は既定値 |
| `ready` / `loading` | `boolean` | 読み込み完了 / 読み込み中 |
| `durationMs` | `long` | 曲の長さ (ms)。未読み込みなら 0 |
| `playing` | `boolean` | 再生中か。開始待ちの予約中も true |
| `startAtServerMs` | `long` | 開始サーバー時刻 T0。停止中は 0 |
| `fromMs` | `long` | T0 の時点の曲内位置 (ms) |
| `positionMs` | `long` | リレーが最後に報告した再生位置 (ms) |
| `alignmentDelayMs` | `double` | スピーカーラインの待ち時間 H (ms)。再生状態に関係なく、つないだ PA 卓のセッションの今の値。セッションが ACTIVE でなければ 0 (`sessionActive` = false で区別) |
| `clockDeltaMs` | `int` | リレーの壁時計 − サーバーの壁時計 (ms)。直近の再生要求の時点 |
| `failureReason` | `String` | 読み込み・再生の失敗理由 (無ければ空文字) |
| `linkedConsole` | `Optional<GlobalPos>` | つないだ PA 卓 |
| `sessionActive` | `boolean` | つないだ PA 卓の AOO セッションが ACTIVE か |
| `songStartMs` | `double` | 実効の曲始め時間 (ms)。`songStartMode` が AUTO なら `detectedSongStartMs`、MANUAL なら手入力の値 |
| `detectedSongStartMs` | `double` | リレーがロード完了時に推定した曲始め時間 (ms)。Ready でない・状態未受信なら 0 |
| `songStartConfidence` | `float` | その推定の信頼度 (0〜1)。Ready でなければ 0 |
| `songStartMode` | `SongStartMode` | `AUTO` (推定値、既定) / `MANUAL` (手入力) |

曲始め時間は音源の中で曲が鳴り始める位置で、照明側の曲頭フラグと対応付けるためのものです。リレーの再生には使われません。

#### 照明のアンカー

音源位置 p は サーバー時刻 `T0 + (p − fromMs)` に鳴ります。したがって曲頭は サーバー時刻 `startAtServerMs + songStartMs − fromMs` に鳴ります。照明の曲頭フラグをここに置いてください。H (`alignmentDelayMs`) や観客の遅延はアンカーに足さず、各クライアントが `LiveListeningDelay` の値を足して描きます。

### PlaybackListener

全メソッドが `default` 実装で、サーバースレッドで呼ばれます。API 経由の操作だけでなく、GUI の単独試験やリレー側の終了 (曲の終わり、PA 卓のセッション停止) でも呼ばれます。例外は記録されて処理は続行します。

| メソッド | 発火条件 |
|---|---|
| `onPlaybackScheduled(MediaPlayerRef mediaPlayer, long startAtServerMs, long fromMs)` | リレーが予約を受理した。再生中の予約し直しでも呼ばれる |
| `onPlaybackStopped(MediaPlayerRef mediaPlayer)` | 再生が停止した (停止要求が受理された、またはリレーの状態が再生中でなくなった) |
| `onPlaybackRejected(MediaPlayerRef mediaPlayer, String reason)` | 予約をリレーが拒否した (セッション非 ACTIVE、曲未準備、開始時刻が範囲外など)、または届かなかった。`reason` は人が読むためのもので書式は保証されない |

### 例

```java
public final class ShowController implements ModInitializer {
    @Override
    public void onInitialize() {
        LivePlaybackApi.get().addPlaybackListener(new PlaybackListener() {
            @Override
            public void onPlaybackScheduled(MediaPlayerRef ref, long startAtServerMs, long fromMs) {
                // 受理された。ここで照明のアンカーを確定する
            }

            @Override
            public void onPlaybackRejected(MediaPlayerRef ref, String reason) {
                MyMod.LOGGER.warn("playback rejected at {}: {}", ref.pos(), reason);
            }
        });
    }

    /** サーバースレッドから呼ぶこと。3 秒後に曲頭から再生する。 */
    public static void start(ServerLevel level, BlockPos pos) {
        long t0 = System.currentTimeMillis() + 3000;
        long fromMs = 0;
        PlaybackResult r = LivePlaybackApi.get().schedulePlayback(level, pos, t0, fromMs);
        if (r.status() != PlaybackResult.Status.APPLIED) {
            MyMod.LOGGER.warn("not scheduled: {} {}", r.status(), r.message());
            return;
        }
        LivePlaybackApi.get().status(level, pos).ifPresent(st -> {
            long songHeadServerMs = t0 + (long) st.songStartMs() - fromMs;
            // 照明の曲頭フラグを songHeadServerMs に置く
        });
    }
}
```

## LocalMediaPreview (クライアント)

パッケージ `api.live.client`。自分のイヤホンにだけメディアを鳴らすローカルプレビューで、演出編集中の確認用です。伴奏装置・PA 卓・AOO セッションとは無関係で、送信ミックスには入りません。どのスレッドからでも呼べます。サーバーから切断すると停止します。

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `isAvailable()` | `boolean` | ネイティブ音声エンジンが稼働しているか。稼働していなければ `play` は音を出せない |
| `play(String url, long fromMs, long startDelayMs)` | `void` | 今から `startDelayMs` 後に曲内位置 `fromMs` が鳴るよう再生する。再生中なら置き換える |
| `stop()` | `void` | 停止。プレビュー中でなければ何もしない |
| `playoutPositionMs()` | `long` | 聞こえている曲内位置 (ms)。鳴っていなければ -1 |

`play` の例外:

- `IllegalArgumentException`: URL が空、scheme が http/https 以外、host が無い、`fromMs` が負、`startDelayMs` が 0〜3600000 (1 時間) の範囲外。
- `IllegalStateException`: ネイティブエンジンが稼働していない。

ダウンロードが開始時刻に間に合わなかった場合は、遅れた分を読み捨てて時間軸に合わせます (曲長を超えていれば鳴らしません)。

### 宛先の制限

- URL は http/https のみ。
- ダウンロード前に host を DNS 解決し、解決先が loopback / link-local / private (site-local) / unique-local (fc00::/7) / any-local / multicast / 0.0.0.0/8 / 100.64.0.0/10 (CGNAT) のいずれかなら取得を拒否します。
- redirect は自動追従せず、Location ごとに同じ検証をして手動で追います (上限 5 回)。
- scheme 不正と host 欠落は `play` が同期的に例外で拒否します。**DNS 解決以降の拒否 (非公開アドレス・redirect 先・解決失敗) は非同期のため例外になりません**。理由をログに記録して再生を取り下げ、`playoutPositionMs()` は -1 のままです。
- 検証と接続で名前解決が別々に行われるため、検証後に応答を差し替える DNS rebinding は防げません。信頼できない URL を渡さないでください。

```java
if (LocalMediaPreview.isAvailable()) {
    LocalMediaPreview.play("https://example.com/song.ogg", 30_000, 500);
}
// 聞こえている位置を照明エディタの再生ヘッドに使う
long pos = LocalMediaPreview.playoutPositionMs(); // 鳴っていなければ -1
```

## LiveListeningDelay (クライアント)

パッケージ `api.live.client`。このクライアントの聴取遅延です。どのスレッドからでも呼べます。**シグネチャは固定**で、照明 Mod がリフレクションで呼ぶ前提のため変更されません。

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `static double listeningDelayMs()` | `double` | リレーが曲の時間 t の伴奏を送出した瞬間から、このクライアントの耳に届くまでの遅延 (ms)。不明なら -1 |
| `static String listeningPath()` | `String` | 聴取の経路 |

`listeningPath()` の値:

- `"PERFORMER"`: AOO セッション参加中 (イヤモニ)
- `"AUDIENCE"`: セッションのチャンネルを流すスピーカーが聞こえる
- `"NONE"`: どちらでもない

`listeningDelayMs()` が -1 になるのは、経路が `"NONE"` のとき、経路はあるが成分がまだ測れていないとき、および tick が 1 秒以上止まっている間 (ネイティブ音声エンジンの停止・ワールド外など) です。tick が止まっている間は `listeningPath()` も `"NONE"` になります。値は 250ms の移動中央値で平滑され、急変は 1 秒かけて寄せられます。

照明のアンカー (上記) にこの遅延を足して描くと、各自が実際に聞く音に照明が合います。人ごとにタイミングが違うのが正しい動作です。

トランシーバーだけで聴いている観客は `"NONE"` / -1 になります (経路を特定できないため)。そのため、フォールバックの遅延値を自分で持つことを推奨します。

```java
double d = LiveListeningDelay.listeningDelayMs();
long drawAtServerMs = anchorServerMs + (d >= 0 ? (long) d : FALLBACK_DELAY_MS);
```
