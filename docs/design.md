# Thirsty Engine 設計

この文書は Thirsty の設計の確定事項を、実装の正本として整理したものである。後から置き換わった案は仕様にしない。Tauto 自体への要求は扱わず、ここでは Thirsty 側の設計を書く。

コード片は作者向け API の形を示す未検証のスケッチである。Tauto の現行構文でそのままコンパイルできることは、この文書では保証しない。

## 目的

Thirsty は、ゲーム開発のための世界シミュレータである。RimWorld、Elona、SimCity のような、多数の entity が時間をかけて相互作用する世界を、Tauto と Eure で追加していく。

追加の単位は直交する。

| 追加するもの | 書く場所 | 世界への入り方 |
| --- | --- | --- |
| component | Tauto の struct / enum | 登録 ID を持つデータ型 |
| 行動・恒常処理・反応・介入 | Tauto の関数 | effect / system / trigger / middleware |
| entity と template の初期データ | Tauto の属性付き関数 | 定義を合成して entity を生成 |
| schedule | Tauto の宣言 | system などの実行順 |
| Mod | 同じ Tauto の宣言と tote | 標準コンテンツと同じ経路 |

共有するのは契約である。可燃性のような共通 component があれば、火の tote は既存ファイルを変えずに燃やす。後付けの component も、実行時の mutation として行う。事前に契約がない相互作用は、既存 component の組み合わせを処理側の query に書く。

ゲームロジックは世界で何が起きたかを表し、演出側がその出来事を購読する。効果音や画面演出の選択は購読側が担う。演出を追加したり差し替えたりしても、出来事を発生させるロジックはそのまま使える。[trigger の実行境界と演出の例](design/declarations.md#trigger)

標準コンテンツと Mod の読み込み経路は同じである。package は tote である。

## 設計文書

- [構成と識別子](design/architecture.md) — compiler・実行器・engine の分担、登録と ID
- [作者向けの宣言](design/declarations.md) — entity、template、component、effect、system、trigger、middleware、mutation、Query
- [schedule と project manifest](design/eure.md) — schedule、プロジェクト設定
- [時間・状態・transaction](design/runtime.md) — 固定 tick、決定性、State、分離レベル、wait
- [更新・保存・migration](design/persistence.md) — 更新方針、world の状態としての継続、save / load、型の version と migration
- [world](design/worlds.md) — world の登録、既定の main、他の world の読み方と phase の購読、sync、駆動、描画
- [namespace](design/namespaces.md) — 同じ時計の分岐、primary の付け替え、CoW、配置と権限、実行の共有
- [時計と並行実行](design/concurrency.md) — 全体で一つの schedule、world の時計、world ごとのスレッド、一つの格納と commit の順序
- [並列実行と格納の配置](design/parallel.md) — 不変の塊を参照で共有する格納、log と commit、worker と三つのモードの実装、VM の読み取り、実装の段階
- [型付きの値の表現とヒープ](design/repr.md) — 線形メモリ、NIR が決める配置と解放、ISA 3 の VM、engine との所有の受け渡し、実装の段階
- [ヒープの上の store](design/store.md) — 列の塊、道だけを写す commit、revision の表と退役、query の行を作る回数、速さの関門
- [bytecode](design/bytecode.md) — repr.md より前の命令列の設計（今の engine は使わない）
- [JIT](design/jit.md) — VM の値・フレーム・継続を共有して perform の間を機械語にする設計、実装順、検収条件
- [未確定事項と撤回した案](design/design-notes.md) — 既存文書に記録された未確定事項と旧案

## engine が提供しないもの

次は利用者の Tauto コードが、各設計文書の汎用 API の上に書く。

- 評価関数、重み、行動候補の生成、ビームサーチ、その他の探索アルゴリズム。補助 tote も engine には付属させない。
- 信念。観測できた component だけを同期し、持たない component を不明とみなす規則はコンテンツが書く。不明は component の不在で表す。
- ゲーム内の占有。手や対象の占有、割り込み、後始末はコンテンツの effect と component で書く。engine が保証するのは、実行時の読み書きを壊さない短い排他と、schedule の順序である。
- キャンセルという組み込みの状態。継続を再開しないことと、コンテンツの出来事で表現する。

- 決定的な乱数。状態の上のライブラリ effect として書く。[乱数](design/runtime.md#乱数)
- 描画。描画 world と system を持つ通常のコンテンツとして書く。既定の描画は tote として用意する。[描画はコンテンツ](design/worlds.md#描画はコンテンツ)

world と namespace、world 間の読み取り・phase の購読・sync、分岐先での通常コードの実行、CoW、world ごとの時計、実行予算、登録情報の取得は engine が提供する。任意の外部 I/O を自動で仮想化することはしない。探索で処理する effect は handler で明示し、未対応の外部操作を primary へ流さない。
