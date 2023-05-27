実務で Git を使うための最短ルートを記載する目的です。

使用頻度の低いものなどはどんどん省いていきます。

記載されたコマンドは一例であり、全ての使い方が記載されているわけではありません。

より Git を詳しく知りたい場合は以下のリソースを参照してください。
- https://www.atlassian.com/ja/git/tutorials
- https://backlog.com/ja/git-tutorial/


# 活用事例
## 簡易的なチーム開発（必要レベル１,２）
1. 最新状態のメインブランチを取得する。
1. 自分が開発するためのブランチをメインブランチから作成する。
1. 作成したブランチの中で実装する。
1. 実装が終わったらプルリクエストを出す。
1. 他のチームメンバーにレビューをしてもらい承認してもらう。
1. 承認されたらメインブランチへマージする。
1. 1-6を繰り返す。

## 一般的なチーム開発（必要レベル１,２,３）
1. 最新状態のデベロップブランチを取得する。
1. 自分が開発するためのブランチをデベロップブランチから作成する。
1. 作成したブランチの中で実装する。
1. 実装が終わったらデベロップブランチへプルリクエストを出す。
1. 他のチームメンバーにレビューをしてもらい承認してもらう。
1. 承認されたらデベロップブランチへマージする。
1. 1-6をデベロップブランチの実装が終わるまで繰り返す。
1. メインブランチへプルリクエストを出す。
1. 他のチームメンバーにレビューをしてもらい承認してもらう。
1. 承認されたらメインブランチへマージする。
1. マージされた変更履歴にタグを付ける。
1. 1-11を繰り返す。

# ステップアップ

## レベル１
- git clone
    - 既存のリポジトリをローカルディレクトリに複製します。
    ```
    $ git clone https://github.com/OWNER/REPOSITORY.git
    ```
- git init
    - 作業ディレクトリに.gitディレクトリを作成し、空の新規リポジトリを作成します。
    ```
    $ git init 
    ```
- git remote add
    - .git/config ファイルを変更し、他のリポジトリと接続します。
    ```
    $ git rmeote add origin https://github.com/OWNER/REPOSITORY.git
    ```
- git config
    - .git/configや.gitconfig ファイルを変更し、設定を変更します。.git/configの設定が優先となります。
    ```
    $　git config --global user.email "YOUREMAIL@EXAMPLE.COM"
    ```
- git branch
    - ブランチの作成や一覧表示などブランチに関わる操作を行います。
    ```
    $ git branch hoge
    ```
- git switch
    - .git/HEAD ファイルを変更し、使用するブランチを切り替えます。
    ```
    $ git switch hoge
    ```
- git add
    - 作業ディレクトリで変更されたファイルをインデックスに登録します。
    ```
    $ git add .
    ```
- git commit 
    - インデックスにあるファイルをローカルリポジトリに記録します。
    ```
    $ git commit -m "hoge"
    ```
- git push
    - ローカルリポジトリをリモートリポジトリへアップロードします。
    ```
    $ git push origin hoge
    ```
- README
    - リポジトリの説明を期待されるファイルです。github上で内容が表示されるなど特別な扱いを受けます。
- gitignore
    - 特定のファイルやディレクトリをgitの追跡から外すためのファイルです。コマンドでの操作は提供されておらず直接書き換えます。
## レベル２
- git remote
    - .git/config ファイルを変更し、他のリポジトリとの接続を管理します。
    ```
    $ git remote -v
    ```
- git status
    - 作業ディレクトリとインデックスの変更状態を表示します。
    ```
    $ git status
    ```
- git log
    - リポジトリに記録されたコミット履歴を表示します。
    ```
    $ git log
    ```
- git reset
    - 作業ディレクトリ、インデックス、コミット履歴の変更を元に戻します。
    ```
    $ git reset
    ```
- git checkout
    - ブランチを切り替えたり、変更を元に戻したりします。
    ```
    $ git checkout hoge
    ```
- git reflog
    - refの変更履歴を表示します。
    ```
    $ git reflog
    ```
- git pull
    - フェッチとマージを行いリモートブランチの状態をローカルブランチに反映します。
    ```
    $ git pull origin hoge
    ```
- プルリクエスト
    - GitHub上でブランチをマージする際、他の人にコードレビューやマージを依頼する機能のことです。
- レビューとマージ
    - プルリクエストを依頼された際、コードに問題がないか確認し、問題があった場合指摘することです。
    - レビューが終了したらマージをします。
- マージ競合
    - 複数のブランチが同じ箇所を変更した際、競合が発生します。
- Issue
    - GitHubの機能で残りのタスクを管理するためなどで使われる。
## レベル３
- github wiki
- git fork
- git show
- git diff
- git tag
- git rm 
- git mv
- git revert
- git restore
- git fetch
- git merge
- LICENSE
## レベル４
- github actions
- github project
- github security 
- github setting
## レベル５
- git rebase 
- git cherry-pick
- git filter-branch
- git stash
- git gc
- git blame
- git ls-files
- git ls-remote

