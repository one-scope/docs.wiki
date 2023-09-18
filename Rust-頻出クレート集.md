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

## [`log`](https://github.com/rust-lang/log)
## [`env_logger`](https://github.com/rust-cli/env_logger/)

# データ構造

## [`rustc_hash`](https://github.com/rust-lang/rustc-hash), [`hashbrown`](https://github.com/rust-lang/hashbrown), [`fxhash`](https://github.com/cbreeden/fxhash)

標準の `std::collections::{HashSet, HashMap}` よりも高速な実装です。

## [`id-arena`](https://github.com/fitzgen/id-arena)

## [`typed-arena`](https://github.com/thomcc/rust-typed-arena)

# 数学系

## [`rand`](https://github.com/rust-random/rand)

## [`ndarray`](https://github.com/rust-ndarray/ndarray)

# コマンドライン引数

## [`clap`](https://github.com/clap-rs/clap)
## [`structopt`](https://github.com/TeXitoi/structopt)

# エラー

## [`anyhow`](https://github.com/dtolnay/anyhow)

## [`thiserror`](https://github.com/dtolnay/thiserror)

# Python 連携

- 詳しくは [Rust Python 連携](https://github.com/one-scope/docs/wiki/Rust-Python-%E9%80%A3%E6%90%BA) を参照してください。

## [`pyo3`](https://github.com/PyO3/pyo3)

# WebAssembly 関連

- 詳しくは [Rust で WebAssembly](https://github.com/one-scope/docs/wiki/Rust-%E3%81%A7-WebAssembly) を参照してください。

## [`wasm-bindgen`](https://github.com/rustwasm/wasm-bindgen)

`#[wasm_bindgen]` attribute を利用し、Rust <-> Wasm の連携をするためのクレートです。

```rust
// README.md より

use wasm_bindgen::prelude::*;

// Import the `window.alert` function from the Web.
#[wasm_bindgen]
extern "C" {
    fn alert(s: &str);
}

// Export a `greet` function from Rust to JavaScript, that alerts a
// hello message.
#[wasm_bindgen]
pub fn greet(name: &str) {
    alert(&format!("Hello, {}!", name));
}
```

## [`console_error_panic_hook`](https://github.com/rustwasm/console_error_panic_hook)

デバッグ用に使われるクレートです。
Rust 側のコードがパニックした場合に、その内容が `console.error` により報告されるようになります。（i.e. ブラウザのコンソールから確認できる）

これを使わないと、バックトレースも、そもそもなぜ落ちたのかも。表示されません。

```rust
// 使い方の一例

extern crate console_error_panic_hook;

fn your_own_init() {
  console_error_panic_hook::set_once();
}
```

# 並行・非同期

## [`tokio`](https://github.com/tokio-rs/tokio)

# Web 関連

## [`axum`](https://github.com/tokio-rs/axum)

## [`reqwest`](https://github.com/seanmonstar/reqwest)

# AWS Lambda 関連

## [`cargo-lambda`](https://github.com/cargo-lambda/cargo-lambda) サブコマンド

これはクレートではないですが、AWS Lambda 関連なので一応紹介します。

しかし、これを書いている私は簡単に AWS にアクセスする術を持たないので、今のところは以下の資料を参考にしたほうが良いです。

- 公式ドキュメント: https://www.cargo-lambda.info/guide/getting-started
- AWS Lambda with Rustでレスポンスストリーミング - DevelopersIO: https://dev.classmethod.jp/articles/rust-response-streaming/
