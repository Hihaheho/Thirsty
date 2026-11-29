# 時計と並行実行

[設計の目次へ](../design.md)

コード片は作者向け API の形を示す未検証のスケッチである。

## schedule は全体で一つ

schedule は、phase の並びと、各 phase で動く system の順序である。package が宣言し、engine が一つにまとめる。world ごとの schedule は持たない。

- system はすべての world で候補になり、行の query が一致する所で起動する。その world に関係のない system は起動しないので、phase を world ごとに分ける必要がない。[配置と primary_only](namespaces.md#配置と-primary_only)
- 順序はすべての world で同じである。先読みの world は、main と同じ system を同じ順序で回すので、予測が本物と一致する。
- phase の名前は package で修飾されるので、world の間で衝突しない。

world が自分で持つのは時計である。

## world の時計

時計は、その world がいつ 1 tick 進むかを決める。1 tick は、全体の schedule を一回、その world の active な namespace で回すことである。world は時計を一つ持つ。

| 時計 | いつ進むか | 例 |
| --- | --- | --- |
| 固定 | 実時間で D ミリ秒ごと | main、固定 framerate の描画、遅く回す world |
| 追従 | 相手の world が 1 tick 終えるたび | 記録、リプレイ、音 |
| 自走 | 前の tick が終わったらすぐ | 上限なしの描画、先読み |
| なし | 進まない。trigger だけが動く | 反応するだけの world |

```tauto
@world!(#("economy::market", fixed(1000)))
@world!(#("audit::log", follows(Main::world)))
@world!(#("render::view", free))
@world!(#("render::view", fixed(16, skip)))
@world!(#("fire::lookahead", free))
```

- main は固定である。幅は `Thirsty.eure` の `simulation.tick-duration-ms` で決める。
- 「前の tick が終わった」とは、その world の schedule を最後の phase まで回し終えたことである。`wait` で待機に入った system の続きは、tick の終わりを待たせない。画面に出す effect が出るまで戻らないなら、その時間は tick に含まれる。自走の描画 world は、これで垂直同期の間隔で回る。
- 固定の時計は、遅れたときの扱いを持つ。既定は、tick を飛ばさず、上限つきで追いつく。`skip` は、過ぎた分を捨てる。main は前者、描画は後者を使う。
- paused は、どの時計でも時計を止める。自走の先読み world は、結果を返したあと自分を paused にする。止まっている間は `while_paused` の system と trigger だけが動く（[paused な world](worlds.md#paused-な-world)）。
- 追従は、その world の schedule を丸ごと 1 tick 回す。相手の phase の終わりに一つの反応をするだけなら、時計は要らず、`PhaseDone` の trigger で足りる。[別の world の phase を購読する](worlds.md#別の-world-の-phase-を購読する)

`time()` は、world の tick の番号に、その world の tick 幅を掛けた時刻である。追従は相手の幅、自走は sync の元にした world の幅を使う。自走の描画 world のように幅が一定でない world では、`time()` は tick の番号であり、実時間の差分は別の effect で取る。

## world は自分のスレッドで動く

自走と固定の world は、それぞれ自分のスレッドで動く。時計の意味は文字どおりであり、ある world の tick が長くかかっても、他の world の時計は止まらない。描画の 1 tick が長引く間に、main は固定の時計で複数 tick 進む。

- **world が一つの game は何も払わない。** 登録された world が main だけなら、world のスレッド・queue・lock を作らない。`advance` は今の関数のままであり、境界ごとの queue の確認もない。
- **追従する world は main のスレッドに残る。** 定義により main の tick ごとに一 tick 進むので、別のスレッドに置いても main を待つだけである。main と同じ engine の値の中で、今と同じく main の step のあとに順に進む。main に追従する world しかない game も、スレッドを作らない。
- スレッドを持つのは、自走の world と、main 以外の固定の world である。これらを「独立した world」と呼ぶ。main とそれに追従する world の組を、main のスレッドと呼ぶ。

world の間で共有するのは ECS のデータだけである。格納は全体で一つで、確定した版は不変の値として参照で共有する（[並列実行と格納の配置](parallel.md)）。

| world ごと | 全体で一つ |
| --- | --- |
| fiber area、coordinator（[parallel §4](parallel.md#4-worker-と-scheduling)） | program の image（code、型の表、記述子） |
| namespace ごとの「今の版」の slot と commit の記録 | 確定した版と塊（不変、参照で共有） |
| scheduler、schedule の plan、row の plan、site の表 | generation の表（`Generation`、`Other`）、binding、schedule、登録 |
| 止まっている継続、trigger の material、held | worker の組と、worker ごとの run area |
| inbox、読んだ版、observations、profile、trace、診断 | |

image・generation・schedule・登録は reload でしか変わらない。各 world は不変の参照として持ち、tick の間に書き換えない。

### 他の world を読む

world はデータベースであり、他の world はそれに問い合わせる。どの world の確定した版も、向きの規則（[向きと入力の queue](worlds.md#向きと入力の-queue)）が許せば他の world から読める。

| 操作 | 読む側がすること |
| --- | --- |
| `query_in_world(W, T)` | `W` の namespace が公開している最新の版への参照を取り、その上で普通の query を走らせる |
| `sync_world(W)` | `W` の primary の版への参照を自分の namespace の版にする。継続は今と同じく複製する |
| `send_to_world(W, T)` | 値を相手の queue に入れる（返事はない） |
| `PhaseDone(W, P)` | 登録時の購読。phase `P` を終えた版で発火する（下） |

版は不変で参照で共有するので、写しも取り寄せもなく、先読みの world を持ってもメモリは 2 倍にならない（[並列実行と格納の配置](parallel.md)）。読む側は slot から最新の版を取り出して参照だけを持ち、持ち主は読む側を待たない。world が一つの game は、この仕組みのために何も作らない。

### world をまたぐ他の操作

- **`send_to_world`。** 値を相手の queue に入れる。相手の次の tick 境界で、届いた相手の tick の印とともに inbox に入る。印を記録すれば、実行を再生できる。
- **`PhaseDone(W, P)`。** 持ち主 `W` が phase `P` を終えたとき、購読がなければ何もせず先へ進む。world が一つなら購読はありえない。購読があれば、`W` はその版と発火を購読した world の queue に入れ、その trigger の最初の commit（または commit せずに終わったこと）の知らせを待ってから先へ進む。購読した world は境界を待たず、その知らせを受けたらすぐ trigger を動かす。trigger が求めた `sync_world(W)` は、その版への参照を取る。購読した world が paused で、trigger が `while_paused` でなければ、発火を捨てて待たない。main のスレッドの中の購読（追従する world）は、今と同じく main の step の中で動く。
- **pause と再開。** paused な独立した world のスレッドは、自分の queue で眠る。届くのは inbox・`PhaseDone` の発火・engine の知らせである。`while_paused` の trigger を動かす。再開は inbox の値か trigger の effect で起き、時計を再び回す。
- **画面。** 各 world は `present_frame` の値を自分の slot（`Mutex`）に置く。window host はスレッドから最新を取る。今の host が `Mutex` の slot で報告するのと同じである。
- **reload。** main のスレッドが新しい generation を作り、各 world に「次の境界で入れ替える」知らせを送る。各 world は自分の境界で、自分の版と継続を新しい generation に合わせて移す（今の reload と同じ処理を world ごとに行う）。すべての world が受け取ったと返すまで、前の generation を解放しない。
- **save と load。** main のスレッドが各独立した world に「境界での状態」を問い、返ってきた値と main のスレッドの状態をまとめて書く。`unsaved` の world には問わない。load は、world ごとの値を各スレッドに渡して作り直す。
- **診断・trace・profile。** world ごとに溜め、host が求めたとき、または engine を止めるときに main のスレッドが集める。行には world の名前と tick を付ける。
- **停止。** main のスレッドが各 world に停止を送り、各 world は今の step を終えて止まり、残りの診断を返す。スレッドは `detach` してあるので（`Task` は線形で `div` をまたげない）、終わりは `Mutex` の slot で知る。

### namespace

一つの world の namespace は、同じ格納の版を参照で分岐する。namespace の実行は、書く先の交わらない実行として worker に配る（[parallel §4](parallel.md#4-worker-と-scheduling)）。

### 自走の時計と決定的な実行

スレッドの実行では、自走の world は前の tick が終わったらすぐ次を回す。`simulation.free-steps-per-tick` は、決定的な実行で自走の代わりをする数え方としてだけ残る。テストと verify は、すべての world を一つのスレッドで、今と同じ順と数で進める。

| | 決定的な実行 | スレッドの実行 |
| --- | --- | --- |
| 各 world の中の結果 | 同じ入力から同じ | 同じ入力（届いた値を含む）から同じ |
| inbox・`PhaseDone` の規則 | 同じ | 同じ |
| 結果が main のどの tick に届くか | 数え方で決まる | 機械の速さで変わる |
| `query_in_world` が見る相手の版 | step の始まりの相手の版 | 読んだ時点で相手が公開している最新の版 |

コンテンツから違って見えるのは、world をまたいだ値が相手のどの tick に現れるかだけである。必ず同じ tick に要るなら、`PhaseDone` の trigger で相手を止めたまま処理する。

### 失敗

- system の失敗の巻き戻しは、今も world ごとである。他の world には知らせない。
- world のスレッドが死んだら（`Mutex` の poisoning を含む）、その world を止まったものとして扱い、診断を main のスレッドに残す。main はその world の queue に送らない。死んだ world を読んでいた world は、その world が最後に公開した版を読み続ける。その world を購読元とする `PhaseDone` の待ちは起きない。購読された側が死んだ world を待っているなら、待ちを解く。
- main のスレッドが止まったら、上の停止を行う。

## 格納は一つ

ECS の格納は全体で一つであり、namespace と world の版はすべてその中にある。考え方はデータベースと同じで、確定した版は不変、書き込みは実行ごとの log、commit は log を最新の版に当てる。配置・log・commit・commit の記録は [並列実行と格納の配置](parallel.md) が決める。sync と分岐は参照を写すだけで、どこからも参照されなくなった版は解放される。

すべての実行は snapshot として動く。[実行は snapshot で動く](runtime.md#実行は-snapshot-で動く)

### commit の順序

同じ world の中の commit の順は、実行モードが決める（順序を守るモードは schedule 順と登録順、`speculative-unordered` は終わった順。[scheduler との関係](runtime.md#scheduler-との関係)）。

world の間には、この順序の制約を置かない。world の間のやり取りが上の操作に限られるためである。別の world から届いた値は tick の番号とともに記録するので、届く tick が実機の速さで変わっても、リプレイは再現できる。

## 実装の順

段階は [並列実行と格納の配置 §8](parallel.md#8-実装の順) に従う。独立した world をスレッドに載せるのは、その段階 4・5 である。目標は、計画の回の main の tick を静かな tick に近づけることである。

## 確かめたこと

Tauto の Rust backend（`rust.executor = "threads"`）で、小さなプログラムを動かして確かめた。断りのない値は最適化なしの build での値である。

- `spawn` したタスクは別々のスレッドで同時に動く。同じ量の計算 4 つ分が、順に行うと 204 ミリ秒、4 つのタスクに分けると 56 ミリ秒だった。
- 不変の構造はスレッドをまたいで共有される。100 万個の値を 8 つのタスクに渡して読ませたとき、メモリの最大値は 107.7 MB だった。8 回複製した場合は 480.4 MB だった。
- 一つのタスクが新しい版を `Mutex` に置き続け、他のタスクが最新を取り出して読む形で、読む側が 0・1・4 のとき、書く側の一回は 82・88・108 マイクロ秒だった。読む側が矛盾した版を見ることはなかった。読む側が `Mutex` を掴んだまま全部を読む形では、書く側の一回は 8016 マイクロ秒になった。
- 所有した `Vec(u64)` はタスクに移し、`join` で返せる。100 万語のベクタ二つにそれぞれ 200 回書くと、順に 179〜188 ミリ秒、二つのタスクで 89〜94 ミリ秒だった。
- `spawn` する closure に `Vec` を渡すときは、引数で渡す。
- `Task` は線形で `div` をまたいで持てないので、終わらないループは `detach` し、`Mutex` の slot で報告する。`&mut` と、`var` を捕まえた closure はタスクに渡せない。
- 使えるのは `Mutex(A)`（競合なしの lock は約 240〜270 ナノ秒）、`Atomic`（u64 一つ）、`Channel(A)`、`Semaphore`、`wait(Signal)` である。Thirsty は window host が `spawn` するので、すでにスレッド安全な参照カウントで build している。
- 複数のスレッドが lock なしで読み書きする可変の語の配列と、配列の要素への atomic な操作は使わない。一つのヒープを複数のスレッドが直接使う方式は取らない。

- page（4096 語）の単位で変わったところだけを追っても、省けるのは半分ほどである。

## 今の実装：時計と一つのスレッド

時計は二つを作った。world ごとのスレッドは設計だけで、まだない。決めたことは次のとおりである。

- 構文：`@world!(#("human::plan", free))`、保存しない world は `#("human::plan", unsaved, free)`（順は問わない）。`free` は自走である。書かなければ、今までどおり main に追従する（main の一 tick ごとに一 step）。固定（`fixed(D)`）と「なし」はまだない。`WorldDeclaration` は `free: Bool` を持つ。
- main は固定である（`simulation.tick-duration-ms`）。engine の一回の進行（`advance`）は、main と追従する world を一 step ずつ進め、続いて自走の world を下のとおり進める。
- 自走の world は、main の tick のあとに、登録順に一 step ずつ、`simulation.free-steps-per-tick` 回まわる。paused な world は最初の回にだけ paused な step を取り、その回で再開しなければ残りの回は飛ばす（[paused な world](worlds.md#paused-な-world)）。例えば 10 なら、自走の world が 100 tick 進む間に main は 10 tick 進む。
- これは上の「決定的な実行」である。時刻を見ないので、同じ入力からはいつも同じ結果になる。テストと verify もこの実行である。自走の world を持たない game（boids・cells）は、スレッドの実行でも同じになる。
- sync・inbox・`PhaseDone`・pause は、world がどの順で進んでも同じ規則で働く。sync は取り込む world の次の step の始まりで、inbox はあて先の world の次の step の始まりで適用する。`PhaseDone(Main, P)` の trigger は、main の step の中で動く（購読した側の world が自走でも同じ）。
- engine は一つの値（`Engine`）で、ヒープ・pool・run area の位置は一つである。store の参照カウントはヒープの中の語である。world ごとの `Realm`（store の World、止まっている継続、trigger の material）も、すべて共有のヒープにある。`sync_world` と `branch_namespace` はかたまりを参照で共有する。world の step は `Engine` 全体を `&mut` で借りる。

## 未確定

- 固定の時計（`fixed(D)`、`skip`）と「なし」の時計の構文と実装。
- 先読みに要るものだけに絞った sync（コンテンツの API の追加）。今は primary の全体を取る。
- 死んだ world を作り直すか、止めたままにするか。
- スレッド安全な参照カウントによる、一つのスレッドでの速度の低下の量。
- 評価器（`tauto run`）は `spawn` した本体をその場で終わりまで実行するので、並行に動かない。スレッドの実行は Rust backend でだけ確かめられる。
