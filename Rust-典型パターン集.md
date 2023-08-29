Rust でコードを書き始めて間もない頃は、**理由はよくわからないがコンパイルエラー**から抜け出せなかったり、**見通しの悪いコード**を書いてしまうことが多々あります。

その場合、単純な間違いをしている（e.g. そもそも構文を覚え間違えている、標準ライブラリの機能を自前で実装している）か、**典型的な実装パターンを知らない**ことが大抵の原因です。

この文章では、Rust コンパイラ内部や有名な OSS でも普通に使われている、典型的な実装パターンを紹介します。

なお、[Rust Design Patterns](https://rust-unofficial.github.io/patterns/intro.html) にはより多くのデザインパターンが紹介されているため、そちらを参考にしても良いでしょう。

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
            None => get_location_name(self.position)?
        };
        let timezone = match self.timezone {
            Some(timezone) => timezone,
            None => Timezone::new(self.position)?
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