# 描画

ゲームの見た目は、描画の world が組んだフレームを host に渡して描く（[world](../design/worlds.md#描画はコンテンツ)）。engine（`thirsty <game>`）は、ゲームの `Thirsty.eure` が描画 pipeline を選んでいれば、既定で窓を開いて描く。描画のない実行（`--headless`、[running](running.md)）は描画の MOD を読まず、出力も変わらない。

## 部品

| 場所 | 役割 |
| --- | --- |
| `<game>/render/` | 描画の MOD（どのゲームも同じ内容）。描画 world `render::view`（namespace `render::frames`）、フレームの型 `Rect`・`Camera`・`Frame`、組み立て `build_frame`（layer の順に安定に並べる）と、渡す関数 `present` |
| `<game>/view/` | ゲームの見た目の MOD。描画 world に置く `PhaseDone(Main, <最後の phase>)` の trigger が、`query_in_world` で main の component を読み、`Rect` の list にして `present` を呼ぶ |
| `src/host.taut`・`src/cli.taut` | engine の host：窓（tauto-lang/draw の `totes/winit`）と GPU device（同 `totes/wgpu`）を持ち、メインスレッドと engine の task の受け渡し、画面外の書き出し、キー入力、Escape・窓を閉じたときの停止を行う。どの pipeline でも同じ |
| `totes/pipeline/` | 描画 pipeline の plugin の interface `Plugin(F, S)` |
| `plugins/rects/` | 標準の pipeline の plugin `rects`：`<game>/render` のフレームを `totes/frames` で復号し、letterbox に合わせて矩形をインスタンス描画する |
| `plugins/iso/` | pipeline の plugin `iso`：箱を固定の等角投影で、深度バッファを使って描く（[iso](#iso箱を斜め上から見る)） |
| `src/pipelines.taut` | engine に link した plugin の名前の表 |
| `totes/frames/` | `rects` が使う純粋な部分：渡された値（engine のヒープの中にあるまま読む）から `HostFrame` への復号、画素への配置 `layout`、PPM |

### 位置をどう知るか

描画の MOD はゲームの component を知らない。位置の component を描画の MOD が持ってゲームに書かせる形と、ゲームごとの抽出の system を書く形のうち、後者にした。前者は main の entity に component を足し、毎 tick の同期の system も要るので、main の版・セーブ・テキストの出力が変わる。後者は main に何も足さず、ゲームが自分の component を読む十数行で済む（cells は四つの素材の位置、boids は位置）。

## ゲームに足す

`Thirsty.eure`：

```eure
@ content
mods = ["world", "stone", "sand", "water", "wood", "health", "fire", "field"]

@ render
pipeline = "rects"
mods = ["render", "view"]
```

`render.pipeline` は描く pipeline の plugin の名前、`render.mods` はフレームを組む MOD（描画のある実行でだけ読む）。

各ゲームは、自分の root に `render` の MOD（`cells/render`・`boids/render`。内容は同じ）を持つ。

`cells/view/Tauto.eure` は `workspace { members = ["systems"] }`。`cells/view/systems/Tauto.eure` は `render-systems { path = "../../render/systems" }` と、読む component の tote に依存する。`cells/view/systems/src/look.taut` の要点：

```tauto
import render_systems::view { Frames, present }
import render_systems::frame { Camera, Frame, Rect, cell_rect }

pub struct Fire {}   // PhaseDone(Main, Fire) の marker：main の最後の phase

pub(open) struct Grains { position: &Position, sand: &Sand }

@trigger!(#("look", Placement { namespaces: [named(Frames::namespace())] })) => fn look::trigger
pub fn look(trigger: PhaseDone(Main, Fire)): Unit ! {query_in_world(Main, Grains), …, present_frame(Frame)} {
  match trigger { PhaseDone {} => #() }
  let sand := squares(grains(perform query_in_world(<W: Main, T: Grains>).iter()), 3770704127, 1) // 0xE0C060FF
  …
  present(Camera { x: 0, y: 0, w: 8, h: 4 }, 64, 32, 404234495, append(stone, append(wood, append(sand, water))))
}
```

`Rect { x, y, w, h, rgba, layer }` はゲームの単位の整数（y は上向き）、色は `0xRRGGBBAA`。`Camera` は見せる平面の矩形、`width`・`height` は画面外の画像の画素数、四つ目の引数は背景色。layer の小さいものから、同じ layer では渡した順に描く。

描画のある実行で `--dump` を付けると、テキストの出力に描画 world の行が一つ増える（`namespace render::frames slot=0 tick=N primary active`、各 tick の出力の main の後）。trigger は何も保存しない。

## host への受け渡し

`present_frame(T)`（`api::world`）は、world ごとの最新の値を host に渡す。engine の run loop（`src/run.taut`）は tick の後に `host_exchange(frames)` を行い、host は続けるかどうかと、world の inbox へ送る値を返す。描画のない実行は「続ける、何も送らない」と答える。

engine のスレッド（`Tauto.eure` の `rust { main-thread = true  executor = "threads" }`）：

- プロセスのメインスレッド（OS 既定の 8 MiB）：窓を開き、イベントを pull し、最新のフレームを plugin の `draw` で描く。浅いコードだけ。
- engine の task（1024 MiB）：`run_project` 全体。VM・content のコンパイル、plugin の `decode` もここ。
- 二つの間は `Mutex(Slot(F))`：engine はフレームを plugin の `decode` で `F` にして置き、窓は最新だけを描く（古いものは捨てる）。`--frames` では engine が前のフレームが書き出されるまで待つので、tick ごとに一枚になる。窓のキーの押下・解放は `render::view` の inbox へ `Key { code, pressed }` として送る（cells の `look` は R の押下を読み、main へ新しい盤面を頼む）。窓を閉じるか Escape を押すと、engine はその tick の後で止まる。F5（`Code(F5)`）も host が取り、content には送らない：game を最初の状態からやり直す（[やり直す](running.md#やり直すf5)）。
- `--headless` でも engine は task で動き（メインスレッドの stack では足りない）、メインスレッドは終わるのを待つだけで、窓も device も開かない。

`Arc` の費用：task を起こすと生成された Rust の `Shared` の値が `Rc` から `Arc` になる。release build の boids で、60 tick の差分から tick の眠り（10 ms）を引くと、`Rc`（task のない前の engine）は 1 tick 約 8.0 ms、`Arc` で engine を task にしたものは約 12.3 ms だった（3 回ずつ、wall clock）。engine は今は描画のない実行も task で動かすので、この差は `--headless` にもかかる。

## pipeline の plugin

描画 pipeline は、決まった interface を実装する tote である（`totes/pipeline/src/pipeline.taut`）。`F` は plugin のフレームの型、`S` は plugin が描画の間に持つ GPU の物（pipeline・buffer など）。engine は `F` の中身を知らない。

```tauto
pub(open) struct Plugin(F: Shared, S: Shared) {
  decode: (&Heap, &Types, Handle) -> Result(F, Text) ! {div, divzero, overflow},
  size: (&F) -> i64 × i64,
  init: (&mut Device, Target, i64, i64) -> Result(S, Text) ! {div, divzero, overflow},
  resize: (S, i64, i64) -> S,
  draw: (&mut Device, S, &F) -> Result(S × FrameStatus, Text) ! {div, divzero, overflow},
  close: (&mut Device, S) -> Unit,
}
```

- `decode`：content が `present_frame` で渡した値（`render::view` の最新）を `F` にする。値は engine のヒープの中にあるまま渡される（ヒープ、その世代の型、値の handle。`totes/repr/src/view.taut` で読む）。`F` にヒープの中身を残さない。engine の task で動くので深い再帰でよい。`Err` は実行をそのメッセージで止める。
- `size`：`F` の画素の大きさ。`--frames` で `--size` がないときの画像の大きさ。
- `init`：engine が用意した target（窓の surface か画面外の RGBA8）とその画素の大きさで、`S` を作る。
- `resize`：同じ target の新しい大きさ（窓の大きさ・倍率が変わったとき）。
- `draw`：target 全体を消して `F` を描き、submit する。窓では surface の状態（`Submitted`・`Outdated`・`Lost`・`TimedOut`、tauto-lang/draw の `totes/wgpu` の README）を返し、engine が作り直しや描き直しをする。
- `close`：`init` が作ったものを放す（target は engine が放す）。

`init`・`resize`・`draw`・`close` はメインスレッドで動くので、浅いコードにする。テクスチャを使う pipeline や別のフレームの型の pipeline も、同じ interface で書ける（`Device` で texture・別の shader を作り、`decode` で自分のフレームの型を読む）。

### pipeline を選ぶ

ゲームは `Thirsty.eure` の `render.pipeline` に名前を書く。コマンドラインの `--pipeline NAME` がそれより優先する。知らない名前は、使える名前を並べたエラー（`unknown rendering pipeline "x"; available: rects, iso`、終了コード 1）になる。

### pipeline を足す

Tauto は実行時にコードを読み込めないので、plugin は build のときに engine に link する。

1. `plugins/<名前>/` に tote を作り、`pipeline`・`wgpu`（と自分の使う tote）に依存して、`pub fn <名前>_plugin(): Plugin(F, S)` を公開する。plugin が自分の bridge（extern）を持つなら、engine の `trust.extern` に足して承認し直す。
2. engine の `Tauto.eure` の `dependencies` に一行足す（`<名前> { path = "plugins/<名前>" }`）。
3. `src/pipelines.taut` に plugin の import を足し、`draw_with` に一行足し（`"<名前>" => Some(host(<名前>_plugin(), out, args))`）、`available` の list に名前を足す。

ゲームごとの接着コードは要らない。ゲーム自身の依存から plugin を選べるようにするのは、予定している「MOD を依存にする」変更と一緒に行う。それまでは engine の root が link したものからだけ選べる。

## 動かす

engine は Rust backend で build した一つの実行ファイル `thirsty` である（[running](running.md#build-する)）。`Tauto.eure` の trust の節（extern の wgpu・winit、`run.env`、`run.div`）は、初めて使うとき、または変えたときに一度だけ承認が要る。

```sh
tauto build --approve-trust --yes --release --backend rust .
B=target/tauto/target/release/thirsty
```

窓（既定。今のモニターのボーダーレス全画面、winit の `Fullscreen::Borderless(None)`）：

```sh
$B cells
$B cells --ticks 200
```

cells のキー：`R` で新しい盤面、`F` で火を付ける、Escape か窓を閉じると止まる。

`--windowed WxH`（例 `--windowed 1280x720`）は、その物理画素の大きさの普通の窓で開く。Escape を押すか窓を閉じると、engine はその tick の後で止まり、実行が終わる。`--ticks` がなければ止めるまで動く。step の上限は `Tauto.eure`（`trust.run.div = true`）で切ってあるので、長い実行でも環境変数は要らない。

画面外（PPM P6、`DIR/frame-0001.ppm` から tick ごと）：

```sh
mkdir -p target/frames
$B cells --frames target/frames --ticks 3
```

GPU のアダプターがなければ `no adapter: …` で終了コード 1。`--size WxH`（例 `--size 2560x1440`）を付けると、各フレームをその大きさの画像に、窓と同じ合わせ方で描く。

窓も GPU も使わない実行（テスト、測定、`src/verify.taut`）は `--headless` を付ける。`render.pipeline` のないゲームは、付けなくても描画のない実行になる。`--dump`・`--trace` は描画の有無を変えない。

フレームは窓に合わせて拡大し、camera の縦横比を保って中央に置く。余りは背景色で埋める（letterbox）。camera の 1 単位に 1 画素以上入るときは、全単位に同じ整数の画素数を割り当てるので、マス目のゲームのマスは同じ大きさの正方形のまま、ぼけずに出る。入らないときは、同じ縦横比で入る最大の大きさにする。camera の外の矩形は letterbox に出ないよう切る。窓の大きさや倍率が変わると、その大きさで合わせ直す。例えば 2560×1440 では、cells（camera 64×36）は 1 単位 40 画素の 2560×1440 をちょうど埋めて、boids（40×40）は 1 単位 36 画素の 1440×1440 を左右 560 画素ずつ空けて置く。（ここまで `rects` の振る舞い。）

cells は暗い背景（`0x181820`）の上の 64×36 のマス目として、灰の石・茶の木・黄の砂・青の水が出る。始めと、10 秒（200 tick）ごとと、R を押したとき（数え直す）に、盤面を消して新しい乱数の盤面（石と木の棚、床の石の山、その上の砂と水の湧き口）を置く（`cells/board/systems/src/board.taut`。R は描画 world の `look` が main へ `NewBoard` を送る）。砂と水は tick ごとに落ちて流れ、床（y = 0）・天井（y = 35 の上）・左右の壁（x = 0 と 63 の外）で止まる（`cells/world/components/src/position.taut` の `Cells::inside`）。

boids は端でつながった 40×40 の世界（位置と速度は単位の百分の一。[flock の components](../../boids/flock/components/src/components.taut)）の全体を、画面外では 320×320 に、各 boid を 1 単位の明るい四角で描く。群れは数 tick で向きをそろえ、まとまって飛び、端から出ると反対の端から戻る。

```sh
$B boids --ticks 300
```

画素の試験（`rects` で固定の 8×4 の場面を engine の画面外の経路 `render_offscreen` で描き、全画素で照合し、同じ場面を 20×14 に合わせた letterbox も照合する。アダプターがなければ `skipped: no GPU adapter` で終了コード 77）。`src/verify.taut` もこれを build して走らせる。GPU が使える環境で実行する：

```sh
tauto build --yes --release --backend rust src/pixels.taut
target/tauto/run-<hash>/target/release/pixels
# 実際の game の確認：2560×1440 に合わせた cells の 1 枚
$B cells --frames target/frames --size 2560x1440 --ticks 1
```

純粋な部分の試験：`(cd totes/frames && tauto test tests)`、root の `tests/render_frame.taut`・`tests/present_frame.taut`。

## iso：箱を斜め上から見る

`iso` は、直方体（箱）を固定の等角投影で描く pipeline の plugin である（`plugins/iso/`）。カメラの向きは変えられない。動かせるのは、見る場所（pan）と大きさ（zoom）だけである。箱はどの順に渡してもよい。tauto-lang/draw の `totes/wgpu` の深度つきの pipeline（`Pipeline::create_depth`）が、画素ごとに最も手前の面を残す。

### フレームの形

`iso` が読むのは、次の field を持つ値である。ほかの field は読まない。

```tauto
pub(open) struct Box { x: i64, y: i64, z: i64, w: i64, d: i64, h: i64, rgba: i64 }
pub(open) struct Eye { x: i64, y: i64, zoom: i64 }
// eye: Eye, width: i64, height: i64, clear: i64, boxes: List(Box)
```

- 座標は x が東、y が北、z が上の整数。単位はゲームが決める。
- `Box` は (`x`, `y`, `z`) から (`x + w`, `y + d`, `z + h`) までの直方体。`rgba` は `0xRRGGBBAA` で、不透明に描く（アルファは使わない）。
- `Eye` は地面の点 (`x`, `y`, 0) を見る。その点が画面の中央に来る。`zoom` は画面の高さに入る単位の数で、小さいほど大きく見える。
- 目は南西の上にあり、(1, 1, -1) の向きに見る。画面では東が右上、北が左上、上が真上になる。見える面は、上の面と、-x・-y を向いた二つの側面である。上の面は色のまま、側面は 0.8 倍と 0.62 倍の明るさで塗るので、箱が立体に見える。
- `width`・`height` は画面外の画像の画素数（`--size` がないとき）、`clear` は背景色。
- 高さ 0 の箱は、上の面と下の面が重なる。地面のような平らなものにも、薄い厚みを持たせる。同じ高さの面が重なると、どちらが見えるかは決まらない。

窓や画像の縦横比が変わっても、1 単位は縦と横で同じ長さになる。高さに `zoom` 単位が入り、横は幅に応じて見える範囲が変わる（`rects` のような letterbox はない）。

投影は plugin が整数で計算し、uniform として shader に渡す（`plugins/iso/src/scene.taut` の `projection`）。奥行きの範囲は、`zoom` と箱の最も高い点から決める。画面に入る箱は、必ずその範囲に入る。

### iso を使う

`iso` を使うゲームは、フレームに `eye` と `boxes` を入れ、`Thirsty.eure` の `render.pipeline` に `iso` を書く。`--pipeline iso` でも選べる。

```eure
@ render
pipeline = "iso"
```

画素の試験（GPU が要る。アダプターがなければ `skipped: no GPU adapter` で終了コード 77）：`tauto build --yes --release --backend rust src/iso_pixels.taut` で build した実行ファイルは、二つの箱を 64 × 64 に描き、背景、上の面と二つの側面の明るさ、後から渡した奥の箱が手前の箱を隠さないことを、五つの画素で確かめる（`iso: 5 pixels match`）。

純粋な部分の試験（GPU は要らない）：投影・奥行き・縦横比・バイト列は `(cd plugins/iso && tauto test tests/scene.taut)`、`decode`（ヒープの中のフレームの復号と、フレームでない値の断り方）は `(cd plugins/iso && tauto test tests/scene_heap.taut)`。深度の画素の試験は [tauto-lang/draw](https://github.com/tauto-lang/draw) の `totes/wgpu` の `bridge/tests/depth.rs`（GPU が要る）。

## 依存の安全性と公開

engine（ルートの tote）は Cargo のプロジェクトを生成する。ルートの `.cargo/config.toml`（公開後 14 日、`incompatible-publish-age = "deny"`）と `rust-toolchain.toml`（1.100.0）がそれにも効く。tote の build は `Tauto.eure` の隣の `Cargo.lock`（Git 管理）を使う。依存を変えたら、全 crate の取得元（crates.io だけ）と公開日を確かめ直す。

wgpu・winit の tote は [tauto-lang/draw](https://github.com/tauto-lang/draw) の `totes/wgpu`・`totes/winit` である。各ゲームの `render` は、同じ内容の MOD をそれぞれ持つ。
