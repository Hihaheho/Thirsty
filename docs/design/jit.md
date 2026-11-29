# perform 間の Cranelift JIT と VM の実装計画

> この文書は [repr.md](repr.md) より前の値の表現（`Cell`）を前提に書いてある。この文書は書き直す。

[設計の目次](../design.md) · [bytecode](bytecode.md) · [実行時の値](architecture.md#値の表現)

**決定案。VM は値と継続を所有し、Cranelift はその VM の次の状態を計算する。** レジスタファイル、呼び出しフレーム、ハンドラ、停止中の fiber を両者で共用する。JIT の入口と出口に、全レジスタの pack/unpack は置かない。数値だけは区間の中で JIT 側に持ち、その区間が書いた分だけを出口で書き戻す。実装の対象は Thirsty の現行 ISA で VM が実行できるすべての経路である。現行 VM が理由を返して停止する命令も、その位置に到達すれば同じ理由で停止する。以下は設計であり、engine で稼働中の機能は計測までである。

> **この文書は、古い値の表現（`Cell` と stamp）を前提に書いてある。** 値の表現は [型付きの値の表現とヒープ](repr.md) で作り直す。そちらを先に実装し、この文書は、その段階 5 の後に、新しい表現を前提にして書き直す。§3 の bridge、§4 の数値の枠と helper の規則は、そのときに大半が不要になる。

## 0. 速度の前提と関門

**JIT だけでは、ゲームは速くならない。** tick の時間は、レジスタの書き込みと割り当て、store の操作、clone / drop、fetch / dispatch に使われる。JIT で消えるのは fetch / dispatch と、数値を JIT 側に持つ分だけである（§4 の 5）。store の操作は、JIT が既存の操作を呼ぶだけなので費用は変わらず、entity が多いゲームでは tick 時間の下限を決める。

そこで、次の順に進める。1 と 2 はこの文書の外の作業で、JIT の段階（§7）より先に終える。

1. **store の費用を下げる。** 行変換、get、update、commit。
2. **VM の値の表現を直す。** [型付きの値の表現とヒープ](repr.md) のとおりに作り直す。`nat_int` の単項再帰の除去は、それを待たずに行う。
3. **同期 effect の直接呼び出しを、interpreter に入れる。** 機械語を必要としないので、段階 2 で共通 driver に実装する（§4）。
4. **JIT を入れる。** 数値レジスタは JIT 側に持つ。

**速度の関門。** 段階 1 で、手書きの CLIF で boids の `move` 相当（field の読み取り、数値の計算、record の構築）を動かし、同じ処理の interpreter と warm の時間を比べる。helper 呼び出し一回の時間も測る。interpreter より 3 倍以上速くならなければ、段階 2 以降の JIT の部分には進まず、helper の境界と値の表現を見直す。

**比較の対象。** 二つの数値は、比べる相手を次のように固定する。

| 数値 | 比べるもの | 条件 |
|---|---|---|
| 段階 1 の 3 倍 | 手書きの CLIF と interpreter。同じ field の読み取り・演算・record の構築 | warm。interpreter は 1 と 2 を終えた後のもの |
| 完成時の 2 倍（§1 の 5） | JIT と interpreter の tick 時間 | warm。**両方とも同期 effect の直接呼び出しを有効にする** |

後者は、直接呼び出しの利益を両側に入れることで、JIT 自体の採否を判断するための比較にする。3 倍と 2 倍は暫定の値である。機械語にできる部分がちょうど 3 倍速くなり、残りが変わらないとき、tick 全体が 2 倍になるのは、その部分が元の tick の 75 % 以上を占める場合だけである。1 と 2 を終えた後に boids と cells をそれぞれ測り、内訳を見て二つの値を決め直す。

## 1. 何をもって完成とするか

1. 強制 JIT モードでは、関数先頭、handler の腕、perform の再開点、実行中に初めて値から決まる closure の本体も機械語で動く。到達した命令の interpreter dispatch 回数は、pure call の子を含めてゼロ。大きな関数、複合値、再帰、別世代、複数出口を対象に含める。
2. VM → JIT → VM と切り替えても、現用のレジスタファイルをそのまま渡す。切り替え自体の時間・割り当て量は、生きているレジスタ数、値の深さ、呼び出しの深さに依存しない。リストの全走査、shadow stack の構築、全レジスタの box/unbox は禁止する。JIT 側に持った数値の書き戻しは、その区間が書いたレジスタの数に比例してよい。
3. 内容が起こした演算の費用は区別する。例として constructor は新しい値を作り、closure は環境を捕捉し、永続データ構造の更新は必要な枝をコピーする。CPU レジスタへの数値の load、演算結果の store、save の直列化も必要な処理である。どれも tier 切替の都合で追加しない。
4. 観測するのは最終値だけではない。perform の順序・引数、content handler の選択、エラー、残り燃料、保存内容、何回再開できるか、store の更新、世代保持が全モードで一致する。高速化は正しさ・網羅性とは別にゲームで測る。
5. 速度も完成の条件にする。同じ content・入力・tick・seed で、warm の tick 時間が interpreter より短いこと。比べる相手は §0 の「比較の対象」のとおりで、両方とも同期 effect の直接呼び出しを有効にする。boids と cells で 2 倍以上を暫定の目標にし、届かなければ既定のモードを off のままにする。段階 1 の関門（§0）を通らずに、後の段階へ進まない。

## 2. 現在の実装から引き継ぐ契約

| 正本 | 実装で守ること |
|---|---|
| `totes/api/src/value.taut` | `Cell` は register と store の共通値。Text、CData の owner・variant・tag・順序付きラベル、関数、世代付き closure の捕捉、adapter の引数、型値を表せる。共有される木を展開しない。 |
| VM の命令・body の表 | ISA 1 と 2、body ごとの命令・入口・head・site・slot/region 対応・入れ子の closure。ロード時の索引は再生成できる。`Body.pure` は適格性の条件に使わない。 |
| VM の `tick/step/fast_parts/loop_from` | fetch 後の pc で step する。ブロック、次の site 番号、レジスタの有無と束縛順を持つ。命令ごとのエラーの種類・優先順位も意味論に含む。 |
| VM の `resume_at/arrive/deliver/take_found`、`vm_resume/vm_raise/vm_drop` | フレームとハンドラは値の snapshot を持つ。局所 handler、host による abort、再開量、使った継続 ID の管理を共通にする。 |
| VM の保存と復元 | fiber の位置は世代・関数・closure path・block・site/join。保存した slot/region と束縛順から復元する。生成コードのアドレスを保存しない。 |
| `Tauto.eure`（ルートの tote） | engine の通常の実行入口。 |

依存は Cranelift 0.137.0 を出発点にする。

## 3. 共通 VM とネイティブ境界

### 状態を三つの寿命に分ける

- **不変の Image** に bytecode と実行計画を置く。本体の識別子は `(image の実体, fun, closure path)`。実行計画には各 pc の block/site、直接の後続、定数・field・arm・builtin の記述子を置く。これはコードを一度翻訳した結果で、ゲームの値を含む実行用コピーではない。
- **一回の実行**は `Run` を正本にする。`mem(regs, code), pc, at, done, back, steps`、handler、parts、focus、caller stack、depth、spent、next、参照可能な世代、halt を一組で受け渡す。現行の `VM.ops` に加算すべき量も保持する。更新権を持つ実行者は常に一つ。コード cache はこの値の外側に置く。
- **残る値**は今の `Cell/Regs/Mem/Frame/Handler/Fiber` の共有と寿命を継承する。共通 Mem への書き込みは VM 共通の `put_reg/drop_reg` を通す。区間の中で JIT 側に持つ数値は、出口で同じ規則の結果になるように書き戻す（§4 の 5）。空→束縛で clock を stamp に採番し、上書きは stamp を保ち、clear 後の再束縛は新規扱い。clock の overflow 時も既存規則を使う。handler 設置と ω 継続が持つ古い Mem に後からの書き込みが漏れないこと。配列の成長・CoW をまたぐ要素参照を保持しない。

### VM の改設計

現行の `loop_from` に JIT の条件分岐を足すだけでは、pure call が内部で別の interpreter を起動する。そこで **命令の意味、次に実行する位置の選択、コード生成** を分ける。VM の共通遷移は「レジスタを読む・書く」「block に入る」「call frame を積む」「結果を宛先へ置く」「perform を配送する」などの型付き関数にする。既存関数を抽出し、両 tier の単体テストを同じ関数に当てる。

実行ドライバは、実行位置に対して interpreter または生成済み body の入口を選ぶ。body 間の移動はループで繰り返す。guest の再帰深さを Rust の呼び出し深さにしない。pure call 用には、親 Run・結果の dst・戻り方を持つ**実行中だけの親レコード**を追加する。これは両 tier 共通で、保存される通常の Frame と区別する。呼び出しが深くても perform から再開するための機械スタックの復元は不要になる。

### Rust から Tauto の配置を推測せずに呼ぶ

採用案は、**既存の Tauto 値を所有権ごと運ぶジェネリックな bridge** と、同期の型付き操作である。新しい `totes/jit` は VM の型を import しない。VM は executor を引数で受け取る入口を追加し、既存の公開関数は interpreter executor を渡す。native engine だけが driver の組み立て時に jit bridge を注入する。scheduler、runtime、起動、resume、raise から pure call まで同じ executor が伝播することを確認する。evaluator の VM テストに native extern の初期化を要求しない。

ABI のスケッチ（識別子は新設予定、Tauto の構文ではない）。

```text
engine → bridge.invoke<S>(compiled_body, entry, state: S, borrowed_operations) → S
S = VM の所有状態（Run と driver の作業状態）
bridge 内だけの activation = { owned: Option<S>, borrowed_operations, status }
generated_body(activation*, operations*, entry_id: u32) → status: u32   [C ABI]
例  read_i64(activation*, reg_id, out_i64*) → status
    write_i64(activation*, reg_id, value) → status
    field(activation*, descriptor_id, src_reg, dst_reg) → status
```

生成コードから呼ぶ関数は bridge が用意する C ABI shim。Rust 側で具体化された S を所有し、Tauto 側で型付けされた短命の callback を呼ぶ。読み取りは S を借用し、更新は S を消費して次の S を返すか、型検査できる排他的な借用で行う。Rust は S のフィールドに触れない。所有状態の一時移動に `Option::take` を使う場合、戻る全経路で所有先を一意にする。callback の環境にも同じ S をコピーしない。Text/List/Cell/Fiber/Tauto closure は C ABI に出さない。整数・浮動小数・レジスタ番号・定数プール番号・有効期間内のポインタだけを渡す。複合値の move/field/ctor はレジスタ番号を受けて Tauto 側で直接行う。

これは bridge の**要実証箇所**である。Tauto の Rust backend は同期 callback を前提とする。helper 内で言語の effect を Rust frame の外へ飛ばさず、guest の停止や perform はデータで返す。第 1 段階で実際の生成 wrapper を読み、一般型 S、借用 callback の tier、`! {div}` を含む実操作の可否、clone の有無を確かめる。実証なしに生成 Rust の enum レイアウト、非公開のシンボル名、C ABI と Rust ABI の一致を仮定しない。

## 4. コンパイル単位と出口

**汎用経路の実行区間**は入口から次に実際に起きる perform、最外 return、停止までである。engine がその場で一度だけ結果を返す経路では、後述の直接呼び出しでこの区間をつなぐ。**生成・cache の単位**は一つの body とする。同一 body 内の block は直接分岐で結び、関数・closure 呼び出しと frame への return は共通 driver で次の native body に接続する。これで effectful な呼び先、値から決まる再帰、別世代への遷移も同じ区間に含められる。全呼び先の静的な列挙や再帰的なインライン展開は不要である。

1. ロード時に命令境界、block、skip の両後続、site の次、join、handler の entry、closure path を索引化する。CFG のリーダーは入口・全分岐先・条件分岐の次・resume/call 後の途中 pc。単一 block の途中を再開できる entry 表を作る。pos+1 と site+1 の計算は一か所に持つ。
2. Cranelift IR の block を先に割り当て、各 `Ins` を網羅的に lower する。分岐、ループ、短絡、算術を生成する。複合演算は事前に決めた型付き helper を呼び、返った status ごとに分岐する。helper に pc を渡して命令を fetch/decode し直す実装や `step/run_until` 一個への委譲は不可。記述子は不変な operand のみ指す。
3. 動的な遷移は `Transfer`（次の body/pc が Run にある）、`Effect`（一回だけ配送する要求）、`Halt`（完了・失敗）、`PureReturn`（親へ戻す）のように有限個へ分ける。`Transfer` は driver 内部の遷移である。`Effect` を受けた driver は引数評価を繰り返さず共通配送を呼ぶ。content handler が受ければその腕の機械語から次の区間を開始し、host が受ければ既存の Exec を返す。
4. 各 helper 呼び出し・外部に観測される停止位置に、元の `Code/block/site/命令pc` を対応付ける。現在命令の pc と fetch 後の pc を区別し、エラー経路で次の命令の書き込みを実行しない。機械語を離れる時点で Run が正本として完成していること。複合値の書き込みはその命令で確定する。数値は次項のとおり JIT 側に持ち、出口で書き戻す。入口で一括 load しない。
5. **数値レジスタは JIT 側に持ち、出口で VM に書き戻す。** 整数・Float・Bool を書く命令は、共通 Mem ではなく、activation の中の native の枠（種類、値、stamp）に書く。同じ block の中では SSA の値として CPU レジスタに置く。
   - **最新値の持ち主は一つ。** 各レジスタの最新の状態は、どの時点でも native の枠か共通 Mem のどちらか一方にある。枠の状態は次の四つである。

     | 枠の状態 | 最新値のある場所 | 出口での書き戻し |
     |---|---|---|
     | 未取得 | 共通 Mem | しない |
     | 取得済み（Mem から読んだだけ） | どちらも同じ | しない |
     | 束縛（この区間が数値を書いた） | 枠 | 記録した stamp で書く |
     | 未束縛（この区間が clear した） | 枠 | `drop_reg` と同じ結果にする |

   - **無効化。** helper が読むレジスタと書くレジスタは、呼び出しの前に、枠が「束縛」か「未束縛」なら書き戻す。helper が書いた dst の枠は、呼び出しの後に「未取得」に戻す。これで、数値を書いたレジスタに `ICtor` などが複合値を書いても、次の読み取りが枠の古い数値を拾うことも、出口で古い数値が複合値を上書きすることもない。`IClear` は枠を「未束縛」にする。以後の読み取りは共通 Mem を見ずに未束縛として扱い、Mem に残る古い値を拾わない。
   - **最初の書き込み。** 枠が「未取得」のレジスタに数値を書くときは、先に共通 Mem でそのレジスタが束縛済みかを調べ、束縛済みならその stamp を枠に引き継ぐ。この確認は、区間ごと・レジスタごとに一度である。
   - **読み取り。** native の枠にあればそれを使い、なければ共通 Mem から、最初に読むときにだけ取り出す。型・束縛有無の証明がないときは動的に確かめる。失敗時にも同じ命令の正しい型の計算または VM エラーへ進む。Float や複合値に遭遇したことを interpreter に戻る条件にしない。
   - **書き戻す場所。** perform、handler の設置、closure の作成、body 間の Transfer（call と return）、エラーと停止、燃料の枯渇。それぞれの直前に、その区間が書いた枠だけを共通 Mem へ書き戻す。複合値の helper が読むレジスタは、その呼び出しの前に書き戻す。エラー経路では、失敗した命令の書き込みを含めない。
   - **stamp と clock。** 採番の順序は現行の `put_reg` と同じにする。空→束縛の時点で、**現在の clock の値を stamp として枠に記録し、その後に clock を一つ進める**。加算が溢れるときは clock を据え置く。上書きは stamp を保ち、clear 後の再束縛は新規に採番する。書き戻しは記録した stamp を付けて行う（VM に stamp を指定する書き込みを足す）。
   - **論理 clock は一つ。** 区間の中の正本は activation の clock である。区間に入るときに `Regs.clock` から受け取り、機械語を離れるときに `Regs.clock` へ戻す。native の初束縛も、helper の中の初束縛も、この同じ値から採番する。レジスタを束縛しうる helper は、呼び出しのときに現在の clock を受け取って `put_reg` に使い、進めた後の値を返す。これで、native の初束縛の直後に helper が別のレジスタを初束縛しても、束縛順は interpreter と一致する。
   - **古い Mem との分離。** handler の設置と ω 継続の snapshot の前に必ず書き戻すので、snapshot の後の書き込みが古い Mem に出ることはない。
   - 書き戻しそのものを省く最適化（死んだ書き込みの除去）には、stamp・エラー位置・handler snapshot を含む生存性の証明が必要で、初版は行わない。
   - これは**要実証箇所**である。段階 1 の関門（§0）で、この形の手書きの CLIF を測る。

### 一つの分岐を lower する例

`IField(r1,r0,count) → IConst(r2,1) → IArith(Add,r3,r1,r2) → TBranch(r4,work,wait)` を考える。生成コードは最初に field 記述子と r0/r1 を指定して projection を呼ぶ。失敗ならその位置の Stuck を返す。成功した経路だけが次へ進む。r1 が整数なら、その値を native の枠に取り出す。整数 1 を r2 の枠に束縛し、CLIF の `sadd_overflow` に r1 の値と即値 1 を渡す。overflow 辺では r3 を書かず、r2 までを書き戻して停止する。正常辺でだけ r3 の枠を束縛する。r1 が整数以外なら VM の `num_arith` と同じ失敗理由を選ぶ。r4 の Bool を検査し、生成した二つの辺でそれぞれの target に対する `go_at` の条件を適用する。wait 側で perform に到達したら、その直前に、この区間が書いた r2 と r3 を記録した stamp で共通 Mem へ書き戻す。r0 の record と、projection が書いた r1 は既に共通 Mem にある。入口と出口のどちらにも、record の変換や、register 配列の全体の変換は要らない。

### 命令別の実装表

| ISA 命令 | 生成する動作と検証点 |
|---|---|
| IConst、IMove、IClear、ICheckInt | 定数 pool または即値から共通 register へ。未束縛と Unit を区別し、IMove の固有理由を保持。src=dst、array 成長、stamp を検証。 |
| INeg、IArith、ICmp、IEq、INot | int/Float を判別し checked 整数演算、除数 0 と MIN/-1 を除算前に検査。失敗は `HaltStuck("div0"/"overflow")` 等。Float の ±0、NaN、無限大、丸めを VM に合わせる。初版の Float は共通演算で bit 一致を優先する。IEq は exec の cells_eq を使う。 |
| ISkip、ISkipIf、ISkipIfNot、TGoto、TBranch、TWhile、TCtl | skip は fetch 後 pc 基準。block 進入、同一 owner への戻り、arrive 経由の join、短絡の戻り値を区別する。 |
| ICtor、IField、IPart、TEnter、TTest | ordered fields、名前/位置投影、focus/parts、case 順・tag と field 数・default を共通実装で扱う。失敗する field/path も検査。 |
| IClosure、ICallPure、ICallValuePure | closure の slots・明示 capture・世代・path を保持。pure 子にも executor を渡し、独立の終了規則で結果を親 dst に置く。 |
| IBuiltin、ICall | builtin はロード時に名前を解決し `builtin_result` と同じ演算・未知名の Stuck を生成。静的 Fn、動的 Function/Closure、Adapter、TgStuck を別々に処理。adapter の呼び出しは暗黙の host perform。 |
| IPlace、TEnd | DReg、DSkip、DJump、DDone の全経路。DDone が続く caller を反復で戻る。到達した TEnd は既存の end 診断。 |
| THandle、IPerform、TPerform | handle 設置は区間を継続。顕在・暗黙 perform は共通境界へ。op の index、result/targs、引数順、host 用 metadata の生成位置を保持。 |
| IFail、TStuck | 実行が当該命令に到達したときに元の理由で停止する。到達不能枝にこれらがある body もコンパイルする。 |

命令表に加え、`Konst/Target/Dest/Quant/EdgeKind/Case` の各 variant と `builtin_result` が受理する名前・拒否する名前について実行例を持つ。lowerer に unknown 命令を interpreter に振る catch-all を置かない。ブロック形のコンパイラーが現在 `IFail/TStuck` にする言語機能の追加は、ISA の拡張として個別に扱う。

### engine が同期的に答える effect をまたいで実行する

目標は、たとえば boids の `move` で、生成コードが `query → rows.iter → 各 entity の座標計算と update → return` の成功経路を通して実行すること。engine の既存コードが query や更新を実行し、生成コードはその呼び出しと後続の制御を持つ。通常の VM 内 call/return に伴う body 間 Transfer は許す。同期 effect ごとの `HaltPerform → NeedHost → drive_resume` の往復と一時 Fiber を成功経路から取り除く。

**効果行を選別に使う。** system の具体化済みの行から operation と型引数を解決し、engine の登録表で「同期応答可能」「配送が必要」「未知」を求める。effect グループ（例 `System`）は展開し、`div` など VM 内で処理するものと engine 操作を区別する。起動判定用の `^query` も含め、行は起こり得る効果の上限である。行だけでは handler の行き先や継続の使われ方は決まらない。ISA の Fun は行を保持していないので、コンパイル・登録時に image ごとの補助表を作る。旧 save の bytecode だけから起動し、行の情報が欠けるときも汎用経路で実行できるようにする。

閉じた行で対象がすべて解決できれば system 全体を候補にする。その上で各 site で、現在の handler 鎖に優先される content handler がないこと、実際の callee/adapter・世代・operation の束縛が登録表と一致することを証明するか、副作用の前に guard する。`THandle` や呼び出し元から継承した handler も対象。`query` が返す Rows は `CAdapter("thirsty::rows_iter", ...)` を含むため、明示的な perform と合わせて動的 call でもこの解決を行う。開いた行、未知の closure、wait を含む system でも、個々の既知の site は同じ規則で直接呼べる。

**engine の契約を共有する。** `src/play.taut` の `NeedHost` 成功経路から、Fiber や再開を要求しない操作本体を抽出し、通常配送と JIT helper が共用する。実行中の engine・task・namespace・Transaction・read view を呼び出しの寿命で activation に結び、VM の snapshot や save には入れない。現在は `handle_bridge` の結果の tx を採用し、成功時は `record_read` と `counted` を通している。この順序、および tracing/profiling の論理上の perform/resume イベントを両経路で一致させる。

| 実行時の結果 | 生成コードと driver の分担 |
|---|---|
| 対象外・handler に遮られる | 操作前に汎用配送へ移る。そこから一度だけ実行する。 |
| 同期成功 | 更新された tx と値を確定し、IPerform の dest、TPerform の join、adapter の caller への復帰を共通遷移で処理する。そのまま次の native block/body へ進む。 |
| 実行済みで ECS エラー | 戻った tx・reason・error_args と元 site の状態を持って既存の raise/unwind 相当へ一度移る。update をやり直さない。engine の build_error も同じ診断で終了する。 |
| scheduler・継続の保持が必要 | 初版では wait、save/load、commit は操作前に汎用経路へ。commit は FirstCommit と通常 task で後続の扱いが異なる。 |

直接経路も host が論理的に受け取った継続の ID 採番と消費（next/spent）、量、fuel、site、handler の owed を通常経路と同じ結果にする。物理的な Fiber を省ける条件は、成功時に一度だけ直ちに再開し、操作本体が継続を検査・保存・複製・公開しないこと。エラー時の raise 用に当該 site の論理的な再開情報を保つ。汎用経路と同じ snapshot が必要になるまでは構築を遅延できる。

**初版の直接呼び出し対象。** 次の表を段階 6 の必須範囲とする。operation の解決には現行の `handle_bridge` / `handle_state` と共通の識別子を使う。component の追加は公開 API の `insert` に対応する。

| 操作 | 汎用配送との照合項目 |
|---|---|
| `query`、`get`、`thirsty::rows_iter` | 同じ read view と tx で行・取得値・読取記録を比較する。adapter は呼び先と捕捉値を確認する。 |
| `spawn`、`despawn` | spawn が返す Entity、その ID・次回の採番・mutation 順序、despawn に伴う各 component の削除記録まで比較する。二度目の despawn と、以後の entity 操作のエラーを通す。 |
| `insert`、`update`、`remove` | 同じ tx で spawn→insert→update→remove→despawn を行い、各段階の可視値・変更前の値・version・facts・trigger の順序を比較する。重複 insert、未登録 component の update/remove、存在しない entity では、失敗した操作による書込がなく、元の ECS エラーが一度だけ配送されること。 |
| `state_get`、`state_set` | キーは実行中 task の registration と型。二つの system が同じ型を使っても独立すること、set 後の get が同じ tx の値を見ることを比較する。 |
| `world_state_get`、`world_state_set` | キーは型で、対象は実行中の tx。同じ namespace の別 system から commit 済みの値が見えること、分岐した namespace の更新が混ざらないことを比較する。 |

両種の get は対象セルの読み取りを tx に記録し、未初期化なら default をその tx に stage する。未使用の get も消去しない。異なる default を渡す二回の get、set 後の get、tx を破棄して別の default で再実行する場合を試す。State 系の bridge エラーは既存の build_error 経路に渡す。ECS の abort と一律に扱わない。

**実装順と採否。** 直接呼び出しは機械語を必要としない。段階 2 で共通 driver に実装し、まず interpreter から使う。汎用配送を比較基準に固定してから、最初に boids の query・rows_iter・update を一組通し、続いて表の全操作を実装する。生成コードからの接続は段階 6 で行う。以下の「強制 JIT」は、段階 2 では interpreter に読み替える。fixtures の spawning・events・dice・lanes を使い、不足する経路を追加する。強制 JIT に直接経路の on/off を設け、同じ入力で effect 列、tx の読取記録・書込・facts、失敗時の handler と診断、後続の wait の fiber tokens、store dump を比較する。正常系では対象 site の直接呼び出し回数が正で、対象 site の一時 Fiber 作成・汎用配送がともにゼロであることを数える。局所 handler、caller 側の handler、未知の adapter、entity 不在、update 後の wait を個別に通す。時間は既に JIT 済みの汎用配送と比較し、engine 操作そのものと配送の時間を分けて報告する。

## 5. 意味論で間違えやすい経路

- **呼び出し中の wait。** A の block b の site s から B を呼び、B 内の `TPerform(wait, ..., j, true)` に達した例を基準にする。A の既存 Frame は b,s とレジスタ・handler・focus を所有する。host は B の join j を含む Fiber を受け取る。load 後の resume は B の `arrive(j,value)` から始まり、B が返ると A の sites[b][s] の次へ結果を place する。A の call も B の wait も再実行しない。
- **二種類の perform。** `IPerform` の host 経路は site の frame を積んで answer=true。再開で deliver する。`TPerform` は `cont` と quant に応じた既存の `do_perform` を使う。特に cont=false でも QZero では host の raise 用 fiber が生じうる。「resume 0 なら常に fiber なし」という最適化は誤りである。動的 CAdapter は captured++args、QOne、answer=true。content handler は `find_handler/take_found` の ESusp/EAbort 探索順、設置時の stack/depth、owed を引き継ぐ。
- **一度だけの処理。** `spent/next`、`vm_drop` の義務、`vm_raise` の unwind、`fiber_copy` の ID 規則は既存のまま共用する。ω で異なる値を渡して二度再開し、片方の register 書き込みがもう片方の保存状態に出ないことを確かめる。
- **pure 子。** `call_pure` は fresh machine、空 spent、next=0、親の back、独立の steps から開始。`call_value_pure` は closure 解決に親の gens も受ける。子の fuel、spent、ops を親へ加算しない。子の HaltPerform は親の Stuck("perform")、Exceeded は Stuck("exceeded")、Trap/Stuck は既存の EvBad 経由。host へ子の要求を誤配送しないよう pure 境界を先に処理する。子の content handler で処理される perform は通常どおり子の中で続く。
- **燃料と統計。** `enter` では block の存在を先に調べ、steps を一つ消費する。枯渇は Stuck("step limit")。`go_at` は target < at かつ両 head の owner が同一の Some の時だけ先に back を一つ消費し、足りなければ HaltExceeded。`go_plain`、site 復帰、join はそれぞれ既存の遷移順に従う。現行 ops は fast が進んだ pc の差（skip 分込み）+ tick 一回で、pure call は親で一命令。計算溢れ時の扱いも含め、coverage 用の native 命令数とは別に検証する。
- **保存と世代。** `fiber_toks/take_fiber` の形式を据え置く。初版は Fiber の作成にも再開にも変換層が要らない。コード cache は `vm_install_at/vm_replace_code/vm_rebuild/vm_retain` と連動させる。gen 番号を再利用する別 world、同じ gen での再構築、古い closure が残るケースを区別するため、各 image のインストールにプロセス内の一意な版を付ける。再構築した表には新しい版を付ける。cache のキーは版・body・helper ABI 版・target/flags。fiber は既存の論理座標のみを持つ。

## 6. 生成コードの検証と寿命

コンパイル前に schema の版、operand 幅、branch/skip の行先、site と opcode の対応を検証する。VM が動的に Stuck とする欠損 operand や到達不能な不正参照には、その pc に到達したときのエラー block を生成する。到達しない命令のエラーで正常な経路を拒まない。レジスタ番号に基づく無制限な事前配列確保、未検証 index による native load、guest の値をアドレスとして使う indirect call を避ける。動的な callee と入口は検証済みの body/entry 表で解決する。

呼出し規約は target の C ABI と pointer width から作る。descriptor/status の幅と helper signature は bridge の一つの表から生成する。IR verifier、define、finalize のすべてが成功してから entry を公開する。生成関数と helper の両方で同じ規約・引数・戻り型を確認する。`unsafe` は bridge の実行境界に集める。callback の借用は invoke 中だけ、panic は C 境界の内側で捕捉可能な構成を検証し、実行途中の内部失敗ではゲームを再実行しない。ゲストの overflow に CPU trap を使わない。

cache は初版では engine 実行スレッド単位。`JITModule` と entry を一緒に所有し、実行中の module の寿命を pin する。tick 間で完成品を交換し、現在の invoke が戻り、参照が尽きてから解放する。ゲームの Fiber の寿命と機械語の寿命は独立で、機械語を破棄しても interpreter または再生成したコードで再開できる。コードのディスク保存や thread 間の生ポインタ共有は初版の要件外。

## 7. 実装順と各段階の終了条件

| 順序 | 変更と成果物 | 次へ進める条件 |
|---|---|---|
| 0　基準を固定 | 現行 interpreter のトレース取得をテスト時だけ追加。Code、実行前 pc、at/site、halt、effect、fiber tokens、fuel、ops、store dump を採取。既存テスト・ゲームの参照結果を保存。 | 既存 verify が通り、計測の有無で dump が一致する。 |
| 1　ABI を実証 | 小さい native engine テストで S を実際の Regs/Mem を含む状態にし、bridge で `move → i64 加算 → CData field → エラー/正常 return` の手書き CLIF を動かす。借用・所有・helper の error return と module 破棄を検査。新規 bridge は allowlist、固定 toolchain、Cargo の14日規則・lock・engine の trust を実例に従って用意する。 | 大きな共有木を含む register の数を変えても invoke 自体の clone/走査はゼロ。生成 wrapper で確認し、成功・失敗両方で所有者が回収される。**速度の関門（§0）を通る。** 通らなければ、段階 2 の interpreter 側の作業だけを進め、JIT の部分は設計を見直す。 |
| 2　VM を分解 | `exec.taut` の共通遷移と driver を抽出。pure の親レコード、明示的な Transfer/Effect、旧 API の off 実行を先に完成させる。同期 effect の直接呼び出し（§4 の表の全操作）を共通 driver に入れ、interpreter から使う。 | JIT 無効で段階 0 の比較が全件一致。pure 子と旧世代を含め driver の再帰がない。直接呼び出しの on/off で結果が一致し、対象 site の一時 Fiber 作成と汎用配送がゼロ。on の tick 時間が off より短い。 |
| 3　CFG と scalar | `isa/table` から検証済みの body 記述子を作る。Cranelift verifier、const/move/checked arithmetic/skip/branch/loop、VM の停止・燃料を実装。数値は native の枠に持ち、出口で書き戻す。 | 途中 entry・多出口・算術境界・fuel 0,1 の differential が一致。全出口で、書き戻した後の値・束縛の有無・stamp・clock が interpreter と一致。次の四例を含む：数値 → 複合値 → 読取、数値 → clear → 未束縛の読取 → 再束縛、束縛済みのレジスタへの最初の上書き、native の初束縛の直後に helper が別のレジスタを初束縛。開発中の未実装命令は強制モードで明示的な実装エラー。 |
| 4　値・call・全命令 | 全命令表を埋め、builtin/closure/dynamic call/pure call/handler/return を driver と接続。関数内に複数 entry を生成。 | 全 ISA variant と runtime builtin を表駆動で検査。純粋な子、未知の callee、adapter を含め、成功した強制実行の interpreter dispatch がゼロ。 |
| 5　engine と永続化 | 通常の system・trigger・action・resume・raise に接続。再ロード、古い世代の保持、save/load、namespace の分岐を検証。 | 下の交差テストと既存 engine の参照出力が全件一致し、切替時に値を詰め替えるコードがない。 |
| 6　同期 effect・選択と性能 | 段階 2 の直接呼び出しを、生成コードから呼べるようにする。起動時の off/all と tick 間の hot 選択を接続。`src/profile.taut` の入口集計を利用。compile 時間、native 命令カバー率、helper 回数、cache サイズを追加測定。既存ゲームでボトルネックを確認してから SSA を延ばす。 | 表の各操作の正常系で直接呼び出しを観測し、一時 Fiber・汎用配送がゼロ。off/all/hot の同一入力に対する結果が一致。cold と warm の測定、悪化例、どの helper が時間を使うかを記録して既定モードを判断。 |

`off/all/hot` は追加予定のモード名。all は到達前に compile するか、未準備の entry に初めて着いた時にその場で compile する。失敗は body/pc・CLIF 診断付きでテスト失敗。hot は tick 間に準備できた body だけを選び、生成失敗・非対応 CPU なら一度診断して、まだ実行していない入口から interpreter を選べる。guest 実行開始後に失敗した処理を interpreter でリトライしてはならない。

## 8. 検収手順

- **単体の照合。** VM の単体試験の既存期待値を残す。各入力を off/all、さらに決定的な順で entry ごとに tier を交替して実行する。大きなレジスタ番号、clear→再束縛、同じ値の別レジスタ、名前/位置での field、入れ子の match と closure、短絡で到達しない失敗、全 Dest、別世代の closure、深い再帰を追加する。
- **数値。** i64 の両端、MIN/-1、整数・Float ともゼロ除算、-0、NaN、∞、subnormal、Float→i64 の境界、異なる型、未束縛を比較する。Float の保存比較はビット列、VM の等値命令は VM の述語で検査する。超越関数は同一ランタイムの結果を使う。
- **効果。** 同じ op を捕捉する入れ子の handle、callee 内 wait、callee の return 直後の perform、続けて二回の perform、adapter、pure 子の未処理 perform を通す。QZero/QAtMostOne/QOne/QMany/QDirect、二重 resume、未再開 drop、raise の handler 有無を検証し、境界イベントの回数も比較する。
- **保存の交差。** 保存の既存試験を基準に、off 保存→all 読込、all 保存→off 読込、旧 ISA 読込、同世代再構築後の resume、wait 中の更新、ω の分岐と古い handler に戻るケースを追加する。正規化した fiber tokens と同一条件の save 出力を比較する。ID・stamp 由来の順序や世代を正規化で消さない。
- **網羅性の証拠。** opcode ごとに「生成した数」と「実行した数」、pure 子を含む interpreter dispatch・helper・Transfer・Effect の数をテスト側で数える。生成だけで未実行の opcode は該当経路を通る fixture を加える。到達不能経路用の fixture は別に置く。有限燃料で終わる小さい CFG の組合せを seed 固定で生成し、違えば seed、ISA、最初に違う pc と状態を出す。
- **変換ゼロの証拠。** native 境界の全引数と allocator/clone を監査する。共有する大きな CData を多数の register、handler snapshot、store に同時に置き、書き込みのない空区間を繰り返し切り替える。テスト用の共有ノード同一性・割り当て数・要素訪問数で再構築ゼロを確認する。次に一方を更新し、他方の値と保存時の順序が維持されることを調べる。実時間だけでは合格にしない。
- **通常入口。** thirsty 直下で `tauto run --yes src/verify.taut` を基準に、同じ release engine で各モードの boids 10、cells 3 tick を headless で比較する。fixtures の saving、sleeper、events と大きな map を使う経路も通す。bridge は固定版を `cargo --version` で確認して `cargo test --locked`、実 engine は `tauto build --yes --release --backend rust .`。細かな起動方法は [running](../users-guide/running.md) を使う。
- **性能。** 同じ content、入力、tick、seed、release 設定、ホストで、compile 込み初回と warm tick を分けて複数回計測する。wall time の中央値・ばらつき、vm 時間、compile 時間、code bytes、helper 内訳を残す。比較元の記録は末尾の「計測」にある。

## 計測

既存の `--profile` は engine が見ている入口（関数先頭、fiber の再開位置）ごとに ops と回数を集計する。content handler への内部遷移や pure 子の native coverage は専用カウンタで測る。hot 選択では入口の表示用文字列とは別に Image の実体と body をキーにする。初版の再現可能な選択法は、計測 tick の ops 合計の降順、同数なら body の論理座標順で、tick 間に未生成の上位一件をコンパイルする。計測間隔・一回の compile 予算・cache 上限の既定値は段階 6 の測定で決める。全入口を検査する all モードには順位や閾値を適用しない。

計測の例（sleep・報告出力・reload を除く tick 時間）では、boids 約 75%、cells 約 84% が VM 時間だった。再測定の手順と各集計値の意味は [engine の profile](../users-guide/running.md#profile) にある。
