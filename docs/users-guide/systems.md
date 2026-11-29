# 関数と system

世界を操作する処理は、通常の Tauto 関数として書く。必要な Query は関数の途中で effect を使って取得する。行の型は、行と取得箇所の両方に同じ形で書く。呼び出し元が Query を引数で渡す必要はない。

## Query を必要な場所で取得する

```tauto
pub def HealthTargets(): Type := {
  entity: Entity,
  health: &Health,
}

pub fn recover(): Unit ! {
  query(HealthTargets()),
  update(Health),
} {
  let targets := perform query(<T: HealthTargets()>)
  for target in targets {
    if target.health.current < target.health.maximum {
      perform update(
        target.entity,
        Health {
          current: target.health.current + 1,
          maximum: target.health.maximum,
        },
      )
    }
  }
}
```

行の型は三通りに書ける。名前付きの struct（`pub(open) struct HealthTargets { entity: Entity, health: &Health }` と `query(HealthTargets)`）、上の `def`（使う側は `HealthTargets()` と `()` を付ける）、その場に書く record である。record は名前を付けずに、行と取得箇所に同じものを書く。

```tauto
pub fn hurt(): Unit ! { query({ entity: Entity, health: &Health }), update(Health) } {
  let targets := perform query(<T: { entity: Entity, health: &Health }>)
  for target in targets {
    perform update(target.entity, Health { current: target.health.current - 1, maximum: target.health.maximum })
  }
}
```

field の順は関係なく、別のファイルに書いた同じ record は一つの型である。三通りのどれでも、system の起動の条件は同じになる（[行の型の書き方](../design/declarations.md#行の型の書き方)）。

`perform query(<T: T>)` は `Query(T)` を返す。取得した Query は有限 Iterator（`iter`）で使う。一つの entity は `perform get(<T: T>, e)` で引く（[一つの entity を引く](../design/declarations.md#一つの-entity-を引く)）。すべてを訪れるには `query`、一つの entity には `get` を使う。行の型が名前に持つ component が、その実行の読んだものとされるので、行の型は狭く書く。`With`、`Without`、`Has`、積・union・`Or` による条件の組み合わせも同じである。同じ world の active な namespace を横断するときは `perform query_across(<T: T>)` を使い、行には `query_across(T)` を書く。

Query を取得する場所は関数の先頭に限らない。条件分岐の中でも、補助関数の中でも取得できる。不要な経路では query を実行しない。ただし、effect 行には読む可能性のある component が現れる。scheduler はこの情報を事前のアクセス判定に使い、`speculative` と `speculative-unordered` の実行モードでは、実際に行った query と一致した archetype を commit 時の照合に使う。

Query は実行中の namespace と transaction に結び付く。返された component の参照には Tauto の借用規則が適用される。

## 一度呼ぶ処理は普通の関数

`recover()` は引数なしで呼べる。別の関数から呼ぶ場合も、呼び出し元の namespace・transaction の中で実行される。別のスケジュール実行を起動するわけではない。

このように必要なときだけ呼ぶ処理を oneshot system と呼ぶ。普通の関数なので、引数と戻り値は自由に定義できる。専用のマクロや登録は必要ない。関数から別の関数を呼ぶと、必要な query や mutation の行が呼び出し元にも伝播する。

oneshot system は呼び出し元の namespace で動く。同じ処理を別の namespace でも毎 tick 動かすには、恒常 system の配置先にその namespace を指定する。[配置](../design/namespaces.md#配置と-primary_only)

namespace を分岐させる・active にする・primary を付け替えるには、`branch_namespace`・`set_namespace_active`・`set_primary_namespace` を使う。要求は world の step の終わりに適用される。[namespace の操作](../design/namespaces.md#namespace-の操作)

先の tick を試す先読みは、namespace ではなく別の world で行う。先読み world へ sync し、止まらずに n tick 進め、結果を tick 印付きの入力 queue で元の world へ返す（[別の world へ値を返す](#別の-world-へ値を返す)）。[world](../design/worlds.md)

## 周期的に呼ぶなら @system!

同じ `recover` の宣言に次の属性を付けると、恒常 system として登録される。

```tauto
@system!("recover") => fn recover::system
```

恒常 system は scheduler が起動するため、引数なしの関数にする。引数を取る oneshot system は、その本体から呼べる。実行する phase・周期・順序は Tauto の schedule 宣言に書く。`@system!` を付けなければ、自動では起動しない。

### MOD に置くとき

system は `Thirsty.eure` の `content.mods` に並べた MOD（[content](../design/eure.md#content)）の member に置く。`macros::system` の `@system!` を使い、関数を `pub` にする。macro は登録を返す関数 `{関数名}::system` を一つ作り、作者はそれを `=>` の後に書く。

```tauto
import macros::system { system }

@system!("recover") => fn recover::system
pub fn recover(): Unit ! {query(Wounded), update(Health)} { ... }
```

- 配置は属性に書く。`@system!(#("recover", Placement { namespaces: [named(Ward::namespace())] }))` とする。
- 各 world の primary でだけ動かすなら、行に `^primary_only` を書き（`api::world` の `primary_only`・`Placement`・`NamespaceTarget` を import する）。primary を付け替えると、止まっている継続も新しい primary へ移る。どこで起動するかの規則（下）はそのまま効き、`primary_only` は場所を狭めるだけである。
- 一つの world でだけ動かすなら、行に `^world(W)` を書く（`W` は `@world!` を付けた struct か `Main`。`api::world` の `world` と `Placement`・`NamespaceTarget` を import する）。`W` のすべての namespace で動き、`^primary_only` も書けば `W` の primary だけで動く。どの tote も登録していない world を書けば登録を拒否する（[配置](../design/namespaces.md#配置と-primary_only)）。
- component の値で entity を引くなら、MOD が索引を持つ（[索引](indexes.md)）。
- trigger は `macros::trigger` の `@trigger!("name") => fn {関数名}::trigger` と書く。購読・読み取り・`after_commit`・配置は macro が属性と行から読む。
- component は `@component!("feature::name") => instance Component` と書く（import は `macros::component` だけ）。entity は `init(Position { x: 1, y: 2 })` と値を書いて component を並べる（`api::entity_spec` の `init`）。フィールドは `i64`・`Bool`・`Float`・`Text` のものを宣言できる。entity の builder も `pub` にすれば登録される。一覧の関数は書かない。

### どこで動くか

恒常 system は、すべての world の active なすべての namespace で起動の候補になる。何もすることがないと分かる namespace では起動しない。

- 行に `query(Q)`・`query_across(Q)` があれば、そのどれかに一致する entity がある namespace で起動する。`query_across` は、同じ world の active な namespace のどれかに一致する entity があれば起動する。行の他の effect（`wait`・`State`・`WorldState`・`spawn`・行動 effect・namespace の操作など）は関係しない。
- 本体が行わない query を起動の条件にするときは、行に `^query(Q)` と書く。`^` は「本体はこれを perform しない」と Tauto に伝える印で、起動の判断は `^` の有無で変わらない。本体が行う query に `^` を付けない（`^query(Q)` と `query(Q)` を並べると Tauto が拒否する）。
- 行に query がなければ、`world_state_get(T)` の項目（`^` 付きでもよい）のどれかの WorldState の cell がある namespace で起動する。
- どこでも起動させたい system は `@system!("name, always")` と書く。
- 自分の world が止まっている間も動かす system は `@system!("name, while_paused")` と書く（[world を止める](#world-を止める)）。
- query も `world_state_get` もなく `always` でもない system は、登録時に拒否される。診断に system 名が出る。

```tauto
pub fn player_cast(): Unit ! {wait, query(Casters), query(Victims), ..., System} { ... }
pub fn clock(): Unit ! {^world_state_get(Season), world_state_get(Ticks), world_state_set(Ticks)} { ... }
```

- 行の `System` は、一回の実行が失敗で終わる道（`entity_not_found`・`component_not_found`・`component_already_exists`・`overflow`・`divzero`）の group である。五つを並べずに `System` と書く。
- 止まっている継続は、この判断と関係なく再開する。判断が決めるのは新しい起動だけである。
- 配置を書いた system は、配置した namespace でだけ起動する。`Primary` は、動く world それぞれの primary を指す。
- `query_in_world`・`sync_world`・`send_to_world` を行に持つ system と trigger は、動く一つの world の namespace を配置に書く。書かなければ登録時に拒否する。相手の world では動かない。こうした system には query が要らず、配置した namespace で毎 tick 起動する。

`wait` を使えば、tick をまたぐ処理も書ける。待機中は世界と他の system が進むが、同じ namespace の同じ登録 system は、その実行が終わるまで新規起動しない。通常の関数呼び出しは、この scheduler による起動とは別である。

`wait` で止まった処理は世界の一部であり、save に含まれ、load で戻り、先読み world への sync でも写る。そのため次のことに気を付ける。

- `wait` のあとは query し直す。`wait` の前に取った `Entity` や値は、その間に消えたり、primary が別の namespace へ移ったりしていても書き換わらない。消えた entity を使うと `entity_not_found` で処理が終わる。
- `wait` をまたいで持てるのは、保存できる値だけである。host が中身を持つ値を持ったまま `wait` すると、その `wait` が実行エラーになる。
- engine やコンパイラーを更新すると、保存した待機中の処理が読めなくなることがある。そのときは処理を捨て、その system を先頭から始め、診断を出す。長い待機は、進み具合を component や `State` にも残しておくとよい。

`save` は、保存した直後と、その保存を load したあとの二回戻る。どちらかは結果で分かる。

```tauto
match perform save(path) {
  Saved => ...
  Loaded => ...
}
```

## 行動 effect との使い分け

| 目的 | 書き方 |
| --- | --- |
| 処理をまとめ、必要なときに呼ぶ | 引数・戻り値が自由な通常の関数。oneshot system に専用属性は不要 |
| schedule から周期的に呼ぶ | 引数なしの関数に `@system!` を付ける |
| 行動そのものに handler・middleware が介入できるようにする | 単一の入力を受け取る関数に `@effect!` を付ける |

例えば `heal(arg)` を行動 effect にすると、生成された effect 操作を handler が受け取り、入力を変更したり、本体の実行を省略したりできる。再開量が許せば、継続を複数回再開することもできる。

通常の関数も内部で effect を使える。その関数自体への介入点を公開するかどうかが、`@effect!` を付ける判断になる。

行動 effect は行動入力、trigger は出来事を引数で受け取る。Query はどちらも本体で取得するので、Query 用の extractor 引数は不要である。

## world の時計

`@world!("feature::name")` の world は main に追従し、main の一 tick ごとに一 step 進む。`@world!(#("feature::name", free))`（保存しないなら `#("feature::name", unsaved, free)`）の world は自走で、main の一 tick ごとに `Thirsty.eure` の `simulation.free-steps-per-tick`（既定 1）step 進む。先読みの world を自走にすれば、main が数 tick 進む間に先読みを終えられる。いつも同じ数だけ進むので、同じ入力からは同じ結果になる（[今の実装](../design/concurrency.md#今の実装時計と一つのスレッド)）。

## 別の world を読む

別の world の component は `query_in_world` で読む。行に `query_in_world(W, T)` を書き、macro がそれを登録の `reads` に並べる。`W` は `@world!` を付けた struct である。

```tauto
@system!(#("look", Placement { namespaces: [named(Ahead::namespace())] })) => fn look::system
pub fn look(): Unit ! { query_in_world(Main, Clocks), world_state_set(Seen) } {
  let main := perform query_in_world(<W: Main, T: Clocks>)
  // main.iter() は query の Rows と同じように使う
}
```

- 相手の world は止まらない。読むのは相手の primary の確定済みの版で、一回の schedule の実行の中ではすべての system が同じ版を見る。
- 別の world の phase の終わりに合わせるなら、第一引数を `PhaseDone(W, P)` にした trigger にする。trigger は発火した時点の版を、`commit` のあとも読み続ける。先頭で `perform commit()` すれば相手を待たせない。
- この system は、配置に書いた namespace の world で動く。配置は必須である。[どこで動くか](#どこで動くか)
- 互いに読み合う・購読し合う world（自分自身を読むことを含む）は登録時に拒否される。

## 別の world を取り込む

`sync_world` は、処理が動く world を別の world の版のコピーにする。読み取りと同じく、行に `sync_world(W)` を書き。

```tauto
@system!(#("catch_up", Placement { namespaces: [named(Ahead::namespace())] })) => fn catch_up::system
pub fn catch_up(): Unit ! {sync_world(Main)} {
  let _synced := perform sync_world(<W: Main>)
}
```

- 取り込みは、処理が動く world のその step の終わりに行う。取り込むのは、その時点の `W` の確定済みの最新の版と、`wait` で止まっている継続である。一つの step に複数あれば、最後のものが残る。
- `W` の phase を購読する `PhaseDone(W, P)` の trigger が `sync_world(W)` すると、取り込むのはその trigger を起動した版（`W` のその tick の phase `P` を終えた版）と、そのときの継続である。適用は自分の world の次の step の始まりで、その step の system が動く前である。先読みを、対象が現れた tick の状態から始めるときに使う。
- 自分の world の以前の内容と継続は、すべての namespace で捨てる。取り込んだ継続は、それぞれ独立に再開する。paused かどうかは変わらない。
- 自分の world のすべての namespace が、`W` の primary の版になる。namespace の数は違ってよい。tick は `W` のものになり、active かどうかの印は自分のものを保つ。取り込んだ後は namespace ごとに独立に進む。
- 継続は `W` の primary で止まっているものを、各 namespace に複製する。`[primary]` に配置した system の継続は自分の primary にだけ置く。
- `W` への読み取りと同じ向きとして扱うので、`W` が自分を読む・購読する構成は登録時に拒否される。

## 別の world へ値を返す

読む側の world から読まれる側の world（先読み world から main など）へ値を返すには、入力 queue を使う。送る側は行に `send_to_world(W, T)` を書き、配置を書く。受け取る側は `world_inbox(T)` で読む。

```tauto
@system!(#("report_ahead", Placement { namespaces: [named(Ahead::namespace())] })) => fn report_ahead::system
pub fn report_ahead(): Unit ! {query(Witnessed), send_to_world(Main, Foreseen)} {
  let _sent := perform send_to_world(<W: Main, T: Foreseen>, Foreseen { id: 3, current: 0, burning: true })
}

@system!("preview_scene") => fn preview_scene::system
pub fn preview_scene(): Unit ! {^query(Scenes), world_inbox(Foreseen)} {
  let arrived := perform world_inbox(<T: Foreseen>)
}
```

- 送った値は、`W` の次の step の始まりに届く。`W` のすべての namespace の system が、その step の間だけ、送った順に読める。次の step では消える。
- `world_inbox` だけでは起動の条件にならない。届く値を読む system も、行の query（例の `^query(Scenes)`）で起動の条件を書く。
- 送り先は、自分が読む・取り込む・購読する world である。逆向きの構成（自分を読む world へ送る）は、互いに読み合う構成と同じく登録時に拒否される。
- 送り先の world が paused なら、値はその world の `while_paused` の system が動く paused な step で届く。そうした system がなければ、再開した step で届く（下の「world を止める」）。

## world を止める

world を止める（paused にする）と、その world の時計は進まず、system も trigger も動かない。止まっている間も動かしたい system と `PhaseDone` の trigger には `while_paused` を付ける。

```tauto
@world!(#("human::plan", unsaved, free, paused)) => fn Plan::world
pub struct Plan {}

@system!("listen, while_paused") => …
pub fn listen(): Unit ! {^query(Ears), world_inbox(Ping)} { … }

@trigger!(#("begin_plan, while_paused", Placement { namespaces: [named(Plan0::namespace())] })) => …
pub fn begin_plan(event: PhaseDone(Main, Decide)): Unit ! {query_in_world(Main, InFlight), sync_world(Main), resume_world} {
  let _synced := perform sync_world(<W: Main>)
  perform resume_world(Plan::world())
}
```

- `pause_world()` は自分が動く world を、`pause_world_of(W::world())` と `resume_world(W::world())` は名前を指した world を止める・再開する。どれも、要求した処理が動く world のその step の終わりに効く。読みの宣言は要らない。
- `@world!` の印 `paused` で、world は止まった状態で始まる。
- `while_paused` は `always` と並べられる（`"name, always, while_paused"`）。止まっている間、その system は main の一 tick に一度、active な namespace ごとに動く。tick は進まず、`wait` の期限も来ず、`PhaseDone` も起きない。
- `while_paused` の `PhaseDone` の trigger は、止まっている自分の world で動く。そこで要求した `sync_world` は次の step の始まりに、`resume_world` はその step の終わりに効くので、取り込んだ状態から再開できる。
- 再開した world は、止めたときの tick から続く。paused の印は save に入る。
- 規則の全体は [paused な world](../design/worlds.md#paused-な-world) にある。
