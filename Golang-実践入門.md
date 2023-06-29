実務で Golang を使うための最短ルートを記載する目的です。
使用頻度の低いものなどはどんどん省いていきます。

より Golang らしいコードを書きたい場合は以下のリソースを参照してください。
- [100 Go Mistakes and How to Avoid Them](https://github.com/teivah/100-go-mistakes)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go by Example](https://gobyexample.com/)
- [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments)
- [Go Walkthrough](https://medium.com/go-walkthrough)
- [GOLANGBOT.COM](https://golangbot.com/)
- [How to avoid Go gotchas](https://divan.dev/posts/avoid_gotchas/)
- [Idiomatic Go](https://dmitri.shuralyov.com/idiomatic-go)

# 基礎

## Hello World

リポジトリを作成し、[このリポジトリ](https://github.com/one-scope/golang-devcontainer)の `.devcontainer` ディレクトリ、`.vscode` ディレクトリをコピーします。  
Visual Studio Code を起動して、コマンドパレット(Ctrl + Shift + P)から `Dev Containers: Reopen in Container` を実行して devcontainer を起動します。

リポジトリの直下で以下を実行し、モジュールを初期化します。  
モジュールは、プロジェクトのようなもので依存しているパッケージや Golang のバージョンを管理するものです。  
成功すると `go.mod` ファイルが作成されます。

```bash
$ go mod init github.com/{your-userid}/{your-repository}
```

次に、ソースコードを記述するファイルをつくります。  
Golang のソースコードには拡張子 `.go` をつけます。  
`main` パッケージの `main` 関数がプログラムのエントリポイントとなります。  
エントリポイントのあるファイルは一般的に `main.go` というファイル名をつけます。

```go
package main

func main() {
    println("Hello OneScope.")
}
```

`main.go` ファイルがつくれたら、以下のコマンドでソースコードをビルドします。  
成功するとリポジトリ名と同じ名前の実行ファイルが出力されます。  
この実行ファイルは、OSやCPUアーキテクチャが同じならどこでも動きます。

```bash
$ go build
```

## 型とゼロ値

Golang にはいろいろな型がありますが、とりあえず覚えるべきものだけ列挙します。

|型名   |概要                  |ゼロ値|
|-------|----------------------|------|
|bool   |真偽値を取り扱う      |false |
|int    |整数を取り扱う        |0     |
|float64|浮動小数点数を取り扱う|0     |
|string |文字列を取り扱う      |""    |

※ スライス、マップ、ポインタのゼロ値は `nil` です。

## 変数

変数を宣言するには主に２種類の方法があります。

変数を宣言し初期化するには次のように `変数名 := 値` と記述します。

```go
  v := 10
```

初期化せず、ただ変数を宣言する場合は、`var 変数名 型` と記述します。  
このとき、変数の値はその型のゼロ値です。

```go
 var v int
```

## 制御構文

### if と else

単純な if 文です。条件式に()は必要ありません。

```go
if v == 0 {
    println("v is zero")
}
```

if ～ else 文です。

```go
if v == 0 {
    println("v is zero")
} else {
    println("v is not zero")
}
```

else if 文です。

```go
if v == 0 {
    println("v is zero")
} else if v == 1 {
    println("v is one")
} else {
    println("v is not zero and one")
}
```

Golang では if 文で(C言語の for 文のように)初期化子を記述できます。  
この場合、変数 `v` のスコープは if ～ else を抜けるまで（この例の0～4行目）です。

```go
if v := GetValue(); v == 0 {
    println("v is zero")
} else {
    println("v is not zero")
}
```

### switch

変数 `v` の値によって処理を切り替える switch 文です。  
golang では break は必要なく、いずれかひとつの case を実行したら switch を抜けます。次の case に処理させるには明示的に fallthrough が必要です。

```go
switch v {
    case 0:
    case 1:
    case 2:
    default:
}
```

case にカンマ区切りで複数の値を記述できます。  
この場合、OR条件で `v` が `0` か `1` のときにひとつめの case が実行されます。

```go
switch v {
    case 0, 1:
    case 2:
    default:
}
```

if 文同様に初期化子を記述できます。  
この場合、 変数 `v` のスコープは switch 文を抜けるまでです。

```go
switch v := GetValue(); v {
    case 0, 1:
    case 2:
    default:
}
```

switch に値を渡さずに、case に式を書くこともできます。  
if ~ else if ~ else if ... を繰り返しても書けますが、いずれかひとつの処理を実行することが読み取りやすいので  switch で書くことをオススメします。

```go
switch {
    case v % 2 == 0:
    default:
}
```

### for と for range

一般的な for 文と同じですが、() は不要です。

```go
for i := 0; i < 10; i++ {
    println(i)
}
```

初期化子、反復式を省略して、条件式だけを書くこともできます。  
golang には while が無く、for で表現します。

```go
for true {
    println("infinity")
}
```

初期化子、条件式、反復式を省略すると、無限ループになります。

```go
for {
    println("infinity")
}
```

golang には do ~ while が無く、for と break で表現します。  

```go
for {
    if v == 100 {
        break
    }
}
```

range を使うと、配列、スライス、マップの値を繰り返し処理できます。  
配列、スライスの場合、第1戻り値がインデックス、第2戻り値がインデックス番目の値です。  
マップの場合は、第1戻り値がキー、第2戻り値がキーに対応する値です。  
第1戻り値が不要な場合は、`for _, v := range x` のようにアンダースコアを使用します。  
第2戻り値が不要な場合は、`for i := range x` のようにカンマ以降を省略できます。  
range で受け取った変数は繰り返し処理を行っているあいだ再利用されます。  
ループごとに新たな変数が使用されるわけではないので注意が必要です。

```go
s := []int{1, 2, 3}
for i, v := range s {
    println(i, v)
}
```

```go
s := []int{1, 2, 3}
for i := range s {
    println(i, s[i])
}
```

```go
s := []int{1, 2, 3}
for _, v := range s {
    println(v)
}
```

```go
m := map[string]int{"壱": 1, "弐": 2, "参": 3}
for k, v := range m {
    println(k, v)
}
```

```go
m := map[string]int{"壱": 1, "弐": 2, "参": 3}
for k := range m {
    println(k, v[k])
}
```

```go
m := map[string]int{"壱": 1, "弐": 2, "参": 3}
for _, v := range m {
    println(v)
}
```

### break

break を使うとループを途中で抜けることが可能です。
以下のコードは `i % 5 == 0` を満たすときにループを抜けるため、`i = 5` までしか出力が行われません。

```go
for i := 1; i <= 10; i++ {
    println(i)
    if i % 5 == 0 {
        break
    }
}
```

また、ネストされたループの場合、その break が含まれているスコープの for しか抜けることは無いことに注意してください。

```go
for {
    for {
       break 
    }
    // ここに抜ける
}
```

もしもネストされたループを全て抜けたい場合は `goto` 等を用いることが有効です。

```go
for {
    for {
        goto L
    }
}
L:
```

### continue

continue を使うと continue 移行の処理をスキップして次のループの処理を行うことが可能です。
以下は偶数の総和を求めるコードの例です。

```go
evenSum := 0
for i := 1; i <= 10; i++ {
    if i % 2 != 0 {
        continue
    }
    evenSum += i
}
```

## 関数

### 基本的な関数

引数を受け取らず、何も返さない関数です。

```go
func PrintHello() {
    println("Hello")
}
```

int 型の引数 `v` を受け取り、何も返さない関数です。

```go
func PrintInt(v int) {
    println(v)
}
```

int 型の引数 `v` を受け取り、int 型の戻り値を返す関数です。

```go
func Inclement(v int) int {
    return v + 1
}
```

### 複数の戻り値を返す関数

int 型の引数 `v` を受け取り、int 型と error 型の戻り値を返す関数です。  
Golang ではエラーが発生したかどうかを、最終戻り値の error 型が `nil` かどうかで判断する文化があります。  
一般的に、error 型が非 `nil` の場合、その他の戻り値はゼロ値とします。

```go
func Inclement(v int) (int, error) {
    if v < 0 {
        return 0, errors.New("v is not positive.")
    }
    return v + 1, nil
}
```

### 型引数を受け取る関数

型引数 `V` をとり、`V` 型の引数 `v1`、`v2` を受け取り、大きいほうを返す関数です。  
`v1` と `v2` が比較可能でなければならないため、型引数 `V` に型制約 `constraints.Ordered` を指定します。

```go
func Max[V constraints.Ordered](v1 V, v2 V) V {
    if v1 > v2 {
        return v1
    }
    return v2
}
```

## 構造体(struct)

`struct` は `int` や `string`、また `struct` や `[]int` などのような複数のデータ型をひとまとめにして扱うことのできるデータ型のことです。

**構造体の定義**

以下は todo リストにおける task を struct で定義した際の例です。

```go
type Task struct {
    ID int              // id
    Title string        // タイトル
    Deadline time.Time  // 締め切り日時
    Author string       // 担当者
    Tags []string       // タグ一覧
}
```

**構造体変数の宣言**

```go
task := Task{
    ID: 1,
    Title: "hoge",
    Deadline: time.Now(),
    Author: "onescope",
    Tags: []string{"important", "easy"},
}
```

構造体へのポインタとして宣言する場合は `&` をつければ良いです。

```go
task := &Task{
    ID: 1,
    Title: "hoge",
    Deadline: time.Now(),
    Author: "onescope",
    Tags: []string{"important", "easy"},
}
```

**構造体のフィールドへのアクセス**

`{構造体変数}.{フィールド}` でアクセスをすることが可能です。

```go
fmt.Println(task.Title)  // hoge
task.Title = "fuga"
fmt.Println(task.Title)  // fuga
```

## slice

slice とは可変長配列のことを指します。名前の通り、動的に配列のサイズを変更することが可能です。

宣言は以下のようにして行います。

```go
s := []int{}
```

サイズ、キャパシティを与えて宣言することも可能です。

```go
s := make([]int, 0, 100)
```

要素の追加は append ビルトイン関数で可能です。

```go
s := make([]int, 0)
s = append(s, 1)
```

要素の削除はスライスをすることで可能であり、ビルトイン関数は特に存在しません。

```go
s := []int{1, 2, 3}
s = s[:len(s)-1] // 3 が削除される
```

## map

map とは連想配列のことを指します。slice や array は int でしか indexing をすることはできませんが、map を使うことで string や struct などを key として indexing をすることが可能となります。

宣言は以下のようにして行います。

```go
m := map[string]int{}
```

また、slice と同様にサイズを与えて宣言を行うことも可能です。

```go
m := make(map[string]int, 10)
```

key と value の格納は以下のようにして行います。

```go
m := map[string]int{}
m["key"] = 100
```

特定の key を map から削除する際は以下のようにします。

```go
m := map[string]int{"key": 100}
delete(m, "key")
```

map は array や slice と同様に走査をすることが可能です。
`for key, value := range map` のようにします。

```go
m := map[string]int{"key": 100}
for k, v := range m {
    println(k, v)
}
```

**注意**

map を走査する際、map から key と value が取り出される順番はランダムとなることに注意してください。
https://go.dev/play/p/gsKlsUSw7nU

## パッケージ

パッケージとは、関数や型などを一まとめにしたもののことです。
私たちがいつも書く `package main` は、その Go ソースファイルが main パッケージに属することを意味しています。また、main パッケージは複数のパッケージの中でも一番最初に実行されるパッケージであることを意味します。

具体的な例として、以下のような Go プロジェクトを考えてみましょう。

```
.
├── cow
│  └── cow.go
├── go.mod
└── main.go
```

`main.go`

```go
package main

import "example/cow"

func main() {
	cow.Say("hi!")
}
```

`cow.go`

```go
package cow

import "fmt"

func Say(message string) {
	fmt.Printf("🐮 < %s\n", message)
}

func say(message string) {
	fmt.Printf("🐃 < %s\n", message)
}
```

`go.mod`

```go
module example

go 1.20
```

自分で package を作成してそれを import したい場合、import の箇所に `{module_name}/{path/to/package}` という形式で記述すれば良いです。
例えば、今回の場合は module name が `example` であり、`cow` package は module のルート(一番上)から見て `/cow` にあるため、import するときは `import example/cow` というように記述をすれば良いです。
また、外部パッケージの関数や型を使う時は、使いたいものの前に `{package_name}.` を付ければ良いです。これは `fmt.Println` などと同様です。

**注意**

Go では関数や型を外部パッケージに公開するかは名前の先頭が大文字か小文字かで区別され、大文字なら公開(public)、小文字なら非公開(private)となります。そのため、main package で cow package の `say()` を呼ぼうとしても、`say()` は private な関数なので呼び出しをすることができないことに注意してください。


## エラーハンドリング

## 標準パッケージ

### os パッケージ

### path パッケージと filepath パッケージ

### fmt パッケージ

### io パッケージ

### log パッケージ

### strings パッケージと bytes パッケージ

### strconv パッケージ

## 構造体メソッド

## インターフェース

### io.Reader を満たす MyReader をつくる

### MyReader を直接変更せず、io.ReadCloser を満たすように拡張するユーティリティをつくる

### 標準パッケージが提供する interface を知る

## 外部パッケージ

### go mod init

### go get

### go mod tidy

### go mod vendor

## error 型をつくる

## CLI をつくる

### flag パッケージ

### 標準出力と標準エラー出力（一般）

### オプション引数とコマンド引数（一般）

### 標準入力とパイプ（一般）

### github.com/urfave/cli パッケージでサブコマンドをつくる

### リリースする

クロスビルド

github Release ページ

git tag

セマンティックバージョニング

## WebServer をつくる

### net/http パッケージ

### http.Handler と http.HandlerFunc

### URL クエリパラメータ（一般）

### Status Code（一般）

200
401
403
404
500

### Response Header（一般）

Content-Type
Content-Length

### Response Body（一般）

### github.com/go-chi/chi パッケージでのルーティング

パスパラメータ

### Request Header（一般）

### Request Body（一般）

io.LimitReader

### REST API を実装する

encoding/json パッケージ

### リリースする

Dockerize する

マルチステージビルド

.dockerignore

volume の永続化

ポートの expose

docker-compose

github Release ページ

git tag

セマンティックバージョニング

## go キーワード

### 関数を非同期で実行する

### chan による待ち合わせ

### sync.WaitGroup による待ち合わせ

### golang.org/x/sync/errgroup パッケージによる待ち合わせ

## 排他制御

### ミューテックス

sync.Mutex、sync.RWMutex

### セマフォ

chan を使ったセマフォ

### sync/atomic パッケージ

### golang.org/x/sync/singleflight パッケージ 

## context パッケージ

### withCancel でキャンセルする

### WithCancelCause でキャンセルされた理由を伝搬する

## 関数を受け取る関数

## 関数を返す関数

## 関数メソッド

## reflect パッケージ

## type アサーション

## type switch

## chan と select

## context.WithCancel
