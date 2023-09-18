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

- 詳しくは [Rust で WebAssembly](https://github.com/one-scope/docs/wiki/Rust-%E3%81%A7-WebAssembly) を参照してください。

## [`wasm-bindgen`](https://github.com/rustwasm/wasm-bindgen)

## [`console_error_panic_hook`](https://github.com/rustwasm/console_error_panic_hook)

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
