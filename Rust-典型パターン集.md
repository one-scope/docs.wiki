Rust でコードを書き始めて間もない頃は、**理由はよくわからないがコンパイルエラー**から抜け出せなかったり、**見通しの悪いコード**を書いてしまうことが多々あります。

その場合、単純な間違いをしている（e.g. そもそも構文を覚え間違えている、標準ライブラリの機能を自前で実装している）か、**典型的な実装パターンを知らない**ことが大抵の原因です。

この文章では、Rust コンパイラ内部や有名な OSS でも普通に使われている、典型的な実装パターンを紹介します。

なお、[Rust Design Patterns](https://rust-unofficial.github.io/patterns/intro.html) にはより多くのデザインパターンが紹介されているため、そちらを参考にしても良いでしょう。

# あるオブジェクトを、色々な設定を元にして構築したい

小さな構造体のオブジェクトを作る場合は、例えば以下のようなコードを書くでしょう。[[実行]](https://play.rust-lang.org/?version=stable&mode=debug&edition=2021&gist=0512bd3384aaa37742416130473ccc49)

初期化時にフィールドの値を指定したくない場合は、デフォルトの値で埋めることができます。

```rust
#[derive(Debug, Default)]
struct Dog {
    name: String,
    age: usize,
}

fn main() {
    let puppy = Dog {
        name: "Puppy".into(),
        ..Dog::default()
    };
}
```