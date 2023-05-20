## git add したファイルを個別に add 前に戻したい
```
$ git reset -- file_name.txt
```

## git add でいろいろステージしたけど全てを add 前に戻したい
```
$ git reset
```

## git rm のはずが普通に rm で消してしまった
```
$ git add -u
```

## worktree でいろいろ編集したけど特定のファイルだけやっぱり直前のコミット時点の状態に戻したい
```
$ git checkout HEAD file_name.txt
```

## worktree でいろいろ編集したけど全ての状態を直前のコミット時点の状態に戻したい
```
$ git add .
$ git reset --hard
```
- untracked なファイルが追加されていた場合、そのファイルが残ってしまうので add で無理矢理追加してから reset --hard で戻す
（逆に言えば、untracked なファイルはそのままにしたい場合は add を省いて reset だけやる）

## reset --hard を適当にしてしまって最新のコミットが消えてしまった。reset --hard する直前まで戻りたい
```
$ git reflog  # HEADの履歴を確認する
$ git reset --hard HEAD@{1}
```
## worktree でいろいろ編集したけど別のブランチで作業してた。今の編集内容はそのままでブランチを切り替えたい
```
$ git checkout -m feature/branch
```
- -m は変更を (必要に応じて) マージさせるためのオプション。コンフリクトをエラーにしたいなら不要
- 普通にそのままコミットしてから「コミットすべきブランチを間違った」の手順に従うほうがよい

## さっきコミットした際のコミットメッセージを typo してしまった。コミットメッセージだけ修正したい
```
$ git commit --amend -m "typo していないコミットメッセージ"
```
- -m "メッセージ" を省けばエディタで編集することもできる
- ファイルをaddしてしまっていると下の例のようにコミットに含まれてしまうので、その場合は git reset HEAD して stage をきれいにしておく

## さっきコミットした際に間違って不要なファイルを含めてしまった/必要なファイルを add し忘れた。内容を変えてコミットし直したい
```
$ git reset HEAD ingored_file.txt
$ git add important_file.txt  # などなど
$ git commit --amend -C HEAD
```
- -C HEAD を使うことで HEAD にあるコミットと同じコミットメッセージを設定することができる

## Username と email を間違えてコミットしてしまった
```
$ (git config で username と email を修正した後に)
$ git commit --amend --author "username <mail@address.com>" -C HEAD
```
- 直前のコミットだけ
- コミットにはauthorとcomitterのふたつの情報があり、設定を変更して commit --amend してもcomitterしか修正されない。これを修正するには --author "..." を使う。
- もしくはコミット作成日時を維持する必要がなければ、--reset-author を使ってもよい

## Username と email を間違えてコミットしてしまった (しかも何回も)
```
$ git rebase -i HEAD~9  # したあとに e でコミット編集
```

- 試行錯誤のためにいろいろコミットしたがもういらないので develop ブランチと同じ状態まで戻したい
```
$ git reset --hard develop
```
- worktree にある変更がすべて消失するので注意

## 結構前にコミットした際のコミットメッセージが間違っていた。昔に戻ってコミットメッセージだけ編集したい
```
$ git log  # などを使って何個前のコミットに戻ればよいか当たりをつけておく
$ git rebase -i HEAD~5
```
- rebase -i により以下のような内容が書かれた状態でエディタが起動するはず。
```
pick b19d1c2 さっきのコミット
r c75f3c7 何かを修正しｔ
pick 83ac837 機能のコミット
 
# Rebase a43a9de..83ac837 onto a43a9de (3 commands)
#
# Commands:
# p, pick = use commit
# r, reword = use commit, but edit the commit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like "squash", but discard this commit's log message
# x, exec = run command (the rest of the line) using shell
# d, drop = remove commit
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out
```
- 編集したいコミットの "pick" の部分を "r" / "reword" に変更してエディタを閉じる
- もう一度、今度はコミットメッセージ変更用にエディタが立ち上がるので適切な文言に修正してエディタを閉じる
- rebase -i する範囲を間違えた等でキャンセルしたい場合は、全ての行を削除して保存終了する

## ブランチ変更後にさっきまでいたブランチに戻りたい
```
$ git checkout -      # 1つ前のブランチに戻る。- は @{-1}の省略形
$ git checkout @{-2}  # 2つ前のブランチに戻る
```

## ローカルのHEADがリモートの同ブランチより古い場合に、リモートと同じコミットまでHEADを移動したい
```
$ git merge --ff-only @{u}
```
- @{u} は現在のブランチのupstream (checkoutした時やpushした時に対応付けされる) を指す
    - origin/hoge 等を直接指定してもOK
- --ff-only は fast-forward merge (マージ先が現在のコミットの単純な未来なので、マージコミットがいらないマージ）を強制する = 歴史が分岐していた場合はエラーにするオプション
- 結果として、現在のブランチのupstreamがHEADの単純な未来である場合に限り、upstreamの位置にHEADを移動する、という動きになる