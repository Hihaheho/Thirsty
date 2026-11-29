# 構成と識別子

[設計の目次へ](../design.md)

## 構成

三つの要素を接続する。

| 要素 | 役割 |
| --- | --- |
| Tauto compiler / CLI / LSP | 構文、マクロ、名前解決、型・所有権・effect 検査、増分コンパイル、診断、正規化した型定義 |
| 実行器 | NIR tote のブロック形から作る型付きの命令列（ISA 3）を、`totes/repr` の VM が Thirsty のヒープの上で実行する。効果と継続も含む（[repr](repr.md)）。機械語にする段（[jit](jit.md)）は未実装 |
| Thirsty | entity、component、query、schedule、trigger、transaction、world、namespace、save / load、migration |

依存の向きは Thirsty → Tauto である。Tauto に component、登録 ID、schedule、version、namespace の意味を組み込まない。

意味論の正本は Tauto の型検査と effect である。NIR は compiler と実行器の交換形式であり、型検査の代替にはしない。別々に生成した NIR を動的リンクすることは初期の前提にしない。有効な tote 群を一つの構成として渡し、増分計算の結果として整合した一世代を受け取る。実行器はその世代を NIR tote のブロック形から ISA 3 の命令列にしてから走らせる。詳細は [repr](repr.md) §6。engine は NIR を得るために `tauto` を子プロセスとして起動する。子には環境変数を一つも渡さない（`tauto` はそれで build できる）。

`perform`、`handle`、継続、再開量は Tauto 本来のものを使う。ゲーム上の出来事を、独自のコールバックで代数的 effect の代わりにはしない。

作者は Thirsty.eure の `content.mods` で有効な MOD を選び、MOD の member の tote の Tauto コードで system、schedule、world、namespace などを宣言する。project の src/main.taut に登録関数を再列挙する手順は設けない。engine が候補世代ごとに `target/thirsty/` へ全 member に依存する root の tote を生成し、`--export` で compile して、登録を export から読む（[content](eure.md#content)）。

登録は package 単位で行う。候補の registry で生成コードを実行し、重複・型・DAG・effect 行を検査してから一括公開する。不正な更新は診断を返し、公開済みの世代を維持する。

## 実行

engine は Rust backend で build した実行ファイルで動かすのを既定とする。Thirsty のルートで `tauto build --yes --release --backend rust .`（入口は `src/main.taut`）が `target/tauto/target/release/thirsty` を作り、それを `thirsty <game> --headless --ticks N` などで何度でも走らせる。content は実行のたびに子の `tauto build --backend llvm --emit nir` で compile するので、build し直すのは engine のソースを変えたときだけである。bench（`src/bench.taut`）も同じ。コマンドと debug / release の選び方は [game と bench を動かす](../users-guide/running.md)。

engine の run loop（`src/run.taut` の `run_project`）は evaluator でも動く。root のテストは Rust backend の release build で走らせ、tote の suite は `tauto test` で動かす（[全部を確かめる](../users-guide/running.md#全部を確かめる)）。

`rust { executor = "threads" }` での build は、world ごとの thread（予定）の前提として確かめてある。

## 値の表現

値の表現は一つである。値は Thirsty のヒープ（一本の `Vec(u64)`）に、NIR の型が決める配置で置く。VM も store も同じ配置を読み書きし、engine は値を（型、番地）の `repr::view::Handle` で持つ。store は component・`State`・`WorldState`・inbox の値をヒープの store の領域に置く。詳細は [repr](repr.md) と [store](store.md)。

tote の依存は次のとおりである（矢印は依存する向き）。

```text
repr    → api, nir
store   → api, repr, nir
frames, pipeline → repr
macros, random → api
engine（thirsty の src） → api, repr, store, scheduler, macros, frames, pipeline, nir, eure
```

関数の値・継続・参照・型の値は store に入らない。これを実行時に値をたどって確かめることはしない。代わりに、登録のときに型で確かめる（`src/storable.taut`）。登録した component の型と、program の中の `insert`・`update`・`state_get`・`state_set`・`world_state_get`・`world_state_set`・`send_to_world`・`world_inbox` の perform の型引数が、保存する型である。その型から届くフィールドの型をたどり、関数・参照・shared variable があれば、型とフィールドを挙げて登録を拒否する。

```text
WorldState type Plan cannot be stored: Plan.step holds a function
```

entity 宣言の値（`init_int` などで書く名前付きのフィールド、`InitValue`）は作者の書く形であり、store の形ではない。フィールドの値は `InitScalar`（`i64`・`Bool`・`Float`・`Text`）だけである。宣言から store の値を作るのは一か所（`src/placement.taut` の `stored_value`）で、型の構成子の順にフィールドを並べ、種類を確かめる。store の値を宣言の形に読み戻すのは `src/stored.taut` の `declared_value` である。

初版は engine 全体で一本のヒープを持つ。world ごとの thread を入れるときは world ごとに一本にし、world をまたぐ値を記述子に従って複製する（[repr](repr.md) §7）。

## 識別子

登録 ID は tote 名で修飾する。entity と template のローカル ID は関数の ident から導出でき、属性で上書きできる。[宣言と ID の例](declarations.md#entity-と-entity-template)

```text
survival::health
survival::heal
survival::primary::Update
```

同じ entity への定義片は対象 ID で合成し、一つの entity を登録する。同じ登録集合での登録の重複は、起動時も動的登録時も拒否する。Tauto 内部の宣言 ID や NIR の数値インデックスは、永続 ID として使わない。同じ tote 内でファイルを動かしても ID は維持する。entity と template で ID を省略した場合、関数を改名すると登録 ID も変わる。

処理の種類は effect、system、trigger、middleware である。登録 ID と、その回の論理的な実行インスタンスは別である。
