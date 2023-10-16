Python から Rust で書かれたコードを呼び出したいときは、[pyo3](https://github.com/PyO3/pyo3) クレートを使うことでバインディングの作成が簡単に行えます。

この文章では、pyo3 の基本的な導入方法を解説します。

[公式ユーザーガイド](https://pyo3.rs/latest) も参考にしてください。

# プロジェクト設定

```toml
...

[lib]
...
crate-type = [ "cdylib" ]

[dependencies]
...
pyo3 = { version = "0.20.0", features = [ "extension-module" ] }
```

# Rust 側コード

# Python 側コード