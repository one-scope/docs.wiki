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
### プロジェクトを開始
- git clone
    - https://codelikes.com/git-clone/
    - https://www.sejuku.net/blog/71436
- git init
    - https://www.sejuku.net/blog/71268
### 設定
- git remote add
    - https://www.sejuku.net/blog/71492
- git config
    - 基本的に一度設定すれば共通して使えるので詳しく知る必要はありません。
    - https://git-scm.com/book/ja/v2/%E4%BD%BF%E3%81%84%E5%A7%8B%E3%82%81%E3%82%8B-%E6%9C%80%E5%88%9D%E3%81%AEGit%E3%81%AE%E6%A7%8B%E6%88%90
### 開発
#### ブランチの切り替え
- git branch
    - https://backlog.com/ja/git-tutorial/stepup/07/
- git switch
    - https://qiita.com/RINYU_DRVO/items/958e0723178f88da8101
#### 変更履歴を記録
- git add
    - https://codelikes.com/git-add/
- git commit 
    - https://codelikes.com/git-commit/
- git push
    - https://codelikes.com/git-push/
### 特殊ファイル
- README
    - https://style.potepan.com/articles/33682.html
- gitignore
    - https://www.sejuku.net/blog/72389


## レベル2
### 設定
- git remote
    - https://www.sejuku.net/blog/71492
### 状態チェック
- git status
    - https://26gram.com/git-status
- git log
    - https://codelikes.com/git-log/
### 開発
#### ブランチの切り替え
- git checkout
    - https://backlog.com/ja/git-tutorial/stepup/08/
#### 変更の取り消し
- git reset
    - https://www.sejuku.net/blog/71512
- git checkout
    - https://web-engineer-wiki.com/git/git-checkout/#i-2
- git reflog
    - https://qiita.com/getty104/items/cfd98f5f0ea89ef07bf0
#### リモートの変更をローカルに反映
- git pull
    - https://codelikes.com/git-pull/

### チーム開発
- プルリクエスト
    - 作成方法
    - タイトル
    - 説明
    - issueとの関連付け
    - レビュワー
- レビューとマージ
- 競合
- issue
## レベル3
- git wiki
    - https://docs.github.com/ja/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages
### プロジェクトを開始
- git fork

### 状態チェック
- git show
- git diff

### 開発
- git tag
- git rm 
- git mv
#### 変更の取り消し
- git revert
- git restore
#### リモートの変更をローカルに反映
- git fetch
- git merge

### 特殊ファイル
- LICENSE

## レベル4
### ci/cd
- git actions
    - 類似サービス gitlab
### その他
- git project
- git security 
- git settingの中にあるいろいろ
## レベル5
よく使うのがあれば移す、逆にいらないものはここに持ってくる

- git rebase 
- git cherry-pick
- filter-branch
- git stash
- git gc
- git blame
- git ls-files
- git ls-remote

