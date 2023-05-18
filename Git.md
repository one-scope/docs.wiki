# Git,GitHub - ステップアップドキュメント

- ユースケース
    - 一般的なチーム開発（必要レベル1,２）
- ステップアップ
    - レベル１
        - プロジェクトを開始
        - 設定
        - 開発
        - 特殊ファイル
    - レベル２
        - 設定
        - 状態チェック
        - 開発
        - チーム開発
    - レベル３
        - プロジェクトを開始
        - 状態チェック
        - 開発
        - 特殊ファイル
    - レベル４
        - ci/cd
    - レベル５

## ユースケース
### 簡易的なチーム開発（必要レベル1,２）
1. 最新状態のメインブランチを取得する。
1. 自分が開発するためのブランチをメインブランチから作成する。
1. 作成したブランチの中で実装する。
1. 実装が終わったらプルリクエストを出す。
1. 他のチームメンバーにレビューをしてもらい承認してもらう。
1. 承認されたらメインブランチへマージする。
1. 1-6を繰り返す。

### 一般的なチーム開発（必要レベル1,２,３）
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

## ステップアップ
レベル分けの基準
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

### レベル1
#### プロジェクトを開始
- git clone
    - https://codelikes.com/git-clone/
- git init
#### 設定
- git remote add
- git config
#### 開発
##### ブランチの切り替え
- git branch
    - https://backlog.com/ja/git-tutorial/stepup/07/
- git switch
##### 変更履歴を記録
- git add
- git commit 
- git push
#### 特殊ファイル
- README
- gitignore


### レベル2
#### 設定
- git remote
#### 状態チェック
- git status
    - https://26gram.com/git-status
- git log
    - https://codelikes.com/git-log/
#### 開発
##### ブランチの切り替え
- git checkout
    - https://backlog.com/ja/git-tutorial/stepup/08/
##### 変更の取り消し
- git restore
##### リモートの変更をローカルに反映
- git pull

#### チーム開発
- プルリクエスト
    - issueとの関連付け
- レビューとマージ
- 競合
- issue
### レベル3
git wiki
#### プロジェクトを開始
- git fork

#### 状態チェック
- git show
- git diff

#### 開発
- git tag
- git rm 
- git mv
##### 変更の取り消し（推奨を決める）
- git reset
- git revert
- git checkout
- git reflog

##### リモートの変更をローカルに反映
- git fetch
- git merge

#### 特殊ファイル
- LICENSE

### レベル4
- git project
- git security 
- git settingの中にあるいろいろ

#### ci/cd
- git actions
    - 類似サービス gitlab

### レベル5
よく使うのがあれば移す、逆にいらないものはここに持ってくる

- git rebase 
- git cherry-pick
- filter-branch
- git stash
- git gc
- git blame
- git ls-files
- git ls-remote




# 逆引き
逆引き用のページ作る？
多分つくる

- https://backlog.com/ja/git-tutorial/
    - 逆引き

- confluenceの何かをもとに戻すを内容全てwikiに書き写す