# world

[設計の目次へ](../design.md)

## world と namespace

world は独自の時計を持つ単位である。world ごとに、時計、namespace の pool、primary marker、tick、保存するかどうかを持つ。schedule は全体で一つであり、world ごとには持たない。[時計と並行実行](concurrency.md)namespace は一つの world の中で、同じ時計に乗る分岐である。[namespace](namespaces.md)

| 単位 | 時計 | 用途の例 |
| --- | --- | --- |
| world | world ごとに独立 | ゲーム本体、描画、音、録画、先読み |
| namespace | 属する world と共通 | 同じ tick で並べて比べる分岐 |

world は paused にでき、namespace は inactive にできる。この二つは別の概念である。

| 状態 | 意味 |
| --- | --- |
| paused な world | その world の時間が進まない。tick は増えず、`wait` の期限も来ない。phase が終わらないので `PhaseDone` も起きない。`while_paused` を付けた system と trigger だけが動く（[paused な world](#paused-な-world)） |
| inactive な namespace | world の時間は進む。その namespace では system を実行しないだけである |

paused な world の確定済みの版は、`query_in_world` でそのまま読める。world を paused で始めるかは、その world を宣言した tote が `@world!` で決める。止める・再開するのはコンテンツの effect である（[paused な world](#paused-な-world)）。

現実の世界が進み続ける間に先へ進める処理（早送り・先読み）は、namespace ではなく別の world で行う。別の world へ sync し、止まらずに n tick 進め、結果を元の world へ返す。

### 既定の main

`main` world は既定で存在する。固定 tick で進み、他の world に追従しない。仕組みの上では他の world と同じであり、特別扱いしない。world を一つしか使わないゲームは何も書かない。

### 登録

world と namespace は `Thirsty.eure` には書かない。component や system と同じく tote から登録する。Mod は既存ファイルを変えずに、自分の world を足し、既存の world へ namespace を足せる。

```tauto
import api::worlds { Main, NamespaceDeclaration, WorldDeclaration, WorldRegistration, namespace_registration, world_registration }
import macros::world { namespace, world }

@world!("maps::minimap") => fn Minimap::world
pub struct Minimap {}

@namespace!(#(Minimap::world, "maps::overview", primary)) => fn Overview::namespace
pub struct Overview {}

@namespace!(#(Main::world, "maps::scratch")) => fn Scratch::namespace
pub struct Scratch {}
```

- `@world!` と `@namespace!` は空の struct に付け、宣言を返す関数 `Name::world` / `Name::namespace` を足す。engine はこの関数を export から型で読む。参照は文字列ではなく、import したこの関数で行う。placement は `named(Scratch::namespace())` と書く。
- ID は `feature::name` と書く。`feature` は登録する package の feature（package 名の最初の `.` または `-` より前）であり、登録時に一致を検査する。
- `@namespace!` の第三要素 `primary` は、world の開始時に primary になる namespace を示す。world ごとにちょうど一つである。第三要素 `active` は、primary でない namespace を world の開始時から active にする。書かなければ inactive で始まる（[namespace](namespaces.md)）。
- `@world!(#("feature::name", paused))` は、paused で始まる world を宣言する。`unsaved`・`free` と並べてよく、順は問わない。main は paused で始まらない。
- `@world!(#("feature::name", unsaved))` は、save が保持しない world を宣言する。書かなければ保存する。`main` は常に保存する。[save と load](persistence.md#save-と-load)
- world の primary を決めるのは、その world を宣言した tote だけである。`main` は engine が宣言するので、`main` へ namespace を足すゲームの tote が決める。
- engine は宣言を export から型で読む（[content](eure.md#content)）。struct は `pub` にする。一覧の関数は書かない。
- world と namespace の集合は一つの世代の中で固定である。追加・削除・改名は世代の境界で受け付ける。削除した world と namespace の止まっている継続は、その状態と一緒に消える。
- 同じ content package を複数の world に読み込める。先読み world に必要である。
- system は、すべての world の active なすべての namespace で起動の候補になる。何もできないと分かる namespace では起動しない。判断の規則は [配置](namespaces.md#配置と-primary_only) にある。同じ game system が main と先読み world の両方で動くのはこのためである。
- 別の world を読む・取り込む・購読する処理（行に `query_in_world(W, …)`・`sync_world(W)`・`send_to_world(W, …)` のいずれかを持つ system と trigger、`PhaseDone(W, …)` を購読する trigger）は、動く一つの world の namespace を配置に書く。書かなければ登録を拒否する。一つの配置に二つの world の namespace を並べても拒否する。`W` 自身では動かない。world の間の向きはこれで登録時に決まる。
- entity の宣言は main にだけ置く。他の world は空で始まり、`sync_world` か自分の system で中身を得る。
- world の時計は [時計と並行実行](concurrency.md#world-の時計) にある。schedule は全体で一つで、world は持たない。保存しない宣言は上の `unsaved`、paused で始まる宣言は `paused` である。namespace の上限の属性は、使う処理ができたときに足す。

登録時に次を診断し、宣言の ID と package を示す。

- world または namespace の ID の重複。`main` の再宣言。
- 未知の world を名指す namespace。
- namespace のない world。primary のない world、primary が複数の world。
- world を宣言していない tote による primary の指定。
- ID の修飾と登録した package の feature の不一致。

`main` へ namespace を足すゲームがなければ、`main` は primary の namespace `main::main` を一つ持つ。

`Thirsty.eure` に残すのは、Tauto をコンパイルする前に読む必要がある `content.mods` と、main world の `simulation.tick-duration-ms` である。[project manifest](eure.md#プロジェクトルート)

`Entity` は namespace に加えて world も識別する。[Query](declarations.md#query)

## 他の world を読む

読む側の world は、二つの方法で別の world を読む。

| 方法 | 読む版 | 相手の world |
| --- | --- | --- |
| `query_in_world(W, T)` | 読む側の schedule の実行開始で固定した、相手の最新の commit 済みの版（相手が別のスレッドで動くときは、手元に届いた最新の返事の版。[他の world を読む](concurrency.md#他の-world-を読む)） | 止めない。読み取り専用 |
| `PhaseDone(world, phase)` を購読する trigger | 相手がその phase を終えた tick の版 | trigger の実行が最初に commit するまで、その phase の先へ進ませない |

### query_in_world

```tauto
@system!(#("look", Placement { namespaces: [named(Ahead::namespace())] })) => fn look::system
pub fn look(): Unit ! { query_in_world(Main, Clocks), world_state_set(Seen) } {
  let main := perform query_in_world(<W: Main, T: Clocks>)
  // main.iter() は Query の Rows と同じ
}
```

- `W` は `@world!` を付けた struct、`T` は `query` と同じ行の型である。`WorldRows(W, T)` を返し、`iter` は `query` の `Rows(T)` と同じ形である（今の実装では `get` もある）。読むのは相手の world の primary の確定済みの版である。
- 読む側の schedule の一回の実行の中では、すべての system が同じ版を見る。版はその schedule の実行開始（Start）で固定し、system ごとには取り直さない。`wait` から戻った system は、戻った実行の版を読む。
- `PhaseDone` の trigger は、発火した時点の版を、最初の commit のあとも、`wait` をまたいでも、その実行が終わるまで読む。
- 読む world は行に書く。`@system!` と `@trigger!` は行の `query_in_world(W, T)` を登録の `reads` に並べ、engine は登録時にこれを world の間の向きとして調べる（[向きと入力の queue](#向きと入力の-queue)）。行に書いていない world は読めない。

### 別の world の phase を購読する

別の world の phase の完了を待つ処理は、出来事型 `PhaseDone(world, phase)` を第一引数の型に持つ trigger である。[trigger](declarations.md#別の-world-の-phase-の完了)

```tauto
@trigger!("copy_happenings") => fn copy_happenings::trigger
pub fn copy_happenings(
  trigger: PhaseDone(Main, Last),
): Unit ! { query_in_world(Main, Happenings), /* 自分の world への書き込み */ } {
  // main のこの tick の版を読み、自分の world の queue へ写す
}
```

- `PhaseDone(W, P)` の `W` は `@world!` を付けた struct、`P` は phase の名前の marker 型である。`@trigger!` は登録の `subscription` に購読を書く。出来事の値は中身を持たない。
- 購読は登録時に固定する。相手がその phase を終えるたびに一度起動し、engine はその時点の相手の版を固定する。trigger はこの版を `query_in_world` で読む。tick を取りこぼさず、未 commit の transaction を抱えて待つ処理もない。
- 相手の world は、各実行が最初に commit するまで、その phase の先へ進まない。最初の commit は、明示的な `commit()`、`wait`、実行の終了のいずれかである。先頭で `commit()` すれば相手を止めない。
- 渡された版は不変であり、commit のあとも、その実行が終わるまで読める。
- trigger は自分の world の transaction で書き込む。失敗や retry で相手の tick は巻き戻らず、相手は待つだけである。
- 発火ごとに別インスタンスである。commit のあとの処理が相手の一 tick より長くかかれば実行は重なる。engine はこれを止めず、重なりの数を診断に出す。
- paused な world の trigger は、`while_paused` を付けたものだけが起動する（[paused な world](#paused-な-world)）。

版は不変なので、整合性のために相手を止める必要はない。止めるのは、遅れと保持する版の数に上限を付けるためと、tick ごとにちょうど一フレームを作りたい描画のためである。止めた時間は trigger ごとに計測して診断に出す。world は止められる時間の上限を宣言できる。行に `commit` がある trigger は早く手放し、ない trigger は終了まで止める。登録時にこの区別が分かる。

### 向きと入力の queue

購読と読み取りの向きは一方向である。world は、自分を購読する world や自分を読む world（main に対する描画など）を、購読することも `query_in_world` で読むこともできない。間に別の world を挟む輪も、自分自身を読む・購読することも同じである。engine は登録時に、購読と 登録の `reads` の読み取りを world の間の向きとして並べ、輪があれば拒否するので、相互の待ち合わせは起きない。

逆向き（入力、先読みの結果など）は、tick 印付きの入力 queue を通す。queue は対象の world の tick 境界で適用し、そこの通常の system が読む。対象 world の結果は相手の world の速さに依存せず、再生もできる。

```tauto
pub(open) struct Foreseen { id: i64, current: i64, burning: Bool }

@system!(#("report_ahead", Placement { namespaces: [named(Ahead::namespace())] })) => fn report_ahead::system
pub fn report_ahead(): Unit ! { query(Witnessed), send_to_world(Main, Foreseen) } {
  let _sent := perform send_to_world(<W: Main, T: Foreseen>, Foreseen { id: 3, current: 0, burning: true })
}

@system!("preview_scene") => fn preview_scene::system
pub fn preview_scene(): Unit ! { ^query(Scenes), world_inbox(Foreseen) } {
  let arrived := perform world_inbox(<T: Foreseen>)
}
```

- `send_to_world(W, T)` は値を world `W` の queue に入れる。`W` は `query_in_world` の読み取りと同じく 登録の `reads` に並び、一方向の規則の向きになる。送る側は `W` を読む・取り込む・購読する側、またはその下流の world であり、行に `send_to_world` を持つ処理は world をまたぐ。逆向きの書き込みはこれだけである。
- 値は、`W` の次の step の始まり（tick 境界）で適用し、その tick の印を付ける。`W` 自身の step の中で送った値も次の境界で適用する。paused な world には、その world の `while_paused` の system が動く paused な step の始まりで、そうした system がなければ再開した step の始まりで適用する。
- `world_inbox(T)` は、処理が動く world にその step の始まりで適用された `T` の値を、送った順に返す。その world のすべての namespace が同じ値を読む。読めるのはその step の間と、次の境界までにその world に置いた `PhaseDone` の trigger が動くとき（描画 world の `look` が host のキーを読む）で、次の境界で消える。
- `world_inbox` は、自分の query で得た entity の外を読むので、行に持つ system は query に束縛されない。条件（`^query(Q)` など）を書く。

### 出来事を取りこぼさない読み方

main が一フレームに複数 tick 進んでも、tick ごとの出来事を失わない構成は次である。

- 軽い trigger が `PhaseDone(main, Last)` を購読し、起きたことを読む側の world の queue へ写してから commit する。
- 重い system は `query_in_world` で、自分の速さで読む。

読む側のすべてを commit しない trigger の下で行えば、Bevy の barrier と同じ振る舞いになる。

### Extract は engine の概念ではない

描画などの Extract は、上の方法を使う通常の system と trigger である。「Extract」phase は、作者が読む側の world の schedule に付ける名前にすぎない。world をまたぐ出来事型は `PhaseDone` だけである。engine の mutation の記録を他の world へ query の API として公開することはしない。

## sync

sync は world の間の仕組みである。コンテンツが同じ world が、別の world の版を自分の開始状態として取り込む。

- 意味はコピーである。取り込んだあと、二つの world は独立する。
- 実装は構造共有 / CoW である。粒度は API に含めない。
- sync は取り込む側の以前の内容を捨てる。
- コンテンツは `sync_world(W)` で、自分が動く world に `W` を取り込む。`W` の phase を購読する `PhaseDone(W, P)` の trigger が求めた sync は、その trigger を起動した `W` の版（その tick の phase `P` を終えた版）と、そのときの継続を取り込む。適用は取り込む側の次の tick 境界、つまり次の step の始まりで、その step の system が動く前である。それ以外の sync は、取り込む側の step の終わり（tick 境界）に、そのときの `W` の確定済みの最新の版と継続を取り込む。`W` は `query_in_world` の読み取りと同じく 登録の `reads` に並び、一方向の規則の向きになる。
- 取り込む側のすべての namespace が、`W` の primary の版になる。二つの world の namespace の数は違ってよい。各 namespace は branch と同じく元のかたまりを共有し、書き込んだかたまりだけを自分の印で複製する。tick と State の cell も版と一緒に取り込むので、取り込む側の tick は `W` の tick になる。active かどうかの印は取り込む側のものをそのまま保ち、paused の印は取り込まない。取り込んだ後は namespace ごとに独立に進む。
- 継続は、`W` の primary で止まっているものを、取り込む側の各 namespace に新しい fiber の複製として置く。`[primary]` に配置した system の継続は、その system が primary でしか動かないので、取り込む側の primary にだけ置く。それ以外の継続は、その system がどの active な namespace でも候補になるので、すべての namespace に置く。どこで動くかの判断は、取り込む側のすべての namespace で見直す。

主な用途は先読み world である。sync し、n tick 進め、結果を返す。先読み world には、一つの component の値だけを変えた namespace を複数置くことが多い。[namespace 間での実行の共有](namespaces.md#namespace-間での実行の共有)

異なる system を走らせる world（描画、音、録画）は `query_in_world` を使う。描画 world へ sync することもできるが、描画 world が足したものは毎回失われる。

先読み world は次の形で組む。

- 先読みを始めるのは、先読み world に配置した `PhaseDone(Main, P)` の trigger である。行に `query_in_world(Main, …)` と `sync_world(Main)` を持つ。main に先読みの対象があり、自分の world にまだなければ `sync_world(Main)` する。取り込むのは main のその tick の phase `P` を終えた版であり、同じ進行の先読み world の step の前に適用するので、先読みは対象が現れた tick の main の状態から始まる。
- 取り込んだあとは、main と同じ game system が、データのある先読み world でも動く。先読みに固有の処理（一度だけ試す行動、tick の数え方、報告）は先読み world に配置する。
- 先読み world は、engine の一回の進行で一 tick 進む。数えた tick に達したら、結果を `send_to_world(Main, …)` で送り、`pause_world()` で止まる。止まった world の最後の版は、そのまま読める。
- main の system は、次の step の始まりに届いた結果を `world_inbox` で読む。対象が main の tick t に現れ、先読みが n tick 進むなら、先読み world はその進行から n 回の進行で n tick を進め、最後の step で結果を送る。main がそれを読めるのは、早くて tick t + n である。queue は main の tick 境界でしか適用しないので、先読み world が一回の進行で一 tick しか進まない限り、これより早くならない。先読み world が自走の時計（`free`）で動けば、取り込んだ直後に n tick を続けて進められるので、結果は先読みが終わった後の最初の main の境界、早くて tick t + 1 に届く。

結果を返す時点は、先読み側が commit しない `PhaseDone(main, Last)` の trigger で main を止めない限り、実機の速さに依存する。保持しない場合、結果はプレイヤーの入力と同じく tick 印を付けて記録する。

sync は `wait` で止まっている継続も持ち込む。継続は world の状態であり、`ω` なので複製できる。sync の前に quiesce はしない。取り込む側の以前の継続は、以前の内容と一緒に捨てる。取り込んだあと、二つの world の継続はそれぞれ独立に再開する。

## world を進める

利用者が書く単一のゲームループも、全体の指揮役もない。

- main は固定 tick で進む。追いつく実行の上限は [時間と決定性](runtime.md#時間と決定性) に従う。
- engine は一回の進行で、main を一 step 進め、続いて main に追従する他の world を登録順に一 step ずつ、自走（`free`）の world を `simulation.free-steps-per-tick` 回ずつ進める。paused な world は paused な step を取る（[paused な world](#paused-な-world)、[今の実装](concurrency.md#今の実装時計と一つのスレッド)）。
- 他の world に追従する world は、`PhaseDone` を購読する trigger によって進む。
- 描画 world は、自走または固定の時計を持つ world である。別のフレーム駆動の仕組みはない。[時計と並行実行](concurrency.md#world-の時計)

自走と固定の world は自分のスレッドで動き、main に追従する world は main のスレッドで動く。[時計と並行実行](concurrency.md#world-は自分のスレッドで動く) 今の engine は、上のとおり一 step ずつ順に進める。

### paused な world

world が paused のあいだ、その world の時計は進まない。止まっている間も、作者が選んだ system と trigger だけは動かせる。

- 止める・再開するのはコンテンツの effect（`api::world`）である。`pause_world()` は自分が動く world を、`pause_world_of(W::world())` と `resume_world(W::world())` は宣言で名前を指した world を止める・再開する。どれも、要求したコンテンツが動く world のその step の終わりに適用する。動いている world の再開、止まっている world の停止は何も変えない。相手の world を読むことではないので、`W` を読みとして宣言しなくてよく、world の間の向きの規則にも入らない。engine の `set_paused` は道具とテストのためのものである。
- `@world!(#("feature::name", paused))` は paused で始まる。
- `@system!("name, while_paused")` の system と、`@trigger!("name, while_paused")` の `PhaseDone` の trigger は、自分の world が paused でも動く。`always` と並べてよい（`"name, always, while_paused"`、順は問わない）。データの出来事の trigger には付けない（発火元の実行の中で動くので、その system が動けば動く）。止まっていない world では、印のない system と同じに動く。

paused な world の一 step（engine が world を進める番が来たとき）は次のとおりである。

1. その world に向けた、`PhaseDone` の trigger の `sync_world` を適用する（[sync](#sync)）。止まっている world へ取り込める。取り込んでも paused の印は変わらない。
2. `while_paused` の system がその world に配置されていれば、送られた値（[入力の queue](#向きと入力の-queue)）が届き、その system を active な namespace ごとに一度ずつ（primary から、schedule の順に）実行する。値はその step の間だけ `world_inbox` で読める。tick は進めず、phase は終わらないので `PhaseDone` は起きず、判定地点は各実行の終わりだけである。`wait` の期限は来ない（止まっている継続も、trigger の commit の後の残りも、再開まで待つ）。
3. その step の要求（sync・namespace の操作・`pause_world`・`resume_world` など）を適用する。ここで再開した world は、次の step から普通に進む。

- `while_paused` の system がその world に一つもなければ、送られた値は queue に残り、再開した step の始まりに届く。要求もなければ、その world の step は何もせず、費用もかからない。
- 自走の world（`free`）が paused のあいだは、main の一 tick に一度だけ paused な step を取る（`simulation.free-steps-per-tick` 回ではない）。main の step の中で再開した world は、その回の進行から普通に進む。
- 再開した world は止めたときの tick から続く。
- `while_paused` の `PhaseDone` の trigger は、相手の phase の終わりに、paused な自分の world で動く。そこから `sync_world` と `resume_world` を要求すると、次の自分の step の始まりで取り込み、その step の終わりに再開する。
- paused の印は save に入る（[save と load](persistence.md#save-と-load)）。印を持たない古い save は、動いている world として読む。

## 描画はコンテンツ

描画は通常のコンテンツである。描画の package が自分の phase（Extract / Prepare / Queue / Render / Cleanup などの名前は作者が決める）を宣言し、描画 world で起動する system が、上の方法で main を読む。

描画の world は、組んだフレームを effect `present_frame(T)`（`api::world`）で host へ渡す。input の queue の逆向きで、型つきの値を一つ渡す。host は main の step ごとに、world ごとの最新の値を読む（`src/play.taut` の `take_frames`）。host がまだ読んでいない前の値は捨てる。どの world も変わらず、content は渡した値を読み返さない。その world の最後の phase（または main の最後の phase を購読する `PhaseDone` の trigger）で行う。`T` は登録時に inbox の型と同じく保存できるか検査する（`src/storable.taut`）。host へ渡す値はこれだけで、host から world への値は input の queue（`send_to_world` と同じ経路、`src/play.taut` の `host_input`）で届く。GPU device は host の Affine な資源であり、component にはしない。

既定の描画は、各ゲームの MOD `render`（`<game>/render`、描画 world `render::view`、フレームの型と組み立て）と、engine に link した標準の描画 pipeline の plugin `rects`（`plugins/rects`。engine が開いた `draw/totes/wgpu` の device と `draw/totes/winit` の窓の上で、矩形をインスタンス描画する）である。ゲームは、自分の component を描画 world で sprite に変える小さな MOD を持つ（[描画](../users-guide/rendering.md)）。ゲームは `Thirsty.eure` の `render.pipeline` で pipeline を選び、描画の MOD を `render.mods` に並べる。描画の MOD は描画のある実行でだけ読む（[eure](eure.md#content)）。

component の依存は役割によって両向きである。今の既定の描画は、main に component を足さず、ゲームの MOD が描画 world から main の component を読む形だけを使う。

- ゲームコンテンツは、データだけの `render/components` tote（sprite や layer のような汎用の見た目）に依存してよい。既存の entity には、別 package の定義片で付けられる。例えば cells の `fire/entities/beam-lit.eure` は、`wood` の MOD が定義する `wood::beam-lit` に fire の component を足す。
- 描画側の package は、機能固有の見た目のためにゲームの component に依存してよい。
- `render/components` は独立した tote にし、複数の描画が同じ component を読めるようにする。

main world が持つのは「どう見えるべきか」である。フレームごとの表示状態（アニメーションの時刻、補間した位置、GPU のハンドル）は描画 world に置く。実時間に依存する値を、main、セーブ、分岐に入れない。

## 未確定

- CoW の粒度（archetype の列か、より小さい単位か）。
- 見た二つの版の間で despawn・削除されたものの値を system がどう読むか。前の版を区間の終わりまで読める状態に保つ必要がある。
- 古い版からの借用が `wait` をまたげるか。Tauto の借用規則による。
- component ID を world ごとにするか、全体で共通にするか。
- world の時計の構文（[時計と並行実行](concurrency.md)）と、namespace の上限の属性の構文。
- 別の world のデータの出来事（その world の `Added(...)` など）を trigger が購読できるか。
