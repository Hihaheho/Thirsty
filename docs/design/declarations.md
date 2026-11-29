# 作者向けの宣言

[設計の目次へ](../design.md)

## 作者向けの宣言

属性マクロは宣言のそばに置く。作者は登録一覧を手で維持しない。マクロはトップレベルで登録処理を生成し、初回起動と、更新世代の初期化入口の両方で実行できるようにする。順序は初期化の実行順に依存させず、Tauto の schedule 宣言 で指定する。

### component

struct と enum の両方を登録する。enum は値を持つ variant を含む。

```tauto
@component!("health") => instance Component
pub struct Health {
  current: i64,
  maximum: i64,
}

@component!("activity") => instance Component
pub enum Activity {
  Idle,
  Working { remaining: i64 },
}
```

version は属性に書かない。engine が正規化したデータ定義の変化から自動採番する。

### entity と entity template

初期データは Tauto の引数なし関数に書く。`@entity_template!()` は `TemplateSpec` を返す関数を、`@entity!()` は `EntitySpec` を返す関数を登録する。関数は定義値を組み立てる。世界への生成は、engine が有効な定義を合成し、候補の package を検査した後に行う。template は初期値の再利用に使う。

```tauto
@entity_template!()
fn agent(): TemplateSpec {
  TemplateSpec {
    inherits: Nil,
    components: Cons(init(Health { current: 100, maximum: 100 }),
                     Cons(init(Idle), Nil)),
  }
}

@entity!()
fn alice(): EntitySpec {
  EntitySpec {
    definition: TemplateSpec {
      inherits: Cons(agent::template, Nil),
      components: Cons(init(Working { remaining: 3 }), Nil),
    },
    update: KeepDirty,
  }
}
```

`survival` tote ではこの例の登録 ID は `survival::agent` と `survival::alice` になる。引数を省略すると関数の ident 全体をローカル ID に使う。`alice_entity` の末尾もそのまま残る。`@entity!("alice") fn protagonist() ...` と書けば同じ ID を維持して関数を改名できる。template にも同じ規則を使う。完全修飾 ID はそのまま使う。例えば fire tote の `@entity!("body::player")` は、既存の player に component を足す定義片を表す。登録元の tote と対象 ID は区別する。

```tauto
struct TemplateSpec {
  inherits: List(TemplateRef),
  components: List(ComponentInit),
}

struct EntitySpec {
  definition: TemplateSpec,
  update: UpdatePolicy,
}
```

- `TemplateRef` は template 宣言が公開する型付き参照である。例の `agent::template` は登録 ID を指す。entity と template はそれぞれ自分の ID を持つ。
- `ComponentInit` は登録された component 型とその型の値を対にし、component・field の更新方針も保持できる。例えば `Health::init` の引数型は `Health` であり、`Activity` の値を渡すと呼び出し位置で型エラーになる。異なる tote の型を同じリストに追加できる。型を隠す内部表現と方針指定の補助 API は実装時に検証する。
- `inherits` は親を記述順に保持し、`components` はこの宣言自身の初期値だけを保持する。複数段・複数 tote の継承を許す。親を順に重ね、最後に自身を重ねる。同じ component は値全体を上書きする。例の alice は HP 100 と Working を持ち、alice 側の Working を消すと親の Idle に戻る。
- Tauto は各関数の戻り型、component のフィールド・variant・値を検査する。engine は候補の registry で参照先、継承の循環、定義片の整合性、合成結果を検査する。不正な候補は診断して旧世代を維持する。合成後の定義と稼働中の世界の同期は[更新方針](persistence.md)に従う。

#### tote 間の定義片

初期版では、別 tote の定義片から同じ entity に異なる component を追加できる。複数の定義片が同じ component を指定したら、候補の登録を拒否し、双方の宣言位置を示す。親 template からの継承には前述の明示順を使う。既存個体の値の変更・削除は `ToteLoaded` の trigger が通常の mutation で行う。

### 行動 effect

`@effect!` は、一回の呼び出しを囲む関数と、本物の effect を生成する。作者が書く関数は行動入力の単一型を引数に取る。Query は本体で effect を使って取得し、extractor 引数は設けない。

```tauto
pub def HealthTargets(): Type := {
  entity: Entity,
  health: &Health,
}

pub struct HealArg {
  entity: Entity,
}

@effect!("heal") => replace fn heal
pub fn heal(arg: HealArg): Unit ! {
  query(HealthTargets()),
  System,
  update(Health),
} {
  let healths := perform query(<T: HealthTargets()>)
  let target := healths.get(arg.entity)
  perform update(
    target.entity,
    Health { current: target.health.current + 1, maximum: target.health.maximum },
  )
}
```

この本体が行動の既定実装になる。初期実装ではこれを使う。以下の entrypoint による override は将来の拡張とする。

override を導入する場合、別の tote は代替 handler を Tauto の値として公開できる。どれをゲーム全体で使うかは game entrypoint の Tauto コードで effect ごとに明示する。指定がなければ既定実装を使う。Mod の import、ロード順、依存グラフは handler を選択しない。同じ構成で同じ effect に複数の override を指定したら、競合する登録を示して構成を拒否する。

entrypoint の選択はゲーム全体の handler 環境を構成する。その内側で明示的に同じ操作を `handle` すれば、実行地点を囲む最も近い該当 handler が受ける。再開は捕捉した継続へ値を渡す操作であり、外側の handler の自動呼び出しではない。再開量は effect の宣言に従う。

別の処理からの起動は通常の関数呼び出しである。

```tauto
heal(HealArg { entity: arg.target })
```

展開の骨子は次である。

```tauto
enum HealExecution {
  Execute(arg: HealArg),
  Ret(ret: Unit),
}

pub(handle) effect heal(arg: HealArg): HealExecution resume <=1
```

handler が `Execute` で入力を返すと、関数側が元の本体を実行する。`Ret` はその値で戻り、本体は実行しない。本体は handler arm の中へ移さない。本体から呼ぶ effect は、通常の行規則で外側へ伝播する。

ゲーム effect は、マクロ生成 module 内の `pub(handle) effect` として再公開する。直接の `perform` は拒否し、行への記載と `handle` は許す。module と `pub(handle)` は Tauto の仕様に従う。

行動 effect の名前には、engine が自分で答える operation（`wait`・`commit`・`sync_world`・`send_to_world`・`world_inbox`・`present_frame`・`pause_world`・namespace の操作など）を使えない。使うと登録を拒否する。`present_frame(T)` は描画の world が host へフレームを渡す operation である（[world](worlds.md#描画はコンテンツ)）。

再開量の既定は `resume <=1` である。複数回再開する effect は属性で `ω` を明示する。数えるのは呼び出し側の継続を何回再開できるかであり、handler 内の処理回数ではない。

### oneshot system と恒常 system

oneshot system は、必要なときに呼ぶ通常の Tauto 関数である。引数と戻り値は自由に定義でき、専用の属性や登録は必要ない。Query などの依存は本体で effect を通じて取得し、必要な行は呼び出し元へ伝播する。

恒常 system は引数なしの関数に `@system!` を付けて登録し、schedule から起動する。引数を取る oneshot system は、その関数の本体から必要な入力を渡して呼べる。通常の関数呼び出しでは、呼び出し元の namespace と transaction に参加し、別のスケジュール実行や transaction を開始しない。行動自体への handler・middleware の介入点を公開する場合は `@effect!` を使う。

```tauto
@system!("recover") => fn recover::system
pub fn recover(): Unit ! {
  query(HealthTargets()),
} {
  let targets := perform query(<T: HealthTargets()>)
  // targets を使って処理する
}
```

実行レベルは書かない。すべての実行は snapshot で動く。[実行は snapshot で動く](runtime.md#実行は-snapshot-で動く)

どの world・namespace で起動するかは、行の `query` の項目（なければ `world_state_get` の項目）と archetype から決まる。本体が行わない query を条件にするときは `^query(Q)` と書く。`^` は Tauto に perform しないことを伝える印で、判断には関係しない。どこでも起動する system は `@system!("name, always")` と書く。`@system!` は行の `query`・`query_across` の項目を、登録の中の呼ばれない closure で perform し、engine はその operation の具体的な行の型から起動の条件を作る。`world_state_get` の項目と `always` は登録の `runs` に書く。生成物の一覧と配置の書き方は [MOD に置くとき](../users-guide/systems.md#mod-に置くとき) にある。[配置](namespaces.md#配置と-primary_only)

system は world 内で登録 ID ごとに singleton である。`wait` 中も同じインスタンスを維持し、次の周期が来ても新規起動しない。再開が周期と重なった tick も、再開だけを行う。trigger と effect は発火・呼び出しごとに別インスタンスであり、前の実行が `wait` 中でも別の発火を受け付ける。並列に走れるかはアクセス競合と schedule に従う。

### trigger

`@trigger!` の引数は、発火時に渡される出来事である。世界の Query は行に書き、本体で `perform query` する。条件の成否だけの判定関数は分けない。追加の判断は本体に書く。

```tauto
@trigger!("on_burning_added") => fn on_burning_added::trigger
pub fn on_burning_added(
  trigger: Added(Burning),
): Unit ! { query(HealthTargets()) } {
  let targets := perform query(<T: HealthTargets()>)
  // 出来事と targets に応じて反応する
}
```

trigger は entity の生成・消滅、component の追加・更新・削除、tote のロード、別の world の phase の完了を購読する。行動の引数や結果を観測する処理は、その handler の middleware に書く。

ロード通知の出来事型は `api::world` の `ToteLoaded` で、field `tote` に通知対象の tote 名を持つ。名前は登録 ID と同じ形（package `fire/systems` なら `fire.systems`）である。任意の tote の trigger がこの型を受け取り、本体で `tote` を見て自分の tote か判断する。新規 world の初期化時とセーブの load 成功時に、有効な各 tote について一度ずつ通知する。定義の合成・初期配置または保存値の復元と必要な migration を終えた world で、通常の tick を始める前に通知する。稼働中に tote を新たに追加した場合も、登録と適用に成功した tote について通知する。既に有効な tote のコード編集だけでは再通知しない。

Mod が既存 entity の component を変更・削除したい場合は、この trigger で対象を query し、通常の mutation を使う。処理間の順序には通常の trigger schedule を使う。この world で一度だけ適用したい処理は、Mod が用途ごとに `WorldState` に印を持ち、変更と印を同じ transaction で確定する。

ロードの出来事はその世界をロードするたびに届ける。世界ごとに一度だけ適用したい変更は、Mod が用途別の `WorldState` に適用済みの印を持つ。trigger は未適用の場合に変更を行い、同じ transaction で印を記録する。次回ロード時は、そのセーブに保存された印で判定する。

| query | 渡すもの |
| --- | --- |
| `Added(A)` | その集約範囲で A が追加された entity の一覧 |
| `Added(A) ∧ Added(B)` | 同じ tick の二つの一覧。両方に対象があれば一度渡す。entity は別でもよい |
| `Added(A × B)` | 同じ entity に A と B が追加された一覧 |
| `PhaseDone(W, P)` | world W が phase P を終えた tick の W の版 |

entity・component の出来事型は `api::world` の `Spawned`・`Despawned`・`Added(C)`・`Removed(C)`・`Updated(C)`・`Added(A × B)` と、二つを組み合わせる `And(L, R)`（`∧` にあたる）・`Or(L, R)` である。前の五つは `entities: List(Entity)` を持ち、`Updated(C)` と `Removed(C)` はさらに `before: List(Before(C))` を持つ（「前の値」）。`And` は `left`・`right` に両側の値を持ち、`Or` は `left: Option(L)`・`right: Option(R)` を持つ（「Or」）。engine は trigger の第一引数の型から購読を読むので、`PhaseDone` 以外の出来事型には購読の関数を作らない。データの trigger は実行中の namespace の出来事に反応し、配置がなければ、出来事が起きたすべての world と有効な namespace で動く。出来事そのものが起動の条件であり、query の項目は要らない。配置を書けば、その namespace に限る。

各 namespace の各 tick で、trigger ごとに未配信の出来事を保持する。system が終了または `wait` に達した時点で、それまでに同じ tick の先行する判定地点から残った材料に、その system が新しく持ち込んだ材料を加える。通常の関数や行動 effect の呼び出しと復帰、明示的な `commit()` は判定地点を作らない。並行する system の判定地点は scheduler の論理順で評価する。

新しい材料で条件が成立した trigger を、その判定地点につき一度だけ起動する。一覧内の entity は重複を除き、AND の組ごとの直積は作らない。発火に使った各一覧をその trigger について消費する。他の trigger の材料は残る。例えば別々の system が A、B を追加すれば、後者の終了時に `Added(A) ∧ Added(B)` が一度発火する。さらに B だけが追加されても、消費済みの A では再発火しない。未成立の材料は tick の終了時に破棄する。

条件を成立させた判定地点の実行が発火元になる。発火した trigger 自身が生じさせた出来事も、その終了・待機で同じ規則により処理し、連鎖を深さ優先にする。trigger の呼び出し自体は出来事にしない。発火・材料の消費・独立開始の予約は発火元の transaction に参加する。retry は未確定の試行だけを取り消し、以前の明示 commit で確定した出来事は一度だけ使う。

#### 前の値

`Updated(C)` と `Removed(C)` は、entity ごとに C の変更前の値を渡す。

```tauto
pub(open) struct Before(C: Shared) { entity: Entity, value: &C }
pub(open) struct Updated(C: Shared) { entities: List(Entity), before: List(Before(C)) }
pub(open) struct Removed(C: Shared) { entities: List(Entity), before: List(Before(C)) }
```

- `before` は `entities` と同じ順に、一つの entity につき一つ並ぶ。今の値は、trigger が`get` で読む。`inherit` の trigger は発火元の区間の中で読むので、その区間の変更を含む。
- 前の値は、その namespace の一つ前の判定地点での値である。言い換えると、この出来事が知らせる変更のうち最も早いものの直前の値である。一つの実行が判定地点までに同じ C を何度更新・削除しても、渡すのは最初の変更の前の値（trigger が前に見た値）で、途中の値は渡さない。そのため `Updated(C)` と `Removed(C)` は、更新と削除の両方をその C の材料として持つ。例えば同じ実行が A を 1 → 10 → 20 と更新して判定地点に達すれば、`before` は 1 である。続く実行が A を外せば、`Removed(A)` の `before` は 20 である。
- 同じ判定地点までに C を足した entity では、まだどの判定地点も C を見ていない。その entity の前の値は、足した後で最初に変える直前の値（足した値）である。索引のように「前の鍵から外す」処理では、入っていない鍵から外すことになり、何も変わらない。
- `despawn` はその entity のすべての component を外すので、持っていた各 C について `Removed(C)` になり、`before` に消える直前の値を渡す。`Despawned` は entity だけを渡す。
- 連鎖（`inherit`）では、子の trigger の判定地点は親の trigger の終わりである。親の trigger が C を変えると、子に渡る前の値は、親が呼ばれた判定地点の時点の値（親が `get` で読めた値）である。
- 前の値は、変更を記録する transaction の記録（journal）と、判定地点の間の材料が持つ。その変更を材料に持つ trigger がすべて発火して材料を消費すれば、engine は前の値を捨てる。成立しないまま残った材料は、ほかの材料と同じく tick の終わりに捨てる。値は共有されるので、写しは作らない。

#### Or

一つの trigger は、第一引数の型に `Or(L, R)` を書いて二つの出来事を購読できる。三つ以上は入れ子にする（`Or(A, Or(B, C))`）。`L`・`R` は、データの出来事型（`Spawned`・`Despawned`・`Added`・`Removed`・`Updated`・`And`・`Or`）である。`PhaseDone` は含められない。

```tauto
@trigger!("cells_changed") => fn cells_changed::trigger
pub fn cells_changed(event: Or(Added(Position), Or(Updated(Position), Removed(Position)))): Unit ! { ... } {
  let moved := match event.right { Some(o) => o.left, None => None }
  ...
}
```

- 判定地点で片方でも成立すれば一度だけ起動する。成立した側は `Some`、しなかった側は `None` である。両方が成立すれば、一度の呼び出しで両方を `Some` で受け取る。
- 起動の条件・材料の消費・配置・`inherit`/`after_commit`・順序・連鎖の予算は、一つの trigger として扱う。成立した側の材料だけを消費し、別々に書いた trigger と同じく、成立しなかった側の材料は残る。別々に書いた trigger との違いは、同じ判定地点で両側が成立したときに呼び出しが一回になることだけである。

#### 宣言した entity の出来事

`@entity!` の宣言（`EntitySpec`）を世界に置くことは、一つの実行として扱う。engine は、置いたことで生じた出来事（新しい entity の `Spawned` と、各 component の `Added(C)`。宣言を変えて install し直した場合は `Updated(C)`・`Removed(C)`・`Despawned` も）を、その実行の判定地点として trigger に渡す。宣言は main の primary に置くので、この判定地点も main の primary にあり、そこに置かれた trigger が動く。判定地点は main の次の tick の前、`ToteLoaded` より先である。

| 経路 | 出来事 |
| --- | --- |
| 新しい world の開始（`new_engine`）で宣言を置く | 置いた entity と component の出来事を一度渡す |
| 稼働中の install（MOD の追加・宣言の変更、`reload_engine`） | 宣言を置き直して変わった分だけを渡す。変わらない宣言は何も起こさない |
| `ToteLoaded` などの trigger や system の `spawn`・`insert` | 通常の実行なので、その判定地点で渡す |
| save の load | 渡さない。保存された世界は、それまでに trigger が作ったもの（索引の WorldState を含む）をすでに含む |
| sync（world の写し）と namespace の分岐 | 渡さない。WorldState も一緒に写るので、索引も写る。索引は entity の ID を持ち、引く側が `place_here` で自分の namespace の `Entity` に作り直すので、写した先でも正しい |

宣言を置く処理そのものは trigger の前に確定している。そこで起きる trigger は、宣言を置いた後の世界を読み、自分の transaction で書く。

trigger が発火元に参加するか、独立して開始するかは、登録上の選択である。既定は `inherit` とする。独立開始は、属性の名前の後に `after_commit` を書いて `@trigger!("on_impact, after_commit")` と指定する。macro は登録の `after_commit` に印を付け、engine はそれを export から読む。`PhaseDone` の trigger はもともと自身の transaction で動くので、`after_commit` を書くと登録を拒否する。

同じ world の `inherit` の trigger では、`inherit` と `commit` effect は排他である。候補の registry で各 trigger の実効 effect 行を検査し、`inherit` の trigger が直接または呼び出し先を通じて現在の区間の commit を要求すれば登録を拒否する。`wait` も現在の区間を commit するため、この検査の対象になる。独立開始の trigger は自身の区間で `commit` と `wait` を使える。発火元が途中で `commit` して、その境界で `inherit` trigger を起動することは許す。

| 実行境界 | 意味 |
| --- | --- |
| `inherit` | 発火元の終了処理として、commit 前に、発火元と同じ snapshot と log で走る。trigger のアクセス集合は発火元のものに含める |
| 独立開始 | 発火元の commit 成功後に、自身の実行として開始する。発火元が失敗したら起動しない |

`after_commit` の trigger は、発火元の判定地点で発火が決まると予約され、その一つの連鎖の予算から一回分を消費する。発火元の transaction が publish された後（終了なら commit の後、`wait` なら待機の確定の後）に、予約の順に、発火元と同じ namespace で一つずつ自身の transaction で起動する。発火元の連鎖が予算を超えて破棄されたり、発火元が失敗したりした場合は、予約ごと捨てて起動しない。起動した trigger は残りの予算を引き継ぎ、自身の終了・`wait` を判定地点として、自身が持ち込んだ出来事を同じ規則で処理する。失敗した trigger は自身の transaction だけを失い、engine はその名前と理由を診断に加え、world は進む。

例えば、ゲームが火球の着弾を Impact component を持つ entity の生成で表せば、音を担当する tote は独立開始の `@trigger!` でその生成を購読し、爆発音を鳴らす。発火元が競合で retry されても、失敗した試行の命中で音は鳴らない。画面演出も同じ命中を購読できる。

例えば命中の commit で消滅と演出の独立 trigger が順序指定なしで同時に起動可能になれば、消滅の worker が先に処理を終えても、演出 trigger は命中直後の敵の位置を読める。schedule に「消滅 → 演出」と指定すれば、演出は消滅の commit 後の版から始まる。`inherit` の trigger は発火元と同じ区間に参加し、そこまでにその区間が行った変更も見る。[snapshot の起点](runtime.md#scheduler-との関係)

発火した trigger の連鎖は、遅延評価のない関数呼び出しと同じく深さ優先で実行する。A が B、C をこの順に起動し、B が D を発火させたら、実行順は A → B → D → C である。D がさらに起動する trigger にも同じ規則を適用する。独立開始には発火元の commit 成功が必要であり、`wait` に達した実行は現在の区間を確定して後続を解放する。
`inherit` は非 `inherit` より前、という順序を engine が固定する。逆向きを schedule に書くと、起動後ではなく指定側のエラーになる。複数ファイルを経由する逆向きも拒否する。順序は実際に発火する処理に適用し、未発火の trigger を待たせない。

同じ出来事の材料を同じ trigger に繰り返し渡すことはしない。trigger が新しい変更を起こした場合の再発火は許す。一つの発火元から続く連鎖には実行予算を設け、子へ引き継ぐ。commit や独立 trigger の開始では予算をリセットしない。超過時は進行中の transaction の未 commit 変更を破棄し、連鎖を止めて診断する。engine の予算は一つの発火元につき 64 回の起動である。`wait` に達した判定地点で超過した実行は、待機せずに終わる。すでに commit した変更は戻さない。

#### 別の world の phase の完了

出来事型 `PhaseDone(W, P)` は、別の world がその phase を終えたことを表す。`W` は `@world!` を付けた struct、`P` は phase の名前の marker 型である。出来事の値は中身を持たない。engine はその tick でその phase を終えた時点の相手の world の版を固定し、trigger の本体はこの版を `query_in_world` で読む。[world](worlds.md#別の-world-の-phase-を購読する)

```tauto
@trigger!("collect") => fn collect::trigger
pub fn collect(
  trigger: PhaseDone(Main, Last),
): Unit ! { query_in_world(Main, BurningView), update(Flame) } {
  // main のこの tick の版を読み、自分の world へ書き込む
}
```

- 購読は登録時に固定する。`@trigger!` は登録の `subscription` に購読を書く。相手の各 tick のその phase の完了ごとに一度起動するので、tick を取りこぼさない。
- `PhaseDone` は `∧` で組み合わせられない。world が違うと時計が違い、「同じ tick」を定義できないためである。`PhaseDone` を含む `∧` は、`@trigger!` がコンパイルエラーにする。複数の world に合わせたい trigger は、一つの world の `PhaseDone` を購読し、他の world は `query_in_world` で読む。
- world をまたぐ出来事型は `PhaseDone` だけである。

trigger は監視対象を止める。`inherit` の trigger は発火元の終了処理であり、発火元はそれが終わるまで先へ進まない。world をまたぐ trigger では、相手の world はその trigger の実行が最初に commit するまで、その phase の先へ進まない。最初の commit は、明示的な `commit()`、`wait`、実行の終了のいずれかである。

- 本体の先頭で `perform commit()` すれば、相手を止めない。
- 軽い処理のあとで commit すれば、その処理の間だけ止め、重い処理は相手が進む間に行う。
- commit しなければ、終了まで止める。
- 渡された版は不変であり、commit のあとも、その実行が終わるまで読める。

world をまたぐ trigger は自分の world へ書き込むので、自分の transaction を持つ。相手を止めることは同じ world の `inherit` と共通だが、発火元と一緒に確定・巻き戻すことはしない。trigger が失敗または retry しても相手の tick は巻き戻らず、相手は待つだけである。そのため「`inherit` と `commit` は排他」は world をまたぐ trigger には適用せず、`commit` と `wait` を使える。

- 発火ごとに別インスタンスである。commit のあとの処理が相手の一 tick より長くかかれば、実行は重なって増える。engine はこれを止めず、重なりの数を診断に出す。
- 行に `commit` があれば、登録時に早く手放す trigger と分かる。なければ終了まで止める。保持時間の計測と world ごとの上限はこの区別を使う。
- paused な world の trigger は、`while_paused` を付けたものだけが起動する（[paused な world](worlds.md#paused-な-world)）。
- 購読と読み取りの向きは一方向である。[向きと入力の queue](worlds.md#向きと入力の-queue)

### middleware

`@middleware!` は、対象 effect の一回の呼び出しを囲む。内部は本物の handler と継続であり、結果型はその呼び出しの戻り値に固定する。呼び出し元の残りまでは囲まない。

```tauto
@middleware!(heal)
fn log_heal(
  arg: HealArg,
  k: (HealExecution) -> Unit ! e,
): Unit ! { /* handler と継続の行 */ } {
}
```

`<=1` は一度だけ再開するか、再開せず結果を返す。`ω` は複数回再開できる。戻った結果の観測と変更はどちらでもできる。`Ret` は本体を省略して正常に戻る意味であり、親の行動全体の中断ではない。

実行は一列のチェーンである。リストの先頭が最も外側で、後処理は逆順になる。同じ操作の handler を並べただけでは全員を通らないため、後続へ委譲して結果を戻す処理を生成する。順序制約は schedule の tree で指定し、複数ファイルを合成する。記載のない middleware も自動登録されて参加する。同順位は登録順とする。同じ登録 ID の更新は位置を維持し、新しい ID は末尾に加える。

### mutation

component の変更は三つの effect に分ける。`update` は既存値の置換であり、欠落を追加で埋めない。

| effect | 対象がある | 対象がない |
| --- | --- | --- |
| `insert` | `component_already_exists` | 追加する |
| `update` | 値を置き換える | `component_not_found` |
| `remove` | 削除する | `component_not_found` |

entity がなければ `entity_not_found` である。失敗した操作はその変更を行わず、それ以前の mutation は巻き戻さない。成功した追加・更新・削除は、対応する lifecycle の出来事になる。

system の一回の実行が失敗で終わる道は、`api::world` の effect の group `System` にまとめてある。`entity_not_found`・`component_not_found`・`component_already_exists` と、算術の `overflow`・`divzero` である。コンテンツの行は、この五つを並べずに `System` と書く。

entity を実行中に作る・消すのは `spawn` と `despawn` である。

```tauto
pub(open) effect spawn(): Entity
pub(open) effect despawn(entity: Entity): Unit ! { entity_not_found }
```

- `perform spawn()` は、実行中の namespace に component を持たない entity を作り、その `Entity` を返す。初期の component は、同じ transaction で続けて `insert` する。commit 前でも、同じ transaction の query には現れる。
- `perform despawn(entity)` は、entity をすべての component ごと消す。以後その `Entity` への操作は `entity_not_found` である。
- `spawn` は `Spawned`、`despawn` は `Despawned` の出来事になる。`despawn` は、消した entity が持っていた component ごとの `Removed` も出す。
- 新しい ID は namespace の割当の続きから取り、消した entity の ID を別個体に渡さない。
- `spawn`・`despawn` は起動の判断に加えない。`spawn` だけで entity を作る system も、起動の条件を行の query（`^query(Q)` でもよい）か `always` で書く。[配置](namespaces.md#配置と-primary_only)
- entity 宣言から作る entity と違い、`spawn` で作った entity は宣言の key を持たず、定義の更新（`KeepDirty` など）の対象にならない。

### Query

`perform query(<T: T>)` は、現在の namespace と transaction に結び付いた `Query(T)` を返す。関数の途中や条件分岐、補助関数内でも取得できる。`Query` は一致するすべての entity を走査する窓口であり、持つ操作は `iter` だけである。一つの entity を引くには、別の effect `get` を使う（[一つの entity を引く](#一つの-entity-を引く)）。

#### 行の型の書き方

行の型は三通りに書ける。どれも `query`・`query_across`・`query_in_world`・`get` で使える。型引数は名前付きで指定し、値引数は渡さない。

| 書き方 | 宣言 | 使う側 |
| --- | --- | --- |
| 名前付きの struct | `pub(open) struct Vitals { health: &Health, fire: &Fire }` | `query(Vitals)`、`perform query(<T: Vitals>)` |
| その場に書く record | なし | `query({ health: &Health, fire: &Fire })`、`perform query(<T: { health: &Health, fire: &Fire }>)` |
| record に名前を付ける `def` | `pub def Vitals(): Type := { health: &Health, fire: &Fire }` | `query(Vitals())`、`perform query(<T: Vitals()>)` |

- record は field 名の集合で決まる struct である。別々の場所に書いた同じ record は一つの型であり、同じ query を共有する。field の順は関係ない。`pub(open)` は要らない。
- 長い行の型には名前（struct か `def`）を付ける。

**今の実装。** 三つの書き方は、`query`・`query_across`・`query_in_world`・`get` の実行と起動の判断で、同じ経路を通る。実行は perform の箇所の具体的な結果の型（`Rows(T)` など）から行の計画を作る。起動の判断には、`@system!` が行の `query(T)`・`query_across(T)` の項目（`^` の付いたものも）を、登録の関数の中の呼ばれない closure で `perform query(<T: …>)` と書き写したものを使う。Tauto はその operation を具体的な行の型で宣言するので（record は `$"query@@record.fire.health(&Fire,&Health)"(): Rows($"@record.fire.health"(&Fire, &Health))` のようになる）、engine はその型から実行と同じ計画を作り、その filter で起動を決める（`src/starts.taut`）。macro は型を名前で読まないので、`def` を見通せなくても困らない。行の型の data 定義は record では generic（field の型が型変数）なので、namespace 間での実行の共有の判定も、使う側の型引数を当てはめた field で行う。

補助関数の引数の型には、`def` ではなく record をそのまま書く。行・`perform` の型引数・`get` に書いた `def` は展開される。

```tauto
pub(open) struct Flocks {
  entity: Entity,
  position: &Position,
  velocity: &Velocity,
  neighborhood: &Neighborhood,
}

@system!("steer") => fn steer::system
pub fn steer(): Unit ! { query(Flocks) } {
  let flocks := perform query(<T: Flocks>)
  for boid in flocks.iter() {
    // 操舵の計算と更新をここに書き、必要な effect を行に加える。
  }
}
```

関数の行には `query(T)` が現れる。未実行の分岐も含む読み取りの可能性は scheduler の事前判定に使い、`speculative` と `speculative-unordered` の実行では、実際に行った query と一致した archetype を commit 時の照合に使う（行ごとの記録はしない。[読んだ集合と書いた集合](runtime.md#読んだ集合と書いた集合)）。参照の寿命と有限 Iterator の契約は、取得を effect にしても変わらない。

```tauto
pub(open) struct Targets {
  entity: Entity,
  health: &Health,
  armor: Option(&Armor),
  burning: Has(Burning),
  poisoned: Has(Poisoned),
  _filter: Without(Dead) × (With(Burning) | With(Poisoned)),
}

// この取得を行う関数の行には query(Targets) を書く。
let targets := perform query(<T: Targets>)
```

| 要素 | 意味 |
| --- | --- |
| `&T` | その component を持つ entity に一致し、共有参照を返す |
| `Option(&T)` | 有無では絞らず、あれば `Some`、なければ `None` |
| `Entity` | 一致した entity 自体。絞り込み条件にはしない |
| `With(T)` / `Without(T)` | 存在 / 不在。一致すれば空の値 |
| `Has(T)` | 有無では絞らず、Bool へ coerce できる存在値を返す |
| レコードと積 | すべての条件を満たす AND |
| `A \| B` | どちらかに一致。先に成功した枝の値を一つ返す。両方持っていても entity は一度 |
| `Or(A, B)` | 両方を判定し `Left` / `Right` / `Both` を返す。両方不一致なら query 不一致。`Neither` は作らない |

`_filter` は予約名ではない。union の枝の選択は query の検査順であり、並列実行の競争にはしない。左側を優先できるかは、Tauto の union が記述順を保持するかに合わせて検証する。`Has` を条件式で Bool として使えるかは compiler で確認する。

`Query` は有限 `Iterator` の `IntoIterator` を実装する。`for` は有限 for の仕様に従い、走査そのものを理由に `div` を要求しない。

- `iter()` は開始時に、一致する archetype を順にたどり、各 archetype 内の格納順で候補 entity の ID 一覧を固定する。
- 同じ初期状態から、挿入・削除・component の変更による archetype 間の移動を同じ論理順で適用すれば、複数の archetype にまたがる場合も同じ順で走査できることを保証する。
- 次の要素を返すときに、その時点の状態で条件を確認する。
- 削除済み、または必須 component がなくなった候補はスキップする。
- 走査開始後に生まれた entity や、新たに条件を満たした entity は、その走査に加えない。
- 取得済みの参照は取得時の値を指し続ける。取り直すと、その時点の値を読む。

component の参照の借用元は source であり、進行状態や一時バッファではない。

#### 一つの entity を引く

```tauto
pub(open) effect get<T: Shared>(entity: Entity): T ! { entity_not_found, component_not_found }
```

`perform get(<T: Vitals>, e)` は、`e` の一行を `T` の形で返す。`T` は `query` と同じ行の型である（`&C`、`Option(&C)`、`entity: Entity`、filter の field）。

- `Option(&C)` の component がなければ `None` を返す。失敗ではない。
- 必須の component がなければ `component_not_found`、entity がなければ `entity_not_found` になる。
- `get` は、system をどこで起動するかの判断に加わらない（`spawn`・`update` と同じ）。`get` だけを使う system には、query のない system と同じく別の起動の条件が要る。
- 読んだ集合は（`e`、`T` が名前に持つ各 component）と、`e` とそれらの component の有無である（[読んだ集合と書いた集合](runtime.md#読んだ集合と書いた集合)）。
- 別の namespace・world の entity を引く変種（`get_across`、`get_in_world`）は未確定である。

**今の実装。** `get` は名前付きの struct の行で動く（`cases/get.taut`）。entity は、実行中の world と namespace のものに限る。別の world・namespace の entity を渡すと、mutation と同じく実行の失敗になる。`Rows(T)` と `WorldRows(W, T)` は `iter` だけを持ち、query の結果から一つの entity を引く方法はない。`cells`、`fixtures/lookup`、[索引](../users-guide/indexes.md) の例は `get` で引く。

`perform query_across(<T: T>)` は、同じ world の primary を含む active な namespace を横断する `Query(T)` を返す。行には `query_across(T)` を書く。inactive な namespace は対象外である。別の world を読むには `query_in_world` を使う。`perform query_in_world(<W: W, T: T>)` は、world `W` の primary の固定した版を読む `WorldRows(W, T)` を返し、行には `query_in_world(W, T)` を書く。[他の world を読む](worlds.md#他の-world-を読む)filter と Iterator は `query` と共通である。取得元は `entity.namespace` で識別する。

```tauto
struct Entity {
  id: i64,
  world: Text,
  namespace: WorldNamespace,
}
struct Place { world: Text, namespace: WorldNamespace }
```

`Entity` は namespace に加えて、属する world も識別する（`world` は world の ID、main は `"main"`）。engine が渡す entity（query の行・`spawn`・出来事・`query_in_world` の行）は、それが住む world と namespace を持つ。`insert`・`update`・`remove`・`despawn`・`get` に別の world の entity を渡すと、別の namespace の entity と同じく実行の失敗になる。

- sync と namespace の分岐は同じ id のまま写す。component に入れた `Entity` は写した後も元の world と namespace を指すので、写した先で使うときは `Entity::at(&e, &place)` で「この場所の同じ entity」にする。`place` は `Entity::place(&row.entity)` か `place_here()` で得る。
- `Entity::same(&a, &b)` は、住む場所によらず同じ entity か（id が等しいか）を返す。
- `place_here()` は処理が動く world と namespace（`Place`）を返す。索引のように id だけを持つ値からは `Place::entity(&here, id)` で entity を作る。前の `namespace_here()` は、namespace だけでは entity を作れなくなったので `place_here()` に置き換えた。
- 保存・`--dump`・save の中でも `Entity::Mk(id=…, world=…, namespace=…)` の形になる。

#### 値で引く索引は content が持つ

engine は値による検索を持たない。ある component の値で entity を引きたい MOD は、索引を自分の状態として持つ。索引は `WorldState` の値（`Ordmap`）であり、その component の `Or(Added(C), Or(Updated(C), Removed(C)))` を購読する一つの `inherit` trigger が、発火元の区間の中で更新する。前の値（`before`）で古い鍵から外し、今の行で新しい鍵へ入れるので、逆引きの表は要らない。despawn は `Removed(C)` になり、宣言した entity も `Added(C)` を起こすので、読み込みのたびに作り直す trigger も要らない（「宣言した entity の出来事」）。WorldState・trigger・検索は、その component を持つ MOD が普通の宣言として手で書く。索引のための共通の tote やマクロは置かない。鍵の型（位置なら `i64 × i64`、持ち主なら entity の ID）と引き方、同じ実行の中での見え方は MOD ごとに違い、一つの形に合わせると、どの MOD にも合わない制限（鍵の型・完全一致だけ・WorldState だけ）が残るからである。書き方と規則は [索引](../users-guide/indexes.md) にある。

- 索引は entity ID を持ち、`Entity` を持たない。sync と namespace の分岐は WorldState を別の namespace へ写すので、検索は自分の namespace（`place_here`）で entity を作り直す。
- 検索は、鍵が今もその値である entity だけを返す（実行中の transaction で `get` を通して確かめる）。同じ実行の中で消した・鍵を変えた entity は見つからない。
- 同じ実行の中で足した・その鍵へ移した entity は、その実行の判断点（終わりか `wait`）で trigger が走るまで索引にない。その実行が自分の変更を検索に含めるには、手元の索引の写しにそれを入れて持ち回る（cells の `Cells::put`）。engine はこれを自動ではしない。
- 索引は普通の WorldState なので、保存・読み込み・sync・分岐で他の状態と一緒に動く。版と競合の規則も WorldState のものである（索引を変える実行どうしは、その cell の書き込みで競合する）。

同じ namespace で despawn 済みの `Entity` が後から生成した別個体を指すことはない。内部スロットを再利用しても、この識別を維持する。古い参照による mutation は `entity_not_found` になる。

同じ `EntityId` が primary と別の namespace にあれば、別の `Entity` として返す。同じ world の namespace は常に同じ tick にある。別の world と比較したい時点は、利用者が component に持たせる。
