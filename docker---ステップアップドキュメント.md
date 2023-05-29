# dockerとは
dockerは意図した仮想環境を簡単に作成，配布，実行，削除するためのプラットフォーム
> [Docker入門（第一回）～Dockerとは何か、何が良いのか～ - さくらのナレッジ](https://knowledge.sakura.ad.jp/13265/)
>
> [「Docker」を全く知らない人のために「Docker」の魅力を伝えるための「Docker」入門 - Qiita](https://qiita.com/odekekepeanuts/items/4604f530fe25786240db)
>
> [コンテナを使う動機　なぜDocker（コンテナ）が期待されるのか - Qiita](https://qiita.com/NewGyu/items/d0b0d6074e13acd51f3e)
## どうしてdockerを使うのか
軽量な仮想環境を簡単に構築できるから．

普通，仮想環境を動かそうとすると，自分のOS (Windows等，MacならMac OSとか) の中にまた違うOSを起動させている．OSというのは，普段パソコンをいじっているときに常に何らかの処理をしているので，OSの中にOSを立ち上げるとなるとかなり重くなりそう．これをハイパーバイザ型の仮想環境という．

それを解消するのがdocker．dockerはOSの中でOSを立ち上げているのではなく，OSの中に小部屋 (コンテナ) を作って自分のOSの環境とは隔離してあげることで，疑似的にその小部屋だけの環境を作っている．これがコンテナ型の仮想環境という．

コンテナ型の何が良いかというと，小部屋の中のOSの基本的な機能は，自分のOSの機能と共有している部分にある．これをすることでハイパーバイザ型よりも効率的に仮想環境での作業ができる．要はコンテナ型は無駄がないということ．
![image](https://github.com/one-scope/docs/assets/93305622/1355356d-4888-41c1-897d-65c0fa82795c)
> Docker入門（第一回）～Dockerとは何か、何が良いのか～ - さくらのナレッジ より引用

また，簡単に仮想環境を構築できることもメリットの一つ．小部屋を作るのにdockerをくちゃくちゃいじったりしなくてよくて，設計書としてのコード (イメージ) を用意してそれを実行するだけで簡単にその環境が建つ．

## コンテナとは
コンテナとは上の説明で言うところの小部屋に当たる．

コンテナはイメージから簡単に作成できたり，その環境が気に入らなくなったら簡単に削除できたりする．

## イメージとは
コンテナを作成する際に必要になるもの．コンテナの設計書．

イメージの実体はコードなので，小さいデータで簡単に配布できる．

# インストール
## Ubuntuにインストール
> [Install Docker Engine on Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

## Windows11 に Docker Desktopをインストール
1. WSL2をインストールする．
1. 次のURLからDocker Desktopをダウンロードする．(https://docs.docker.com/desktop/install/windows-install/)
1. Install required Windows components for WSL 2のオプションをチェックしてインストールを進める．
1. インストールが終了したら起動して右上の歯車ボタンを押し設定を開く．
1. Use the WSL2 based engine にチェックをする．
### 個人的ハマりポイント
WSL 2 (厳密にはUbuntu)を入れる前に Docker Desktop を入れてしまうとWSL 2 の既定のディストリビューション (自動で立ち上がるOS) が Ubuntu にならずに Docker Desktop になるので注意！

以下のコマンドで確認
```
$ wsl --list
docker-desktop（既定）
...
```
上のように出力されたら，既定のディストリビューションdocker-desktopになっているので以下のコマンドで解決
```
wsl --set-default Ubuntu-(自分のバージョン)
```

# 実践編
実際にコマンドを叩いてdockerを動かす．以下のコマンドは全てLinux上で叩く．(WindowsならWSL上)

## コマンド例の見方
コマンド構文ヘルプの読み方に準拠．
```
docker run IMAGE COMMAND [ARG...]
```
とあったら，

アルファベットの小文字(docker runの部分)はそのまま．

アルファベット大文字 (IMAGE COMMAND の部分) は別の文字列に置き換え．

大括弧 [ARG...] の部分はあっても無くてもいい部分．

上の例だと，docker run ubuntu ls とか，docker run ubuntu ls -a とかを叩く．

## レベル1
###コンテナを起動してコマンドを実行する
コンテナはdocker側に「このコンテナを使いますよ」と言わないと建たない．使うには起動する必要があり，使い終わったら停止する．(自動で停止する？)

この例では実行するコマンドはcd などは受け付けない．(ディレクトリを変更しても，このコマンド処理が終了した直後にコンテナが停止するため意味がない．)

コマンド
```
docker run IMAGE COMMAND [ARG...]
```

例
```
$ docker run ubuntu:18.04 cat /etc/lsb-release
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=18.04
DISTRIB_CODENAME=bionic
DISTRIB_DESCRIPTION="Ubuntu 18.04 LTS"
```

### コンテナを起動して対話的なコマンドを実行する
上の例では自分のOS，つまりコンテナの外からコンテナの中で実行したいコマンドを入力して実行していたが，コンテナの中に入ってコマンドを実行していくことも可能．(対話的なコマンド実行)

docker run コマンド にはlinuxコマンドなどと同じようにオプションを付与することができる．この例ではオプションとして "-i -t" を付与している．

"-i" オプションはコンテナ内の標準入力とターミナルの標準入力とを結び付け，コンテナ内の標準入力にコマンド入力が可能となる．

"-t" オプションはコンテナ内の標準出力とターミナルの標準出力とを結びつけ，コンテナ内の標準出力がターミナルに出力される．

これらを組み合わせて対話的なコマンドを実行している．

コマンド
```
docker run -i -t IMAGE COMMAND [ARG...]
```

例
```
$ docker run -i -t ubuntu:18.04 bash
 
root@de30a84ec94b:/# cat /etc/lsb-release
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=18.04
DISTRIB_CODENAME=bionic
DISTRIB_DESCRIPTION="Ubuntu 18.04 LTS"
 
root@de30a84ec94b:/# exit
exit
```

### コンテナを起動してコマンドを実行し、コマンドの終了とともにコンテナを削除する