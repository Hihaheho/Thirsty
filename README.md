# Thirsty

Thirsty は、Tauto で書いたゲームエンジン（世界シミュレータ）です。多数の entity が時間をかけて相互作用する世界を、Tauto の MOD と Eure の定義で組み立てます。ゲームの content は実行時に compile され、engine の VM が動かします。world・namespace・保存と読み込み・hot reload を持ちます。

## 状態

実験的です。API・保存の形式・ディレクトリの構成は予告なく変わります。

## 必要なもの

- `tauto` CLI（PATH に置く）
- Rust の toolchain。版は `rust-toolchain.toml` で固定しています（Cargo 1.100.0）。

## build と実行

ルートで engine を build します。

```sh
tauto build --yes --release --backend rust .
```

初めて build するとき（または `Tauto.eure` の `trust` の節が変わったとき）は、trust の節の承認を求められます。内容を確かめてから承認してください。

できた実行ファイルにゲームの名前を渡して動かします。入っているゲームは `boids` と `cells` です。

```sh
B=target/tauto/target/release/thirsty
$B boids                                  # 窓（ボーダーレス全画面）で動かす
$B cells --windowed 1280x720              # 普通の窓で動かす
$B cells --headless --ticks 100           # 窓も GPU も使わない
mkdir -p target/frames
$B cells --frames target/frames --ticks 3 # 画面外に PPM で書き出す
```

cells では、R で新しい盤面を置き、F で火を付けます。Escape か窓を閉じると止まります。`--ticks` がなければ止めるまで動きます。

## 確認

すべての試験（root のテスト、各 tote の suite、画素の試験、`tests/references/` との出力の比較）を次で走らせます。

```sh
tauto run --yes src/verify.taut
```

最後に `all passed` が出れば成功です。詳しくは [game と bench を動かす](docs/users-guide/running.md) を見てください。

## 文書

- 設計：[docs/design.md](docs/design.md)
- 使い方：[docs/users-guide/](docs/users-guide/)

## ライセンス

[MIT](LICENSE-MIT) または [Apache-2.0](LICENSE-APACHE) のどちらかを選んで使えます（MIT OR Apache-2.0）。
