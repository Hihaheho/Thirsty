# namespace

[設計の目次へ](../design.md)

## namespace

namespace は一つの world の中で、同じ時計に乗る分岐である。namespace の pool は world ごとにある。world 自体と、別の時計で進む処理は [world](worlds.md) に書く。

namespace は tote から `@namespace!` で登録し、ID は `feature::name` と書く。Mod は既存の world へ namespace を足せる。集合は一つの世代の中で固定であり、追加・削除・改名は世代の境界で受け付ける。削除した namespace の止まっている継続は、その状態と一緒に消える。[登録](worlds.md#登録)

```tauto
@namespace!(#(Main::world, "maps::scratch")) => fn Scratch::namespace
pub struct Scratch {}
```

namespace が持つ状態は active / inactive の印だけである。world の active な namespace はすべて、毎 tick そろって進む。一つの world の namespace は常に同じ tick にある。`time()` と `wait` の期限も world ごとである。inactive な namespace には CPU を割り当てない。namespace が inactive でも world の時間は進み、active に戻した namespace は world の現在の tick にある。world の時間を止めるのは world の paused であり、別の概念である。[world と namespace](worlds.md#world-と-namespace)停止中の zero cost は実行コストの話であり、保持している版のメモリとは分ける。

`primary` は固定の namespace ID ではなく、pool 内の一つの namespace に付く役割のマーカーである。world ごとに常に一つだけ存在し、別の namespace へ付け替えられる。namespace の ID と、その世界のデータは付け替えによって変わらない。world の primary を決めるのは、その world を宣言した tote である。

### 分岐の版

分岐の意味は snapshot であり、実装は CoW または不変データの構造共有でよい。粒度は API から切り離す。

query は primary の最新値と CoW の和集合にはしない。その namespace から見える一つの状態へ解決してから照合する。

- 変更した値は、その namespace の値を使う。
- 未変更の値は、分岐時点の版を使う。
- その namespace で削除した component と entity は、primary へフォールバックして復活させない。
- primary の分岐後の追加と削除は、その namespace の query の一致集合を変えない。
- archetype の所属、entity の存在、`State`、`WorldState`、止まっている継続も版で分ける。

長寿命の namespace は古い版を保持する。不要になった版は解放する。

### namespace の操作

コンテンツは、自分が動く world の namespace を次の effect で操作する。`Primary` はその world の現在の primary、`Named` はその world の namespace を指す。要求はその world の step の終わり、つまり tick の境界で、要求した順に適用する。適用できない要求は診断に出し、world はそのまま進む。

```tauto
perform branch_namespace(named(Scratch::namespace()), NamespaceTarget::Primary)
perform set_namespace_active(named(Scratch::namespace()), true)
perform set_primary_namespace(named(Scratch::namespace()))
```

- `branch_namespace(target, source)` は、`target` を `source` の最新の確定版の snapshot にする。chunk は書くまで共有する。`source` の止まっている継続も、別々に再開できる複製として `target` に入る。`target` の以前の状態と継続は捨てる。active の印は `target` のものを保つ。複製が primary marker に追従するのは、`target` が primary のときだけである。
- `set_namespace_active(target, active)` は印を変える。active にした namespace は、その時点で world の tick に合わせる。primary は inactive にできない。
- primary でない namespace は inactive で始まる。`@namespace!(#(World::world, "feature::name", active))` と宣言した namespace は、world が始まるときから active である（`NamespaceDeclaration.active`）。save の load・reload・sync は印を変えない。
- `set_primary_namespace(target)` は primary marker を active な namespace へ付け替える。

world の step では、primary を先に、ほかの active な namespace を slot の順に、同じ tick で進める。止まっている継続は、その namespace の tick で期限が来たときに再開する。`PhaseDone` は world の phase の終わりであり、primary の実行で一度だけ起きる。

### primary の付け替え

付け替えは、世界のコピーや置換ではなく、primary 向けの system・trigger・effect が動く namespace の変更である。

1. tick の境界で、primary marker と、それに依存する配置・権限を一括して付け替える。quiesce はしない。
2. `[primary]` に配置した system の止まっている継続は、新しい primary の namespace で再開する。primary を付け替えるとはそういうことである。
3. 新 primary は通常の schedule で進む。

付け替え時には sync しない。entity、component、`State`、`WorldState` は、各 namespace にそのまま残す。primary 向け system も移動先の `State` を使い、未初期化なら通常どおり default で初期化する。旧 primary の system-local な値を持ち運ばない。

継続が捕捉した値は書き換えない。付け替えの前に取った `Entity` は旧 namespace を指したままであり、使えば通常の早期終了である `entity_not_found` になる。付け替えのあとに使う `State` は新しい namespace のものである。`wait` のあとは query し直す。

`Entity.namespace` は具体的な namespace ID を（`Entity.world` は world を）保持するため、既存の Entity 参照は引き続き同じ世界を指す。`QueryAcross` は同じ world の active な namespace を対象にする。

共有している版は primary marker の所在に依存せず保持し、新 primary の更新によって他の namespace の値が変わることはない。

VM は命令数などの quantum で実行権を scheduler へ返せる必要がある。これは `wait` でも transaction の commit でも論理 tick の進行でもない。外部の分割不能な処理は、この仕組みだけでは中断できない。

### 配置と primary_only

system は、すべての world の active なすべての namespace で起動の候補になる。何もすることがないと分かる namespace では、最適化として起動しない。判断は system の effect 行の `query` と `world_state_get` の項目と、namespace にある archetype・WorldState の cell から行う。

- 行に `query(Q)`・`query_across(Q)` の項目がある system は、そのどれかに一致する空でない archetype があるとき起動する。`query` はその namespace の archetype、`query_across` は同じ world の active な namespace のどれかの archetype で判断する。一致は、必要な component をすべて持ち、除外した component を持たないことである。最後の entity が去っても位置を保っている archetype は数えない。行の他の effect（`wait`、`State`・`WorldState`、`spawn`、行動 effect など）は判断に加えない。`Q` は名前付きの struct・その場に書く record・`def` のどれで書いてもよい。engine は、`@system!` が登録の中で perform する operation の具体的な行の型から、実行と同じ計画で一致を判断する（[行の型の書き方](declarations.md#行の型の書き方)）。
- `^` は判断に関係しない。`^` は、その項目を本体が perform しないことを Tauto に伝える印にすぎない（印がないと Tauto は使わない項目を拒否する）。本体が行わない query を起動の条件にしたいときは `^query(Q)` と書く。同じ行に `^query(Q)` と `query(Q)` を並べない（Tauto の `unused_marker_used`）。`^` を他の項目に付けるかどうかも Tauto が決めることで、engine は拒否しない。
- 行に query の項目がなく、`world_state_get(T)` の項目がある system は、そのどれかの WorldState `T` の cell がある namespace で起動する。query の項目があれば、query が決める。
- `@system!("name, always")` と書いた system は、行によらず、すべての world の active なすべての namespace で起動する。配置はこれも狭める。
- query の項目も `world_state_get` の項目もなく、`always` でもない system は登録時に拒否する。診断は system 名を示し、行に query を足すか `always` を書くよう案内する。
- 判断は world と namespace ごとに保持し、次のときだけ見直す。登録と再読み込みでは全部。namespace で archetype ができたとき、空と空でないの間で切り替わったときは、その archetype の component を query に含む system だけ（component から system への索引を持つ）。WorldState の cell の集合が変わったときは、`world_state_get` で起動を決める system だけ。`sync_world` のあとは取り込んだ world のすべての namespace の全部（取り込んだ world の namespace はどれも元の world の primary の版になる。[sync](worlds.md#sync)）、namespace の分岐のあとはその namespace の全部。tick ごとには見直さない。tick の途中で前の system が entity を足せば、後の system はその tick から起動する。

- 止まっている継続は、判断と関係なく再開する。判断が決めるのは新しい起動だけである。
- 配置は、書いた system・行動 effect・trigger を、並べた namespace に限る。並べる namespace は一つの world のものである。`Primary` は、処理が動く world それぞれの、その時点の primary を指す。配置を書かない処理は、すべての world の active な namespace が候補である。
- 別の world を読む・取り込む・購読する処理（行に `query_in_world(W, …)`・`sync_world(W)`・`send_to_world(W, …)` のいずれかを持つもの、`PhaseDone(W, …)` を購読する trigger）は world をまたぐ。動く一つの world の namespace を配置に書く。書かない、または `Primary` だけを書けば登録を拒否する。`W` 自身では動かない。world をまたぐ system には上の判断を行わず、query の項目も要らない。配置した namespace で毎 tick 起動するので、空の world（sync する前の先読み world など）でも動く。別の world の `PhaseDone` を購読する trigger は、購読した側の world の、配置の最初の namespace で起動する。

明示した列挙と、「primary 以外全部」を扱える。後者の構文は未確定である。

`[primary]` は現在の primary marker に追従する。`[Scratch::namespace]` のような具体的な namespace は、その namespace に固定される。「primary 以外全部」の対象集合も、付け替えと同時に更新する。配置の対象になるのは active な namespace である。

`primary_only` は effect 行のマーカーであり、属性のフラグとしては書かない。

```tauto
fn autosave(...): Unit ! {primary_only, save} {
  perform save(path)
}
```

- 行に `primary_only` がある処理は、primary の実行環境だけが扱う。
- ない処理は sandbox にも配置できる。
- `file_read`、`save`、`load` のように primary 専用の操作を要求するのにマーカーがなければ、登録マクロが診断する。直接の `perform` の字面ではなく、検査された行を見る。
- マーカーは通常の関数呼び出しでも伝播する。sandbox から primary へ自動転送しない。
- `primary_only` を handle できるのは engine の primary 実行環境だけである。コンテンツがマーカーを消して実操作を通すことは許さない。
- 配置指定と権限は独立である。`primary_only` な処理を非 primary へ配置したら登録を拒否する。付け替え時にも、変更後の配置が権限と整合するかを検証し、不整合なら付け替えを拒否する。具体的な namespace に固定した配置へ、primary 権限を残すことはしない。

配置を書かない処理は、権限がなければ sandbox を含むすべての namespace で候補になる。`primary_only` な処理は `[primary]` に配置する。

今の書き方：system・trigger・行動 effect の行に `^primary_only` と書くと（`api::world` の effect で、perform はしない。`^` は Tauto の未使用の印）、属性マクロが `thirsty_placement_<名前>` を `[Primary]` として作る。各 world の primary でだけ動き、primary を付け替えると止まっている継続も新しい primary へ移る。起動の判断（行の query など）はそのまま効き、`primary_only` は場所を狭めるだけである。名前のある namespace への配置は属性に `#("名前", Placement { namespaces: [named(Scratch::namespace())] })` と書く。権限の検査（上の箇条書き）はまだない。行動 effect では、マクロが生成する関数の行から `primary_only` を外すので、呼び出し元の行に書かなくてよい。

一つの world でだけ動かすには、行に `^world(W)` と書く（`W` は `@world!` を付けた struct か `Main`。`api::world` の effect `world` で、perform はしない）。属性マクロは `thirsty_placement_<名前>` を `[InWorld(W の ID)]` として作り、engine は `W` のすべての namespace に配置する。同じ行に `^primary_only` もあれば `[InWorld(W の ID), Primary]` で、`W` の primary だけになる（付け替えれば新しい primary へ移る）。`^world(W)` と属性の配置は一緒に書けない（名前のある namespace はもう world を決めている）。`W` をどの tote も登録していなければ（`@world!` のない手書きの `W::world()` など）、登録時に「placement of … names world …, which no tote registers」と拒否する。他の world で同じ system が起動しないことは、起動の判断（query など）とは別に配置が保証する。例えば main の primary の版を取り込む先読み world があると、`^primary_only` だけの system はその world の primary でも動いてしまう。main でだけ動かす system は `^world(Main)` と書く。

## namespace 間での実行の共有

ある system を複数の active な namespace で実行するとき、その system が観測し得るものがある namespace の組で同じ版なら、その組について一度だけ実行する。結果の版はその組の namespace が共有する。namespace ごとに再生はしない。分岐していない部分は分岐しないまま残るので、後続の system も共有できる。

観測に含めるものは次である。

- query の一致集合、値、走査順（同じ archetype の版）。
- `State` と `WorldState`。
- 書き込む storage。書き込みは `entity_not_found` などで失敗し得るためである。
- 到達し得る middleware と `inherit` trigger が読むもの。アクセス集合と同じく閉包で求める。

行に `query_across` を含む system と、`entity.namespace` で分岐するコードは共有しない。tick は world の中で常に等しい。乱数の seed は通常の状態として扱う。[乱数](runtime.md#乱数)

実行はすべて snapshot で動く（[実行は snapshot で動く](runtime.md#実行は-snapshot-で動く)）ので、読み取りのたびに最新の状態を読む実行はない。`wait` を持つ system は、継続が `ω` なので wait まで共有して実行し、そのあとは namespace ごとに再開できる。

入力の版を鍵にした結果のキャッシュは持たない。namespace はそろって進むので、実行時の組分けで足りる。

効果は CoW の粒度に依存する。より細かい粒度を選ぶ前に共有率を測ることは未確定事項である。

### 今の実装

world の step で active な namespace が二つ以上あり、`--trace` でないときだけ共有を試みる（`src/play.taut` の `run_shared`）。active な namespace が一つの world は、前と同じ道を通り、組分けも記録もしない。`--no-share`（`Engine.share`）は共有を止める。止めても dump は変わらない。

namespace は前と同じく、primary から slot の順に一つずつ tick を進める。共有は「先に走った namespace の実行を、後の namespace が取り込む」形で行う。ある namespace で共有できる system を実行したら、その前後の revision（store の根の番地。参照を一つ持つ）、entity の番号の counter の前後、判定点の出来事、commit が記録した変更を、その world の step の終わりまで持つ（`Engine.done`）。後の namespace が同じ system を起動するとき、次をすべて満たす記録があれば、実行せずにそれを取り込む。

1. 観測するものが同じ版である（`store::share::same_reads`）。比べるのは、値ではなく塊の番地である。
   - tick（revision の語）。
   - system の行の State・WorldState の slot の（版、box の番地）。slot がまだ出ていなければ、どの namespace にもない。
   - archetype の表の形（数と、各 archetype の型の並び。型の並びだけは中身で比べる）。
   - query と `get` の filter に合う archetype の、行の数、生きている行の数、page ごとの ID の塊の番地、filter が読む列（`Required`・`Optional`）の番地。
   - ID で entity を引く system（`insert`・`update`・`remove`・`despawn`・`get`）は、すべての archetype の行の数と ID の塊。
2. entity の番号の counter が、記録の実行の前と同じである。
3. その namespace の判定点で、記録の出来事がどの trigger も起こさない（`src/driver.taut` の `quiet_judgement`）。起こさなければ、trigger の material は、別に実行したときと同じに更新する。
4. 実行が書いた所が、その namespace でも実行の前と同じ版である（`store::share::share_commit` が取り込みながら確かめる）。書いた所は、archetype の表、archetype、page、列、ID の索引、State の cell の順に、記録の前後で番地の違う所である。どこかで合わなければ何も変えない。

取り込みは、その namespace の新しい revision を作り、書いた所だけ記録の後の revision の塊を指させる（参照を一つ増やす）。それ以外はその namespace の塊のままである。新しく値を持った State の cell は、その namespace の既存の cell の後に、記録の実行と同じ順で並ぶ。commit の数は一つ増え、変更の記録も一つ増える。合う記録がなければ、その namespace で実行し、その実行も記録する。

記録するのは、一回の commit で終わり、trigger を起こさず（実行の数が一つだけ増える）、診断を出さなかった実行だけである。失敗した実行は step ごと巻き戻る。記録が持つ revision は、step の終わりと、失敗した step の後に返す。

共有してよい system は、世代を入れるときに NIR から決める（`src/sharing.taut`）。engine が実行に namespace を渡すのは `WorldNamespace` の値の中だけである（query の行の `entity`、`spawn`、`place_here`、`run_context`）。その値を丸ごと写して engine に返すだけの実行は、別の namespace でも、その namespace の値を持って同じことをする。そこで、system の入口から届くもの（呼ぶ関数、作る関数の値と closure、置く handler）がどれも次をしないとき、共有してよいとする。

- `WorldNamespace` の `slot` を読む、作る、match で調べる。
- `WorldNamespace` を含みうる型（型の引数を含む）の値を、比べる（`==`・`<`）、表示する、builtin（`drop` は除く）や extern に渡す。
- `Entity` を含む保存された値を読む（query の行の `entity` 以外の field）、書く（`insert`・`update`・State）。保存された `Entity` は書いた namespace を持ったままなので、別の namespace では指す先の扱いが変わる。
- namespace や world によって違うもの、実行の後まで残るものを求める：`query_across`、`query_in_world`、`sync_world`、`send_to_world`、`world_inbox`、world と namespace の操作、`wait`、`commit`、`save`、`load`、`present_frame`、登録した行動（配置が namespace ごとである）。
- block の形で書かれた関数を呼ぶ（読んでいない）。

設計との違いと、保守的に外したもの。

- `wait` を持つ system は共有しない。wait までを共有すると、継続が持つ値（行の `entity` など）は先に走った namespace を持ったままになり、namespace ごとに書き換える仕組みがまだない。
- `inherit` trigger と middleware の閉包は、実行時に扱う。記録の実行が trigger を起こしていれば記録せず、取り込む namespace で起こすなら取り込まない。
- 実行レベルはない。engine の transaction は一種類で、始めた版を読み、その上に自分の書き込みを重ねる。engine は直列に動き、実行の途中にその namespace へ別の commit が入らないので、commit の照合はいつも何もしない（始めた版が最新のままである）。
- `--trace` の間は共有しない（trace の行は namespace ごとに出る）。命令数・実行の数・host の操作の数は減る。

共有できる system は、ほとんどが一行ずつ値を足すもの（`tire`・`thirst_rises` など）である。行動を選ぶ・行う system（`score_*`・`do_*`・計画）は共有しない。理由は、component と WorldState が `Entity` を持つこと、計画が `entity.namespace.slot` を読むことである。content はそうした `Entity` を `Entity::at`・`Place::entity` で今の place に置き直して使っているが、それを静的に確かめる方法がない。保存する値に namespace を持たせない（entity の番号だけを持ち、読むときに今の place を付ける）設計にすれば、これらも同じ規則で共有できる。そのうえで、効果はさらに CoW の粒度に依存する。一人が動けば、その人の page（64 行）の列が namespace ごとになる。
