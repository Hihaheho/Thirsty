# 更新・保存・migration

[設計の目次へ](../design.md)

## hot reload

コードの更新は best-effort である。実行中の継続は旧コードで完了してよく、安全に切り替えられる地点から新しいコードを使う。型の非互換変更を、稼働中の同じ version へ直接適用することはしない。

Tauto の entity 定義は、entity 全体の方針を `EntitySpec.update` に、component とそのフィールドの方針を `ComponentInit` に持つ。既定は `keep_dirty` である。親の合成と component 全体の上書きを済ませてから、得られた定義に対して更新方針を適用する。追加は新しい定義、削除は直前の定義の方針に従う。

| 方針 | 反映 |
| --- | --- |
| `force` | 定義値で上書き、追加、削除、despawn する |
| `never` | 初期生成時だけ使い、以後の reload では変えない |
| `keep_dirty` | 最後に反映した定義値から実行中に変わっていなければ反映する。変わっていれば維持する |

- 維持はエラーにしない。型不一致などの不正は package を拒否する。
- dirty の基準は、最後に実際へ反映した定義値と現在値の比較である。見送りのときに基準を新しい定義へ進めない。
- 同じ variant の中はフィールドごとの方針を使う。variant が変わるとき、または現在値だけ別 variant のときは、enum 全体の方針で置換する。異なる variant のフィールドは混ぜない。
- component の追加と削除、entity 定義の削除も、対象全体の方針に従う。
- 定義から消えても維持した component や entity は、以後の定義同期の対象から外す。削除を毎回再試行しない。
- 判定はファイルパスではなく登録 ID で行う。同じ更新内のファイル移動で、同じ ID を削除して再生成しない。導出 ID が改名で変わった場合は旧 ID の削除と新 ID の追加として扱う。属性で旧 ID を明示した改名では同じ entity を同期する。
- template を消しても、そこから生成済みの entity をまとめて despawn しない。残った継承参照が不整合なら更新を拒否する。
- schedule は実行途中の並びを差し替えず、次の実行境界から使う。tick 番号は維持する。
- 固定 tick 幅を稼働中に変えたときの `Timer` と待機期限の意味は未確定である。

## save、load、migration

`wait` で止まった継続は world の状態である。`State` や `WorldState` と同じく namespace ごとに持ち、world の版と一緒に分岐し、world の sync で写り、save に含まれる。world や namespace を消せば、その継続も状態と一緒に消える。`wait` をまたげるのは `ω` の値だけであり、Affine な資源は Tauto の検査が拒否する。継続はこの VM では普通の値なので、tick の境界で存在する継続は止まっているものだけである。

`quiescent` を要するのは型の migration だけである。`quiesce` は、新規の `wait` を生む起動を止め、既存の実行を完了させて、その状態へ移る操作である。save、load、world の sync、primary の付け替えは quiesce しない。

tick をまたぐ可能性のある行は、現時点では `wait`、`save`、`load` である。

### 継続を保存できること

継続を保存できるかは、save のときではなく `wait` のときに確かめる。保存できない値を捕捉した継続は、その `wait` を実行エラーにする。そのため、止まっている継続はいつでもすべて保存でき、save がこの理由で失敗することはない。保存できない値は、host が中身を持つ値（保存できないと登録された host の関数の値など）である。継続の保存の形は [repr](repr.md) §7 に書く。

### save と load

保存するかどうかは world ごとの宣言で決める。world は既定で保存する。main world は常に保存する。保存しない world は `@world!(#("feature::name", unsaved))` と宣言する。[world](worlds.md#登録)

保存する world の中で、保存・置換の対象は現在 primary marker を持つ namespace だけである。他の namespace は保存しない。primary を付け替えたあとは、付け替え先が save / load の対象になる。save / load の適用途中に対象が変わらないよう、primary の付け替えとは同じ実行境界で直列化する。

```tauto
match perform save(path) {
  Saved => ...
  Loaded => ...
}
perform load(path)
```

`save(path)` は、要求を含む区間を commit し、その tick の境界で、保存するすべての world をそのまま保存する。待機中の継続を終わらせるために tick を進めることはしない。`save` を呼んだ system はその場で止まり、次の tick に再開する継続になる。この継続も他の継続と同じく保存する。`save` は二つの結果を返す。動き続ける world で再開したときは `Saved`、その保存を load した world で再開したときは `Loaded` である。どちらも同じ tick から始まるので、load した世界は保存しなかった世界と同じ順に進む。

`load(path)` は、要求を含む区間を commit する。適用は、その world の schedule の一回の終了と、次の開始のあいだである。保存する各 world の、primary marker を持つ namespace の内容を、継続と一緒に置き換える。置換対象は entity、component、`State`、`WorldState`、止まっている継続、tick、entity ID の次の割当と、world が paused かどうかである（[paused な world](worlds.md#paused-な-world)）。他の namespace と保存しない world はそのまま残る。乱数の seed は通常の状態に含まれる。`load` を呼んだ実行は置き換えられた world に属するので、その後は続かない。継続に捕捉されたローカル値や取得済みの借用は、新しい世界の値へ暗黙には差し替えない。置き換える world に宛てて queue にあった入力は、置き換えられる時間の流れのものなので捨てる。

`save` と `load` は main の primary だけが要求できる。他の場所からの要求と、save または load の要求が実行されるまでの間に来た別の `save` または `load` は拒否し、engine が診断に加え、要求した実行は続かない。

ファイルの読み書きは content の effect ではなく、engine の process が行う。engine は tick と tick のあいだに、境界で作った保存を一時ファイルに書いて同じ場所へ改名し、load を読み込む。load は候補の世界をすべて組み立てて検査してから切り替える。読めない・壊れた・現在の型定義に合わない保存は、診断を出して拒否し、動いている世界には触れない。型の migration はこの load では行わず、保存された値の形（variant、field の名前と種類）が現在の定義と違えば拒否する。

load の後、engine は動いているコードの世代を、読み込んだどの世代よりも大きい番号で入れ直す。新しく始まる実行は現在のコードで動き、止まっていた継続は保存されたコードで再開する。保存した世代は、ISA 3 の image（型の記述子を含む）と、その元の NIR を持つ。image の checksum が合い読めればそれを使い、読めなければ NIR から compile し直す（`repr::fiber` の `read_code`）。

継続は、engine やコンパイラーの更新をまたぐと失われることがある。image も NIR も読めない世代の継続と、読めない継続は捨て、その system を先頭から始め、診断を出す（`repr::save` の `load_parked`）。

### セーブの中身と無効な tote

World のセーブは値の版を持つ。engine の Eure は、各版の定義と現在の版を持つ。古い World を load しても、採番履歴は巻き戻らない。load 自体は新しい version を採番しない。

World には、archetype の走査順と各 archetype 内の entity の格納順を復元できる情報も保存する。同じ tote 構成・型定義で load したとき、復元直後の primary に同じ Query を実行すると、保存時と同じ entity 列が得られる。複数の archetype に一致する Query にも適用する。content が持つ索引（[値で引く索引は content が持つ](declarations.md#値で引く索引は-content-が持つ)）は WorldState なので、他の状態と一緒に保存し、読み込む。この順序を復元してから `ToteLoaded` を通知し、その trigger が行う追加・削除・archetype 間の移動には通常の走査規則を適用する。

保存ファイルは token の列（`api::codec`）であり、形式は `src/persist.taut` の先頭に書く。先頭は版 `thirsty-save-2` と、使う型ごとの（公開 ID、version、形の hash）である。続けて保存する world ごとに `id`・`tick`・`paused`・次の entity ID・`rows`・`states`・`parked` を持つ。`rows` は archetype を格納順に、空になったものも含めて並べ、各 archetype の後に走査順の行（entity ID と、各 component の型 ID・version・値）を置く。`states` は State と WorldState を最初に置いた順に並べる。型は engine 内部の番号ではなく公開 ID と version で書く。`parked` は、その world の止まっている継続と、継続が指す世代の image と NIR をまとめた文字列である（`repr::save` の `save_parked`）。版の違う保存は読まない。

component・`State`・`WorldState`・inbox の値は、ヒープの store の領域に型の配置のまま置く（[値の表現](architecture.md#値の表現)、[repr](repr.md)）。読み書きのたびに別の形へ写すことはしない。永続的な `Ordmap` は同じ木のまま store に入り、一つの鍵の更新は変わった道だけを作り、namespace の branch は残りを共有する。フィールドは、整数・`Bool`・`Float`・`Text`・`Unit` と、それらからなる構成された値（record、フィールドを持つものを含む enum、tuple、`Option`、`List`、`Entity`、`Ordmap` など）を持てる。関数・closure・参照・shared variable を含む型は、登録のときに型で拒否する。

保存では、値を記述子に従ってヒープからたどり、論理的な形で書く。語（整数、`Bool`、`Float` のビット列）、`Text`、`Unit`、構成された値（構成子の名前と、宣言順のフィールド）のどれかである。番地、共有の数、stamp は書かない。読むときは、保存の型の形の hash が現在の program の型と同じことを確かめてから、記述子に従ってヒープに作る。形の違う型を含む保存は拒否する。内容から消えた型の component も保存できるが、その保存は、その型を持ったことのない engine では読めない。

| 保存先 | 内容 |
| --- | --- |
| World | entity、component、State、WorldState、止まっている継続、それぞれの型 ID と version、時刻。継続が指すコードの世代ごとの、NIR と、それだけで読める ISA 3 の image。無効な tote の保留データ |
| engine の Eure | 型 ID ごとの最新 version、version と定義の対応、採番履歴、旧定義を復元できる情報 |

無効化は、その tote を import path から外すことである。有効・無効の独自状態は持たない。外した tote を参照する import が残れば、通常の解決エラーになる。セーブ内のその tote のデータは捨てずに保持し、世界へは展開しない。次の save でも引き継ぐ。再び import path に入り、型検査が通れば復元対象に戻る。保存されたソースだけを理由に import path へは足さない。無効な tote のコードは実行しない。

保留データは、保存した当時の定義の版と結び付けたままにする。他の tote を更新して再セーブしても、その保留データの定義履歴を新しい版へ置き換えない。削除済み entity に結び付いた保留 component は、再有効化だけでは entity を復活させない。

### version と migration

version は型 ID ごとの増分整数であり、履歴は一本の連番である。分岐は扱わない。実体の識別は `(型 ID, version)` であり、同じ公開 ID の異なる version は別の component として共存する。

採番の比較対象は、マクロ展開と名前解決のあとの正規化したデータ定義である。空白、コメント、span、import の別名、関数本体だけの変更では番号を進めない。field や variant の追加、削除、改名、型の変更は定義変更である。field と variant の順序は並べ替えない。fingerprint は比較の補助であり、型の同一性の証明にはしない。正規化は Tauto 側の汎用機能として受け取り、Thirsty が構文を独自に解釈しない。

```tauto
@migration!("survival::health", 1)
  => def migrate_health_v1::registration
```

キーは `(data id, 移行元 version)` である。同じキーへの複数登録はエラーである。実行順の tree は持たない。古い version のデータを起点に、対応する migration を直列に走らせ、残った旧 version があれば次を続ける。移行先は同じ型の次番号に限定しない。entity の分割や統合、別 component への再編、`State` の更新も行える。

定義変更時の流れは次である。

1. 現在のソースの正規化定義を、engine の Eure に記録された最新定義と比較する。
2. 変わっていれば次の version を割り当てる。新定義は、まだ稼働中の world へ適用しない。
3. 旧コードで既存の実行を完了させ、`quiescent` にする。止まっている継続も旧コードで終わらせる。継続は旧 version の値を捕捉し得るため、migration の前後で持ち越さない。
4. 必要な migration がなければ、差分と `@migration!` のキーを診断して停止したまま待つ。編集と hot reload は受け付ける。
5. 候補の world で migration を実行する。全件成功し、対象の旧 version が残っていなければ、新コードと新データを公開して再開する。
6. コンパイル失敗、実行失敗、旧データの残存、連鎖の循環があれば、移行前の world を維持して停止を続ける。失敗途中の状態からは再試行しない。

migration phase は migration だけを実行する。通常の system と trigger は起動しない。移行中の変更イベントを、通常実行の再開後へ持ち越さない。無効な tote の保留データは、再び読み込む対象になるまで移行しない。
