実務で Git を使うための最短ルートを記載する目的です。

記載されたコマンドは一例であり、全ての使い方が記載されているわけではありません。

より Git を詳しく知りたい場合は以下のリソースを参照してください。
- https://www.atlassian.com/ja/git/tutorials
- https://backlog.com/ja/git-tutorial/
- https://git-scm.com/doc
- https://docs.github.com/ja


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
    - Gitに関するデータは全て.gitに保存してます。
    ```
    $ git init 
    ```
- git remote add
    - .git/config ファイルを変更し、他のリポジトリのアクセス先、URLに名前を付けて扱いやすくしています。
    - originなども実態はアクセス先、URLです。
    ```
    $ git rmeote add origin https://github.com/OWNER/REPOSITORY.git
    ```
- git config
    - .git/configや.gitconfig ファイルを変更し、設定を変更します。
    - .git/configの設定が優先となります。
    ```
    $　git config --global user.email "YOUREMAIL@EXAMPLE.COM"
    ```
- git branch
    - ブランチの作成や一覧表示などブランチに関わる操作を行います。
    - ブランチとは最新コミットのハッシュで.git/refs/heads/に保存しています。
    ```
    $ git branch branch-name
    ```
- git checkout
    - ブランチ名を渡すと移動先のブランチの最終コミットのデータを作業ディレクトリに展開します。
    - その後.git/HEADを変更し、ブランチを切り替えます。
    ```
    $ git checkout branch-name
    ```
- git add
    - 作業ディレクトリで変更されたファイルの圧縮ファイルが作成しインデックスに登録します。
    - ファイルの内容は圧縮ファイル(blob)で.git/objects/に保存します。
    - ファイル名やディレクトリ構造は.git/indexに保存します。
    ```
    $ git add .
    ```
- git commit 
    - インデックスにあるファイルをローカルリポジトリに記録します。
    - 記録の度にディレクトリ構造を表すtreeオブジェクトとcommitオブジェクトを.git/objects/に保存します。
    - commitオブジェクトは親のcommitオブジェクトなどの情報を持っています。
    - HEADも変更します。
    ```
    $ git commit -m "hoge"
    ```
- git push
    - ローカルリポジトリをリモートリポジトリへアップロードします。
    ```
    $ git push origin branch-name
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
    - コミットとパスを渡すと指定したコミットのデータを作業ディレクトリに展開します。
    - パスを渡すとステージしていない変更を取り消します。
    ```
    $ git checkout -- hoge
    ```
- git pull
    - フェッチとマージを行いリモートブランチの状態をローカルブランチに反映します。
    ```
    $ git pull origin branch-name
    ```
- GitHub Pull requests
    - GitHub上でブランチをマージする際、他の人にコードレビューやマージを依頼する機能です。
- レビューとマージ
    - プルリクエストを依頼された際、コードに問題がないか確認し、問題があった場合指摘します。
    - レビューが終了したらマージをします。
- マージ競合
    - 複数のブランチが同じ箇所を変更した際、競合が発生します。
- GitHub Issue
    - GitHubの機能でタスクの管理などで使います。
## レベル３
- git show
    -  ブロブ、ツリー、タグ、コミットの情報を表示します。
    ```
    $　git show
    ```
- git diff
    - 指定したコミット間やブランチ間での変更差分を表示します。
    ```
    $ git diff hoge..fuga
    ```
- git tag
    - 指定したコミットにタグを作成などタグを操作します。
    - タグは.git/refs/tags/に保存します。
    - 名前などオプションを付けるとタグオブジェクトも作成し、.git/objectsに保存します。
    ```
    $ git tag -a tag-name commit-hash -m "message"
    ```
- git stash
    - 作業ディレクトリの編集を一時的に保存し、作業ディレクトリの変更は削除します。つまり、現在の編集を一時的に退避させます。
    - 現在の作業でコミットはできないが他の作業をしなければならない時に使います。
    ```
    $ git stash save hoge
    ```
- git rm 
    - インデックス、作業ディレクトリから指定ファイルを削除します。
    ```
    $ git rm hoge
    ```
- git mv
    - ファイル、ディレクトリ、シンボリックリンクを移動したり、名前を変更したりします。
    ```
    $ git mv hoge fuga
    ```
- git revert
    - 指定したコミットの変更を打ち消すコミットを作成します。
    ```
    $ git revert commit-hash
    ```
- git fetch
    - リモートリポジトリの状態をローカルリポジトリの専用のブランチへダウンロードします。
    そのためローカルリポジトリへの影響はありません。
    - 他の人の作業内容を確認する際に利用します。
    ```
    $ git fetch origin master
    ```
- git merge
    - 主に２つのブランチの統合をします。
    - マージコミットには２つの親commitオブジェクトがあります。
    - 競合が発生した場合、手動で解決します。
    ```
    $ git merge branch-name
    ```
- LICENSE
    - リポジトリの利用規約のようなものです。リポジトリに対して他人が何をしていいのかを明記します。
    - LICENSEがない場合はデフォルトの著作権法が適用されます。
## レベル４
- GitHub Wiki
    - リポジトリごとに利用でき、一般的にリポジトリの説明などを書く機能です。
- GitHub fork
    - 他人のリモートリポジトリを自分のリモートリポジトリとしてコピーする機能です。他人のリポジトリへ影響を及ぼすことなく、開発に参加できます。ＯＳＳに参加する際などに使用します。
- GitHub Actions
    - GitHubの仮想マシンで動くCI/CDのプラットフォームです。
    - Issueの作成やPushをトリガーにできます。
- GitHub Projects
    - 紐づけたリポジトリの Issue と Pull request で構築されています。
    - リポジトリのTODO管理などで使われています。
- GitHub Pages 
    - HTML,CSSなどで作成された静的ページを公開します。
## レベル５
- git reflog
    - refの変更履歴を表示します。
    ```
    $ git reflog
    ```
- git blame
    - ファイルの各行の最終編集者などの情報を表示します。
    ```
    $ git blame hoge
    ```
- git ls-files
    - インデックスのファイルの情報を表示します。
    ```
    $ git ls-files -s
    ```
- git ls-remote
    - リモートリポジトリのブランチやそのブランチの最終コミットを表示します。
    ```
    $ git ls-remote https://github.com/OWNER/REPOSITORY.git
    ```
- git switch
    - refを変更させ、使用するブランチを切り替えます。
    - このコマンドは実験的なものです。動作が変わる可能性があります。
    ```
    $ git switch branch-name
    ```
- git restore
    - ファイルを特定のコミットの状態やaddされる前に戻したりします。
    - このコマンドは実験的なものです。動作が変わる可能性があります。
    ```
    $ git restore --staged hoge
    ```
## レベル６
- git rebase 
    - マージとは異なりブランチを統合する際、履歴を直線的に統合します。
    - 複数のコミットを一つにまとめます。
    ```
    $ git rebase branch-name
    ```
- git cherry-pick
    - 別のブランチから特定のコミットのみ現在のブランチに反映します。
    ```
    $ git cherry-pick commit-hash
    ```
- git filter-branch
    - 指定のファイルを全てのコミット履歴から削除します。
    - パスワードなど公開してはいけないファイルなどに使用します。
    ```
    $ git filter-branch --tree-filter 'rm -f hoge' HEAD
    ```
- git gc
    - 利用できないオブジェクトを削除したり、オブジェクトの圧縮などを行います。
    - git prune,git repack,git pack,git rerereを呼び出して実行しています。
    ```
    $ git gc --auto
    ```
