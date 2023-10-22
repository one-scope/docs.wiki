 Rust で書かれたコードを Python から呼び出したい場合、[pyo3](https://github.com/PyO3/pyo3) クレートを使うことで binding の作成を簡単に行えます。

この文章では、pyo3 の基本的な導入方法を解説します。

[公式ユーザーガイド](https://pyo3.rs/latest) も参考にしてください。

# プロジェクト設定

- [maturin](https://github.com/PyO3/maturin) のインストール
  - maturin は、ビルドや Python モジュールの作成などを担当します

```bash
python3 -m venv env
. env/bin/activate
python3 -m pip install maturin
```

- `maturin init` でプロジェクトを作成できます

```bash
maturin init
# 以下のように質問されるので、pyo3 を選択してください:
#
#  ? 🤷 Which kind of bindings to use?
#   📖 Documentation: https://maturin.rs/bindings.html ›
# ❯ pyo3
#   rust-cpython
#   cffi
#   uniffi
#   bin
```

- `Cargo.toml` の設定
    - ここでは、`name` を `sample` としてください
    - この名前が Python モジュールの名前になります

```toml
[package]
name = "sample"
version = "0.1.0"
edition = "2021"

[lib]
name = "sample"
crate-type = ["cdylib"]

[dependencies]
pyo3 = { version = "0.20.0", features = [ "extension-module" ] }
```

# Rust 側コード

- `src/lib.rs` を以下のように記述

```rust
use pyo3::{pyfunction, pymodule, types::PyModule, wrap_pyfunction, PyResult, Python};

/// Formats the sum of two numbers as string.
#[pyfunction]
fn sum_as_string(a: usize, b: usize) -> PyResult<String> {
    Ok((a + b).to_string())
}

/// A Python module implemented in Rust. The name of this function must match
/// the `lib.name` setting in the `Cargo.toml`, else Python will not be able to
/// import the module.
#[pymodule]
fn sample(_py: Python<'_>, m: &PyModule) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(sum_as_string, m)?)?;
    Ok(())
}
```

# ビルドと実行

- `maturin develop` は、ビルドと venv 環境へのインストールを行います

```bash
maturin develop # --release をつけると最適化
# 作成したモジュールを import できる
python3
>>> import sample
>>> sample.sum_as_string(1, 2)
'3'
```

# Python 側コード
