[パッケージとクレート](https://doc.rust-jp.rs/book-ja/ch07-01-packages-and-crates.html) や
[クレート](https://doc.rust-jp.rs/rust-by-example-ja/crates.html)
にもある通り、**クレート(crate; 木箱; :package:)** とはおおよそ **ライブラリ** のことです。

この文章では、Rust で書かれたコードを読んでいるとよく見かけるクレートを紹介します。
いくつかは自分でコードを書くときにも使うことになるでしょう。

# クレートの使い方

プロジェクトを作り、`Cargo.toml` の `dependencies` セクションに依存を追加しましょう。

手作業で `Cargo.toml` を編集するか、**`cargo add クレート名` で依存を追加**できます。

```sh
# アプリケーションを作る
cargo new --bin app

# クレートを作る
cargo new --lib lib
```

```toml
#### {app,lib}/Cargo.toml の内容

[package]
name = "app"
version = "0.1.0"
edition = "2021"

# See more keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html

[dependencies]
log = "0.4.20" # 基本的な記述方法: クレート名 = "バージョン指定"
               # バージョン指定の詳細については: https://doc.rust-lang.org/cargo/reference/manifest.html#the-version-field
```

# ログ

基本事項

- アプリ内でのロギングには、`log` クレートと追加のロガー実装を使う
  - ロガー実装がないと、ログを出力することができません
- ライブラリ内でのロギングには、`log` クレートを使う
  - ただし、ライブラリの開発をする際も、サンプルアプリ内ではロガー実装を使わないとログを出力できず不便です

## [`log`](https://github.com/rust-lang/log)

ログのために、`log::info!()` や `log::debug!()` などのマクロを提供するクレートです。

あくまで抽象化レイヤーとしての機能しか提供しないため、他にロガー実装を併用する必要があります。

## [`env_logger`](https://github.com/rust-cli/env_logger/)

比較的シンプルなロガー実装のひとつです。広く使われている印象があります。

```rust
// $ RUST_LOG=debug cargo run
// [2023-09-24T10:08:16Z DEBUG a] Debugging...
// [2023-09-24T10:08:16Z WARN  a] Warning!
// [2023-09-24T10:08:16Z INFO  a] Hello
// [2023-09-24T10:08:16Z ERROR a] Oops!

extern crate env_logger;
extern crate log;

fn main() {
    // main 関数の先頭やアプリの初期化時に呼ぶ
    env_logger::init();

    log::debug!("Debugging...");
    log::warn!("Warning!");
    log::info!("Hello");
    log::error!("Oops!");
}
```

# データ構造

## [`rustc_hash`](https://github.com/rust-lang/rustc-hash), [`hashbrown`](https://github.com/rust-lang/hashbrown), [`fxhash`](https://github.com/cbreeden/fxhash)

標準の `std::collections::{HashSet, HashMap}` よりも高速な実装です。

[適当な方法で性能を測ってみる](https://github.com/maekawatoshiki/rust-hash-playground/blob/4233cd6883cd3479006ae24308d69cb818ba7004/benches/main.rs)と、以下のようになりました。
`rustc_hash` や `fxhash` を使うと良いでしょう。

| Benchmark Name | Insert time [ms] | Get time [ms] |
| -------------- | ---------------- | ------------- |
| hashbrown      | 22.271           | 28.452        |
| rustc_hash     | **16.823**       | **24.665**    |
| fxhash         | 18.076           | 24.740        |
| std            | 36.279           | 72.260        |


## [`typed-arena`](https://github.com/thomcc/rust-typed-arena)

相互参照を含むグラフのような構造を扱う場合、Typed Arena を使うと便利です。

[こちらの記事](https://qnighy.hatenablog.com/entry/2017/04/28/070000)も参考になります。

```rust
use std::cell::RefCell;

use typed_arena::Arena;

type NodeRef<'a> = &'a Node<'a>;

struct Node<'a> {
    name: String,
    children: RefCell<Vec<NodeRef<'a>>>,
}

fn main() {
    let arena = Arena::new();
    // ノードへの参照が返ってくる
    let a = arena.alloc(Node {
        name: "a".to_string(),
        children: RefCell::new(vec![]),
    });
    let b = arena.alloc(Node {
        name: "b".to_string(),
        children: RefCell::new(vec![]),
    });
    a.children.borrow_mut().push(a);
    a.children.borrow_mut().push(b);
    b.children.borrow_mut().push(a);
    b.children.borrow_mut().push(b);
}
```

## [`id-arena`](https://github.com/fitzgen/id-arena)

Typed Arena で可能なことに加えて、ライフタイムを持たない識別子（=単なるID）が必要な場合に使えます。

```rust
use id_arena::{Arena, Id};

type NodeID = Id<Node>;

struct Node {
    name: String,
    children: Vec<NodeID>,
}

fn main() {
    let mut arena = Arena::<Node>::new();
    // ノードへの参照ではなく、ノードの ID が返ってくる
    let a = arena.alloc(Node {
        name: "a".to_string(),
        children: vec![],
    });
    let b = arena.alloc(Node {
        name: "b".to_string(),
        children: vec![],
    });
    // ID であるため、ノードへの参照を取得するには `&arena[a]` 等と記述
    arena[a].children.push(a);
    arena[a].children.push(b);
    arena[b].children.push(a);
    arena[b].children.push(b);
}

```

# 数学系

## [`rand`](https://github.com/rust-random/rand)

標準ライブラリは乱数生成器を提供しないため、`rand`クレートを使います。

[こちらのガイド](https://rust-random.github.io/book/guide-start.html)も参考になります。

```rust
use rand::Rng; // Rng は rng.gen() を使うために必要な trait

fn main() {
    let mut rng = rand::thread_rng();
    let n: u32 = rng.gen();
    println!("u32 random number {}", n);
    let f: f64 = rng.gen();
    println!("f64 random number {}", f);
}
```

## [`ndarray`](https://github.com/rust-ndarray/ndarray)

`numpy` 相当のクレートです。

```rust
// 2次元配列の足し算

use ndarray::Array2;

fn main() {
    let x = Array2::<f64>::from_elem((2, 3), 1.0);
    let y = Array2::<f64>::from_shape_vec((2, 3), vec![1.0, 2.0, 3.0, 4.0, 5.0, 6.0]).unwrap();
    println!("{:?}", x + y);
}
```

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
- Create a Lambda in Rust using Terraform - maahl.net: https://maahl.net/blog/rust-aws-lambda/

