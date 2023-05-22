実務で Git を使うための最短ルートを記載する目的です。

使用頻度の低いものなどはどんどん省いていきます。

より Git を詳しく知りたい場合は以下のリソースを参照してください。
- https://www.atlassian.com/ja/git/tutorials
- https://backlog.com/ja/git-tutorial/

# 活用事例
## 簡易的なチーム開発（必要レベル1,２）
1. 最新状態のメインブランチを取得する。
1. 自分が開発するためのブランチをメインブランチから作成する。
1. 作成したブランチの中で実装する。
1. 実装が終わったらプルリクエストを出す。
1. 他のチームメンバーにレビューをしてもらい承認してもらう。
1. 承認されたらメインブランチへマージする。
1. 1-6を繰り返す。

## 一般的なチーム開発（必要レベル1,２,３）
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
レベル分けの目安
- レベル1
    - 必須
- レベル2
    - チームで必須、かなり使う
- レベル3
    - 公開するときに使うもの、知ってると便利なコマンド
- レベル4
    - ci/cd、その他便利機能
- レベル5
    - 使用頻度が少なく、知らなくてもよいもの

## レベル1
- git clone
- git init
- git remote add
- git config
    - 基本的に一度設定すれば共通して使えるので詳しく知る必要はありません。
- git branch
- git switch
- git add
- git commit 
- git push
- README
- gitignore
## レベル2
- git remote
- git status
- git log
- git reset
- git checkout
- git reflog
- git pull
- プルリクエスト
    - レビューとマージ
    - 競合
- issue
## レベル3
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
## レベル4
- github actions
- github project
- github security 
- github setting
## レベル5　
よく使うのがあれば移す、逆にいらないものはここに持ってくる
最終的にココはなくすかな？

- git rebase 
- git cherry-pick
- git filter-branch
- git stash
- git gc
- git blame
- git ls-files
- git ls-remote

