# 時間・状態・transaction

[設計の目次へ](../design.md)

## 時間と決定性

ロジックは world ごとの固定幅 tick で進む。main world の tick 幅は `Thirsty.eure` の `simulation.tick-duration-ms`、他の world の時計はその world の宣言が決める。一つの world の namespace はすべて同じ tick にある。[world](worlds.md)描画フレームや実時間とは分ける。処理が遅れても tick は飛ばさない。連続して追いつく実行には上限を置き、描画と入力へ制御を返したあと、残りの tick を続ける。ゲーム内時間は現実より遅れてよい。

`perform time()` は、その world の現在 tick のゲーム内時刻を返す。同じ tick の中では一定であり、retry でも変わらない。`wait` のあとや、後の tick での retry では、その時点の tick を返す。`time()` と `wait` の期限は world ごとであり、namespace ごとには持たない。実時間は別の操作から取る。

経過 tick の履歴は engine が自動では持たない。作者が `State` と `time()` から計算する。人物や行動ごとの時間は `Timer` component で持つ。描画用の実時間は `RealTimer` で持つ。どちらもコンテンツの component であり、ロジックの判断は `Timer` と `time()` を使う。

```tauto
let time := perform time()
```

競合する処理の優先は、schedule と登録順である。CPU 上で先に終わった方を勝たせない。競合しない処理は並列に実行してよい。登録順は、ロードや実行が完了した順では決めない。

現在の実行コンテキストは effect で取得できる。登録 ID、種類、その回の論理的な実行 ID を持つ。コンテキストの取得は、実行権限の獲得にはならない。

## 乱数

決定的な乱数は engine の組み込みではない。状態の上に `@effect!` で定義するライブラリの effect であり、三つの形を持つ。

| effect | 値を決めるもの | 用途 |
| --- | --- | --- |
| `random()` | system とその論理的な実行 | 一般の抽選 |
| `random_for_entity(e)` | 上に加えて entity | entity を回すループの中。他の entity の追加・削除で、その entity の出目が変わらない |
| `random_in_world()` | world に一本の列 | 全体で一つの順序で引くもの |

- `random()` と `random_for_entity(e)` は、seed、tick、登録 ID、論理的な実行 ID（前述の実行コンテキストの effect から取る）、呼び出し番号から計算する。world へ書き込まない。
- `random_for_entity(e)` は、先読みでの比較を公平にし、namespace 間で実行を共有できる状態を保つ。
- `random_in_world()` は書き込みを要する。これを使う system 同士は競合し、並列に走れない。
- seed は通常の状態である。save・sync・分岐で乱数状態を別に扱わない。乱数のための retry の特別規則もなく、transaction が覆う。namespace 間の共有でも seed を通常の状態として扱う。[namespace 間での実行の共有](namespaces.md#namespace-間での実行の共有)

暗号論的な乱数は別の effect であり、実際に副作用を持つ。world ごとに独立しており、行に現れる。

作者への注意として、sync したあとの先読み world は seed と tick が同じなので、現実の world がこれから得るのと同じ出目を見る。模擬した結果で行動を選ぶ AI は、実質的に出目を知った上で選ぶ。engine はこれに対処しない。気にするゲームは、先読みの開始時に seed の値を変える。

## State

`State(T)` は恒常 system の登録 ID と型 ID の組ごとに一つである。`WorldState(T)` は world 内で型 ID ごとに一つであり、system、trigger、effect、middleware から使える。同じ値型で別の状態が欲しければ、用途別の wrapper 型を定義する。

操作は effect である。

```tauto
let runs := perform state_get(Runs { count: 0 })
perform state_set(Runs { count: runs.count + 1 })
let ticks := perform world_state_get(Ticks { count: 0 })
perform world_state_set(Ticks { count: ticks.count + 1 })
```

- `get` は現在の値を返す。engine の内部では版の共有借用であり、VM へは値として渡る。
- 未初期化なら、`get` に渡した既定値を保存してから返す。既定値は effect を持たない式で書く。保存するのは格納先が空のときだけである。
- 初期化も transaction に参加する。abort すれば破棄し、retry で再び評価され得る。
- `set` は保存先が現在指す値を差し替える。取得済みの借用は取得時の値を指し続ける。
- 借用が生きている間、engine は古い値を保持する。`wait` をまたぐ借用は、Tauto の通常の借用規則と `ω` の制約に従う。

namespace の分岐と sync した world では `State` と `WorldState` も分岐する。hot reload では、識別子が同じ保存済みの値を維持する。`default` の変更は、まだ初期化されていない状態にだけ反映する。

`T` を engine が勝手に複製することはしない。`get` が借用を返すことで、複製可能性を API の前提にしない。

## transaction と wait

`perform commit()` は、呼び出し元と共有している現在の区間をその場で確定し、同じ tick の新しい区間で次の文へ進む。1 tick に何度でも呼べる。変更とそこまでに発生した出来事を確定する。出来事はその実行の終了・wait で判定に渡すため保持する。更新・削除の出来事は前の値も一緒に保持する（[前の値](declarations.md#前の値)）。中途 commit 自体では trigger を起動せず、同じ tick の条件の材料も区切らない。次の区間で競合しても、確定済みの変更と出来事は巻き戻さない。

`wait` は、現在の区間を commit し、継続を保存する境界である。

```text
区間 A → wait → 区間 B → wait → 区間 C
         commit          commit
```

1. 継続が保存できるかを確かめる。保存できない値を捕捉していれば、その `wait` を実行エラーにする。[継続を保存できること](persistence.md#継続を保存できること)
2. その区間の `inherit` trigger まで処理し、commit を試みる。成功したら、変更と、wait 後の継続と再開予定を一体として確定する。
3. schedule 上の後続を実行可能にする。
4. 期限の tick、またはコンテンツが定義した起床に達したら、新しい transaction で継続を再開する。

commit に失敗した区間は、直前の確定済み境界からやり直す。commit 済みの区間と、それによって解放した後続は巻き戻さない。`wait` が捕捉する継続は `ω` である。競合時は未確定の変更を破棄し、同じ継続を再開する。次の境界の commit に成功したら、古い継続を retry には使わない。

止まっている継続は、再開予定と「この恒常 system は wait の途中である」という印と一緒に、namespace ごとの world の状態として持つ。`State` と同じく版で分かれ、namespace の分岐、world の sync、save に含まれる。[save、load、migration](persistence.md#saveloadmigration)

`ω` は再開の権限であり、変更の巻き戻しではない。巻き戻しは transaction が行う。`ω` の継続が捕捉できない Affine な資源は、`wait` をまたげない。この保証は Tauto の検査に任せ、engine の抜け道は作らない。

`wait` の引数に後始末関数は付けない。中断は「保存した継続を再開しない」で表す。続けられるかの判断と後始末は、コンテンツの query、trigger、effect で書く。保存済み継続を検索・破棄する API はコンテンツに公開しない。

固定 tick の待機に加え、コンテンツが定義した出来事でも継続を起こせる。条件の組み合わせと起床理由の選択は、engine の `wait` 式にはしない。監視は trigger、操作は effect である。

区間では、component、`State`、`WorldState`、`inherit` trigger の変更をまとめて確定する。失敗した試行の出来事は外へ残さない。

### 実行は snapshot で動く

実行レベルはない。すべての実行は snapshot で動く。実行とは、恒常 system、独立開始する trigger、行動 effect の一回であり、`wait` で区切られた区間ごとに次のように動く。

- 区間の始めに、commit 済みの版を一つ固定する。
- その版に自分の書き込みを重ねて読む。
- 書き込みは自分専用の log にだけ行い、区間の終わりに log を commit する。

`inherit` trigger と middleware は、発火元の実行の中で同じ snapshot と log を使って動く。通常の関数呼び出しや行動 effect の呼び出しも外側の実行に参加し、呼び出し地点で transaction を開始・commit しない。別の world の `PhaseDone` を購読する trigger は、購読した側の world で新たに始まる実行である。[別の world の phase の完了](declarations.md#別の-world-の-phase-の完了)

ほかのレベルは置かない。読むたびに最新の commit 済み状態を読む `committed` は、すべての読み取りを共有の最新状態に触れさせ、不変の版の上での並列実行を壊す。transaction を持たない `relaxed` は、共有メモリへ直接書く経路がないので成り立たない。`serializable` が求めた保証は、次節の規則によりすべての実行が持つ。

### scheduler との関係

tick の結果を決める順序は二種類ある。

| 順序 | 中身 | 性格 |
| --- | --- | --- |
| 明示の順序 | phase の順、system 間に宣言した before・after、[trigger の連鎖順](declarations.md#trigger) | 作者の意図 |
| 暗黙の順序 | 同じ phase で互いに順序を宣言していない実行の間の登録順 | 結果を一つに決めるための約束 |

実行モードは、どちらの順序を保証するかで二つの種類に分かれる。

| モード | 同時に始めるもの | commit の順 | 再実行 | 保証 |
| --- | --- | --- | --- | --- |
| `scheduled` | アクセス集合が衝突しない実行 | schedule 順と登録順 | 起きない | 明示と暗黙の順序。一つずつ走らせた結果 |
| `speculative` | 衝突し得る実行も | schedule 順と登録順 | 先行の commit が読んだ単位か書いた単位を変えたとき | 同上 |
| `speculative-unordered` | 衝突し得る実行も | 実行が終わった順 | 開始後の commit が読んだ単位か書いた単位を変えたとき | 明示の順序だけ。それに沿う、ある一つずつの実行の結果 |

#### 順序を守るモード

`scheduled` と `speculative` では、tick の結果は常に、実行を schedule 順と登録順（と trigger の連鎖順）に一つずつ走らせた結果である。毎回同じで、worker の数にもよらない。二つの違いはその結果への達し方（性能）だけである。

- **`scheduled`。** アクセス集合が衝突しない実行を同時に走らせる。衝突する実行は順に走らせ、後のものは先のものの commit を含む版から始める。
- **`speculative`。** 衝突し得る実行も同じ版から同時に始める。commit は schedule 順と登録順に行い、その順で先行した commit と照合する。読んだ単位か書いた単位が先行の commit で変わっていれば、log を捨て、それらの commit を含む版から再実行する。先に終わった後続の実行も、自分の順番まで commit を待つ。

直列だけの別のモードはない。worker 一つの実行は、worker 一つの `scheduled` である。テスト・verify・replay は worker 一つで走らせる。N worker の実行も byte 単位で同じ dump を出す。この二つのモードはこれで確かめる。

#### 順序を守らないモード（`speculative-unordered`）

`speculative-unordered` は、衝突し得る実行も同時に始め、終わった順に commit する。明示の順序は保証し、暗黙の順序は保証しない。同じ phase で順序を宣言していない system A と B の結果は、先に終わった側に応じて「A のあと B」か「B のあと A」の結果になる。どちらになるかは実行ごとにタイミングで変わり得る。順序を意図するところは、作者が宣言する。

- **照合。** commit の際、書き込みに加えて読み取りも照合する。開始後に行われた commit が、その実行の読んだ集合か書いた集合に触れていれば、log を捨て、それらの commit を含む版から再実行する。このため、結果は常に、明示の順序に沿う、ある一つずつの実行の結果に等しい。書き込み同士の衝突だけを照合する変種は置かない。どの順序でも作れない状態を許すからである（例：二つの system がそれぞれ「少なくとも一つ残っている」を確かめて一つずつ取る）。
- **飢餓。** 長い実行は短い実行に繰り返し負け得る。決めた回数だけ再実行した実行には優先を与え、衝突するものを同時に始めずに走らせる。回数は未確定である。
- **得るもの。** 先の遅い実行の commit を待たない。実行時間のばらつきが大きいときに効く。
- **テストと replay。** worker 一つの実行は正しい結果の一つを出すだけなので、N worker との byte 単位の比較は当てはまらない。各 tick の commit の順を記録し、その記録で実行を正確に replay する。テスト用に、seed から commit の順を選ぶモードを置く（同じ seed なら同じ結果）。暗黙の順序に黙って依存するコンテンツをこれで見つける。

モードは world ごとに選ぶことを想定する（例：main は順序を守り、先読みの world は `speculative-unordered`）。設定を置く場所は worker 数と合わせて未確定である。現在の実装は worker 一つで、すべての実行を順に走らせる。

#### 読んだ集合と書いた集合

走査の読み取りの単位は（archetype、component の列）、一つの entity の読み取りの単位は（entity、component）である。

- **query（走査）。** 実行が行った query は、一致したすべての entity と、行の型が名前に持つすべての component と、一致集合（一致した archetype の所属）を読んだものとする。一致集合を変える `insert`・`remove`・`spawn`・`despawn` はその query と衝突する。ECS の走査の仕方そのままであり、行ごとの記録が要らず、静的なアクセス集合と一致する。
- **`get(<T>, e)`（点の読み取り）。** （`e`、`T` が名前に持つ各 component）と、`e` とそれらの component の有無を読んだものとする。同じ entity の同じ component への書き込み、`e` の `despawn`、`e` への名前に持つ component の `insert`・`remove` と衝突する。`T` が名前に持たない component の `insert` とは衝突しない。
- **書き込み。** `update`・`insert`・`remove`・`spawn`・`despawn` は log から正確に分かる。点の読み取りと他の書き込みとは（entity、component）で比べ、走査とは（archetype、列）で比べる。一致集合の変化は、関わる archetype を走査した query と衝突する。
- **`State`・`WorldState`。** cell ごとに一つの単位である。
- **アクセス集合の範囲。** query effect に加え、呼ぶ effect、middleware、`inherit` trigger、`WorldState` を含める。読み取りと書き込みを区別し、静的に絞れない部分は保守的に扱う。

component は行の型で分かれる。全員の `Hunger` を読む system と全員の `Thirst` を書く system は、どちらも全員を訪れても衝突しない。実行を互いに独立に保つには、行の型を狭く書く。

`get(T)` の静的なアクセス集合は「`T` が名前に持つ列の、ある entity」なので、`scheduled` は列で判断する。entity の単位の事実は実行時にだけ分かり、同じ列の別々の entity に触れる実行を `speculative` と `speculative-unordered` が同時に走らせられるのはそのためである。`speculative` が `scheduled` より多く同時に走らせられるのは、次の場合である。

- 宣言した query や書き込みを、この実行では行わなかった。
- 一致する archetype が空だった。
- 点の読み取り・書き込みが別々の entity に触れた（一つの entity ずつ扱う trigger が典型である）。

#### 区間と版

- 区間を一括で確定し、`wait` で分割する。
- 同じ発火元の commit 後、相互に順序制約がなく同時に起動可能になる独立 trigger は、論理的な起動の版を共有する。各 trigger は最初の区間でその版に自身の変更を重ねて読む。worker が順に実行しても同じ版を使う。
- 明示した順序があれば、先行する処理が後続を解放した時点で後続を開始し、その時点の版を使う。
- 再実行は、照合で衝突した commit を含む版から始める。破棄した試行の観測・提示したフレーム・他の world への message などの外への要求は確定しない。`speculative-unordered` でも同じである。

#### 未確定

- モードと worker 数を指定する場所（`Thirsty.eure` の engine 設定、world ごと）。
- `speculative-unordered` で優先を与えるまでの再実行の回数。

**今の実装。** worker は一つで照合はまだない。点の参照は `get` の effect で行う（[一つの entity を引く](declarations.md#一つの-entity-を引く)）。transaction の読んだ集合には `get` の行の filter だけが入り、entity ごと・component ごとの記録はまだない。namespace の間の共有（[今の実装](namespaces.md)）では、`get` は行の filter と、ID で entity を引くこと（すべての archetype の形と ID の塊）として観測に数える。

## 一回の実行の上限

VM は、一回の実行（system・trigger・行動 effect の始まりから終わりまで）が入れるブロックの数と、ループの戻りの数に上限を持つ。どちらも 10,000,000,000 である（ブロックの数は `totes/repr/src/fuel.taut` の `initial`、戻りの数は engine が `start_entry` に渡す `back`。`src/driver.taut` の `budget()`）。上限は止まらないループを止めるためだけのもので、world の大きさを制限しない。超えた system は engine を止め、trigger は診断になる。上限で止まることを確かめるテストは、`evaluate` や `start_entry` に小さい `back` を渡す（`totes/repr/tests`）。
