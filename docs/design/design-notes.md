# 未確定事項と撤回した案

[設計の目次へ](../design.md)

## 未確定

実装を止めずに進めてよいものと、公開 API を固定する前に決めるものを分ける。

| 事項 | 現在の扱い |
| --- | --- |
| `after_commit` の trigger どうしの予算 | 今の実装では、一つの判定地点で予約した `after_commit` の trigger はそれぞれ、発火元の連鎖が終わった時点の残りを引き継ぐ。先に起動した兄弟が消費した分は、後の兄弟の予算から引かない。深さごとに少なくとも一回分減るので連鎖は止まるが、上限は兄弟の数だけ広がる |
| 「primary 以外全部」の構文 | 意味は確定。記法は未確定 |
| 型履歴 Eure のファイル名 | World セーブとは分離する。名前は未確定 |
| migration が旧 version の型を参照する書き味 | 通常の module と生成宣言で表せるかを先に検証する |
| 固定 tick 幅の稼働中変更 | hot reload 対象に含める前に意味を決める |
| trigger の出来事型の完全な一覧 | 初期範囲は entity・component の lifecycle、ToteLoaded、別の world の `PhaseDone`。行動の観測には middleware を使う |
| inactive な namespace の `wait` | inactive の間に期限が過ぎた継続を、active に戻したときにどう扱うかは未確定 |
| world の時計の構文 | 時計の種類（固定・追従・自走・なし）は [時計と並行実行](concurrency.md) で決まっている。`@world!` には自走の `free` を書ける。固定と「なし」の構文は未確定。今の engine は時刻を見ず、main の一 tick ごとに追従の world を一 step、自走（`free`）の world を `simulation.free-steps-per-tick` step 進める |
| world の中で並列に動かした system の commit の順 | schedule の順に commit する。並列実行は未実装で、engine は今は Rust backend の build で、一つのスレッドで一 step ずつ動く。[時計と並行実行](concurrency.md) |
| Rust backend 上の engine | 世界ごとのスレッドと並列実行は、engine を Rust backend で動かすときに作る。[時計と並行実行](concurrency.md) |
| 子 schedule の phase の `PhaseDone` | 今の実装では、node のない phase でも `PhaseDone` を出すのは最上位の schedule の phase だけ。子 schedule の phase と最上位の phase の順序を engine がまだ持たないため、最上位の schedule にない phase への購読は登録時に拒否する（黙って発火しない購読を残さない） |
| 別の world のデータの出来事の購読 | world をまたぐ出来事型は `PhaseDone` だけ。相手の world の `Added(...)` などを購読できるかは未確定 |
| union の枝が記述順の左側を保証できるか | Tauto の union の実装に合わせて決める |
| `Has(T)` の Bool coerce が条件式で通るか | compiler で確認する |
| Custom VM と既存 VM のどちらを実行器の核にするか | 確定。[repr](repr.md)。NIR tote のブロック形を参照形とし、型付きの命令列（ISA 3）を `totes/repr` の VM が Thirsty のヒープの上で実行する。機械語にする案（[jit](jit.md)）は未実装 |
| NIR から実行形式への変換をどちら側で行うか | 確定。[repr](repr.md)。ブロック形の安定した直列化は Tauto、ブロック形から ISA 3 へのコンパイルは Thirsty（`totes/repr/src/compile.taut`） |
| 旧版の解放、quantum の測り方 | API を固定したあと、実装で検証する |
| save / load の具体的なファイル形式 | 確定。`thirsty-save-2`（[save と load](persistence.md#save-と-load)）。ISA 3 の image と継続の直列化は Thirsty の形式。world の値は記述子に従う論理的な形で書く |
| ゲーム内占有の標準 component を後で付属 tote に置くか | engine の初期範囲には入れない |
| world の時計・schedule・保存・paused・namespace の上限の属性 | `@world!("feature::name")` と `@namespace!(#(World::world, "feature::name", primary))` は確定。他の属性は使う処理ができたときに決める。[world](worlds.md#登録) |
| フレーム駆動の駆動関数の形 | 起床ごとに呼ばれ、状態を `State` に持つ関数の方向。無限ループにはしない |
| CoW の粒度と、namespace 間の実行共有の共有率 | 細かい粒度を選ぶ前に共有率を測る |
| 二つの版の間で despawn・削除されたものの読み方 | 前の版を区間の終わりまで読める状態に保つ必要がある |
| `query_in_world` の古い版からの借用が `wait` をまたげるか | Tauto の借用規則による。読む版は確定（[world](worlds.md#query_in_world)） |
| component ID を world ごとにするか全体で共通にするか | 未確定 |
| world の間の実際の並列性 | 表示まで戻らない host の `present` と main の進行を両立する手段を Tauto で確認する |
| 並列化の実行モードと worker 数の指定単位 | モードは `scheduled`・`speculative`・`speculative-unordered`。world ごとに選ぶことを想定し、設定を置く場所（`Thirsty.eure` の engine 設定など）は未確定。[scheduler との関係](runtime.md#scheduler-との関係) |
| 保存できない値の範囲 | host が中身を持つ値は `wait` で拒否する。host の資源をゲーム上の識別値に変換する標準の方法は未確定 |
| 読めない継続を捨てたあとの system | 先頭から始めて診断を出す。作者が捨てられたことを content で知る手段を持つかは未確定 |

## 撤回した案

次は設計の途中で置き換わった。実装しない。

- 偽物の代数的 effect、または独自イベントコールバックによる system 合成。
- 分離レベルや execution level の固定一覧を Tauto の組み込み仕様にすること。
- transactional な処理での `wait` 禁止。`wait` は commit 境界である。
- 動的な実行モードの格上げと、外側 transaction 全体の自動再実行。
- `wait` の `on_cancel`、複合待機、起床理由を返す `wait`。
- コンテンツ向けの継続 ID、継続の検索、継続の破棄 API。
- `@component!` への手書き version。採番は engine が行う。
- migration の順序 tree。旧 version から直列に進める。
- namespace の実行要求（`run_namespaces`、要求内の `run_ticks`・`run_schedule`・`run_system`、namespace ごとの要求 queue、要求ごとの `mode`、要求の実時間・tick 上限）。namespace は active / inactive の印だけを持ち、world の中でそろって進む。
- namespace ごとの tick と `time()`。時計は world が持つ。
- `Thirsty.eure` での namespace の宣言（`namespaces.names`・`namespaces.primary`）。world と namespace は tote から登録する。
- engine の組み込みの乱数と、save・sync・分岐で別に扱う乱数状態。乱数はライブラリの effect である。
- engine の概念としての Extract、engine の mutation の記録を他の world から query する API。
- system の本体での `perform after(world, phase)`。呼んだ時点で待っていなければ相手の tick を取りこぼすため、`PhaseDone` を購読する trigger にした。
- engine または付属 tote への評価関数、ビームサーチ、信念世界の実装。
- save・load・world の sync・primary の付け替えの前の quiesce。save が wait の継続の完了まで待つこと。save を呼んだ継続をファイルに含めないこと。quiesce は型の migration だけに残る。
- world ごとの schedule。system はすべての world で候補になり、先読みが main と一致するには同じ順で動く必要があるので、schedule は全体で一つにした。world が持つのは時計である。
- Thirsty が独自の命令を持たず、ブロック形をそのまま実行すること。VM は Thirsty の ISA 3 を実行する。
- 命令にブロック形の命令と式を使うこと。保存した image がブロック形と一緒にしか読めなくなる。
- Mod の有効フラグ。無効化は import path から外すことである。
- template のフィールド単位マージ、schedule の名前付き tree 参照、trigger の `when` 関数、`@handle!` という属性名。
