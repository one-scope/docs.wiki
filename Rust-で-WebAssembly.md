**WIP**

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