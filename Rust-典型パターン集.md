Rust でコードを書き始めて間もない頃は、**理由はよくわからないがコンパイルエラー**から抜け出せなかったり、**見通しの悪いコード**を書いてしまうことが多々あります。

その場合、単純な間違いをしている
（e.g. そもそも構文を覚え間違えている、
標準ライブラリの機能を自前で実装している）か、
**典型的な実装パターンを知らない**ことが大抵の原因です。

この文章では、Rust コンパイラ内部や有名な OSS でも広く使われている、典型的な実装パターンを紹介します。

なお、典型的なデザインパターンについては [Rust Design Patterns](https://rust-unofficial.github.io/patterns/intro.html) にまとめられているため、そちらを参考にしても良いでしょう。

# ファイルの読み書き

## 読み込み

- 一度にすべて読み込む

```rs
use std::fs;

fn main() {
    let filename = "input.txt"; // 読み込むファイルの名前

    match fs::read_to_string(filename) {
        Ok(body) => {
            println!("{}", body)
        }
        Err(error) => {
            panic!("Failed to read file: {error}")
        }
    }
}
```

## 書き込み

- 一度にすべて書き込む

```rust
use std::fs::File;
use std::io::Write;

fn main() {
    let filename = "output.txt"; // 書き込むファイルの名前
    let contents = "Hello, Rust!"; // ファイルに書き込む内容

    let mut file = match File::create(filename) {
        Ok(file) => file,
        Err(error) => {
            panic!("Failed to create file: {error}")
        }
    };

    match file.write_all(contents.as_bytes()) {
        Ok(_) => println!("File written successfully"),
        Err(error) => panic!("Failed to write file: {error}"),
    }
}
```

# 文字列を一文字づつ読む

- 一文字の定義については公式ドキュメントを参照してください
  - > The char type represents a single character. More specifically, since ‘character’ isn’t a well-defined concept in Unicode, char is a ‘Unicode scalar value’.
    >
    > https://doc.rust-lang.org/std/primitive.char.html

```rust
fn main() {
    let string = "hello world"; // 対象となる文字列

    for c in string.chars() {
        println!("{c}"); // 1行に1文字づつ表示
    }
}
```

# `String` と `&str` の使い分け

一度ドキュメントに目を通しておくと良いでしょう。

- `String`: [公式ドキュメント](https://doc.rust-lang.org/std/string/struct.String.html)
- `str`: [公式ドキュメント](https://doc.rust-lang.org/std/primitive.str.html)

これらの使い分けを一言で表すのは難しいですが、以下のようにパターン分けすることはできます。

### 関数の引数・戻り値

- 引数は `&str` で受け取ることが多い
- 戻り値は `String` で返すことが多い

```rust
fn greet(s: &str) -> String {
    format!("Hello, {}!", s)
}

//
// その他...
//

// これはできない
fn greet(s: &str) -> &str {
    format!("Hello, {}!", s)
}

// できるが、これを選ぶ意味がない
fn greet(s: &String) -> &str {
    format!("Hello, {}!", s)
}

// できるが、これを選ぶ意味がない
// 書き捨てるコードならこれでも良い （スクリプト言語の文字列は String のようなものだから）
fn greet(s: String) -> String {
    format!("Hello, {}!", s)
}

// in-place に書き換えたいなら、こうするしかない
fn greet(s: &mut String) {
    *s = format!("Hello, {}!", s);
}
```

もちろん例外もあります

```rust
// String を返す必要はない
fn first_half(s: &str) -> &str {
    assert!(s.len() >= 2);
    &s[..s.len() / 2]
}
```

### 構造体に文字列を持たせる

- 基本的に `String` を持たせた方が楽ではある

```rust
struct Person {
    name: String,
}
```

- `&str` を持たせる場合は、ライフタイムを考慮する必要がある
  - ライフタイムは伝播していく点に注意

```rust
struct Person<'a> {
    name: &'a str,
}

struct People<'a> {
    people: Vec<Person<'a>>, // ライフタイムが伝播していく
}
```

# グラフの作り方

<details>
<summary>内容を見る</summary>

簡単のため、ここでは木を構築する。

- 一般的な方法

```rust
#[derive(Debug)]
enum Node {
    Binary(Box<Node>, Box<Node>),
    Leaf(i32),
}

fn main() {
    let tree = Node::Binary(Box::new(Node::Leaf(1)), Box::new(Node::Leaf(2)));
    println!("{:#?}", tree);
}
```

- あるノードを複数ノードが参照するなら
- ノード同士が相互に参照する場合があるなら

```rust
use typed_arena::Arena;

#[derive(Debug)]
enum Node<'a> {
    Binary(&'a Node<'a>, &'a Node<'a>),
    Leaf(i32),
}

fn main() {
    let arena = Arena::new();
    let l1 = arena.alloc(Node::Leaf(1));
    let l2 = arena.alloc(Node::Leaf(2));
    let root = arena.alloc(Node::Binary(l1, l2));
    println!("{:#?}", root);
}
```

- `typed_arena` に求めるもの + グラフを構築した後編集もしたいなら

```rust
use std::fmt::{self, Display, Formatter};

use id_arena::{Arena, Id};

#[derive(Debug)]
enum Node {
    Binary(Id<Node>, Id<Node>),
    Leaf(i32),
}

struct DisplayNode<'a> {
    arena: &'a Arena<Node>,
    root: Id<Node>,
}

fn main() {
    let mut arena: Arena<Node> = Arena::new();
    let l1 = arena.alloc(Node::Leaf(1));
    let l2 = arena.alloc(Node::Leaf(2));
    let root = arena.alloc(Node::Binary(l1, l2));
    println!(
        "{}",
        DisplayNode {
            arena: &arena,
            root
        }
    );
}

impl<'a> Display for DisplayNode<'a> {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        match self.arena[self.root] {
            Node::Binary(l, r) => {
                write!(
                    f,
                    "Binary({}, {})",
                    DisplayNode {
                        arena: self.arena,
                        root: l
                    },
                    DisplayNode {
                        arena: self.arena,
                        root: r
                    }
                )
            }
            Node::Leaf(i) => write!(f, "Leaf({})", i),
        }
    }
}

```

</details>

# 複雑な構造体の初期化

シンプルな構造体のオブジェクトを作る場合は、例えば以下のようなコードを書くでしょう。[[実行]](https://play.rust-lang.org/?version=stable&mode=debug&edition=2021&gist=0512bd3384aaa37742416130473ccc49)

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

より大きくて複雑な構造体のオブジェクトを作る場合、**Builder パターン**が役に立ちます。[[実行]](https://play.rust-lang.org/?version=stable&mode=debug&edition=2021&gist=ea05749992bb31c716b98c84974d845b)

Builder パターンとは、ある構造体 `Foo` を作るためのビルダー `FooBuilder` を定義する方法です。`FooBuilder` を使って初期値を設定し、最後に`FooBuilder::build()`を呼んで`Foo`のオブジェクトを構築します。

特に、`FooBuilder::build()` を呼ぶ際に、指定されていないフィールド値を自動で計算したり、値を validate したりすることができるため便利です。

```rust
#![allow(dead_code)]

fn main() {
    let _g = GeolocationBuilder::new(Position(36.0, 138.0))
        .build()
        .unwrap();
    let _f = GeolocationBuilder::new(Position(36.0, 138.0))
        .name("Japan")
        .build()
        .unwrap();
    // 今は緯度・経度に負の値を許容しないので、unwrap で失敗する
    let _fails = GeolocationBuilder::new(Position(-1.0, 138.0))
        .build()
        .unwrap();
}

/// 地球上のある点を表現する (緯度, 経度)
#[derive(Debug, Default, Clone, Copy)]
struct Position(f32, f32);

/// 地球上のある地点についての情報を表現する
#[derive(Debug, Default)]
struct Geolocation {
    name: String,
    position: Position,
    timezone: Timezone,
}

#[derive(Debug, Default)]
struct Timezone(String);

/// これがビルダー
#[derive(Debug, Default)]
struct GeolocationBuilder {
    name: Option<String>,
    position: Position,
    timezone: Option<Timezone>,
}

impl GeolocationBuilder {
    fn new(position: Position) -> Self {
        Self {
            position,
            ..Self::default()
        }
    }
    
    fn name(mut self, name: impl Into<String>) -> Self {
        self.name = Some(name.into());
        self
    }
    
    fn timezone(mut self, timezone: Timezone) -> Self {
        self.timezone = Some(timezone);
        self
    }

    fn build(self) -> Option<Geolocation> {
        let position = self.position;
        let name = match self.name {
            Some(name) => name,
            None => get_location_name(position)?
        };
        let timezone = match self.timezone {
            Some(timezone) => timezone,
            None => Timezone::new(position)?
        };
        Some(Geolocation {
            position,
            name,
            timezone
        })
    }
}

impl Timezone {
    /// 本当は緯度・経度からタイムゾーンを計算して返す関数
    /// おかしな Position に対しては None を返す
    fn new(pos: Position) -> Option<Self> {
        if pos.0 < 0.0 || pos.1 < 0.0 {
            return None;
        }
        Some(Self(String::new()))
    }
}

/// 本当は緯度・経度から地点の名前を検索して返す関数
/// たまに失敗するので Option を返す
fn get_location_name(_pos: Position) -> Option<String> {
    Some(String::new())
}
```
