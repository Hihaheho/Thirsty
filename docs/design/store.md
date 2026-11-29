# ヒープの上の store

[設計の目次](../design.md) · [型付きの値の表現とヒープ](repr.md) · [時間・状態・transaction](runtime.md) · [更新・保存・migration](persistence.md)

**決定案。store は、component の値を、ヒープの store の領域に「列の塊」として持つ。値は [型付きの表現](repr.md) の語の並びのまま並べる。読み取りは番地の計算と語の複写であり、値の組み立てはない。** 実装は `totes/store2` で、engine（`src/`）はこれを直接使う。

## 1. 永続データで作る場合の費用

store を Tauto の永続データで作ると、次の費用がかかる。§3 以降の形は、これをなくすためのものである。

| 永続データの形 | 費用 |
|---|---|
| 列は `List(Option(VerPayload))`、page も archetype も `List` | 行を一つ読むたびに、List を先頭からたどる |
| entity の ID から位置を引く表は、`Nat` を鍵にした木 | 一回の `get` で、木を一本たどる |
| 値は汎用のセル。query は一致した行ごとにセルの record を組み立てる | 行ごとに record の組み立てと変換がかかる |
| ID、版、stamp は `Nat` | 比較と増加のたびに、`Nat` の演算を通る |

entity が多いと、ここが tick 時間の最大の要因になる。

## 2. 変えないもの

次は、同じ操作の列に対して記録した結果（`totes/store2/tests/trace_expected.taut`）と同じになる。`totes/store2/tests/differential.taut` が比べる（§9）。

- **transaction の規則。** snapshot と自分の書き込みを読む。前提が合わない `insert`・`update`・`remove` は、書かずに失敗する。commit は衝突がなければ適用する。abort は書き込みを捨てる。
- **衝突の単位。** transaction は一種類で、level を持たない（[実行は snapshot で動く](runtime.md#実行は-snapshot-で動く)）。commit は、始めた版より後の commit が、その transaction の書いたものか読んだものを変えていれば衝突にする。書いたものは（archetype、component）の列と、archetype の行の増減、State の鍵、tick で、読んだものは、読んだ列、不在を確かめた entity、歩いた query の一致集合、読んだ State の鍵、tick で比べる。行を一つ読む操作（`get`）は、その行の filter を一致集合として記録し、行の列は記録しない。以前の store は `relaxed`・`committed`・`snapshot`・`serializable` の四つの level を持っていたが、今の規則は `serializable` のものだけである。そのため固定した列（§9）のうち、別の transaction が途中に commit した `relaxed` の turn は衝突になり、そこから後の結果はこの store のものを持つ（`trace_expected.taut` の冒頭）。
- **順序。** archetype は初めて現れた順で、空になっても位置を保つ。行は末尾に足す。消した行は穴として残す。穴が半分を超え、総行数が 64（1 ページ）を超えた archetype は、同じ順序で詰め直す。
- **namespace。** 分岐は、分岐元の revision を共有して始まる。同じ塊を持っているかどうかは、stamp が等しいかで分かる。
- **State と WorldState。** 鍵ごとに一つの値を持ち、namespace と一緒に分岐し、鍵ごとに衝突する。
- **履歴の退役。** commit の記録は、まだ検証に要る分だけ持つ。`retire` で古い分を捨てる。

## 3. データの形

> この節と §4〜§6 の配置（store の領域、共有の数、`retire`）は [並列実行と格納の配置](parallel.md) が置き換える。塊はヒープの外の不変の値になり、版の参照の数で解放する。以下は、その段階が入るまでの今の実装の記述である。

store の大きなデータは、すべてヒープの store の領域に置く。どの塊も先頭の語が共有の数であり、数が 0 になったら、中が指す塊の数を減らしてから、空きに戻す。

```text
revision      [ 数 | 番号 | archetype の表 | ID の表 | ID 索引の上限 | 公開先 namespace | 予約語 | State の表 | tick ]
archetype の表 [ 数 | 個数 | archetype の番地 … ]
archetype     [ 数 | 型の並び | page の表 | 行数 | 生きている行数 ]
page          [ 数 | stamp | ID の塊 | 列の塊の番地（型の並びの順） … ]
ID の塊        [ 数 | 生きている行の bit | ID × 64 ]
列の塊         [ 数 | stamp | 値がある行の bit | 版 × 64 | 値 × 64（一行は、その型の語数） ]
ID の表        [ 数 | 子の番地 × 64 ]   …   葉は [ 数 | 位置 × 64 ]
State の表     [ 数 | 個数 | （版、値の box の番地、最初に置いた順）… ]
```

- **State の順。** 値のない slot の box は 0 である。順は、その namespace で最初に値を置いた順（1 から）で、`--dump` と保存はこの順に書く（`states_in_order`）。分岐と sync は表を共有するので、順も一緒に移る。一つの transaction が置いた State は、commit で最初に置いた順に適用する。
- **page は 64 行。** 「どの行に値があるか」が一語の bit に収まる。
- **値は語の並びのまま。** `Position { x, y }` の列の塊は、一行が三語である。List や Text を持つ component は、その語が box の番地になり、box は store の領域にあって数で管理する。
- **ID、版、stamp、位置は語。** `Nat` を使わない。位置は u64 の上位 32 bit に archetype 番号 + 1、下位 32 bit に行番号を入れる。0 は「ない」を表す。archetype 番号の上限は 4294967294、行番号の上限は 4294967295 で、詰める前に検査し、範囲外なら診断する。
- **ID の表。** ID を 6 bit ずつに切って引く木である。ID は小さい順に振られるので、木は浅い。一回の `get` は、数回の語の読み取りである。
- **entity ID の発行。** namespace ごとのカウンターから spawn の時点で ID を一つ振る。開いている transaction も同じカウンターを使う。abort や衝突で欠番になった値は戻さない。分岐は分岐元の現在のカウンターを引き継ぐ。revision の ID 索引の上限は、保存中の木の高さを求めるために使う。

- **型の番号は world が振る。** world に、世代をまたいで変わらない型の表を一つ持つ。鍵は（型の公開 ID、version）であり（[version と migration](persistence.md)）、値は store の中で使う番号と、形の hash である。番号は初めて登録されたときに振り、変えず、再利用しない。列の鍵、archetype の型の並び、State の鍵は、この番号を使う。image ごとに変わる記述子の番号は、store に入れない。
- **image との対応。** image を読み込むときに、「その image の記述子の番号 → world の番号」の対応を一度だけ作る。実行中は配列で引くだけである。古い世代の fiber は、自分の image の対応を使って、同じ world の番号で読む。reload で store は書き換えない。同じ（公開 ID、version）で形の hash が違っていたら、読み込みを失敗にして、型名と両方の hash を診断に出す（`bind_types`）。
- **残す型。** reload の後の内容がもう登録しないが、world がまだ値を持つ型は、`bind_types_keeping` の `kept` で、その image の記述子に結び付ける。その行と State は読み・写し・解放できるが、world の番号の列には結び付けないので、その image の内容はその公開 ID で書けない。
- **保存。** 保存には world の番号ではなく（公開 ID、version）を書き、読み込みのときに表を作り直す。

## 4. revision の持ち方と解放

- **stamp の発行。** world の store に一つの u64 カウンターを持ち、1 から発行する。0 は「stamp なし」に予約する。発行済みの値は再利用せず、値を使い切った後の発行はエラーにする。比較は同じ world の二つの塊の等値判定に限る。

- **commit は、触った道だけを写す。** 新しい revision は、書き込んだ列の塊と、そこへ至る道（page、page の表、archetype、archetype の表、ID の表の枝）を写し、残りは古い revision と共有する（数を一つ増やす）。同じ commit の中で同じ塊に何度書いても、写すのは一度である。新しく写した塊には、新しい stamp を振る。
- **revision の表。** namespace ごとに、「生きている revision の番号 → 番地」の表を持つ。revision を数えて持つのは、この表だけである。
- **engine が持つのは番号。** transaction、read view、分岐の基点は、（namespace、revision の番号）を持つ。番地は持たない。Tauto の値として自由に複製してよい。読むたびに、表を引いて番地を得る。
- **退役。** `retire(namespace, 番号)` は、その番号以前の revision を、現在のものを除いて表から外し、数を減らす。engine は、使っている cursor（開いている transaction、read view、持っている読み、待っている sync）を渡して `retire_unheld` を呼び、その一番低い番号より下を退役させる。
- **退役した番号で読むと、エラーになる。** 表にない番号は「退役済み」として失敗し、解放済みの領域を読むことはない。engine の退役の判定に誤りがあっても、壊れた値ではなく、診断になる。
- **実行の間の保証。** transaction が開いている間、その基点の revision は退役しない。[実行が読める store の値は、実行の終わりまで解放しない](repr.md) という約束は、これで成り立つ。

## 5. transaction

- **書き込みは transaction の中に置く。** entity ごとの上書きの表（`Transaction.entities`、ID を鍵にした `Ordmap`）を持つ。値は、perform の時点で実行の領域から store の領域へ写した box である。表そのものは Tauto の値でよい（一つの transaction が一人で持つ、変更できる表）。表を走査する順序は、ID の昇順に固定する。
- **読み取り。** まず自分の上書きの表を見て、なければ基点の revision を読む。
- **commit。** 衝突を検査し、上書きの表を §4 の方法で現在の revision に適用する。値の box の中身を、列の塊へ語として写す。
- **abort と衝突。** 上書きの表の box を解放する。
- **読みの記録。** 読んだ列の鍵（archetype、型）、不在を確かめた ID、歩いた query の一致の条件、読んだ State の鍵、tick。番号で持つ。
- **出来事の材料。** 追加・更新・削除の記録は、操作の順に持つ。更新と削除の「前の値」は、store の領域の box に写して記録に持たせ、trigger の処理が終わったら解放する。

## 6. 読み取り

- **`get(entity, 型)`。** 上書きの表になければ、ID の表で位置を引き、archetype → page → 列の塊とたどって、値の語の番地を得る。内容へは、その語を写して渡す。List や Text は番地を写すだけで、数は変えない。`Unique` の box と `Vec` を含む値だけは、その部分を実行の領域に複製する。
- **版。** 列の塊の、同じ行の版の語である。行ごとの版は維持する。entity が別の archetype へ移るときに、同時に更新された値を引き継ぐかどうかの判定と、更新の出来事に載せる版に使っている。
- **塊の中の行の解放と複写。** 列の塊は、box の header のない行の語を並べて持つ。塊を解放するときと写すときは、行の語の並びをその場でたどって、中の box の数を減らす・増やす。そのための入口を `totes/repr` の走査器に足す。行ごとに仮の box を作らない。
- **State。** State の表の、鍵の番号の位置を読む。

## 7. query

- **一致する archetype。** filter（必須、任意、`With`、`Without`、`Has`、`WithAny`）と archetype の型の並びから、一致するかどうかを決める。archetype は増えるだけで、型の並びは変わらない。そこで、filter ごとに「ここまでの archetype のうち、一致したものの番号」を覚えておき、新しく増えた分だけを調べる。
- **行の走査。** 一致した archetype の page を順に見て、ID の塊の bit が立っている行について、必要な列の塊から値の語を読む。
- **自分の書き込み。** transaction が上書きした entity は、上書きの表の値で読む。新しく作った entity と、archetype が変わった entity の扱いと順序は、§2 の記録した結果と同じである。上書きの表が空の transaction（読むだけの system）は、列だけを歩く。
- **行の値。** 行の型 `T`（`Boids { entity, position, velocity }` など）は、image の読み込み時に「どの field が、どの型の列の、どの語か」を引いておく。行を作るのは、列の語を行の語へ写すことである。
- **`rows.iter()`。** 行の List を、実行の領域に作る。**同じ query の `iter()` を一回の実行の中で繰り返しても、作るのは一度だけにする。** transaction ごとに、（行の型、namespace をまたぐか、world）を鍵にして、作った List の番地と、作った時点の「書き込みの回数」を覚える。その query が読む型や、一致の集合に関わる書き込みを自分がした後は、作り直す。boids の `sense` のように、外側の一羽ごとに `flock.iter()` を呼ぶ内容でも、行は N 個で済む。
- **`rows.get(entity)`。** §6 の `get` を、行の field の数だけ行う。点の参照は `get` の effect に移り、`Rows` は `iter` だけを持つ（[一つの entity を引く](declarations.md#一つの-entity-を引く)）。そのとき、この操作は `get` の effect の処理になる。
- **`query_across` と `query_in_world`。** 対象の namespace や world の revision について、同じ走査を行う。

**後で足せるもの。** `each(rows.iter(), …)` と `fold(rows.iter(), …)` を、List を作らずに列を直接歩く loop にする。compiler が形を見分ける必要があるので、[JIT](jit.md) の段階で、計測してから決める。

## 8. 保存と表示

- **保存。** archetype の順、行の順、型の番号の順に歩き、記述子に従って値を書く。歩くのは `store::export` の `rev_export`（行）と `states_export`（State、§3 の順）である。番地、共有の数、stamp は書かない。読み込み時に world のカウンターから新しく振る。
- **読み込み。** 保存の順に `append` して作る。
- **表示（`--dump`）。** 同じ歩き方で、記述子に従ってテキストにする。

### 確定した行を複写・解放する条件

型表を組み立てるとき、repr は記述子に `plain_row` を計算する。これは「store に受理済みの行を語のまま複写し、退役時の行の走査を省ける」という十分条件である。整数・Bool・Float・Unit から始め、積・和・ユーザー定義型では、すべての constructor のすべての field が直接配置で、field の型にも同じ条件が成り立つ場合に限って広げる。型引数は具体化したものを使う。Shared・Unique の間接 field は、参照先が数値であっても対象から外す。未解決の型や、この条件で扱わない型の初期値は false とする。

この判定は image に保存せず、読み込み時に型表から再計算する。新しい行を受け取るときの constructor tag と領域間複写の検査は引き続き行う。たとえば `Option(Option(Bool))` の列は塊のまま複写できるが、内側の tag が不正な値で既存行を更新すると失敗し、行の値と版を保つ。

## 9. 実装の段階と関門

実装は `totes/store2` である。関門の比較の基準は、§2 の記録した結果である。

| 段階 | 作るもの | 次へ進める条件 |
|---|---|---|
| a　塊と revision | §3 の塊、ID の表、`append`・`set`・`remove`、道だけを写す commit、revision の表と退役 | 操作の後に退役すると、使用中の塊が、生きている revision から届く分と一致する。全部を退役すると 0 に戻る |
| b　transaction | 上書きの表、読みの記録、衝突の検査、commit・abort、State、tick、分岐、primary の付け替え | transaction のテストが通る。乱数で作った操作の列（seed を固定）で、記録した結果と操作ごとの成否、衝突の結果、保存の出力が一致する |
| c　query | 一致する archetype の記憶、行の走査、自分の書き込みの重ね合わせ、`iter()` を一度だけ作る仕組み、`get` | 同じ操作の列の途中で、同じ filter の結果（entity の順序と値）が記録した結果と一致する |

## 10. 未決の点

- **幅の広い component。** 一行が大きい型は、塊を写す量が増える。一行が 16 語を超える型は、値を box にして列には番地を置く、という切り替えを、計測で決める。
- **box を多く持つ列の commit。** List や Text を持つ component の塊を写すときは、行ごとに box の数を増やす。持ち物のような列で時間がかかるなら、塊の中の値を共有する単位を見直す。
- **world ごとのヒープ。** world ごとのスレッドを入れるときは、store も world ごとのヒープに置く。`query_in_world` と sync は、読む側が持ち主の列の塊を stamp とともに写して持ち、stamp が変わった塊だけを取り寄せる。[他の world を読む](concurrency.md#他の-world-を読む)
