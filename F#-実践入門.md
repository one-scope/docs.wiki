実務で F# を使うための最短ルートを記載する目的です。  
使用頻度の低いものなどはどんどん省いていきます。  
開発環境は [F# はじめの一歩](FSharp-%E3%81%AF%E3%81%98%E3%82%81%E3%81%AE%E4%B8%80%E6%AD%A9.md) で解説した F# Notebook を使う前提です。

# 基礎

## 変数

変数を宣言するには `let` を使います。

```fsharp
let x = 42
```

変数は一度初期化したらその値を変更することができません。  
最初は書きづらいと感じるかもしれませんが、F# に慣れるとほとんど苦にならなくなります。

複数の変数をいっぺんに初期化することもできます。

```fsharp
let x, y, z = 1, 2, "hoge"
```

## 関数

関数を宣言するのも、変数と同じ `let` を使います。  
下の例は `x` を引数として `x + 1` の値を返す関数 `func` を定義しています。  
関数内部の最後の式の結果が自動的に関数の戻り値となります。

```fsharp
let func x = x + 1
```

2引数関数を定義する場合は、引数をスペース区切りで指定します。  
下の例は `x` と `y` を引数として `x + y` の値を返す関数 `func2` を定義しています。

```fsharp
let func2 x y = x + y
```

1つの式で終わるような単純な関数ではなく、もっと複雑な関数も書けます。  
F# ではブロックをインデントの深さで表しますので、以下の関数内の2行の式は同じブロック内にあるとみなされます。

```fsharp
let func3 x =
    let y = x + 1
    y * 2
```

関数を呼び出す方法は、定義する時と同じように引数をスペース区切りで指定します。

```fsharp
let two = func 1
let three = func2 1 2
let four = func3 1
```

関数は複数の戻り値を返すこともできます。

```fsharp
let func4 x = x + 1, x + 2
let five, six = func4 4
```

関数内に関数を定義することもできます。  
関数内に定義された関数はその関数内部からしか呼び出すことはできません。  

```fsharp
let func5 x =
    let funcInner y = y + 1
    funcInner (x * 2)
let seven = func5 3
// let eight = funcInner 7  ←関数内関数を外から呼び出すのは無理
```

再帰関数（関数内部で自分自身を呼び出す関数）を定義するには、`let rec` と宣言する必要があります。  
下の例は `0` から `n` までの合計を求める再帰関数 `sum` を定義しています。

```fsharp
let rec sum x = if x = 0 then 0 else x + sum (x - 1)
```

変数宣言と関数宣言がなぜ同じ `let` という構文なのかというと、F# は関数型言語と呼ばれているだけあって、変数も関数と同じように扱うからです。  
変数と関数のどちらも定義に対して `let` で名前を付けただけと理解すればよいです。

## 基本的な型

数値型には int32、int64、float などが存在します。  
変数の型は代入された値から勝手に推論されます。（型がないわけではありません）

```fsharp
let i32 = 42
let i64 = 12345678901L
let f = 3.14
```

文字型は''で1文字を囲むことで表現できます。文字列型は""で表現できます。

```fsharp
let ch = 'a'
let str = "文字列"
```

真偽値を扱う `bool` 型も存在します。

```fsharp
let t = true
let f = false
```

F# ではすべてが式なので、下の例のように一見ただの出力処理であっても式として評価されて値を返します。  
下の例の場合は、値に意味がないことを表す `Unit` という型の唯一の値 `()` が `x` に代入されます。

```fsharp
let x = printfn "Hello, world!"
```

変数や関数の型は勝手に推論されるので普段は指定する必要はないのですが、下のような書き方で型を明示的に指定することもできます。

```fsharp
let x: int = 1
```

関数の引数や戻り値の型を指定したい場合、引数は()で囲ってその中で型を指定し、戻り値は()を付けずにそのまま指定します。

```fsharp
let func (x: int): int = x + 1
```

## if 式

単純な if ～ then 式です。条件式を()で囲む必要はありません。

```fsharp
// F# では等しいかどうかの判定をする演算子は == ではなく =
if x = 0 then printfn "0です"
```

if ～ then ～ else 式です。  
関数のところでも書いた通り、F# ではブロックをインデントの深さで表します。

```fsharp
if x = 0 then
    printfn "0です"
    printfn "ここもthenブロックの中です"
else
    printfn "0ではありません"
    printfn "ここもelseブロックの中です"
```

else if は `elif` というキーワードで書けます。

```fsharp
if x = 0 then printfn "0です"
elif x = 1 then printfn "1です"
else printfn "0でも1でもありません"
```

F# では if も式なので、条件に応じて値を返してくれます。  
式として使う場合、else は必須です。

```fsharp
let y = if x = 0 then "0です" else "0ではありません"
```

## match

match 式を使って、変数の値によって処理を切り替えることができます。
他言語の switch と似ていますが、さらに強力です。  
break は必要なく、いずれかひとつのケースを実行したら match を抜けます。  
`_` はどんな値にもマッチするワイルドカードで、これを使ってどの条件にも当てはまらなかった場合の default 句を書くことができます。

```fsharp
match x with
| 0 -> printfn "0です"
| 1 -> printfn "1です"
| _ -> printfn "0でも1でもありません"
```

`|` を連続させることで複数の値を記述できます。  
下の例の場合、OR条件で `x` が `0` か `1` のときにひとつめの分岐が実行されます。

```fsharp
match x with
| 0 | 1 -> printfn "0か1です"
| _ -> printfn "0でも1でもありません"
```

複数の値をいっぺんに判断することができます。  
`_` によるワイルドカードはひとつの変数に対してだけ使うこともできますし、すべての変数全体に対して使うこともできます。

```fsharp
match x, y with
| 0, 0 -> printfn "両方とも0です"
| 0, _ -> printfn "xは0ですがyは0ではありません"
| _, 0 -> printfn "yは0ですがxは0ではありません"
| _ -> printfn "両方とも0ではありません"
```

match 式は「パターンマッチ」とも呼ばれ、もっと多彩なマッチを実現することができます。  
例えば F# には `Option` 型と呼ばれる、有効な値がある場合を表す `Some` というパターンと、値がない場合を表す `None` というパターンのどちらかの値を取るものがあります。  
この `Option` 型の値が `Some` と `None` の場合で分岐させて、さらに `Some` の場合は中身の値も取り出したい場合、match 式を使って以下のように書けます。

```fsharp
match x with
| Some(value) -> printfn $"Someです。中身の値は {value}"
| None -> printfn "Noneです"
```

なお、上の例のように文字列内に変数の値を埋め込みたい場合は、文字列の先頭に `$` をつけて文字列内では変数を `{}` で囲みます。

パターンマッチでできることを知りたい場合、以下のページを見てください。

- パターンマッチ

## for 式

一般的な言語と同じような for 式を書くことができますが、F# では基本的に変数に再代入することができないため、変数の値を変化させながら繰り返し処理を行うような用途には使いません。  
単に繰り返し出力するような時に使います。

```fsharp
for i in 0 .. 9 do
    printfn $"iの値は{i}です"
```

一般的な言語と違って、F# の for 式はできることが非常に限られています。  
break や continue も存在しません。  
ではどうすれば他の言語のような柔軟な繰り返し処理を行えるでしょうか？

F# での繰り返し処理はリストなどのコレクションを操作する関数を使って行います。

## リスト、配列、シーケンス

for 式を使ってリストを作ることができます。  
リストとは同じ型の値を格納できるイミュータブル（代入不可能）な単方向リンクリストです。  
先頭への挿入・削除は速いですがランダムアクセスは遅いです。関数型言語ではよく使われます。

下の例では `1`～`10` の値を格納したリストが変数 `lst` に代入されます。

```fsharp
let lst = [for i in 0 .. 9 -> i + 1]
```

for 式には `->` を使って単純に値を出力する書き方と、`do` の後に複雑な式を書いた後に `yield` で出力する書き方があります。

```fsharp
let lst =
    [for i in 0 .. 9 do
        let x = i + 1
        let y = x * 2
        yield y
    ]
```

1ずつ増えていく連番の数値をリストにしたい場合、単に `[0 .. 9]` と書くだけでもリストを作成可能です。  
下の例で作っている2つのリストは同じ内容となります。

```fsharp
let lst1 = [for i in 0 .. 9 -> i]
let lst2 = [0 .. 9]
```

増分を自分で指定することもできます。下の例では増分を `-1` に指定して、`9`から`0`まで1ずつ減っていくリストを作成しています。

```fsharp
let lst = [9 .. -1 .. 0]
printfn $"{lst}"  // [9; 8; 7; 6; 5; 4; 3; 2; 1; 0]
```

また、for 式みたいな繰り返し処理ではなく、要素の値を列挙してリストを作成することもできます。  
`,` で値を区切るのではなく `;` で値を区切るのに注意してください。

```fsharp
let lst = [3; 1; 4; 1; 5]
```

以下のように1行ずつ要素を書いていくこともできます。この場合は `;` 区切り文字は不要で、行の区切りが要素の区切りとみなされます。

```fsharp
let lst = [
    3
    1
    4
    1
    5
]
```

リストと同じように配列を作ることもできます。  
リストは `[ ]` で囲みましたが配列は `[| |]` で囲みます。  
配列はミュータブル（代入可能）でランダムアクセスは速いですが固定長なので挿入・削除は遅いです。  
副作用を嫌う関数型言語ではあまり使われませんが、ランダムアクセスが必要な場面では役立ちます。

```fsharp
let arr = [|for i in 0 .. 9 -> i + 1|]
```

さらに「シーケンス」というものも作成することができます。  
シーケンスはそれが作られた段階ではまだ評価はされておらず、単に設計図だけが作られた状態で、シーケンスの中身を実際に見に行くタイミングで始めて評価されます。  
このようにシーケンスは遅延評価される特徴を活かして非常に多くの場面で使われます。  
シーケンスは `seq { }` で囲って定義します。

```fsharp
let sequence = seq { for i in 0 .. 9 -> i + 1 }
```

リストや配列とシーケンスの評価タイミングの違いは、以下のコードを実行すると理解できます。

```fsharp
let lst = [
    for i in 0 .. 2 do
        printfn $"リストの{i}番目"
        yield i
]
printfn "リストは作成されたタイミングで評価されるので「リストのn番目」が既に出力されている"
printfn $"%A{lst}"

let sequence = seq {
    for i in 0 .. 2 do
        printfn $"シーケンスの{i}番目"
        yield i
}
printfn "シーケンスは作成されたタイミングではまだ評価されないので「シーケンスのn番目」はまだ出力されていない"
printfn $"%A{sequence} ← このシーケンス内容の出力処理でシーケンスの中身に触れるので、始めてシーケンスの内容が評価される"
```

実行すると以下の出力結果となります。

```
リストの0番目
リストの1番目
リストの2番目
リストは作成されたタイミングで評価されるので「リストのn番目」が既に出力されている
[0; 1; 2]
シーケンスは作成されたタイミングではまだ評価されないので「シーケンスのn番目」はまだ出力されていない
シーケンスの0番目
シーケンスの1番目
シーケンスの2番目
seq [0; 1; 2] ← このシーケンス内容の出力処理でシーケンスの中身に触れるので、始めてシーケンスの内容が評価される
```

配列もシーケンスも、リストの時に紹介した初期化方法をすべて使うことができます。

```fsharp
let arr = [|
    3
    1
    4
    1
    5
|]
let seq = seq { 1 .. 9 }
```

### リストなどを操作するための関数

リスト・配列・シーケンスには、それらを操作するための関数が豊富に用意されています。  
F# では繰り返し処理をしたい際は for ではなくこれらコレクション関数を使用します。

以下では主にリスト用の関数を紹介しますが、同じ関数が配列用・シーケンス用にも用意されています。

例えばリストの長さを知るためには `List.length` 関数を使用します。

```fsharp
let lst = [1 .. 10]
let len = List.length lst
```

配列の長さを知るためには同様に `Array.length` 関数を使い、シーケンスの長さを知るためには `Seq.length` 関数を使います。

リストの中身を変換した新しいリストを返す `List.map` 関数は非常によく使用します。  
`List.map` 関数ではどういうルールで変換するかを決める関数を引数に与えます。  
下の例では `result` には `2`～`11` の値が格納されたリストが返されます。  

```fsharp
let source = [1 .. 10]
let add1 x = x + 1
let result = List.map add1 source
```

`List.map` 関数はあくまで元のリストから新しいリストを作って返すので、元のリストは何も変更されてません。

```fsharp
printfn $"source = %A{source}"
printfn $"result = %A{result}"
```

上を実行すると下のように出力されます。元のリスト `lst` が変わっていないことが分かります。

```
source = [1; 2; 3; 4; 5; 6; 7; 8; 9; 10]
result = [2; 3; 4; 5; 6; 7; 8; 9; 10; 11]
```

条件に合った要素だけを抽出する `List.filter` 関数もあります。  
条件を表す関数を引数に与え、その条件を表す関数の結果が `true` になる要素だけが残された新しいリストを返します。  
下の例では2で割った余りが0、つまり偶数の要素のみが残ったリストが返されます。

```fsharp
let source = [1 .. 10]
let isEven x = x % 2 = 0
let result = List.filter isEven source
```

`source` と `result` を両方出力すると以下のようになります。`List.filter` 関数も元のリストには変更を加えていないことがわかります。

```
source = [1; 2; 3; 4; 5; 6; 7; 8; 9; 10]
result = [2; 4; 6; 8; 10]
```

リストの中身に対して集計を行う `List.fold` 関数もよく使用します。  
`List.fold` 関数があれば一般的な for ループでできることはほぼ可能となります。  
（実行効率のよい break 以外は可能となります）  
`List.fold` 関数では、「どのような集計を行うかを決める関数」を第1引数に、集計値の初期値を第2引数に、集計対象のリストを第3引数に指定します。  
「どのような集計を行うかを決める関数」は、集計中の途中結果を第1引数に、次の要素の値を第2引数に受け取って、集計結果を更新した結果を返す関数となります。  
下の例はリスト内の要素の合計値を `List.fold` を使って求めています。

```fsharp
let sum s x = s + x  // s が集計中の途中経過（つまり合計の途中経過）、x が次の要素の値
let result = List.fold sum 0 [1 .. 10]
printfn $"result = {result}"  // result = 55
```

`List.map` や `List.fold` のように引数に関数を渡す場合に、わざわざ事前に関数を定義しておく必要があるのは面倒です。  
実は事前に関数を定義しなくても、その場で関数の内容を書くことができます。これをラムダ式といいます。  
ラムダ式は `fun` の後に引数を書き、`->` の後に処理を書きます。普通の関数のように `=` ではなく `->` を使うのに注意です。  
ラムダ式を使って上の `List.fold` と同じことをする例は下のようになります。

```fsharp
let result = List.fold (fun s x -> s + x) 0 [1 .. 10]
```

ちなみに、加算の演算子 `+` を()で囲むことで関数化することができます。（`+`だけでなく他の演算子も同様です）  
`(+)` 関数は2引数を受け取って加算した結果を返す関数となります。  
つまり上の `List.fold` の関数部分に単に `(+)` 関数を渡すことでも同じ結果が得られます。

```fsharp
let result = List.fold (+) 0 [1 .. 10]
```

このように、F# には多種多様なコレクション操作関数が用意されています。  
コレクション操作関数を使うことで、F# の for では実現できなかった break や continue 相当のことも実現できます。  
コレクション操作関数についてもっと知りたければ、以下のページを見てください。

- コレクションを変換したい時に使う関数
- コレクションを畳み込み・集計したい時に使う関数
- コレクションの要素を絞り込みたい時に使う関数
- コレクションを探索したい時に使う関数
- コレクションを平坦にしたい時に扱う時に使う関数

## 自分で定義する型

自分で型を定義する場合、`type` という構文を使います。

### レコード（複数のプロパティを持つ型）

複数のプロパティを持つ型のことを「レコード」と呼びます。  
レコードは以下のように定義します。

```fsharp
type Person = {
    Name: string
    Age: int
}
```

以下のように `;` 区切りで1行にまとめて書くこともできます。

```fsharp
type Person = { Name: string; Age: int }
```

レコードの値を作る方法は以下のようになります。  
特に型名を指定しなくても、要素の名前と型が一致しているので自動的に `Person` 型とみなされています。

```fsharp
let alan = {
    Name = "アラン・スミシー"
    Age = 42
}
```

レコードの値を作る時でも以下のように1行で書くこともできます。

```fsharp
let alan2 = { Name = "アラン・スミシー"; Age = 42 }
```

レコードのプロパティにアクセスするには、他の言語と同じように `.` を付けます。

```fsharp
let name = alan.Name
let age = alan.Age
```

レコードのプロパティも一度初期化した値を変更することはできません。  
その代わり、他のレコードのプロパティを受け継ぎつつ一部のプロパティだけ変更した新しいレコード値を作ることができます。  
下の例はアラン・スミシーさんが1歳年をとった後のレコード値となります。  
`alan` のプロパティの値を受け継ぎつつ、`Age` は新しい値に変更しています。

```fsharp
let alan3 = { alan with Age = alan.Age + 1 }
```

レコード同士の比較をした場合、プロパティがすべて等しければレコード同士も等しいとみなされます。

```fsharp
if alan = alan2 then printfn "alanとalan2は等しい" else printfn "alanとalan2は等しくない"  // alanとalan2は等しい
if alan = alan3 then printfn "alanとalan3は等しい" else printfn "alanとalan3は等しくない"  // alanとalan3は等しくない
```

レコード定義に `with` を付けて、続けて関数やプロパティなどのメンバーを追加することもできます。  
下の例では、以下のメンバー関数やプロパティを定義しています。

- 与えられた `Person` 型の値に1歳加算した新しい値を返す `AddAge` メンバー関数
- 名前の文字数を返す `NameLength` プロパティ
- インスタンスを文字列化する共通の `ToString()` メンバー関数をオーバーライド
- 
`static` を付けたメンバーは `型名.メンバー名` で呼び出し、`static` が付かないメンバーは `値名.関数名` で呼び出します。

```fsharp
type Person = { Name: string; Age: int }
with
    static member AddAge person = { person with Age = person.Age + 1 }
    // メンバーの名前に付いている `this.` はメンバーの定義内で自分自身を表す識別子を表す
    member this.NameLength = String.length this.Name
    // 自分自身を表す識別子を `self` にしてみた例
    override self.ToString() = $"名前={self.Name}, 年齢={self.Age}"

let alan = Person.AddAge { Name = "アラン・スミシー"; Age = 42 }
printfn $"{alan.ToString()} の名前の長さは {alan.NameLength}"  // 名前=アラン・スミシー, 年齢=43 の名前の長さは 8
```

レコードは事前に型の宣言が必要ですが、型の宣言なしにいきなりレコードを使うこともできます。  
型の宣言なしに使えるレコードのことを匿名レコードと呼びます。  
匿名レコードは `{| |}` で囲って使います。

```fsharp
let anonymous = {|
    AnimalType = "Cat"
    Age = 3
    Color = "Black"
|}
```

匿名レコードも `;` 区切りで1行で書くこともできます。

```fsharp
let anonymous2 = {| AnimalType = "Dog"; Color = "White"; Age = 5 |}
```

匿名レコードにもちゃんと型が定義され、プロパティの名前と型がすべて一致すれば同じ型とみなされます。  
つまり上の例の `anonymous` と `anonymous2` は同じ型とみなされます。（プロパティの順番は考慮されません）

### タプル（複数のプロパティを持つ型の簡略版）

レコードのようにいちいち事前の型宣言をするのが面倒で、匿名レコードのようなプロパティ名すら不要の場合、さらにシンプルな「タプル」というものを使うと便利です。  
タプルは単に要素の順番だけで各要素を判別します。  
タプルを使うことで複数のプロパティを持つ値をお手軽に表現することができます。  
下の例は `1` と `2` の2つの値を持つタプル `tuple2` と、3つの値を持つタプル `tuple3` を作っています。

```fsharp
let tuple2 = 1, 2
let tuple3 = 3, "hoge", 5
```

タプルは以下のように分解してそれぞれの値を取り出すことができます。

```fsharp
let one, two = tuple2
let three, hoge, five = tuple3
```

タプルのうち特定の値だけ取り出せばよい場合、いらない値を `_` （ワイルドカードパターン）で無視することもできます。

```fsharp
let one, _ = tuple2
let _, hoge, _ = tuple3
```

特に2要素タプルはよく使われるので、特別に以下の関数が標準で用意されています。

- `fst` : 2要素タプルの1番目の要素を取り出す関数
- `snd` : 2要素タプルの2番目の要素を取り出す関数

```fsharp
let one = fst tuple2
let two = snd tuple2
```

また、タプルの型名は `1つ目の要素の型 * 2つ目の要素の型 * ...` のように表します。  
下の例の `func` 関数は引数に `string` と `int` のプロパティを持つ2要素タプルを取るので `string * int` 型だと宣言しています。  
関数の結果は引数として渡された2要素タプルの1つ目の要素、つまり `string` 型の値を返します。

```fsharp
let func (tuple2: string * int): string = fst tuple2
let hoge = func ("hoge", 1)
```

### 判別共用体（複数のパターンのうちいずれか1つである型）

レコードやタプルは「複数のプロパティを定義できるが、同じ型は必ず同じプロパティを持っている」という性質でした。  
これらとは別に「同じ型だけど別々のプロパティを持つパターンのうちのどれか1つである」という性質を持つ型も定義することができます。  
このような型のことを F# では「判別共用体」と呼びます。（他の言語では「直和型」とか「バリアント」と呼んだりします）

下の例では、四則演算の演算子を定義しています。他の言語の `enum` みたいな使い方ですね。

```fsharp
type Operator =
    | Addition        // 足し算
    | Subtraction     // 引き算
    | Multiplication  // 掛け算
    | Division        // 割り算
```

判別共用体も1行で書くこともできます。

```fsharp
type Operator = Addition | Subtraction | Multiplication | Division
```

判別共用体の値を作る方法は、パターン名が他の判別共用体と被っていなければパターン名を書くだけでOKです。  
もし他の判別共用体とパターン名が被っている場合は、判別共用体の名前から指定すればよいです。

```fsharp
let add = Addition
let sub = Operator.Subtraction
```

各パターンにはそれぞれ異なるプロパティを持たせることができます。  
下の例では、動物の中でも飼われているペット `Pet` には3要素のプロパティが、野良 `Wild` には1要素のプロパティがあることを表しています。  
判別共用体のプロパティは `*` を使って1つのパターンに複数定義できます。タプルの型定義の `*` と似たような使い方です。

```fsharp
type Animal =
    | Pet of Kind: string * Name: string * Age: int
    | Wild of Kind: string
```

プロパティを持つ判別共用体の値を作るには、パターン名にプロパティを指定したタプルを渡す感じになります。

```fsharp
let petPochi = Pet("Dog", "ポチ", 2)
let strayCat1 = Wild("Cat")  // こう書くとコンストラクタっぽく見える
let strayCat2 = Wild "Cat"   // 1要素の場合は()は省略可能。こう書くと関数呼び出しっぽく見える
let petTama = Pet(Name = "タマ", Kind = "Cat", Age = 3)  // プロパティ名を指定した初期化も可能
```

判別共用体がどのパターンなのか判別するには match 式を使用します。  
この時、同時にパターンが持つプロパティも取り出すことができます。

```fsharp
match animal with
| Pet(kind, name, age) -> printfn $"ペット : 種別={kind}, 名前={name}, 年齢={age}"
| Wild kind -> printfn $"野良 : 種別={kind}"  // 1要素の場合は()は省略可能
```

また、プロパティ名を使用して一部のプロパティだけ取り出したり、`_` （ワイルドカードパターン）を使ってプロパティを無視することもできます。

```fsharp
match animal with
| Pet(Name = name) -> printfn $"ペット : 名前={name}"
| Wild _ -> printfn "野良"
```

判別共用体のプロパティ名は省略することができます。その場合、match 式でプロパティ名を指定した取り出し方法は使えなくなります。  
下の例の `Pet` のように2つ以上のプロパティを持つ場合は名前を省略するとわかりにくくなるので名前を指定した方が良いですが、`Wild` のように1要素の場合は省略することも多いです。

```fsharp
type Animal = Pet of Kind: string * Name: string * Age: int | Wild of string
```

判別共用体にもレコードと同じようにメンバーを定義することができます。

```fsharp
type Animal =
    | Pet of Kind: string * Name: string * Age: int
    | Wild of Kind: string
with
    member this.IsPet = 
```

### 型の別名定義

既に定義されている型に別名を付けることができます。

```fsharp
type Message = string
```

この別名は元の型とまったく同じ型とみなされます。従って `Message` 型が要求される箇所に `string` 型の値を渡すこともできますし、その逆もできます。

```fsharp
// Message 型が要求されているところに string 型の "メッセージ" という文字列リテラルを渡している
let message: Message = "メッセージ"
// String.length 関数は string 型の引数が要求されるが、そこに Message 型の値を渡している
printfn $"message の長さは {String.length message}"  // message の長さは 5
```

### 型のラップ定義

既に定義されている型を別の型でラップすることができます。

```fsharp
type WrappedString = WrappedString of string
```

型のラップ定義は、1パターンしかない判別共用体でもあります。  
下の例のように、型名とパターン名に別名を付けることもできますが、普通は同じ名前を使うことが多いです。

```fsharp
type WrappedString2 = InnerString of string
```

ラップした型の値は判別共用体の時と同じ要領で作ることができます。

```fsharp
let wrappedString = WrappedString("中身の文字列")
```

ラップした型の中身を取り出すには match 式などのパターンマッチを使います。

```fsharp
let innerString =
    match wrappedString with
    | WrappedString innerString -> innerString
```

match 式を使うととても冗長になりますが、下の例のように match 式を使わずに中身の値を取り出すこともできます。  
下の例の場合、中身の文字列は `innerString` 変数に格納されます。

```fsharp
let (WrappedString innerString) = wrappedString
```

ラップした型の場合は、中身の型と外側の型は別々の型とみなされます。ここが型の別名定義とは異なる点です。  
従って以下のようなことはできません。

```fsharp
// string 型をそのまま WrappedString 型として扱うことはできないので、以下はコンパイルエラー
let wrappedString: WrappedString = "中身の文字列"
// WrappedString 型をそのまま stirng 型として扱うことはできないので、以下はコンパイルエラー
let innerString: string = WrappedString "中身の文字列"
```

ラップした型を作る際には `[<Struct>]` 属性を付けて構造体（値型）として定義することで、ヒープ上に余計なインスタンスが作られることを防いでパフォーマンスを改善させることができます。

```fsharp
type [<Struct>] WrappedString = WrappedString of string
```

ラップした型の便利な使い方として、中身の値が特定の条件を満たしていることを保証することができます。  
下の例では、XSS防止のためのサニタイズされた文字列をラップした型 `SanitizedString` を定義しています。  
`SanitizedString` 型の中身の文字列は必ずサニタイズされていることが保証されます。

```fsharp
// パターン名に private を付けることで外部から SanitizedString 型の値を直接作れなくする
type [<Struct>] SanitizedString = private SanitizedString of string
// 自前のコンストラクトを用意し、そこでサニタイジングを行う
with
    static member create (innerString: string) = SanitizedString(System.Web.HttpUtility.HtmlEncode innerString)

// パターン名が外部から隠されたことで、そのままでは内部の文字列を取り出すこともできないので、内部の文字列を取り出すための自前のパターンを用意
// 詳細は「アクティブパターン」を参照
let (|SanitizedString|) (SanitizedString innerString) = innerString

// サニタイズされた文字列をHTMLに変換する関数
// 生の文字列を受け取るようにするとXSSに脆弱になるが、SanitizedString を受け取るようにしているので安全
let toHtml (SanitizedString innerString) = $"<html><body?><p>{innerString}</p></body></html>"

let dangerString = "<script>alert(document.cookie)</script>"
let sanitizedString = SanitizedString.create dangerString
let html = toHtml sanitizedString
printfn $"{html}"  // <html><body?><p>&lt;script&gt;alert(document.cookie)&lt;/script&gt;</p></body></html>

// 生の文字列を直接 toHtml に渡せないので以下はコンパイルエラー
let dangerHtml = toHtml dangerString
```

## ジェネリック型

特に自分で型や関数を定義する場合、プロパティや引数の型を自由にしたい場合が出てきます。  
ジェネリック型を使うことでプロパティや引数の型を自由にすることができます。

型名を宣言する場面で `Option<'T>` のように先頭にシングルクォートを付けた名前を `<>` で囲って宣言すると `'T` がジェネリック型であることを宣言できます。  
下の例では、何らかの型の値を持つ `Some` パターンと、値を持たない `None` パターンを持つ `Option` 型を定義しています。

```fsharp
type Option<'T> = Some of 'T | None
```

この `Option` 型はいわゆる `null` の値を取り得る型と同じように、無効な場合があり得る値を表現することができます。

```fsharp
let option1 = Some "hoge"
let option2 = Some 2
match option1 with
| Some str -> printfn $"値は {str}"
| None -> printfn "無効な値です"
```

ジェネリック型を定義する場合は、同じ型名にした箇所には同じ型しか指定できなくなります。

```fsharp
type Option3<'a, 'b> = Some of 'a * 'a * 'b | None
let some1 = Some("hoge", "fuga", 1)       // 'a と指定した箇所はすべて同じ型でなければならない
let some2 = Some("hoge", "fuga", "piyo")  // 'a と 'b がたまたま同じ型になるのは
// 以下は同じ 'a と指定されている1つ目と2つ目の型が異なっているのでコンパイルエラー
let dame = Some("hoge", 2, 3)
```

## モジュール

複数の型・関数・変数を定義したまとまりを「モジュール」といいます。  
特にモジュールを定義しない場合は匿名のモジュールとして扱われますが、明示的にモジュールを定義することもできます。  
下の例では、`number` 変数、`func` 関数、`Person` レコード、`Animal` 判別共用体は全部 `Hoge` モジュールに属しています。

```fsharp
module Hoge =
    let number = 1
    let func x = x + 1
    type Person = { Name: string; Age: int }
    type Animal = Pet of Kind: string * Name: string * Age: int | Wild of Kind: string
```

モジュール内部の要素には、モジュール外部やそのモジュールが属するアセンブリ（dll）の外部から見えるかどうかの可視性を定義することができます。

- `public` （デフォルト） : モジュール外部、アセンブリ外部からもアクセス可能
- `internal` : アセンブリ外部からはアクセス不可能、同じアセンブリ内ならモジュール外部からでもアクセス可能
- `private` : 同じアセンブリ内であってもモジュール外部からアクセス不可能

```fsharp
module Hoge2 =
    let private number = 1
    let internal func x = x + 1
    type public Person = { Name: string; Age: int }
    // デフォルトはpublic
    type Animal = Pet of Kind: string * Name: string * Age: int | Wild of Kind: string
```

他のモジュールに定義された要素にアクセスしたい場合は `モジュール名.要素名` と指定します。  
下の例では `Hoge` モジュールで定義された変数・関数・レコード・判別共用体を使用しています。  
レコードのプロパティ名や判別共用体のパターン名を指定する場合も `モジュール名.プロパティ名` のように指定する必要があります。

```fsharp
let two = Hoge.func Hoge.number
let person = { Hoge.Name = "アラン・スミシー"; Hoge.Age = 42 }
let animal = Hoge.Pet("Cat", "タマ", 2)
```

モジュールは入れ子にすることもできます。  
入れ子になったモジュールに直接アクセスすることもできます。  
また、入れ子になったモジュール自体を可視性で制限することもできます。

```fsharp
module Fuga =
    let number = 1
    module Piyo =
        let func x = x + 1
    let piyoFunc x = Piyo.func x
    module private Foo =
        let func x = x + 2
    let fooFunc x = Foo.func x  // Foo モジュールは Fuga モジュールに属しているので Fuga モジュール自身の要素からはアクセス可能

let two = Fuga.piyoFunc 1
let three = Fuga.Piyo.func 2
// Foo モジュールを外から参照することは不可能なので、以下はコンパイルエラー
let four = Fuga.Foo.func 3
```

他のモジュールで定義された要素をいちいちモジュール名指定するのは面倒です。  
その場合は `open モジュール名` と宣言すると、宣言したモジュール名の指定を省略することができるようになります。

```fsharp
open Fuga

let one = number         // Fuga.number と指定するのと同じ
let two = Piyo.func one  // Fuga.Piyo.func one と指定するのと同じ

open Fuga.Piyo

let three = func two    // Fuga.Piyo.func two と指定するのと同じ
```

ちなみに、今まで特に名言はしていなかったのですが、F# では通常上から順に厳格に評価されていくので、下の方に書いた定義を上の方で使用することはできません。  
通常、以下のコードはコンパイルエラーとなります。

```fsharp
module Bar =
    let animal = Pet("Dog", "ハチ", 7)  // 下で定義されている Animal を上ではまだ使うことができないため、コンパイルエラー
    type Animal = Pet of string * string * int | Wild of string
```

これを回避するには、module に `rec` を付けて宣言します。  
（ただし通常は `module rec` を使用しないことをオススメします）

```fsharp
module rec Bar =
    let animal = Pet("Dog", "ハチ", 7)  // module rec と宣言されていれば下で定義されている Animal を上で使うことができる
    type Animal = Pet of string * string * int | Wild of string
```

## 名前空間

複数の型・モジュールを定義したまとまりを「名前空間」といいます。  
名前空間はモジュールと似ていますが、名前空間の直下に変数や関数を定義することはできません。  
名前空間はファイルの最初に記述し、そのファイル内の要素がどの名前空間に所属するか示します。  
名前空間は複数の区切りを一度に指定することもできます。

```fsharp
namespace OneScope.FSharp.Hoge

type Animal = Pet of string * string * int | Wild of string
module Fuga =
    let number = 1
    let func x = x + 1
```

他の名前空間にある要素を参照したい場合、モジュールと同じように `名前空間名.要素名` で指定します。

```fsharp
namespace OneScope.FSharp.Hoge

type Animal = Pet of string * string * int | Wild of string
module Fuga =
    let number = 1
    let func x = x + 1

namespace OneScope.FSharp.Other

type Life = Animal of OneScope.FSharp.Hoge.Animal | Plant of string
```

`open 名前空間名` でモジュールと同じように名前空間名の指定を省略できるようになります。

```fsharp
namespace OneScope.FSharp.Other

open OneScope.FSharp.Hoge

type Life = Animal of Animal | Plant of string
```

ファイル内の要素がすべて特定のモジュールに含まれる場合、ファイルの最初に名前空間の代わりにモジュールを書くこともできます。  
その場合、区切りの最後以外は名前空間となり、区切りの最後の部分がモジュール名となります。

```fsharp
module OneScope.FSharp.Hoge.Fuga

let number = 1
let func x = x + 1
```

上の書き方は下の書き方をしたのと同じです。

```fsharp
namespace OneScope.FSharp.Hoge

module Fuga =
    let number = 1
    let func x = x + 1
```

同じモジュールを複数のファイルで続けて記述することはできませんが、同じ名前空間については複数のファイルで記述することが可能です。

- ファイル1

```fsharp
namespace OneScope.FSharp.Hoge

module Fuga =
    let number = 1
    let func x = x + 1
```

- ファイル2

```fsharp
namespace OneScope.FSharp.Hoge

module Piyo =
    let piyoNumber = 2
    let fugaFunc x = Fuga.func x  // Fuga モジュールは同じ名前空間に属しているので名前空間の指定なしでいきなりモジュール名からの指定でOK
```

## 外部ライブラリ

外部ライブラリを使う方法は、F# を開発している環境によっていくつかの方法があります。  
以下は [F# はじめの一歩](FSharp-%E3%81%AF%E3%81%98%E3%82%81%E3%81%AE%E4%B8%80%E6%AD%A9.md) で解説した F# Notebook を使っている場合の方法です。

F# や C# などの .NET ライブラリは一般的に [NuGet](https://www.nuget.org/) というリポジトリで管理されています。  
`#r "nuget: ライブラリ名"` と書くことでそのライブラリをロードすることができます。  
下の例は `FSharp.Data` という外部ライブラリをロードし、そのライブラリに定義されている `FSharp.Data.Http.RequestString` という関数を使って Google から F# で検索した結果のページを取得しています。

```fsharp
#r "nuget: FSharp.Data"
open FSharp.Data

let response = Http.RequestString("https://www.google.com/search?q=F%23")
```

バージョン番号を指定して、特定のバージョンのモジュールをロードすることもできます。  
（バージョン番号を省略した場合、安定版の最新バージョンのモジュールが自動的にロードされます）

```fsharp
#r "nuget: FSharp.Data, 6.2.0"
```

## パイプライン演算子

F# には Unix のパイプラインのような書き方ができるパイプライン演算子 `|>` があります。  
パイプライン演算子を使うことでコードが読みやすくなります。

例えば、以下の2つの関数 `noPipeline` と `pipeline` はどちらも「リストの要素が2で割り切れる要素だけを抽出し、その各要素に1を足したリストを返す」関数です。  
上が普通の書き方、下がパイプライン演算子を使った書き方です。

```fsharp
let noPipeline lst = List.map (fun x -> x + 1) (List.filter (fun x -> x % 2 = 0) lst)

let pipeline lst = lst |> List.filter (fun x -> x % 2 = 0) |> List.map (fun x -> x + 1)
```

パイプライン演算子は `|>` の前の処理結果を後ろの関数の最後の引数に渡すという意味です。  
`lst` を `List.filter` の最後の引数、つまり絞り込みを行いたいリストの箇所に渡し、その結果を `List.map` の最後の引数、つまり変換を行いたいリストの箇所に渡しています。  
パイプライン演算子を使った書き方の方が、リストを `List.filter` 関数に渡し、その結果を `List.map` 関数に渡す、という処理の流れをそのまま表現できています。

パイプライン演算子には可読性が上がる効果だけではなく、型の推論を助ける効果もあります。  
例えば `string` 型のインスタンスは `Length` という文字列長が入っているプロパティを持っていますが、このプロパティにアクセスするには変数が `string` 型と事前にわかっている必要があります。  
下の例は「リスト内の各要素を文字列に変換し、さらにその要素の文字列長に変換したリストを返す」関数を実装しようとしていますが、コンパイルエラーとなってしまいます。

```fsharp
// 以下はコンパイルエラーとなる
let toLengthOfString lst = List.map (fun str -> str.Length) (List.map (fun x -> string x) lst)
```

なぜコンパイルエラーになるかというと、前の方の `List.map` をコンパイルしている時点ではラムダ式の `str` 引数が何の型なのか確定していないので `str` が `Length` というプロパティを持っているかどうかも確定していないからです。  
関数全体を俯瞰すると、前の `List.map` の引数には後ろの `List.map` の結果である文字列のリストが渡されることは明らかなのですが、それより前に書かれている `List.map` のコンパイル時点ではまだその情報がないわけです。

これをパイプライン演算子を使った書き方に変更すると、コンパイルが通るようになります。

```fsharp
// 以下は普通にコンパイルが通る
let toLengthOfString lst = lst |> List.map (fun x -> string x) |> List.map (fun str -> str.Length)
```

コンパイルが通るようになった理由は、パイプライン演算子を使って `List.map` が出現する順番を変えたことに起因します。  
文字列化する方の `List.map` が先にコンパイルされてその処理結果が `string` のリストになることが確定し、その後文字列長を得る方の `List.map` がコンパイルされるため、`str` の型はリストの要素の型である `string` だから `str` は `Length` プロパティを持っているとコンパイラが推測できるからです。

このようにパイプライン演算子は非常に便利なため F# のコードでは基本的にパイプライン演算子を使った書き方をします。

## 例外処理

`try` ブロック内で発生した例外は `with` ブロックのパターンマッチでキャッチすることができます。

```fsharp
try
    let nullString: string = null
    let nullStringLength = nullString.Length  // ここで NullReferenceException が発生
    printfn $"文字列の長さ: {nullStringLength}"
with
| :? System.NullReferenceException ->  // :? は例外の型が一致した場合にマッチする
    printfn "ぬるぽ"
| e ->                                 // 条件がないのですべての例外にマッチする
    printfn $"その他のエラーが発生: {e}"
    reraise e                          // 例外を再スロー
```

自分で例外を投げたい場合は `raise` を使います。

```fsharp
try
    raise (exn "自前で例外を投げる")       // exn は最も基本的な例外で文字列のメッセージを渡す（System.Exception の別名）
with
| e -> printfn $"例外発生！ {e.Message}"  // 出力結果: 例外発生！ 自前で例外を投げる
```

## リソースの解放

`try` ブロックを抜けた場合に必ず行いたい処理は `finally` ブロックに書くことができます。  
確保したリソースの解放を `finally` ブロックで行うことができます。

```fsharp
open System.IO

let readJson() =
    let reader = new StreamReader("sample.json")  // ファイルの読み込みを行うクラスを作成。ここでファイルリソースが確保される
    try
        let jsonString = reader.ReadToEnd()       // ファイルを読み込み
        printfn $"{jsonString}"
    finally
        reader.Dispose()                          // ファイルリソースを解放。F# ではリソース解放は Dispose というメソッドで実装する
```

この `finally` ですが、F# で使うことはほとんどありません。  
他の言語で `finally` で行うようなリソースの解放を自動的に行うための機能が F# に用意されているからです。

`let` の代わりに `use` を使って変数を宣言すると、変数のスコープから抜けた問に自動的に `Dispose` メソッドを呼び出してリソースを解放してくれます。
下の例は、`finally` の代わりに `use` を使って上の例と同じ処理を行っています。

```fsharp
open System.IO

let readJson() =
    use reader = new StreamReader("sample.json")  // let の代わりに use を使って変数を宣言
    let jsonString = reader.ReadToEnd()           // ファイルを読み込み
    printfn $"{jsonString}"
    // 関数の終了時に reader 変数のスコープから抜けるため、reader.Dispose() が自動的に呼び出される
```

変数のスコープから抜けた時に確実に `Dispose` が呼び出されるため、例えば `reader.ReadToEnd()` を実行した際にファイルの読み込みに失敗して例外が発生した場合でも確実にファイルリソースが解放されます。

## ファイルの読み込み

テキストファイルの読み込みを行うためには `System.IO.File` を使います。

### ファイルを全部文字列として読み込み

```fsharp
open System.IO

// 第1引数はファイルパス、第2引数は文字コード
File.ReadAllText("sample.txt", System.Text.Encoding.UTF8)
```

### ファイルを行ごとの配列として読み込み

```fsharp
open System.IO

File.ReadAllLines("sample.txt", System.Text.Encoding.UTF8)
```

### ファイルを1行ずつ読み込みながら処理

上記までの方法では、ファイルを全部一気に読み込んでしまいます。  
もしファイルサイズが巨大でファイルの内容を全部メモリに読み込むのが難しい場合、1行ごとに読み込みを行いつつ処理を行います。  
`File.ReadLines` 関数で行ごとのシーケンスが得られるので、そのシーケンスに対して処理を実装します。  
最後にシーケンスを実体化するタイミングで実際にファイルアクセスが行われます。

下の例では、行をコンマ区切りで分割し、最初の列が空だったらそこでファイル読み込みを中止します。

```fsharp
open System.IO

let lines = File.ReadLines("sample.txt", System.Text.Encoding.UTF8)
let rows = lines |> Seq.map (fun line -> line.Split(',')) |> Seq.takeWhile (fun columns -> columns[0] <> "")
rows |> Seq.toList  // ここでシーケンスをリストに変換することで実体化している。実際にファイルアクセスが行われるのはこのタイミング
```

### バイナリファイルの読み込み

ファイルをバイト配列として読み込みます。

```fsharp
open System.IO

File.ReadAllBytes("sample.txt")
```

## ファイルの書き込み

ファイルの読み込みを行うためには `System.IO.File` を使います。

### 文字列をそのままテキストファイルに書き込み

```fsharp
open System.IO

let contents = "Hello, World!"
// 第1引数はファイルパス、第2引数は書き込む文字列、第3引数は文字コード
// この例では文字コードにBOMなしUTF-8を指定している。BOMありUTF-8を指定する場合は System.Text.UTF8Encoding(true) を渡す
File.WriteAllText("sample.txt", contents, System.Text.UTF8Encoding(false))
```

### 行ごとのリストをテキストファイルに書き込み

```fsharp
open System.IO

let lines = ["1行目"; "2行目"; "3行目"]
// 第2引数に行ごとのリストを渡す。リストの代わりに配列やシーケンスでもOK
File.WriteAllLines("sample.txt", lines, System.Text.UTF8Encoding(false))
```

### バイト配列をバイナリファイルに書き込み

```fsharp
open System.IO

// 接尾辞の uy は byte 型であることを表す
let bytes = [| 0uy .. 9uy |]
// 第2引数にバイト配列を渡す。リストやシーケンスはNG
File.WriteAllBytes("sample.txt", bytes)
```
