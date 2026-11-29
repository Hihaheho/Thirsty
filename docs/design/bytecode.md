# 実行形

> この文書は [repr.md](repr.md) より前の実行形（bytecode と `Cell`）を書いてある。今の実行形は repr.md の ISA 3 である。この文書は書き直す。

[設計の目次へ](../design.md)

コードの参照形は、NIR tote のブロック形である。`nir::parse`、`nir_read`、`b_lower_fn` が `NFnBlocks` を作る。ブロック形の版付きの直列化と、それを出力する手段を安定させるのは Tauto の責務である。意味の正本は NIR の型、effect、継続、再開量であり、ブロック形も bytecode も実行のための形である。

Thirsty は自分の bytecode を持つ。bytecode はブロック形からコンパイルし、VM は bytecode だけを実行する。実行の経路は一つである。bytecode の形式は Thirsty が版を付けて管理し、NIR tote の型に依らない。

インタプリタは Tauto で書く。効果、継続、再開量はここで扱う。機械語にする範囲と方法は [JIT](jit.md) が決める（perform と perform の間を単位にする）。いまはまだ機械語にしていない。Cranelift の IR は命令セットではない。

## ブロック

関数は基本ブロックの列である。ブロックは命令が並び、終端が一つで終わる。命令と終端は NIR tote の `NInst` と `NTerm` である。

`if`、`&&`、`||` は `control` と、条件で選ぶ本体、合流ブロックへの `jump` になる。`while` はヘッダの `branch` と、本体からヘッダへ戻る `jump` になる。入れ子の命令列にはしない。

`handle` は命令ではない。本体ブロックを、そのハンドラの鎖の下で実行する印である。

算術の桁あふれ、ゼロ除算、到達不能は trap である。effect ではない。

## bytecode

bytecode はレジスタ機械の命令列であり、ブロック形の本体（関数と、その中の closure）ごとに一つある。NIR tote の型を含まない。命令、被演算子、定数、値として渡す型は Thirsty が定める。ブロック形の効果、継続、再開量、`direct` の操作、trap をそのまま保つ。ブロック形を読むのはコンパイラーだけであり、実行器はブロック形なしで動く。

形式の版は `isa_version()` であり、いまは `2` である。版 2 は版 1 に足しただけである（Float の定数、算術と比較の Float の被演算子、組み込み）。版 1 の bytecode は版 2 でも同じ意味なので、`isa_oldest()`（`1`）から `isa_version()` までの版を読む。それより新しい版は読まない（[継続の保存](#継続の保存) の手順 2 へ進む）。

### 被演算子

被演算子はレジスタの番号と定数である。式の木は持たない。

| 種類 | 中身 |
| --- | --- |
| レジスタ | 本体ごとの番号 |
| 定数 `Konst` | `KUnit`、`KInt(i64)`、`KBool`、`KText`、`KFloat(Float)`（版 2）、`KFn(関数)`、`KType(型)` |
| 型 `VTy` | 整数の幅、`Bool`、`Text`、data 型の名前と引数など。host へ渡す操作の型に使う |
| 行き先 `Dest` | `DReg(r)`（レジスタへ入れて続ける）、`DSkip`（捨てて続ける）、`DJump(b)`（ブロック `b` へ値を持って入る）、`DDone`（本体から返す） |
| 呼び先 `Target` | `TgFn(関数)`、`TgBuiltin(名前)`、`TgValue(r)`（レジスタの関数・closure・host の adapter）、`TgStuck(理由)` |
| 操作 `Perf` | 操作の番号、再開量、host に渡す結果の型と型引数 |

### 命令

一つの命令は一つのことをする。

| 命令 | 意味 |
| --- | --- |
| `IConst(d, k)` | 定数を入れる |
| `IMove(d, s, 理由)` | 写す。`s` が空ならその理由で止まる（未束縛の局所変数など） |
| `ICheckInt(r)` | 整数でなければ止まる |
| `INeg`、`IArith(op, d, a, b)` | 符号反転、加減乗除。整数どうしか Float どうし（版 2）。整数の桁あふれとゼロ除算、Float のゼロ除算は trap |
| `ICmp(op, d, a, b)`、`IEq(否定, d, a, b)`、`INot(d, a)` | 比較（整数どうしか Float どうし。版 2 からコンパイラーは比較の前に `ICheckInt` を置かない）、等値、否定 |
| `ISkipIfNot(r, n)`、`ISkipIf(r, n)`、`ISkip(n)` | ブロックの中で後ろの n 命令を飛ばす。式の `&&`、`\|\|`、`if` に使う |
| `ICtor(d, data, variant, tag, ラベル, 値)` | record・enum・tuple を作る |
| `IField(d, s, field)` | フィールドを位置か名前で取り出す |
| `IClosure(d, 番号, 引数のスロット, 捕捉)` | closure を作る。値は捕捉する本体の全スロットと、借用で捕捉するもの |
| `ICallPure(d, 関数, 値)` | 式の中の呼び出し。終わるまで走らせ、frame を作らない |
| `IBuiltin(d, 名前, 値)` | 組み込みの計算 |
| `IFail(理由)` | 止まる |
| `IClear(r)` | 局所変数の範囲の終わり |
| `IPart(d, 道筋)` | `match` の対象、またはハンドラの腕の引数から部分を取り出す |
| `IPlace(行き先, r)` | 値を行き先へ置く |
| `ICall(呼び先, 値, 行き先)` | 呼び出す。frame を作る |
| `IPerform(操作, 値, 行き先)` | perform。ハンドラがあればその腕へ、なければ host へ継続を渡す |

終端はブロックを終える。

| 終端 | 意味 |
| --- | --- |
| `TGoto(b)` | ブロックへ移る |
| `TBranch(r, b1, b2)` | 条件で選ぶ |
| `TWhile(後続)`、`TCtl(if・and・or, r, 後続, 合流)` | ブロック形の `control` |
| `TPerform(操作, 値, 合流, 継続を持つか)` | ブロックを終える perform。継続は合流ブロックの入口から再開する |
| `THandle(辺, 合流)` | ハンドラを置き、本体のブロックへ入る |
| `TEnter(r, b)` | `match` の対象を決めて入る |
| `TTest(道筋, 腕, 既定)` | 場合分け |
| `TStuck(理由)`、`TEnd` | 止まる。`TEnd` は行き先がブロックを出る呼び出しの後に置く |

例として `fn nest@0(a#0: i64): i64 S = { let x#1: i64 := add<i64>(a#0, 1i64); add<i64>(x#1, 2i64) }` は次になる。スロット `a#0` はレジスタ 0、`x#1` は 1、末尾の値を受ける区域は 5 であり、ほかは一時的な値である。

```text
block 0:
  IMove(3, 0, "unbound local")   ICheckInt(3)
  IConst(4, KInt(1))             ICheckInt(4)
  IArith(AAdd, 2, 3, 4)          IPlace(DReg(1), 2)
  IMove(7, 1, "unbound local")   ICheckInt(7)
  IConst(8, KInt(2))             ICheckInt(8)
  IArith(AAdd, 6, 7, 8)          IPlace(DReg(5), 6)
  IMove(9, 5, "region has no value")
  IPlace(DDone, 9)
  TEnd
```

`perform` は、値の位置に書いても、ブロック形ではたいていブロックを終える `TPerform` になり、継続は合流ブロックの入口から再開する。

### 表

本体は命令列のほかに次を持つ。

- `entries`：ブロックの入口から命令の位置への表。ブロックの境目は表で見える。
- `heads`：ブロックごとの引数のレジスタ、所有する区域、合流で受ける値のレジスタ。
- `sites`：ブロックごとの呼び出しと perform（`ICall`、`IPerform`）の位置。
- `slots`：スロットからレジスタへの表。`regions`：区域からレジスタへの表。本体の引数が先頭のレジスタを取り、残りは本体の中で最初に現れた順に番号を取る。どちらにもないレジスタは一時的な値である。
- `pure`：効果のない区域の候補になる命令の範囲。
- `closures`：closure の本体。順番はブロック形の closure の表と同じである。

### 再開地点

継続と、呼び出しを待つ frame の位置は、ブロック形の座標で表す。コードの参照（世代、関数、closure の道筋）、ブロック、そのブロックの中で何番目の呼び出しまたは perform か（`site`）である。ブロック形の命令一つから作る呼び出しと perform は高々一つなので、この番号はブロック形の命令の順で決まり、作り直した bytecode でも変わらない。

- 呼び出しを待つ frame は、ブロック `at` の `site` 番目の呼び出しの次の命令から再開し、値をその呼び出しの行き先へ置く。
- ハンドラのない perform の継続は、その perform を待つ frame である。
- ブロックを終える perform（`TPerform`）の継続は、合流ブロックの入口から再開する。

値はレジスタにあり、保存するときはスロットと区域の番号で書く。一時的なレジスタは呼び出しと perform をまたがない。式の中の呼び出しは frame を作らず、呼び出しの引数は呼び出しで使い切る。そのため再開地点で生きている値は、すべてスロットか区域にある。

### 実行器

実行器は bytecode を読み込んだときに、本体ごとの表を配列に並べ直す。命令列、ブロックの入口、ブロックの頭、ブロックごとの呼び出しの位置、スロットからレジスタへの表（番号が 4096 以上のスロットは本体の表を順に探す）、closure の本体を、番号で引く。関数も番号で引く。この配列は bytecode から作るものであり、保存しない。bytecode を差し替えたり作り直したりすると、その bytecode から作り直す。

- 実行位置は本体の中の命令の位置である。ブロックへ入るときは入口の表で、frame へ戻るときは呼び出しの位置の表で、その位置を引く。
- レジスタは番号で引く配列であり、値ごとに、空から値を入れた順番を持つ。継続を保存するときは、この順にスロットと区域の値を書く。
- 実行中の状態は、実行位置とレジスタ、ブロックの中の位置と燃料、それ以外（コード、ハンドラ、frame の列、VM の状態）に分ける。多くの命令は前の二つだけを変える。
- レジスタだけを読み書きしてブロックの中を進む命令（`IMove`、`ICheckInt`、`IConst`、`IPlace` のレジスタ行き、算術、比較、`IField`、`IPart`、`ICtor` など）は、続く限りまとめて実行する。止まる場合（値がない、型が違う、溢れる）とそれ以外の命令は、一つずつ実行する側に渡し、そちらが同じ理由で止まる。

### 効果のない区域の印

`pure` は、ブロックの命令の範囲のうち、`ICall`（組み込み以外）、`IPerform`、`TPerform`、`THandle`、`budget` を含まないものを示す。これを `TGoto`、`TBranch`、`TTest` で辿ってできる集まりが、後で機械語にする効果のない区域の候補である。いまは区域を機械語にしていない。

## 対応表

NIR（`nir::model` の `NKind`・`NTerm`・`NCallee`、組み込みの名前は Tauto の `crates/tauto-nir/src/builtins.rs` の表）のうち、VM がどこまで実行できるか。「未対応」の呼び出しや式は、コンパイルはでき、実行がそこへ来たときに `unsupported builtin: 名前` などで止まる。

### 値

セル `Cell` は `api::value`（`totes/api/src/value.taut`）にあり、store も同じセルを持つ（[値の表現](architecture.md#値の表現)）。

| 値 | 状態 | 備考 |
| --- | --- | --- |
| `i64` | 対応 | セル `CInt` |
| ほかの整数の幅（`i32`、`u8`、`u32`、`u64`、`Nat`、`uhost`） | 一部 | どれも `CInt(i64)` に入れる。幅の間の変換は版 2 で範囲を確かめる。算術は i64 の範囲で溢れを見るので、`u64` の 2⁶³ 以上と、幅ごとの溢れは扱えない（未対応） |
| `Bool`、`Unit`、`Text` | 対応 | |
| `Float` | 版 2 | セル `CFloat`、定数 `KFloat`、保存はビット列 |
| `Float32` | 未対応 | セルがない。使う内容がまだない |
| record・enum・tuple・`Option`・`Result`・`List`・`Pair` | 対応 | セル `CData`（`ICtor`、`IField`、`TTest`） |
| 関数値・closure | 対応 | store には入らない。そうした型を持つ component などは登録で拒否する（[値の表現](architecture.md#値の表現)） |
| union（`NInject`・`NRemap`） | 未対応 | 式は `IFail("leaf")` になる |
| `Array`・`Bytes`・`Region`・`RcRegion`・`secret` | 未対応 | セルがない。組み込みも止まる |

### 式と終端

| 形 | 状態 | 備考 |
| --- | --- | --- |
| 算術 `NArithOf` | 対応（Float は版 2） | 型が `Float` なら `ICheckInt` を置かない |
| 比較 `NCmpOf` | 対応（Float は版 2） | 被演算子の種類は `ICmp` が確かめる |
| `NFloatLit` | 版 2 | `nan`・`inf`・`-inf` と数字。コンパイル時に `Float::of_text` で読む |
| `NShownOf`（`show`）、`NBorrowMut`、`NDeclaration` | 未対応 | `IFail("leaf")` |
| `extern` の呼び出し | 未対応 | 止まる（`extern`） |
| 継続の呼び出し `NCallCont` | 未対応 | 止まる（`call`） |
| `budget` | 未対応 | 止まる（`budget`） |
| `perform`、`handle`、`match`、`if`・`while`・`&&`・`\|\|`、ブロック | 対応 | |
| `abort`・`unreachable`・`decline`・`pending` の終端 | 止まる | 意図どおり |

### 組み込み

| 組み込み | 状態 | 備考 |
| --- | --- | --- |
| `drop`、`release_shell` | 対応（`release_shell` は版 2） | 何もしない |
| `div` | 対応 | 0 へ向かって丸める。ゼロ除算・溢れは trap |
| `mod` | 版 2 | 0 へ向かう剰余（符号は被除数）。Tauto の VM の `checked_rem` と同じ |
| `concat` | 対応 | |
| `Text::of_i64`、`Text::of_u64`、`Text::of_nat`、`Text::len`、`Text::compare` | 版 2 | `Text::compare` は負・0・正の i64（`Ordmap::compare_text` が使う） |
| `Text::byte`、`Text::slice`、`Text::of_code_point`、`Text::of_utf8`、`Text::of_bytes`、`words` | 未対応 | 使う内容がまだない |
| `Float::of_i64`、`I64::of_float`、`Float::of_text`、`Text::of_float`、`Float::is_nan` | 版 2 | `I64::of_float` は NaN・無限大・i64 の外で trap（Tauto 側は実行時エラー） |
| `Float::abs`・`floor`・`ceil`・`trunc`・`round`・`sqrt`・`cbrt`・`exp`・`ln`・`log2`・`log10`・`pow`・`sin`・`cos`・`tan`・`asin`・`acos`・`atan`・`atan2`・`sinh`・`cosh`・`tanh` | 版 2 | |
| `Float::bits`、`Float::of_bits` | 未対応 | 結果が 2⁶³ 以上の `u64` になり得て、セルに入らない |
| `Float32::*`、`Float::of_float32`、`Float32::of_float` | 未対応 | `Float32` のセルがない |
| `I64::of_i32`、`I64::of_u64`、`U64::of_u32`、`U64::of_u8`、`U64::of_uhost`、`U64::of_nat`、`Nat::of_u64` | 版 2 | 値はそのまま |
| `I32::of_i64`、`U64::of_i64`、`U32::of_u64`、`U8::of_u64` | 版 2 | 範囲の外は trap（`overflow`） |
| `U32::*`・`U64::*` のビット演算と `wrapping_*`、`UHost::*` | 未対応 | 2⁶³ 以上の `u64` がセルに入らない |
| `Array::*`、`Bytes::*`、`Region::*`、`RcRegion::*`、`RcPlace::heap`、`secret`、`expose` | 未対応 | セルがない |

### Float の決定性

VM の Float の計算は、VM を動かしている Tauto の `Float` の演算と組み込みそのものである。Tauto は `+ - * /`、`sqrt`、`floor` などを IEEE 754 binary64 の最近接偶数丸めで定め、`exp`・`ln`・`sin` などは Tauto のランタイム（`tauto-rt` の `float_math`）の結果であり、どのバックエンドでも同じとしている（`std/float.taut`）。NaN のビット列は一つにまとめる。したがって次を保証する。

- 同じ Tauto（同じ版のランタイム）で動く Thirsty は、どの機械でも、評価器・Rust バックエンドのどちらで動いても、同じ bytecode から同じ Float を得る。
- 保存した Float はビット列のまま戻る。セーブ・ロードで値は変わらない。
- 0 による Float の除算は、Tauto の `/` が `divzero` を起こすのに合わせて trap にする（`inf` にはしない）。
- Tauto のランタイムの `float_math` が変われば、`exp` などの結果は Tauto の版の間で変わり得る。Thirsty はそれを保証しない。

## 継続

`perform` が継続を作る。継続が持つのは、世代、関数、ブロック、値、ハンドラの鎖、呼び出しを待つ frame の列である。継続はコードを値として持たず、世代の番号で指す。世代のコードは host が一つだけ持ち、それを指す継続がある間は解放しない。

| 再開量 | 継続 |
| --- | --- |
| `resume 0` | 作らない |
| `resume <=1` | 二度目の再開は trap |
| `resume 1` | 一度も再開せず捨てたら trap |
| `resume ω` | 値を共有したまま複製できる |

`direct` の操作は、いまのハンドラ鎖ではなく、その実行を始めた側の鎖が答える。

`query`、`update`、`wait` は `perform` である。専用の命令は持たない。`wait` の再開量は `ω` であり、いつ再開するかはホストが決める。

継続の位置は [再開地点](#再開地点) の座標で表す。作り直した bytecode でも、同じブロック形から作ったものなら同じ継続を再開できる。

### 継続の保存

save は、止まっている継続が指す世代ごとに、ブロック形と bytecode の両方を持つ。二つは別の理由で読めなくなる。ブロック形は Tauto の形式に、bytecode は Thirsty の VM の版による。bytecode はそれだけで読めて実行できる形であり、ブロック形を必要としない。

| 部分 | 中身 |
| --- | --- |
| 先頭 | `thirsty-save` と保存形式の版 `1` |
| 世代ごと | 世代の番号、ブロック形、`bytecode` と bytecode（`thirsty-isa`、その版、操作の表、関数ごとの命令列と表） |
| 継続ごと | system、namespace、期限の tick、`[primary]` の印、再開する値、継続 |

継続はブロック形の座標で書く。コードの参照、ブロック、frame ごとの `site`、値である。値はスロットと区域の番号で書き、読むときは、そのとき入っている bytecode の表でレジスタに戻す。一時的なレジスタは書かない。ハンドラは置いた場所の辺と合流を書く。値として渡す型は Thirsty の型（`VTy`）で書く。

load では世代ごとに次の順に試す。

1. bytecode の版を読めるなら、保存した bytecode を使う。ブロック形が読めなくてもよい。
2. 読めなければ、保存したブロック形から bytecode を作り直す。
3. どちらも読めなければ、その世代を指す継続を捨て、その system を先頭から始め、診断を出す。これは best effort である。

`save` を呼んだ system の継続は、期限をその tick とし、再開する値を `Loaded` にして保存する。呼んだ system 自身は、その場で `Saved` を受けて続く。

ブロック形の直列化は Thirsty 側の暫定形である。bytecode の直列化は Thirsty の形式であり、暫定ではない。

作者には、engine やコンパイラーの更新をまたぐと継続が失われ得ることを伝える。

## 効果のない区域

効果のない区域は、次を跨がずに辿れるブロックの集まりである。

- `perform`
- `extern`
- `budget`
- effect 行が空でない `call`

区域内に残るのは純粋な命令と、`jump`、`branch`、`match`、`return`、effect 行が空の `call` だけである。

この区域は Cranelift で機械語にする予定であり、いまは bytecode の印（`pure`）で見分けられるだけである。機械語にするときの規則は次である。trap は Cranelift の中の分岐である。ループの戻り辺は燃料を一つ消費する。尽きたら `Exceeded` で区域を出る。この確認は区域を拒否する理由にしない。

呼び先のコードが別の世代なら、コンパイルした呼び出しを抜けて、その世代のコードへ移る。同じ世代で効果行が空なら、呼び出しは区域内のネイティブ呼び出しである。

## 世代

コードは世代ごとに不変である。継続は自分の世代のコードを指す。新しい世代を公開しても、止まった継続は古いコードのまま再開する。JIT はコードオブジェクトごとに行う。
