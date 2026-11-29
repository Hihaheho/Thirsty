# store2

The store of immutable shared chunks (docs/design/parallel.md). This file
describes the typed-row read path (`src/rows.taut`), the API the engine and
the VM call for `query` and `get`.

## Row description

The store does not read type descriptors. The engine turns the row type's
descriptor into a `RowSpec`: the row's width in words, and for each field
its offset and a `Want`.

| `Want` | Row type field | Words in the row |
| --- | --- | --- |
| `WantEntity` | `entity: Entity` | 3: `[id, namespace, world]` |
| `WantRef(C)` | `&C` | 1: borrow word |
| `WantMaybeRef(C)` | `Option(&C)` | 2: `[0 \| 1, borrow word]` |
| `WantCopy(C)` | `C` by value | the row words of C, then one borrow word if C's layout is boxed |
| `WantMaybeCopy(C)` | `Option(C)` | `[0 \| 1]` then as `WantCopy` (all 0 when absent) |
| `WantWith(C)`, `WantWithout(C)` | `With(C)`, `Without(C)` | 0 (filter only) |
| `WantHas(C)` | `Has(C)` | 1: `1` when the entity has C |

`&C` and `C` make C required; `Option(…)` and `Has` make it optional (a
type both required and optional is required). The world word of an Entity
is what the caller passes (e.g. `world_tag` of the world the version came
from); the namespace word is the run's namespace.

## API

| Function | Gives | Cost |
| --- | --- | --- |
| `prepare(registry, spec)` | `Plan` for a query row: plan columns (types in first-mention order, required or not, layouts), field slots, filter | once per row type |
| `prepare_row(registry, spec)` | the same plan for `get`; `scan` refuses it | once per row type |
| `matches(version, plan)` | `Matched`: the archetypes that match, ascending, with the table's `count` and the types of its last archetype | one test per archetype |
| `rematch(version, plan, prev)` | `prev` unchanged when `count` and last archetype are the same; only the new archetypes tested when the table grew; recomputed otherwise | O(types of one archetype) when unchanged |
| `scan(plan, version, ns, matched)` | `List(Run)`: by archetype, then page | one small struct per page; no row read |
| `arch_runs(plan, version, ns, arch)` | the runs of one archetype | same, for one archetype |
| `write_row(plan, run, slot, world, buf, base)` | row `slot` of the run written into `buf[base..base+words]` in the row layout | O(row words) |
| `borrowed_word / borrowed_version / borrowed_blob_len / borrowed_blob_word / borrowed_place / borrowed_value(plan, run, w, …)` | read through a borrow word | O(1) (`borrowed_value` copies) |
| `row_of(plan, version, ns, id)` | `Found(run, slot)` / `NoEntity` / `MissingComponent` / `FilterFailed` | one ID-index lookup and one page |
| `overlay(tx)` | `Overlay`: the pages of `tx.base` the log touched and the log's moves | O(written entities) |
| `wrote_entity(tx, id)`, `wrote_page(overlay, arch, page)` | whether the transaction wrote that entity / a row of that page | O(log written entities) |
| `patched_run(plan, tx, overlay, run)` | the run with the log applied (rows despawned or moved away leave `present`; updated rows rewritten into copies of the plan's chunks of that page) | free when only bits change; one chunk copy per plan column otherwise |
| `scan_with_log(plan, tx, matched)` | what the transaction sees: the runs of `scan` over `tx.base` with touched pages patched, after each archetype the runs of the entities the log moved into its shape, and last the runs of shapes `tx.base` has no archetype for; joins the plan's filter to the read set | `scan` plus the touched pages and the logged rows (64 per run) |
| `row_with_log(plan, tx, id)` | `get` through the log: a written entity from its logged record (a one-row run), any other via `row_of(tx.base)`; joins the read set | O(log) + `row_of` |
| `scan_across(plan, world, tx)` / `row_across(plan, world, tx, ns, id)` | the transaction's namespace through its log, every other active namespace at its current version, namespaces ascending | per namespace as above |

`scan_with_log` gives the same rows in the same order as the transaction's
own `txn_query`: tests/rows.taut compares the
two.

## Runs and borrows

A `Run` is one page of one archetype for one plan: `cols` holds the chunk of
each plan column in plan order (`here` false when the archetype lacks that
optional column), `ids` the ID chunk, `present` the rows to read (bit `s`
for slot `s`), `arch`/`page` its place in the version (`log_place()` for a
run built from a log), `namespace` for Entity fields. A caller borrows each
chunk once and reads up to 64 rows.

A borrow of component C is the word `2^63 + k * 2^8 + slot`: `k` is the
plan column of C, `slot` the row. It is never 0, and it is valid while the
caller holds the run (the run holds its chunks, which never change). The
VM resolves it with the run it came from:

- `borrowed_word(plan, run, w, i)`: word `i` of C's row words,
- `borrowed_version(plan, run, w)`: the row's version,
- `borrowed_blob_len` / `borrowed_blob_word(plan, run, w, i)`: C's blob. A
  box word inside C's row words (or inside its blob) is an offset into this
  blob, as in the `Value` the store was given.
- `borrowed_place(plan, run, w)`: the borrow resolved once, for a caller that
  copies all of C (the engine's row delivery): `Borrowed { words, at, count,
  blob, blob_at, blob_len }`, C's row words at `words[at ..]` and its blob at
  `blob[blob_at ..]`, both vectors the chunk's own (shared). Each per-word
  accessor above resolves column → chunk → segment again on every call.

A by-value copy of a boxed C carries the same borrow word after its row
words, so its boxes are read the same way, while the run is held.

## Matching

Archetypes are only appended within a namespace's lineage, so `Matched`
remembers the archetype count and the column types of the last archetype
it saw; `rematch` extends it or recomputes it. Keep one `Matched` per
namespace (or call `matches` again for a version of another lineage: a
sync, a restore, another world).
