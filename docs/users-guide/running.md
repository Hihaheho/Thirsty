# game と bench を動かす

engine は Rust backend で build した実行ファイル `thirsty` で動かす。evaluator より三桁ほど速い。evaluator は、Rust backend に移せていないテストのために残している（[architecture](../design/architecture.md#実行)）。

## build する

Thirsty のルートで、一度だけ build する。

```sh
tauto build --yes --release --backend rust .               # 初回と trust の節を変えたときは --approve-trust
tauto build --yes --release --backend rust src/bench.taut
```

それぞれ最後の行に実行ファイルの場所を出す。

```text
./target/tauto/target/release/thirsty
target/tauto/run-<hash>/target/release/bench
```

engine は Thirsty のルートの tote の build（入口は `src/main.taut`、窓のための `rust { main-thread, executor }` と trust は `Tauto.eure`）で作る。bench の `<hash>` は入口のファイルごとに決まり、ソースを変えても変わらない。`--release` を外すと `target/debug/` に debug build ができる（build は速いが、tick は cells で 4〜6 倍遅い）。速さを測るとき、長く回すときは release、engine を直しながら試すときは debug にする。

build は engine（`src/`・`totes/`、依存の `nir`・`eure`）だけから作る。game の content（`boids/` など）は実行時に子の `tauto` で compile するので、content を変えても build し直さない。engine のソースを変えたら、同じコマンドで build し直す（生成した Rust と main の crate は作り直し、tauto-rt と依存の crate の build は使い回す）。engine の lockfile はルートの `Cargo.lock`（Git 管理）。

## game を動かす

```sh
B=target/tauto/target/release/thirsty
$B cells                       # 窓（ボーダーレス全画面）
$B boids --headless --ticks 10   # 窓も GPU も使わない
$B cells --headless --ticks 3
```

engine は一つの入口である。ゲームの `Thirsty.eure` が描画 pipeline を選んでいれば（`render.pipeline`）、何も付けなくても窓を開いて描く。`--headless` は窓も GPU も開かない（テスト・測定・`src/verify.taut` は必ず付ける）。`--frames DIR [--size WxH]` は画面外に、`--windowed WxH` は普通の窓に描き、`--pipeline NAME` はゲームの選んだ pipeline を置き換える。pipeline を選んでいないゲームは、付けなくても描画のない実行になる。描画は [描画](rendering.md) を見る。

engine は世界について何も出力しない。world 全体のテキスト（最初の tick の前と各 tick の後）が要るときだけ `--dump` を付ける（参照の出力との比較などに使う。大きな world では tick の時間のかなりの部分がこの出力になる）。content が自分で出力するものと、エラーの診断は今までどおり出る。`--trace` を付けると、content の実行と engine のやり取り（実行の始まり `start`、操作で止まる `need`、engine の答え `resume`、ECS エラー `raise`、`wait`、終わり `finished`）を一行ずつ、tick ごとにその後で stderr に出す（形式は `src/trace.taut` の冒頭）。

```sh
$B boids --headless --ticks 10 --dump > boids.txt
```

### やり直す（F5）

窓（`--windowed` や全画面）で動かしている間に F5 を押すと、窓を閉じず、compile し直さずに、game を最初の状態からやり直す（stderr に `reset project` と出る）。engine を、いま読み込んでいる content（起動時のものか、最後に成功した reload のもの）から起動時と同じように作り直し、動いていた engine と取り替える。宣言した entity は置き直され、tick は 0 に戻り、待っている継続・inbox・queue・前の engine が描かせたフレームはすべて捨てる。残すのは窓・描画 pipeline・compile 済みの content と、reload のためのソースの見張り（やり直しの後も変更は今までどおり読み直す）である。`--load` はやり直しでは読み直さない。`--ticks N` と `--save-after` は実行全体の tick を数え、やり直しても数え直さない。`--dump` を付けていれば、やり直した直後の状態を出す。

F5 は host が content に渡す前に取るので、content には届かない（同じ tick の他のキーは新しい engine に届く）。押し続けても、窓はキーのリピートを捨てるので一度しかやり直さない。乱数の seed は engine のものではなく content の状態（`random` tote の `RandomSeed`、既定は `default_seed()`）なので、やり直すと最初と同じ世界になる。

### compile した content の使い回し

engine は起動のたびに game の MOD を子の `tauto`（PATH で見つかるもの）で NIR に compile する（boids で約 10 秒）。compile した NIR は game の `target/thirsty/cache/` に取っておき、NIR を変えうるものが何も変わっていなければ、次の起動からはそれを読むだけにする。窓のある実行の reload（ソースの変更で読み直す）も同じものを使うので、変えて元に戻したソースはすぐに戻る。

使い回すのは、次のすべてが前と同じときだけである。

- game のルートの下の `.taut`・`.eure`・`Tauto.lock`（`Thirsty.eure` も）と、MOD の member から `path` 依存で推移的にたどれるディレクトリ（`totes/api`・`totes/macros`・`totes/scheduler` など）の下のそれらと `.tauto-syntax` の表。中身を一字ずつ比べる。symbolic link はたどった先を読む。
- 生成する root の `Tauto.eure` と、MOD の `Tauto.lock` を合わせた `Tauto.lock`、`--export` の並び。
- compiler：`tauto` の実行ファイルの SHA-256。std は `tauto` に組み込まれているので、これに含まれる。SHA-256 は、実行ファイルの場所・device・inode・大きさ・中身と状態が最後に変わった時刻（マイクロ秒まで）とともに `target/thirsty/cache/tauto-id` に覚え、そのどれかが違えば計算し直す。

MOD の member は Git で tote に依存してもよい。その commit は MOD のディレクトリの `Tauto.lock`（MOD のディレクトリで `tauto lock` を実行して作る）で固定する。engine は MOD の `Tauto.lock` を合わせて生成する root に置き、取得済みの tote を compiler が見つけられるよう、子の `tauto` に PATH・HOME・TMPDIR・TAUTO_TOTES・TAUTO_LANG（設定されているもの）を渡す。

取っておいた NIR はその長さと digest とともに書き、読むときに確かめる。書きかけや壊れたものは使わずに compile し直す。書くときは別のファイルに書いてから名前を変えるので、止めた実行が半端なファイルを残すことはない。同じ game で二つの engine を同時に起動してもよい（compile ごとに `target/thirsty/run-<名前>/` に root を作って消す）。

`--fresh-content` を付けると、取っておいたものを使わずに compile し直す（結果は取っておく。起動のときだけで、reload には効かない）。`--profile` の起動の行の最後に、使い回したか（`content reused`）compile したか（`content compiled`）が出る。`tauto` が PATH にないとき（`--compiler PATH` でも渡せる）や SHA-256 を計算できないときは、毎回 compile する。

### profile

`--profile` を付けると、engine は各 tick の後と最後に、どこで時間を使ったかを stderr に出す（付けなければ何も測らず、何も出さない）。起動時には content の compile と engine の組み立ての時間を一行出す。

```sh
$B cells --headless --ticks 14 --profile 2> profile.txt
```

一つの報告は三つの表である。

- **phases**：world・namespace（`primary` か `ns <slot>`）・phase ごとの経過時間。phase の中で動いたもの（trigger を含む）をすべて含む。
- **owners**：時間を、そのとき動いていたもの（登録名の system・trigger・action、engine 自身の仕事は `engine`）とその部分に分ける。部分は重ならず、足すと tick の時間になる。`runs` は始まった実行の数（`wait` からの再開は数えない）、`ops` は VM の命令数。部分は次のとおり。
  - `vm`：インタプリタが perform と perform の間を実行した時間（`n` は止まった回数）。
  - `host <op>`：host の橋渡し（`query`・`get`・`insert`・`update`・`remove`・`spawn`・`despawn`・`world_state_get`・`world_state_set`・`send_to_world`・`sync_world`・`present_frame` など）。`n` は回数、`rows` は `query` が渡した行の数。
  - `judge`：実行の終わりと `wait` の判定点（trigger の条件の判定と、inherit trigger の起動。inherit trigger 自身の実行はその trigger に付く）。
  - `commit`：判定点の後の commit と公開。
  - `engine` の部分：`schedule`（tick の計画）、`run set`（system が始まるかの判定）、`wake`（継続の再開の準備）、`tick end`（tick を進める commit）、`boundary`・`syncs`（world の境目に適用する sync などの選び出し）、`sync_world`・`branch_namespace`・`set_namespace_active`・`set_primary_namespace`・`pause_world`・`save`（その適用）、`retain`（世代の整理）、`text dump`（`--dump`）、`frame hand-over`、`save and load`、`reload`（ソースの変更の確認）、`trace`、`loop`・`other`（それ以外）。
- **entries**：[jit](../design/jit.md#計測) の入口（関数の先頭は `start`、perform から再開する位置は `<関数> b<ブロック>.<site>`）ごとの命令数と入った回数。多い順に、tick ごとは 15 個、合計は 40 個。

表の順は名前の順（entries は命令数の順）で、時間によって変わらない。命令数は VM の主ループが数える（速い経路で進んだ分と、一命令ずつの分。`call_pure` の中の命令は一つと数える）。

測る費用：`--profile` を付けないときは、境目ごとに一つの `Bool` を見るだけである。付けたときは、境目ごとに時計を一回読み、表に足す。

他の引数は `--dump`、`--save-after COUNT DIR`、`--load DIR` である。保存のファイルの形式は `thirsty-save-2` で、版の違う保存は読まない。窓つきの実行は tick の間に `simulation.tick-duration-ms` だけ眠る。headless と画面外描画（`--frames`）は次の tick へすぐに進む。`--realtime` を付けると、窓がなくても同じ時間だけ眠る。

実行中のソースの変更は、前回の走査から実時間で 500 ms 以上たった後、次の tick の開始時に調べる。`--ticks` を指定した headless 実行は、起動時に読み込んだソースで最後まで進み、実行中の変更を走査しない。

engine の step の上限は、`Tauto.eure` の `trust.run.div = true` で切ってある（game は止めるまで動くため）。環境変数やフラグは要らない。

## bench

```sh
mkdir -p target/bench && ln -s $PWD/totes target/bench/totes   # 一度だけ
BB=target/tauto/run-<hash>/target/release/bench
$BB $PWD $PWD/target/bench 5 8 33 108 300 1000
$BB map $PWD $PWD/target/bench 5 100 1000 10000
```

一つ目は cells を SIZE ごとに写して（`field` の生成する cell の数を SIZE にする）TICKS tick 動かし、tick ごとの時間と、tick あたりの engine の数（インタプリタの命令、始めた実行、host の操作、commit）を出す。時間の内訳は `--profile` で見る。`map` は `fixtures/mapbench` を、WorldState の Ordmap が SIZE 個になるまで（SIZE tick、測らない）動かしてから、TICKS tick を測る。

## 依存の取得

build は生成した cargo project（`target/tauto/run-<hash>/ws/main/`）を、`--locked` で cargo 1.100 に build させる。その `.cargo/config.toml` は公開から 14 日未満の crate を解決しない。`Cargo.lock` はその project の中に初回の build で作られ、以後の build で使い回される。これはファイルの build（bench）の話で、engine（ルートの tote の build）はルートの `Cargo.lock` を使う。

## 描画

窓・画面外の描画も同じ実行ファイルで行う（[描画](rendering.md)）。`--headless` の実行は `render.mods` を読まず、content が `present_frame` で渡したフレームを捨てる。

## 全部を確かめる

Thirsty のルートで次を実行すると、root のテスト（`tests/` の各ファイル、Rust backend の release build）、tote の suite（`totes/{macros,random}`）、engine と画素の試験（`src/pixels.taut`）の release build を並べて走らせ、build ができたら二つの game（boids 10 tick、cells 3 tick）を `--headless --dump` 付きで動かし、出力を参照と比べる。画素の試験は GPU があれば照合し、なければ（sandbox の中など）`skipped` と出して通す。suite と game ごとに一行（`ok` か `FAIL`、かかった秒数、最後の行）を出し、最後に `all passed` か `FAILED` を出す。一つでも落ちれば終了コードは 1 になる。

```sh
tauto run --yes src/verify.taut
```

子の `tauto` と cargo には、この run の `PATH`・`HOME`・`TMPDIR` だけを渡す（`Tauto.eure` の `trust.run`）。trust の節を初めて使うとき、または変えたときは、一度だけ `--approve-trust` を付けて承認する。engine の build も同じ trust を使うので、先に `tauto build --approve-trust --yes --release --backend rust .` で一度承認しておく（この run の中の build は承認しない）。実行中は `target/content-cache/tauto-id` に PATH の `tauto` の SHA-256 を置き、テストは fixture の compile 結果を使い回す。参照の出力は `tests/references/` にある。

root のテストは release で動かす。`tauto test` には `--release` がないので、`tests/` の各ファイルを `tauto build --yes --release --backend rust tests/<ファイル>` で build し、その実行ファイルを `tauto test` と同じ環境変数（`TAUTO_ENTRY=test`、`TAUTO_TEST_REPORT` など）で一ファイルずつ走らせて、報告のファイルから通った数と落ちたテストの名前・理由を出す。始まって終わらなかったテストは落ちたものとする。fixture が同じ `cells/target/thirsty` に compile するので、テストのファイルは一つずつ、game はその後に動かす。

どの子にも時間の上限があり、超えたら終わらせて `timed out after N s` と出す：build は 1800 秒、root の suite（`tests/all.taut`）は 3600 秒、他のテストの実行ファイルと tote の suite は 900 秒、game は 120 秒（`src/verify.taut` の `build_limit`・`root_test_limit`・`test_limit`・`game_limit`）。ルートの tote の trust の `run.div = true` は、game のためにホストの step の上限を外すが、同じ tote から build したテストの実行ファイルでも外れる。そのため、テストがうっかり無限ループしても自分では止まらない。止めるのはこの上限だけである。

テストのファイルを足すときは、`tests/` に置かずに `cases/<名前>.taut` に置き、`pub fn <名前>_tests()` の中で `perform test` して `tests/all.taut` から呼ぶ。`tests/` にファイルを置くと、そのファイルのために engine の elaborate がもう一組増える。
