# feature

コンテンツの単位は feature である。標準コンテンツも Mod も同じ形で、フラットに並べる。feature は tote ではない。ディレクトリの入れ子は依存を表さない。

```text
<feature>/
  components/
  effects/
  systems/
  assets/
```

持たない種類のディレクトリは作らない。

## tote

`components`、`effects`、`systems` が tote である。それぞれ `Tauto.eure` を持つ。

| ディレクトリ | package 名 | 置くもの |
| --- | --- | --- |
| `components/` | `<feature>` | component の struct / enum |
| `effects/` | `<feature>.effects` | effect |
| `systems/` | `<feature>.systems` | system、trigger、middleware、Tauto の schedule 宣言 |

登録 ID は package 名とローカル ID である。

- component は `sand::sand` のように、`components` の package 名を付ける。
- entity と template は Tauto の属性付き関数で登録する。登録先 ID は定義片で指定できる。
- system、trigger、middleware は `sand.systems::fall_sand` のように、`systems` の package 名を付ける。

`assets/` は tote ではない。`Tauto.eure` を置かない。

## 依存

依存は下の層へ向かう。

- `components` は、自分の型が参照する他 feature の `components` だけに依存する。同じ段の材料は互いに依存しない。
- `effects` は、使う `components` に依存する。他の `effects` には依存しない。
- `systems` は、使う `components` と `effects` に依存する。他の `systems` には依存しない。
- `assets` は依存を持たない。

他 feature の entity ID に component を足すときは、追加する側の tote に Tauto の定義片を書く。

phase の並びは、その phase を持つ feature の `systems/` に書く。各 `systems` は、自分の処理だけをその phase に置く。未配置の system が入る既定 phase と tick 幅は `Thirsty.eure` が持つ。このファイルの位置は [engine の設計](../design/eure.md) が定める。

## entities と assets

entity と template の宣言は [作者向けの設計](../design/declarations.md) に従う。`assets/` には、登録 ID を持たない絵や音を置く。

処理の書き方と、通常の関数・恒常 system・行動 effect の使い分けは [関数と system](systems.md) を参照する。
