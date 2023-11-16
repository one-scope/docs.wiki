 Rust で書かれたコードを Python から呼び出したい場合、[pyo3](https://github.com/PyO3/pyo3) クレートを使うことで binding の作成を簡単に行えます。

この文章では、pyo3 の基本的な導入方法を解説します。

[公式ユーザーガイド](https://pyo3.rs/latest) も参考にしてください。

# プロジェクト設定

- [maturin](https://github.com/PyO3/maturin) のインストール
  - maturin は、ビルドや Python モジュールの作成などを担当します
  - ほとんど cargo は使いません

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
name = "sample-crate"
version = "0.1.0"
edition = "2021"

[lib]
name = "sample"
crate-type = ["cdylib"]

[dependencies]
pyo3 = { version = "0.20.0", features = [ "extension-module" ] }
```

# Rust 側コード

まずは簡単な例から見ていきましょう。

- `src/lib.rs` を以下のように記述

```rust
use pyo3::{pyfunction, pymodule, types::PyModule, wrap_pyfunction, PyResult, Python};

/// 2 つの数を足し、文字列として返す
#[pyfunction]
fn sum_as_string(a: usize, b: usize) -> PyResult<String> {
    Ok((a + b).to_string())
}

/// Rust で実装された Python モジュール
/// 関数名は `lib.name` (in Cargo.toml) と同じにしてください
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

- `maturin build` は、ビルドのみを行います
     - `./target/wheels/` に `*.whl` が生成されます

```bash
maturin build # --release
pip install ./target/wheels/*.whl
```

# ロギング

Rust 側で `log::info!(...)` などによりログを出力しても、そのままだと Python 側からログを取得できません。
これを解消するために、`pyo3-log` クレートを使います。

- 依存の追加

```bash
cargo add pyo3-log
cargo add log # このサンプルでは src/lib.rs で log::info!() を使うため追加
```

- `src/lib.rs` の編集

```diff
...

/// 2 つの数を足し、文字列として返す
#[pyfunction]
fn sum_as_string(a: usize, b: usize) -> PyResult<String> {
+   log::info!("a = {a}, b = {b}");
    Ok((a + b).to_string())
}

/// Rust で実装された Python モジュール
/// 関数名は `lib.name` (in Cargo.toml) と同じにしてください
#[pymodule]
fn sample(_py: Python<'_>, m: &PyModule) -> PyResult<()> {
+   pyo3_log::init();
    m.add_function(wrap_pyfunction!(sum_as_string, m)?)?;
    Ok(())
}
```

これで、Python 側からログを確認することができます

```bash
maturin develop -r
python3
>>> import logging
>>> logging.basicConfig(level=logging.INFO)
>>> import sample
>>> sample.sum_as_string(1, 2)
INFO:sample:a = 1, b = 2
'3'
```

# サンプル - 正規表現

[こちらのページの下部（「Python 🤝 Rust」は意外と簡単⁠、それでも「銀の弾丸など無い」）](https://gihyo.jp/article/2023/07/monthly-python-2307)
で紹介されている、
正規表現を使ったコードを高速化してみましょう。

### 改良前

まずは、以下のようにプロジェクトを構成してください。

<details>

<summary>コード例</summary>

- `Cargo.toml`

```toml
[package]
name = "example"
version = "0.1.0"
edition = "2021"

[lib]
name = "replacer"
crate-type = ["cdylib"]

[dependencies]
pyo3 = "0.18.1"
regex = "1.10.2"
```

- `src/lib.rs`

```rust
use pyo3::prelude::*;
use regex::Regex;

// 引数で指定された正規表現を使用して、テキストを置換する関数
#[pyfunction]
fn replace_with_pattern(pattern: &str, text: &str, replacement: &str) -> String {
    let re = Regex::new(pattern).unwrap();
    re.replace_all(text, replacement).to_string()
}

/// A Python module implemented in Rust.
#[pymodule]
fn replacer(_py: Python, m: &PyModule) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(replace_with_pattern, m)?)?;
    Ok(())
}
```

- `bench.py`

```python
import re
import replacer
from timeit import timeit


# 引数で指定された正規表現を使用して、テキストを置換する関数
def replace_with_pattern(pattern, text, replacement):
    return re.sub(pattern, replacement, text)


if __name__ == "__main__":
    pattern = r"\d+"  # 正規表現パターン
    text = "Hello01Python23Rust45with678maturin"  # 置換対象文字列
    replacement = "-"  # 置換する文字列

    loop = 100  # 繰り返し実行回数

    # 本スクリプト内のPython関数を実行
    p_res = timeit(
        lambda: replace_with_pattern(pattern, text, replacement), number=loop
    )
    p_time = p_res / loop * 1_000_000  # 1回あたりの平均実行時間をマイクロ秒で計算
    print(f"Python Avg: {p_time:.2f} μs/call")

    # Pythonバインディングによる実行
    r_res = timeit(
        lambda: replacer.replace_with_pattern(pattern, text, replacement), number=loop
    )
    r_time = r_res / loop * 1_000_000  # 1回あたりの平均実行時間をマイクロ秒で計算
    print(f"Rust Avg: {r_time:.2f} μs/call")
```

</details>

この状態で `python3 bench.py` を実行すると、手元（MacBook Pro M1 Pro）では以下のような結果となりました。
Python の方が速いですね。

```
Python Avg: 1.97 μs/call
Rust Avg: 75.35 μs/call
```

### 改良後

Rust の方が遅いのは、`replace_with_pattern()` が呼ばれるたびに `Regex::new` しているためです。

以下のようにコードを修正します。

<details>

<summary>コード例</summary>

- `src/lib.rs`

```rust
use pyo3::prelude::*;
use regex::Regex;

#[pyclass]
pub struct PyRegex(Regex);

// 文字列を Regex に変換
#[pyfunction]
fn compile(pattern: &str) -> PyRegex {
    let re = Regex::new(pattern).unwrap();
    PyRegex(re)
}

// 引数で指定された正規表現を使用して、テキストを置換する関数
#[pyfunction]
fn replace_with_pattern(pattern: &str, text: &str, replacement: &str) -> String {
    let re = Regex::new(pattern).unwrap();
    re.replace_all(text, replacement).to_string()
}

// 引数で指定された PyRegex を使用して、テキストを置換する関数
#[pyfunction]
fn replace_with_pattern2(pattern: &PyRegex, text: &str, replacement: &str) -> String {
    pattern.0.replace_all(text, replacement).to_string()
}

/// A Python module implemented in Rust.
#[pymodule]
fn replacer(_py: Python, m: &PyModule) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(compile, m)?)?;
    m.add_function(wrap_pyfunction!(replace_with_pattern, m)?)?;
    m.add_function(wrap_pyfunction!(replace_with_pattern2, m)?)?;
    Ok(())
}
```

- `bench.py`

```python
import re
import replacer
from timeit import timeit


# 引数で指定された正規表現を使用して、テキストを置換する関数
def replace_with_pattern(pattern, text, replacement):
    return re.sub(pattern, replacement, text)


if __name__ == "__main__":
    pattern = r"\d+"  # 正規表現パターン
    text = "Hello01Python23Rust45with678maturin"  # 置換対象文字列
    replacement = "-"  # 置換する文字列

    loop = 100  # 繰り返し実行回数

    # 本スクリプト内のPython関数を実行
    p_res = timeit(
        lambda: replace_with_pattern(pattern, text, replacement), number=loop
    )
    p_time = p_res / loop * 1_000_000  # 1回あたりの平均実行時間をマイクロ秒で計算
    print(f"Python Avg: {p_time:.2f} μs/call")

    # Pythonバインディングによる実行
    r_res = timeit(
        lambda: replacer.replace_with_pattern(pattern, text, replacement), number=loop
    )
    r_time = r_res / loop * 1_000_000  # 1回あたりの平均実行時間をマイクロ秒で計算
    print(f"Rust Avg: {r_time:.2f} μs/call")

    # Pythonバインディングによる実行
    r = replacer.compile(pattern)
    r_res = timeit(
        lambda: replacer.replace_with_pattern2(r, text, replacement), number=loop
    )
    r_time = r_res / loop * 1_000_000  # 1回あたりの平均実行時間をマイクロ秒で計算
    print(f"Rust 2 Avg: {r_time:.2f} μs/call")

```

</details>

このように実装することで、Rust の方が速くなります。

```
Python Avg: 1.99 μs/call
Rust Avg: 72.86 μs/call
Rust 2 Avg: 0.60 μs/call
```

