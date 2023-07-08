## この文章を読んでわかること

- F# を試してみることができる環境構築
- F# で Hello World する方法

## はじめに

F# は Microsoft が開発している .NET 言語のひとつで C# の仲間です。  
C# がオブジェクト指向言語なのに対し、 F# は関数型言語という特徴があります。  
Scala を知っている方なら「Java ≒ C#」 と 「Scala ≒ F#」 の関係と考えればイメージしやすいでしょう。

## F# の優れている点

- 厳格な静的型付け言語なのでバグを減らせる、それなのに型推論が強力なので書くのが簡単
- 動作速度が速い
- C# と互換性があり、C# のために用意された数多くのライブラリがそのまま使える
- 数値型に単位（メートルとか）を付けて静的チェックできるので単位取り違えによるバグを防げる
- JSONやCSVファイルを読み込むだけで勝手に静的な型を定義してくれる
- コンパイル言語としてもスクリプト言語としても使える
- マルチプラットフォームで開発・動作可能
- Visual Studio という強力な開発環境が使える、VSCode で気軽に開発もできる

以上のような特徴から、データの加工や集計、数値計算といった分野が得意で、主にデータサイエンティストに使用されています。

## F# をインストールしよう

Visual Studio をインストールするのもいいですが、ここでは Linux、MacOS ユーザーでも気軽に試せるように Visual Studio Code を使う方法を紹介します。

VSCode 内で使うだけなら devcontainer を使って環境構築するのが近道です。

以降は前提条件として VSCode はインストール済みだとして話を進めます。

### devcontainer を使った F# 開発用ディレクトリの構築手順

1. F# 開発を行うための適当なディレクトリを作成し、VSCode を起動してそのディレクトリを開きます
2. コマンドパレットを開き（Linux/Windowsでは`Ctrl+Shift+P`、MacOSでは`Command+Shift+P`）、「Dev Containers: Install Docker」を選択し、dockerをインストールします
    - 既にdockerがインストールされている場合はこの操作は不要です
3. コマンドパレットから「Dev Containers: Reopen in Container」を選択します
4. コンテナ一覧から「F#(.NET)」を選択します
5. 追加機能を選択できるので、お好みの追加機能があれば選択してOKボタンを押します。何も選択しなくても大丈夫です
6. F# 開発用の devcontainer が作成され、devcontainer が自動的に開かれます
7. そのまま VSCode で `.devcontainer/devcontainer.json` を開きます
8. 6行目を修正して、.NET バージョン7 を使うようにします
    - 修正前  
      ```json
      "image": "mcr.microsoft.com/devcontainers/dotnet:0-6.0-bullseye",
      ```
    - 修正後  
      ```json
      "image": "mcr.microsoft.com/devcontainers/dotnet:0-7.0-bullseye",
      ```
9. 16行目からの `"extensions"` のリストに以下のように1行追加して、F# Notebook を使うための拡張機能を追加します
    - 追加前  
      ```json
      "extensions": [
          "Ionide.Ionide-fsharp",
          "ms-dotnettools.csharp"
      ]
      ```
    - 追加後  
      ```json
      "extensions": [
          "Ionide.Ionide-fsharp",
          "ms-dotnettools.csharp",
          "ms-dotnettools.dotnet-interactive-vscode"
      ]
      ```
10. 修正内容を保存します
11. 右下にコンテナの再構築をするかどうか問うダイアログが出てくるので「Rebuild」を押し、コンテナを再構築します

以降はこのディレクトリを VSCode で開くと自動的に devcontainer 内で開かれるようになり、F# の開発環境が整った状態で作業ができます。

## F# で Hello World をしよう

F# を使って、標準出力に **Hello, world!** という文字列を表示しましょう。

そのためには、先程作成した F# 開発用のディレクトリを VSCode で開き、F# Notebook を作成します。

### F# Notebook を使う方法

Python でよく使われている Jupyter Notebook で F# 開発ができます。

1. コマンドパレットから「Polyglot Notebook: Create new blank notebook」を選択します
2. ファイルの拡張子を聞かれます。どちらでも大丈夫ですが、Jupyterの標準に合わせて `.ipynb` を選択します
3. Default Language を聞かれるので `F#` を選択します
4. ノートブックが開きます
5. セルに以下の行を入力します
   ```fsharp
   printfn "Hello, world!"
   ```
6. セルの左にある実行ボタン（再生マーク）を押すか、もしくは最上部にある「Run All」ボタンを押すと、セルに書かれた F# コードが実行されて `Hello, world!` が出力されます
