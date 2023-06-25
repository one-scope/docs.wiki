## この文章を読んでわかること

- Rust を扱うための環境の構築方法
- Rust で Hello World する方法

## はじめに

- Rust には、とてもわかりやすい[入門テキスト (The Rust Programming Language 日本語版)](https://doc.rust-jp.rs/book-ja/)が存在します
- はじめのうちは、このテキストを読んで学びましょう
- これ以降の文章は、入門テキストから重要な部分をピックアップし、必要に応じて追加の情報を記載したものです

## Rust をインストールしよう

まずは、手元の環境に Rust のツールチェイン（コンパイラやパッケージマネージャ）をインストールしましょう。

一番簡単かつスタンダードな方法は、`rustup` を導入することです。

### rustup

- Rust コンパイラなどのインストール・アップデートを行うためのソフトウェア
    - 公式: https://rustup.rs/
    - 基本的に、これさえインストールしておけば他に何も要りません

- 具体的には、以下のコマンドを実行して `rustup` をインストールしましょう
    - 公式ページの指示も一応確認しましょう
    - インストール中にいくつか質問されますが、（特に理由がないならば）すべてEnterを押しましょう

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

- 以下のコマンドを使うと、なにも質問されずにインストールできます
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
```

以上で、`rustup` の導入は完了です。**忘れずに、`source $HOME/.cargo/env` をお使いのシェルの設定に追加してください。**

## Rust で Hello World しよう

Rust を使って、標準出力に **Hello, world!** という文字列を表示しましょう。

そのために、まずは `cargo` を使ってプロジェクトを作成しましょう。

### cargo

- Rust のためのパッケージマネージャ
    - 公式ドキュメント: https://doc.rust-lang.org/stable/cargo/

- 新しいプロジェクトを作成する場合、以下のコマンドを実行します
    - `<PROJECT_NAME>` には、好きな名前を指定します

```bash
cargo new <PROJECT_NAME>
```

### `hello` プロジェクトを作成する

以下のコマンドを実行します。

```bash
cargo new hello
```

`hello` という名前のディレクトリが作成されたはずです。
そのディレクトリに移動すると、以下のようなファイルが存在するはずです。

```bash
# cd hello
# ls
Cargo.toml src
# ls src
main.rs
```

`Cargo.toml` はプロジェクトの設定が記述されたファイル、`src` はソースコードが配置されるディレクトリです（最初から `main.rs` というファイルが用意されています）。

実は、`main.rs` には最初から Hello World プログラムが用意されています。

```bash
# cat src/main.rs
fn main() {
    println!("Hello, world!");
}
```

このプログラムをコンパイルし実行するには、`cargo run` コマンド（または `cargo r`）を実行します。
**Hello, world!** と表示されるはずです。

```bash
# cargo run
   Compiling hello v0.1.0 (/home/uint/work/hello)
    Finished dev [unoptimized + debuginfo] target(s) in 0.28s
     Running `target/debug/hello`
Hello, world!
```

`Compiling hello v0.1.0` ... という表示が邪魔な場合は、`-q` オプションを使うと良いでしょう。 

```bash
# cargo run -q
Hello, world!
```

また、`cargo run` はコンパイル時に最適化を行わないため、行う場合は明示的に `--release` オプションを付けるようにしましょう。

```bash
# cargo run --release
   Compiling hello v0.1.0 (/home/uint/work/hello)
    Finished release [optimized] target(s) in 0.14s
     Running `target/release/hello`
Hello, world!
```

## なにかこう

?