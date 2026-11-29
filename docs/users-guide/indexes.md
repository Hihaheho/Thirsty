# 索引

ある component の値で entity を引くとき（この cell にあるもの、この人の候補）は、全件を走査せず、MOD が持つ索引から引く。engine は値による検索を持たず、索引のための tote やマクロもない。索引は、その component を持つ MOD が手で書く普通の宣言である（[設計](../design/declarations.md#値で引く索引は-content-が持つ)）。

- 索引を持つ `WorldState`。中身（`Ordmap`、または cells の固定の二分割の木のような手書きの木）と鍵の型は MOD が決める（位置なら `i64 × i64`、持ち主なら entity の ID の `i64`）。
- その component の `Or(Added(C), Or(Updated(C), Removed(C)))` を購読する、一つの普通の `@trigger!`（`inherit`）。
- 引く関数。

MOD どうしで同じような数十行が重なるが、共通の tote にまとめない。鍵の型・引き方・同じ実行の中での見え方は、MOD ごとに要るものだけを書く。

## 書き方

cells の `world/components`（`Position` を持つ member）の索引の全文：

```tauto
// ---- the cells by position, kept by hand (docs/users-guide/indexes.md)

// The ids on each cell. A trigger gives the Position each changed entity had
// before, so a move or a removal finds the entry to drop.
//
// Not an `Ordmap`: with hundreds of cells on the board, one `Ordmap` insert
// (closure compares, AVL heights) cost about 4000 VM instructions and the
// index was most of a tick. The cells are a fixed binary split of the rows
// (y in [0, 128)), each row a fixed binary split of the columns (x in
// [0, 256)), both halving down to one cell (`row_halves`, `column_halves`).
// A lookup is one compare per level; a change goes down once and rebuilds the
// path. Empty halves are not stored. Positions are never outside those
// ranges (`Cells::inside` is smaller).
pub(open) enum Line { NoIds, Ids(List(i64)), Columns(i64, Line, Line) }
pub(open) enum Grid { NoLine, Row(Line), Split(i64, Grid, Grid) }
pub(open) struct Cells { grid: Grid }
pub(open) struct CellsRow { entity: Entity, position: &Position }

fn row_halves(): List(i64) { [64, 32, 16, 8, 4, 2, 1] }
fn column_halves(): List(i64) { [128, 64, 32, 16, 8, 4, 2, 1] }

pub fn Cells::none(): Cells { Cells { grid: NoLine } }

fn ids_in_line(l: Line, x: i64): List(i64) {
  match l { NoIds => Nil, Ids(ids) => ids, Columns(m, low, high) => if x < m { ids_in_line(low, x) } else { ids_in_line(high, x) } }
}
fn line_in_grid(g: Grid, y: i64): Line {
  match g { NoLine => NoIds, Row(l) => l, Split(m, low, high) => if y < m { line_in_grid(low, y) } else { line_in_grid(high, y) } }
}
fn ids_on(c: &Cells, p: i64 × i64): List(i64) { ids_in_line(line_in_grid(c.grid, p.snd), p.fst) }

fn without(ids: List(i64), id: i64): List(i64) {
  match ids { Nil => Nil, Cons(n, rest) => if n == id { without(rest, id) } else { Cons(n, without(rest, id)) } }
}
// The ids after the change: `id` first when `adding`, else without it.
fn changed(ids: List(i64), id: i64, adding: Bool): List(i64) { if adding { Cons(id, without(ids, id)) } else { without(ids, id) } }

fn columns(m: i64, low: Line, high: Line): Line {
  match #(low, high) { #(NoIds, NoIds) => NoIds, _ => Columns(m, low, high) }
}
fn split_of(m: i64, low: Grid, high: Grid): Grid {
  match #(low, high) { #(NoLine, NoLine) => NoLine, _ => Split(m, low, high) }
}
fn ids_line(ids: List(i64)): Line { match ids { Nil => NoIds, _ => Ids(ids) } }

// `l`, covering x from `start`, with `id` added on or dropped from column x.
fn change_line(l: Line, start: i64, hs: List(i64), x: i64, id: i64, adding: Bool): Line ! {overflow} {
  match hs {
    Nil => match l { Ids(ids) => ids_line(changed(ids, id, adding)), _ => ids_line(changed(Nil, id, adding)) }
    Cons(h, rest) => match l {
      Columns(m, low, high) => if x < m { columns(m, change_line(low, start, rest, x, id, adding), high) } else { columns(m, low, change_line(high, m, rest, x, id, adding)) }
      _ => if x < start + h { columns(start + h, change_line(NoIds, start, rest, x, id, adding), NoIds) } else { columns(start + h, NoIds, change_line(NoIds, start + h, rest, x, id, adding)) }
    }
  }
}
fn row_line(l: Line): Grid { match l { NoIds => NoLine, _ => Row(l) } }
fn change_grid(g: Grid, start: i64, hs: List(i64), p: i64 × i64, id: i64, adding: Bool): Grid ! {overflow} {
  match hs {
    Nil => match g { Row(l) => row_line(change_line(l, 0, column_halves(), p.fst, id, adding)), _ => row_line(change_line(NoIds, 0, column_halves(), p.fst, id, adding)) }
    Cons(h, rest) => match g {
      Split(m, low, high) => if p.snd < m { split_of(m, change_grid(low, start, rest, p, id, adding), high) } else { split_of(m, low, change_grid(high, m, rest, p, id, adding)) }
      _ => if p.snd < start + h { split_of(start + h, change_grid(NoLine, start, rest, p, id, adding), NoLine) } else { split_of(start + h, NoLine, change_grid(NoLine, start + h, rest, p, id, adding)) }
    }
  }
}

// `c` with `id` on `p`. A run that moves a cell puts it in its own copy, so
// that its later lookups see the move.
pub fn Cells::put(c: Cells, id: i64, p: i64 × i64): Cells ! {overflow} { Cells { grid: change_grid(c.grid, 0, row_halves(), p, id, true) } }
fn take(c: Cells, was: Before(Position)): Cells ! {overflow} {
  Cells { grid: change_grid(c.grid, 0, row_halves(), #(was.value.x, was.value.y), was.entity.id, false) }
}
fn cell_now(e: Entity): Option(i64 × i64) ! {get(CellsRow)} {
  handle { let r := perform get(<T: CellsRow>, e)
    Some(#(r.position.x, r.position.y)) } with { entity_not_found(_) => None, component_not_found(_) => None }
}
fn put_now(c: Cells, e: Entity): Cells ! {get(CellsRow), overflow} { match cell_now(e) { Some(p) => Cells::put(c, e.id, p), None => c } }

// Direct recursion, not `List::foldl`: fewer calls, and the steps may
// perform overflow.
fn take_all(c: Cells, xs: List(Before(Position))): Cells ! {overflow} { match xs { Nil => c, Cons(was, rest) => take_all(take(c, was), rest) } }
fn put_all(c: Cells, es: List(Entity)): Cells ! {get(CellsRow), overflow} { match es { Nil => c, Cons(e, rest) => put_all(put_now(c, e), rest) } }

// Drop each changed entity from the cell it was on, and put each added or
// moved one on the cell it is on now. A despawn is a Removed(Position).
@trigger!("cells_changed") => fn cells_changed::trigger
pub fn cells_changed(event: Or(Added(Position), Or(Updated(Position), Removed(Position)))): Unit ! {get(CellsRow), world_state_get(Cells), world_state_set(Cells), overflow} {
  let moved := match event.right { Some(o) => o.left, None => None }
  let gone := match event.right { Some(o) => o.right, None => None }
  let old := List::append(match moved { Some(updated) => updated.before, None => Nil }, match gone { Some(removed) => removed.before, None => Nil })
  let now := List::append(match event.left { Some(added) => added.entities, None => Nil }, match moved { Some(updated) => updated.entities, None => Nil })
  perform world_state_set(put_all(take_all(perform world_state_get(Cells::none()), old), now))
}

// Whether something is on `p` in `c` and still there in this run (`here` is
// the run's place; each entity is read with `get(CellsRow)`). `c` is the
// WorldState as the run started, or that with the run's own moves put in.
// The world's bounds: the board, Cells::width() × Cells::height() cells from
// (0, 0) (the camera of cells/view, laid by board/systems), and the generated
// field's 64 columns from x = 100 (field/entities), from the floor y = 0
// upward. A cell outside counts as taken, so sand and water stop on the
// floor, under the ceiling and at the side walls instead of leaving.
pub fn Cells::width(): i64 { 64 }
pub fn Cells::height(): i64 { 36 }
pub fn Cells::inside(p: i64 × i64): Bool { p.snd >= 0 && ((p.fst >= 0 && p.fst < Cells::width() && p.snd < Cells::height()) || (p.fst >= 100 && p.fst < 164)) }

pub fn Cells::taken(c: &Cells, here: Place, p: i64 × i64): Bool ! {get(CellsRow)} { if Cells::inside(p) { still_on(here, p, ids_on(c, p)) } else { true } }

// The entities on `p` in `c` that are still there in this run, as `taken`
// checks them; none outside the world. The fire MOD finds its neighbours so.
pub fn Cells::on(c: &Cells, here: Place, p: i64 × i64): List(Entity) ! {get(CellsRow)} { if Cells::inside(p) { now_on(here, p, ids_on(c, p)) } else { Nil } }

fn now_on(here: Place, p: i64 × i64, ids: List(i64)): List(Entity) ! {get(CellsRow)} {
  match ids {
    Nil => Nil
    Cons(id, rest) => {
      let e := Place::entity(&here, id)
      let more := now_on(here, p, rest)
      match cell_now(e) { Some(q) => if q.fst == p.fst && q.snd == p.snd { Cons(e, more) } else { more }, None => more }
    }
  }
}

// Not `List::any`: its predicate cannot perform `get` (its type has no
// effects), and the engine's VM cannot reach a host operation from a function
// value called inside an expression (docs/users-guide/indexes.md 「引く」).
fn still_on(here: Place, p: i64 × i64, ids: List(i64)): Bool ! {get(CellsRow)} {
  match ids {
    Nil => false
    Cons(id, rest) => match cell_now(Place::entity(&here, id)) { Some(q) => q.fst == p.fst && q.snd == p.snd, None => false } || still_on(here, p, rest)
  }
}
```

- `grid` が位置から entity の ID への表である（行 y を二分割で下り、その行の列 x を二分割で下りた葉に ID の列。空の半分は持たない）。逆引きの表は要らない。`Updated` と `Removed` は entity ごとに前の値（`before`、[前の値](../design/declarations.md#前の値)）を渡すので、移った・外れた entity は前の鍵から外す（`take`）。
- trigger は一つで、`Or` で三つの出来事を受ける（[Or](../design/declarations.md#or)）。同じ判定地点で複数が起きれば、一度の呼び出しで両側を `Some` で受け取る。まず前の値の鍵からすべて外し、次に足した・変えた entity を今の行（trigger は発火元の区間の中で走るので、その区間の変更を含む）の鍵へ入れる（`put_now`）。今の行がなければ（その後で外した・消した）入れない。
- despawn は、持っていた component ごとの `Removed(C)` になる。`Despawned` は購読しなくてよい。
- 宣言した entity（`@entity!`）も、置かれたときに `Added(C)` を起こす（[宣言した entity の出来事](../design/declarations.md#宣言した-entity-の出来事)）。だから `ToteLoaded` で作り直す trigger は要らない。save の load では `Added` は起きないが、保存された WorldState に索引も入っている。sync と namespace の分岐でも、WorldState と一緒に索引が写る。
- trigger は配置を持たず、すべての namespace で動く。
- 名前を決めるのは作者である。trigger の登録名は content の中で重ならないようにする（`cells_changed` など、索引の名前を前に付ける）。

## 引く

引く関数には、行に `get(CellsRow), world_state_get(Cells), place_here` を書く。索引の WorldState とその実行の場所（world と namespace、`Place`）を一度取り、鍵ごとに引いて、見つかった entity を `get` で読む。cells の `sand`：

```tauto
fn occupied(cells: &Cells, here: Place, x: i64, y: i64): Bool ! {get(CellsRow)} { Cells::taken(cells, here, #(x, y)) }
```

- 索引は entity の ID を持つ。sync や namespace の分岐で WorldState が別の namespace へ写っても、引いた entity は自分の場所（`place_here` の world と namespace）のものとして `Place::entity` で作り直す。`Entity` は住む world も持つので、namespace だけでは作れない。
- 引くたびに、鍵が今もその値であることを実行中の transaction で（`get` で）確かめる。だから、同じ実行が自分の写しへ入れた移動の古い鍵が残っていても、そこでは見つからない。
- 結果を entity の列で返す関数（cells の `Cells::on`）は、その鍵に入れた順に返す。読みたい行は `get` で取る（`entity_not_found` と `component_not_found` の entity は飛ばす）。
- `get` は system を起動する条件にならない（[一つの entity を引く](../design/declarations.md#一つの-entity-を引く)）。位置を持つ entity のある所で起動したい system は、本体で query しなくても行に `^query(CellsRow)` を書く（cells の `sand`・`water`・`fire`）。
- 一つの実行で何度も引くなら、WorldState と場所を一度だけ取り、下へ渡す（多くの entity を引くときは下の「多くの entity を引く索引」）。
- 確かめる述語を `List::any`・`List::filter`・`List::foldl` に渡さない。これらの関数の型は effect を持たないので、`get` を perform する述語は渡せない。また engine の VM は、式の中（`List::any` の `if` の条件）で呼んだ関数値を最後まで走らせるだけで、そこから host の操作へは出られず、`perform` で止まる。cells の `still_on` や `put_all` のように再帰で書く。`get` を perform しない述語なら `List::any` でよい（`totes/repr/tests/compare.taut` の「a closure called inside an expression returns its value」）。

## 同じ実行の中

索引は、その実行の判断点（終わりか `wait`）で trigger が走ったときに変わる。そのため、一つの実行の中では次のとおりである。

- その実行が消した entity、その鍵から外した entity は見つからない（引くたびに確かめるから）。
- その実行が足した entity、その鍵へ移した entity は、まだ索引にない。実行が終われば次の実行からは見える。
- 自分の変更を同じ実行の中で引きたい MOD は、手元の索引の写しにそれを入れて持ち回る。cells の砂は、動くたびに `Cells::put` で自分の写しへ入れるので、後の砂は前の砂が移った cell を埋まっていると見る：

```tauto
fn fall_to(cells: Cells, grain: &Grains, x: i64, y: i64): Cells ! {update(Position), System, overflow} {
  perform update(grain.entity, Position { x: x, y: y })
  Cells::put(cells, grain.entity.id, #(x, y))
}
```

`Cells::put` は前の cell から外さない（写しは前の鍵を知らない）。外れなかった古い鍵は、引くときの確かめで見つからない。

cells の `board`（5 秒ごとと R で盤面を作り直す）は、数百の cell を一つの実行で despawn し、新しい盤面を spawn する。その実行は盤面を引かないので写しは要らない。索引は実行の終わりに一度の `cells_changed` で、消えたものの前の位置から外し、足したものを今の位置へ入れる。`board` は最初の phase（`Reset`）に一人で置くので、同じ tick の砂と水は作り直し終えた盤面を引く。

## 費用

- 引く：鍵の木をたどる `O(log n)` と、見つかった entity ごとの `get` 一回。
- 変更：変わった entity ごとに `O(log n)` と `get` 一回。trigger は判断点ごとに一度、その間に変わった entity をまとめて受け取る。前の値は engine がすでに持っている値を共有するので、写しは作らない。
- 読み込み（load）・宣言の配置で作り直す手間はない。宣言の配置は、置いた entity の `Added` として通常の変更と同じ費用になる。
- 索引の WorldState を書く実行どうしは、その cell で競合する（その component を変える system は並べて動かない）。

## 多くの entity を引く索引

cells の索引（上の全文）は、初めは鍵ごとの `Ordmap` だった。盤面が 64 × 36 になり数百の cell が動くと、`Ordmap` の一回の挿入（比較の閉包と AVL の高さ）が約 4000 命令かかり、tick の大半が索引になったので、位置の範囲で決まる固定の二分割の木（一段に比較一回、`List::foldl` の代わりに直接の再帰）にした。一回の変更は約 1300〜2000 命令、一回の引きは約 500 命令（`get` の後の分を含む）である。索引の書き方は engine の VM での費用で決まる：関数の呼び出しは一回で数十命令かかり、`Ordmap` は一段ごとに数回の呼び出し（AVL の高さは `Nat`）をする。host の操作は一回が命令よりずっと重い（`get` は一回 100 µs 前後）。そのため、表は呼び出しの少ない木にし、述語の閉包（`List::filter`）より直接の再帰で書き、一回の実行で何度も引くものは一度だけ作る。どれも、索引を引く側から見た結果（どの entity が、どの順で見つかるか）を変えない。
