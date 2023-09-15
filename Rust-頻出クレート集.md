[パッケージとクレート](https://doc.rust-jp.rs/book-ja/ch07-01-packages-and-crates.html) や
[クレート](https://doc.rust-jp.rs/rust-by-example-ja/crates.html)
にもある通り、**クレート(crate; 木箱; :package:)** とはおおよそ **ライブラリ** のことです。

この文章では、Rust で書かれたコードを読んでいるとよく見かけるクレートを紹介します。
いくつかは自分でコードを書くときにも使うことになるでしょう。

# クレートの使い方

wip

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

# Web サービス関連

## `reqwest`

# AWS Lambda 関連

## [`cargo-lambda`](https://github.com/cargo-lambda/cargo-lambda) サブコマンド

これはクレートではないですが、AWS Lambda 関連なので一応紹介します。

しかし、これを書いている私は簡単に AWS にアクセスする術を持たないので、以下の資料を参考にしたほうが良いです:

- 公式ドキュメント: https://www.cargo-lambda.info/guide/getting-started
- AWS Lambda with Rustでレスポンスストリーミング - DevelopersIO: https://dev.classmethod.jp/articles/rust-response-streaming/