[パッケージとクレート](https://doc.rust-jp.rs/book-ja/ch07-01-packages-and-crates.html) や
[クレート](https://doc.rust-jp.rs/rust-by-example-ja/crates.html)
にもある通り、**クレート(crate; 木箱; :package:)** とはおおよそ **ライブラリ** のことです。

この文章では、Rust で書かれたコードを読んでいるとよく見かけるクレートを紹介します。
いくつかは自分でコードを書くときにも使うことになるでしょう。

# クレートの使い方

プロジェクトを作り、`Cargo.toml` の `dependencies` セクションに依存を追加しましょう。

手作業で `Cargo.toml` を編集する以外にも、**`cargo add クレート名` で依存を追加**することもできます。

```sh
# アプリケーションを作る
cargo new --bin app

# クレートを作る
cargo new --lib lib
```


```toml
#### アプリケーションの例 - app/Cargo.toml の内容

[package]
name = "app"
version = "0.1.0"
edition = "2021"

# See more keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html

[dependencies]
log = "0.4.20" # 基本的な記述方法: クレート名 = "バージョン指定"
```

# ログ

## `log`
## `env_logger`

# データ構造

## `rustc_hash`
## `fxhash`
## `id-arena`
## `typed-arena`

# 数学系

## `ndarray`

## `rand`

# コマンドライン引数

## `clap`
## `structopt`

# エラー

## `anyhow`
## `thiserror`

wip


# Python 連携

## `pyo3`

# WebAssembly 関連

- 初心者向けガイド: https://rustwasm.github.io/docs/book/game-of-life/introduction.html
  - ちょっと古いから一部参考にならないかも。
- Wasm + Next.js: https://qiita.com/SoraKumo/items/d68b78bedda91ff08435
  - 結果のみ欲しいなら。

以下の通りに手を動かせば、ひとまず動作するはずです。

```sh
cargo install wasm-pack
cargo new --lib hello-wasm
cd hello-wasm
```

```toml
# Cargo.toml をこのように編集

[package]
name = "hello-wasm"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
wasm-bindgen = "0.2.87" # または: cargo add wasm-bindgen
```

```rust
// src/lib.rs をこのように編集

use wasm_bindgen::prelude::wasm_bindgen;

#[wasm_bindgen]
extern {
    fn alert(s: &str);
}

#[wasm_bindgen]
pub fn hello() {
    alert("hello wasm world!"); // ブラウザ上で alert が表示される
}
```

```sh
wasm-pack build # ./pkg が生成される
                # ./pkg/*.js や ./pkg/*.d.ts も生成されるため、これを TypeScript から利用する
```

## [`wasm-pack`](https://github.com/rustwasm/wasm-pack) コマンド

基本的な使い方: `wasm-pack build` で wasm バイナリや JavaScript のインタフェースを生成。

## [`wasm-bindgen`](https://github.com/rustwasm/wasm-bindgen)

# 並行・非同期

## `tokio`

# Web 関連

## `axum`

## `reqwest`

# AWS Lambda 関連

## [`cargo-lambda`](https://github.com/cargo-lambda/cargo-lambda) サブコマンド

これはクレートではないですが、AWS Lambda 関連なので一応紹介します。

しかし、これを書いている私は簡単に AWS にアクセスする術を持たないので、今のところは以下の資料を参考にしたほうが良いです。

- 公式ドキュメント: https://www.cargo-lambda.info/guide/getting-started
- AWS Lambda with Rustでレスポンスストリーミング - DevelopersIO: https://dev.classmethod.jp/articles/rust-response-streaming/
