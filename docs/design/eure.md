# schedule と project manifest

[設計の目次へ](../design.md)

## Tauto による schedule 宣言

各 tote は Tauto の宣言から型付きの schedule データを返す。engine は候補世代の登録時にこれらを評価して、world ごとの DAG を組み立てる。宣言の評価はゲームの tick・world（乱数の seed を含む）を読み書きしない。schedule は world ごとにあり、その world の宣言に結び付く。Mod の追加・hot reload でも同じ経路で全体を検査し、不正な候補は診断して旧世代を維持する。

schedule は DAG データである。複数ファイルの tree を合成し、同じ登録 ID の leaf は同じ頂点にする。同じ leaf を複数回書いても、実行回数は増えない。循環、参照先不明、対象の不一致は指定側のエラーである。

例えば Tauto 側で、Update phase に hunger、starvation の登録参照をこの順に並べる sequence を返し、全体に every = 10、starvation の leaf に every = 5 を指定できる。node は sequence と parallel、leaf は対象の登録参照を持つ。具体的なコンストラクタの名前は実装時に決める。名前付き tree 参照は設けない。

- `sequence` は隣り合う子のまとまりの間に前後関係を作る。
- `parallel` は順序制約を足さない。並列実行の強制ではない。実際に並列で走れるかはアクセス競合で判断する。
- `every` / `offset` は近い指定がフィールドごとに上書きする。周期を書かない経路は順序だけを追加する。どこにも周期がなければ `every = 1`、`offset = 0` である。
- 起動 tick は解決後の周期から決める。その tick に起動する system の間で順序を守る。休止中の頂点を待たず、起動する頂点の間に残る順序は維持する。
- 同じ system に異なる周期の明示が競合したら、指定側のエラーにする。

phase は schedule に属し、Tauto の宣言が返す順序付きの列に従う。例えば primary の phase を First、PreUpdate、Update、PostUpdate、Last の順に登録する。子 schedule は、親の二つの phase を指定して、その間に並列の経路を追加できる。

先の phase の完了後に始まり、後の phase の開始前に完了する。両端は同じ親 schedule に属する。逆向き、不明な phase、循環は指定側のエラーである。phase の ID は `tote::schedule::phase` の一つであり、schedule と phase を別フィールドに分けない。

前の phase が待つのは、その tick に実行する処理の完了である。`wait` で預けた継続の完了までは待たない。

恒常 system は、未指定なら `Thirsty.eure` の既定 phase へ入る。明示した配置は既定から移すものであり、両方では実行しない。異なる配置の同時指定はエラーである。`@effect!` は既定配置へ自動参加しない。

middleware、system、trigger の順序は種別ごとの型付き schedule 宣言で指定する。middleware の実行結果はチェーン、system の実行結果はアクセスが独立なら並列可能な DAG である。

### プロジェクトルート

`Thirsty.eure` は project root に一つ置く。engine が読む世界設定であり、feature の中には置かない。

```eure
@ simulation
tick-duration-ms = 50

@ defaults.schedule
phase: survival::primary::Update
```

ここに書くのは、Tauto をコンパイルする前に読む必要がある `content.mods`（有効な MOD。[content](#content)）、main world の tick 幅、配置を書かなかった system の既定 phase である。world と namespace はここには書かず、tote から登録する。`namespaces` 節を書いた `Thirsty.eure` は、`@namespace!` での宣言を案内するエラーになる。[world の登録](worlds.md#登録) `tick-duration-ms` の数値は例である。既定幅はコンテンツがこのファイルで決める。feature が schedule を追加しても、この既定 phase は書き換わらない。`Tauto.eure` は tote と依存関係の設定であり、このファイルとは別である。

### content

`content.mods` に、ゲームの root からの相対ディレクトリで MOD を並べる。

```eure
@ content
mods = ["trio", "dice"]
```

MOD は package を持たない workspace の `Tauto.eure`（`workspace { members = ["systems"] }`）を置いたディレクトリである。member はそれぞれ tote で、`workspace = ".."` を書く。member は同じ MOD の別の member にも、別の MOD の member にも、ライブラリーの tote（`totes/random` など）にも `path` で依存できる。ゲームの root の中にある依存先は、どこかの MOD の member でなければならない。作者が書くのは `Thirsty.eure` と MOD だけで、ゲームの root に `Tauto.eure` も `src/main.taut` も置かない。

engine は compile のたびに `<root>/target/thirsty/` へ、全 member に `path` で依存する root の `Tauto.eure` と、`#()` だけの `src/main.taut` を書き、`--export '<member の tote 名>::*'` を member ごとに付けて compile する。登録は export から読む。

- 型で読む登録：`{関数名}::system`（`SystemRegistration`、`@system!`）と `{関数名}::trigger`（`TriggerRegistration`、`@trigger!`。どちらも `api::entries`）、instance `Component(T)` の `registered`（`ComponentType`、`@component!`）、`WorldDeclaration`・`NamespaceDeclaration`（`@world!`・`@namespace!`）。名前で読むもの：`thirsty_action_<名前>`・`thirsty_placement_<名前>`（`@effect!`）。どれも属性マクロが作り、作者が書くのは `=>` の後の一覧だけである（Tauto がそこに生成物をすべて並べることを求める）。
- 型で読むもの：引数のない export の関数で、戻り値の型が `Declaration`（`@entity!`）・`ScheduleDeclaration` のもの、および上の登録。計算で作る `List(Declaration)` を返す関数（cells の field）も entity として読む。一覧の関数は書かない。
- export されるのは `pub` の関数だけである。属性を付ける関数と entity の builder は `pub` にし、`@world!`・`@namespace!`・`@component!` を付ける struct も `pub` にする。
- 登録が `extracted::` の名前で出たら、engine はエラーにする。

member の package ID は、ゲームの root からの member のディレクトリの `/` を `.` にしたもの（`trio/systems` なら `trio.systems`）。登録 ID の `trio.systems::tally` はこれで決まる。

**順序。** 登録の順序は、`mods` の順、MOD の `members` の順、member の中では export の順（Tauto は src の下のファイルのパスの順、ファイルの中では書いた順に出す）である。entity はこの順に生成し、phase の中で schedule に書いていない system もこの順に並ぶ。順序を保つにはファイルの名前で並べる（例えば、ある system を別の system の後に並べたいなら、後に来る名前のファイルに置く）。

**描画（`render`）。** `pipeline` に、ゲームを描く描画 pipeline の plugin の名前を書く（今は `rects` だけ。[描画](../users-guide/rendering.md)）。書くと、engine は既定で窓を開いて描く。書かなければ窓を開かず、描画のない実行になる。`mods` に、描画のある実行（窓か `--frames`）でだけ読む MOD を並べる。省略してよい。描画のある実行では `content.mods` の後に続けて読み、描画のない実行（`--headless`、または pipeline のないゲーム）は読まない。描画のない実行の出力は、この節を書いても変わらない。

```eure
@ content
mods = ["world", "stone", "sand"]

@ render
pipeline = "rects"
mods = ["render", "view"]
```

前の形の `content.view-mods` は読まない。書くと `render` の節を案内するエラーになる（描画のある実行のとき）。

MOD はゲームの root の中に置く決まり（root の外を指す `..` は拒否する）なので、描画の MOD `render` は、各ゲームが自分の root に同じ内容のものを持つ（`cells/render`・`boids/render`）。member の package ID は、ディレクトリ名から `render.systems` になる。member の `path` 依存（`../../../totes/api`）は、どのゲームの `render` でも同じ深さなので、同じ tote を指す。

`content.packages`（MOD の前の形）は読まない。書くと `content.mods` を案内するエラーになる。

型の採番履歴は World のセーブとは別の、Git 管理する Eure に置く。ファイル名は未確定である。候補は `Thirsty.types.eure` である。
