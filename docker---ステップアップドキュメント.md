# dockerとは
dockerは意図した仮想環境を簡単に作成，配布，実行，削除するためのプラットフォーム
> [Docker入門（第一回）～Dockerとは何か、何が良いのか～ - さくらのナレッジ](https://knowledge.sakura.ad.jp/13265/)
>
> [「Docker」を全く知らない人のために「Docker」の魅力を伝えるための「Docker」入門 - Qiita](https://qiita.com/odekekepeanuts/items/4604f530fe25786240db)
>
> [コンテナを使う動機　なぜDocker（コンテナ）が期待されるのか - Qiita](https://qiita.com/NewGyu/items/d0b0d6074e13acd51f3e)
<br>

- **どうしてdockerを使うのか**

軽量な仮想環境を簡単に構築できるから．

普通，仮想環境を動かそうとすると，自分のOS (Windows等，MacならMac OSとか) の中にまた違うOSを起動させている．OSというのは，普段パソコンをいじっているときに常に何らかの処理をしているので，OSの中にOSを立ち上げるとなるとかなり重くなりそう．これをハイパーバイザ型の仮想環境という．

それを解消するのがdocker．dockerはOSの中でOSを立ち上げているのではなく，OSの中に小部屋 (コンテナ) を作って自分のOSの環境とは隔離してあげることで，疑似的にその小部屋だけの環境を作っている．これがコンテナ型の仮想環境という．

コンテナ型の何が良いかというと，小部屋の中のOSの基本的な機能は，自分のOSの機能と共有している部分にある．これをすることでハイパーバイザ型よりも効率的に仮想環境での作業ができる．要はコンテナ型は無駄がないということ．

![image](https://github.com/one-scope/docs/assets/93305622/1355356d-4888-41c1-897d-65c0fa82795c)
> [Docker入門（第一回）～Dockerとは何か、何が良いのか～ - さくらのナレッジ](https://knowledge.sakura.ad.jp/13265/) より引用

また，簡単に仮想環境を構築できることもメリットの一つ．小部屋を作るのにdockerをくちゃくちゃいじったりしなくてよくて，設計書としてのコード (イメージ) を用意してそれを実行するだけで簡単にその環境が建つ．
<br>

- **コンテナとは**

コンテナとは上の説明で言うところの小部屋に当たる．

コンテナはイメージから簡単に作成できたり，その環境が気に入らなくなったら簡単に削除できたりする．
<br>

- **イメージとは**

コンテナを作成する際に必要になるもの．コンテナの設計書．

イメージの実体はコードなので，小さいデータで簡単に配布できる．

# インストール
- **Ubuntuにインストール**
> [Install Docker Engine on Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
<br>

- **Windows11 に Docker Desktopをインストール**
1. WSL2をインストールする．
1. 次のURLからDocker Desktopをダウンロードする．(https://docs.docker.com/desktop/install/windows-install/)
1. Install required Windows components for WSL 2のオプションをチェックしてインストールを進める．
1. インストールが終了したら起動して右上の歯車ボタンを押し設定を開く．
1. Use the WSL2 based engine にチェックをする．

- **個人的ハマりポイント**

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
- **コンテナを起動してコマンドを実行する**

コンテナはdocker側に「このコンテナを使いますよ」と言わないと建たない．使うには起動する必要があり，使い終わったら停止する．(自動で停止する)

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
<br>

- **コンテナを起動して対話的なコマンドを実行する**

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
<br>

- **コンテナを起動してコマンドを実行し、コマンドの終了とともにコンテナを削除する**

実は docker run コマンド はコンテナをイメージからその都度作って起動しているので，このままでは不要なコンテナがどんどんたまっていく．この時 docker run コマンドのオプションで "--rm" を付けると，コンテナが停止した時点でコンテナを削除してくれる．

コマンド
```
docker run --rm IMAGE COMMAND [ARG...]
```

例
```
$ docker run --rm ubuntu:18.04 cat /etc/lsb-release
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=18.04
DISTRIB_CODENAME=bionic
DISTRIB_DESCRIPTION="Ubuntu 18.04 LTS"
```
<br>

- **コンテナの一覧を見る**

起動中のコンテナも停止しているコンテナも全て表示される．"-a" はallのa

コマンド
```
docker ps -a
```

例
```
$ docker ps -a
CONTAINER ID        IMAGE                               COMMAND                  CREATED             STATUS                     PORTS               NAMES
de30a84ec94b        ubuntu:18.04                        "bash"                   5 days ago          Exited (0) 5 days ago                          angry_wescoff
```
<br>

- **コンテナを削除する**

指定するコンテナ名はコンテナの一覧で取得した，"REPOSITORY"ではなく，"CONTAINER ID"の方を指定する．

コマンド
```
docker rm CONTAINER
```

例
```
$ docker rm de30a84ec94b
de30a84ec94b
```

## レベル2
- **イメージの一覧を見る**

コマンド
```
docker images
```

例
```
$ docker images
REPOSITORY                          TAG                 IMAGE ID            CREATED             SIZE
ubuntu                              18.04               113a43faa138        7 weeks ago         81.2MB
```
<br>

- **イメージを削除する**

指定するイメージ名はイメージの一覧で取得した，"REPOSITORY"ではなく，"IMAGE ID"の方を指定する．

コマンド
```
docker rmi IMAGE
```

例
```
$ docker rmi 113a43faa138
Untagged: ubuntu/18.04@sha256:67fd3b9bdd0e1c47311b2dc0f187a219a8a3b795d22aeea18c812d5ddae33a35
Deleted: sha256:34c5addb20c35519ab7504a22489e48b1a48fda3463f2308cfb252f7b9609f5a
Deleted: sha256:aee3602c14ec28734f1efaedc98b01a1e4c30b49d319e3ecc69ef0904a26d139
Deleted: sha256:5e345e7fecd071f2521cb2e30ff5fa01093c5be5dc54ebbcbab09c8bf2ad0d2b
Deleted: sha256:6a13a1e12aa33c634754f34356ae566e81b6d7c73b8d153bd9f9760321d3838e
Deleted: sha256:1cbe0d1cb0f4c6dda4ff84d3abd412b12768672bf497de49918aa365943941cb
Deleted: sha256:f6e42ad2e1e5c8d12f32b903b605e282630f7cd43e2a9db9fec97d9444a21677
Deleted: sha256:1c55b2035b1fa7d184d40b80a168448e34287402aaab065ace05d6d761755e1d
Deleted: sha256:8e759da33a2ba4e0db8075f9cd64f1f63643c80f746d68a7fc4f1c6d0010d24d
Deleted: sha256:022d48bfcad1578506884147e782aa69df72ed62e934ec8c23b0d730dee50adf
Deleted: sha256:7609cdf875e9bbfd261310d669f41a554cf6ecbb88f5057074cc73485184b3b1
Deleted: sha256:4623c1261922a7c66e33d11ab04440fc4a98b1990c8cb4142e8a1b65159d3eae
Deleted: sha256:1a093a40baf250f4cd06f7debcb58f2aa15ede398dfd5310564c53cee8ccb3eb
Deleted: sha256:541a744cc1360cf3447dc1b25af44c1e8a967c2593af0d5cd0764e7b8f1047da
```
<br>

- **コンテナをバックグラウンドで起動し、コマンドを実行する**

レベル1での "対話的なコマンドの実行" とは違い，コンテナの中に入らずにコンテナを動かす．

この例でのコマンドは無限ループするコマンドじゃないとバックグラウンドで実行したとしてもすぐにコンテナが終了してしまう．

dockerコンテナは1つのコンテナにつき，1つのプロセス (メインプロセス，ここで言うと，実行するコマンドのこと) を動かし，そのプロセスが終了したらコンテナが停止してしまう．だから，バックグラウンドで実行しているのを確認するには無限ループするプロセスじゃないと裏で動いているかきちんと確認ができない．

めちゃくちゃ余談だが，例に用いているubuntuイメージはデフォルトでのプロセスはsh，もしくはbashなので，"-i" オプションを付けるとコンテナ内の標準入力が入力待ちになって，対話的なコマンドが可能になる．(メインプロセスが終了しない) 逆に，コマンドも "-i" オプションも指定せずに実行するとコンテナ内で入力が見込めない状態になってメインプロセスが終了する．

コマンド
```
docker run -d IMAGE COMMAND [ARG...]
```

例
```
$ docker run -d ubuntu:18.04 bash -c 'while sleep 1000; do :; done'
08975c763a33eae8c5840ab917c7d0c843ab11f926a4415d521d3bda85bc68aa
```
<br>

- **起動しているコンテナを停止する**

コンテナ名を指定するのに，コンテナIDの上12桁を指定する必要がある．これ，めっちゃやりにくい

コマンド
```
docker kill CONTAINER
```

例
```
$ docker kill 08975c763a3308975c763a33
```
<br>

- **コンテナに名前を付けて起動する**

上のままではやりにくいので，コンテナ起動の際に名前を指定することも可能．停止，削除の際も指定した名前を用いることができる．

以下のコマンドを実行した後，コンテナ一覧で確認するのも良し．

コマンド
```
docker run --name CONTAINER_NAME -d IMAGE COMMAND [ARG...]
```

例
```
$ docker run --name test -d ubuntu:18.04 bash -c 'while sleep 1000; do :; done'
98d9490b01b6eca9e24111dd8cb97fd1acc509dfc56e94493674c8b9a4e80102
```

## レベル3
- **ホストマシンのディレクトリをマウントしてコンテナを起動し、コマンドを実行する**

マウントとは外部のメモリを認識して使える状態にすること．この例では指定したHOSTとGUESTで指定したディレクトリ同士を共有させている．"HOST"は自分のOS上 (ホストOS) で共有させたいディレクトリのフルパス，"GUEST"はコンテナ内の共有させたいディレクトリのフルパスを置き換え．

コンテナ内のマウントされたディレクトリの内容は，ホストOSのマウントされたディレクトリの内容に置き換わってしまうため注意．

コマンド
```
docker run -v HOST:GUEST IMAGE COMMAND [ARG...]
```

例
```
$ docker run -v $(pwd):/docker ubuntu:18.04 ls
README.md
```
※ pwd はカレントディレクトリのフルパスを出力するコマンド<br>
※ -v HOST:GUEST -v HOST:GUEST のように複数指定できる<br>
<br>

- **コンテナのポートをホストのポートに割り当ててコンテナを起動し、コマンドを実行する**

コンピュータには外部と通信するためにポートという通信口みたいなものがある．通常何も指定しなかったらdockerコンテナのポートはホストマシンのポートとはつながっておらず，コンテナ内からは外部との通信が絶たれた状態にある．このホストマシンのポートとコンテナのポートが別になっている状態をネットワークが仮想化されている (bridgeネットワーク) という．

従ってコンテナで何かを外部と通信したいときは，ホストマシンのポートとコンテナのポートを結び付ける必要がある．

コマンド
```
docker run -p HOST:GUEST IMAGE COMMAND [ARG...]
```

例
```
$ docker run -p 8001:8000 python:3.7 python -m http.server
```
※ python -m http.server はカレントディレクトリを公開する HTTP サーバーを起動するコマンド<br>
※ ホストの Web ブラウザで http://localhost:8001/ にアクセスすると、コンテナ内のディレクトリを見れる<br>
※ -p HOST:GUEST -p HOST:GUEST のように複数指定できる<br>
<br>

- **環境変数を指定してコンテナを起動し、コマンドを実行する**

コマンド
```
docker run -e ENV=VAR IMAGE COMMAND [ARG...]
```

例
```
$ docker run -e A=10 --rm ubuntu:18.04 bash -c 'echo ${A}'
10
```
※ -e ENV=VAR -e ENV=VAR のように複数指定できる<br>
<br>

- **起動中のコンテナで別のコマンドを実行する**

コマンド
```
docker exec CONTAINER COMMAND [ARG...]
```

例
```
$ docker exec db680ec8ff98 ps
  PID TTY          TIME CMD
    1 ?        00:00:00 python
   23 ?        00:00:00 ps
```
<br>

- **起動中のコンテナで別の対話的なコマンドを実行する**

コマンド
```
docker exec -i -t CONTAINER COMMAND [ARG...]
```

例
```
$ docker exec -i -t db680ec8ff98 bash
 
root@db680ec8ff98:/# ps
  PID TTY          TIME CMD
   30 pts/0    00:00:00 bash
   37 pts/0    00:00:00 ps
root@db680ec8ff98:/# exit
exit
```

## レベル4
- **コンテナの情報を見る**

コマンド
```
docker inspect CONTAINER
```

例
```
$ docker inspect f4a970b050d0
[
    {
        "Id": "f4a970b050d0969c7ad963719e7c2c10aeca1bd50ef1ad672b09084df0c92b77",
        "Created": "2018-07-25T16:22:33.912760847Z",
        "Path": "python",
:
:
```
<br>

- **Dockerfileをビルドしてイメージをつくる**

例で最後についている "." はカレントディレクトリを示すのできちんと指定すること．なんとなくついているのではない．もしくは画面のごみでもない．

コマンド
```
docker build -t IMAGE PATH
```

例
```
$ docker build -t thamaji/golang:11 .
```
※ IMAGE は「リポジトリ名/イメージ名:タグ」の形式。リポジトリ名は dockerhub 上のリポジトリだが、ローカルだけで運用する場合は実在しなくてもいい<br>
※ PATH は Dockerfile のあるディレクトリのパス<br>
<br>

- **イメージを書き出す**

dockerイメージをtarファイルに書き込むことができる．

イメージを複数保存するときに役立つ．dockerはコンテナ間で通信をする場合があり，その時に今動いている環境を確実に保存して，1つのファイルにまとめることができる．

また，イメージを引っ張ってくる際インターネットを介して持ってきているので，インターネット依存になってしまう．それを解消するために自分のローカルにイメージのバックアップを取って置ける

tarファイルとは複数のファイルを1つのファイルとして扱えるファイルのこと．

コマンド
```
docker save -o FILE IMAGE
```

例
```
$ docker save -o ubuntu18.04.image ubuntu:18.04
```
<br>

- **イメージを読み込む**

tarファイルからイメージを取り出すことができる．

コマンド
```
docker load -i FILE
```

例
```
$ docker load -i ubuntu18.04.image
Loaded image: ubuntu:18.04
```

## レベル5
- **ユーザーIDを指定してコンテナを起動し、コマンドを実行する**

ユーザーIDとは今操作しているユーザーを識別ための番号．(識別子)

つまりはこれを指定すると，コンテナ内の権限を変更しつつ起動できる．デフォルトではroot権限．(OS内の重要なファイルをいじることができる．スーパーユーザー)

コマンド
```
docker run -u UID:GID IMAGE CONTAINER COMMAND [ARG...]
```

例
```
$ docker run -u $(id -u):$(id -g) ubuntu:18.04 id
uid=1000 gid=1000 groups=1000
```
<br>

- **ワーキングディレクトリを指定してコンテナを起動し、コマンドを実行する**

コマンド
```
docker run -w DIR IMAGE COMMAND [ARG...]
```

例
```
$ docker run -w /tmp --rm ubuntu:18.04 pwd
/tmp
```
<br>

- **エントリーポイントを変更してコンテナを起動し、コマンドを実行する**

エントリーポイントとはコンテナ起動時に指定しなくても勝手に実行されるコマンドのこと

エントリーポイントを指定するとコンテナの起動時に"必ず"実行されるコマンドを指定することができる．

コンテナは必ず何らかのエントリーポイントが指定されている．その指定されているエントリーポイントのコマンドでコンテナを起動したくないときに変更して起動する．

コマンド
```
docker run --entrypoint ENTRYPOINT IMAGE COMMAND [ARG...]
```

例
```
$ docker run --entrypoint echo ubuntu:18.04 a b c
a b c
```
<br>

- **DNSを指定してコンテナを起動し、コマンドを実行する**

DNSとはドメイン名とIPアドレスとを1対1対応してくれるもの．

docker開発をしていると，ホストが見ているDNSを見に行かないときがある．そのためのコマンド．

他にも社内独自で定義しているDNSを参照したいときにも使う．

コマンド
```
docker run --dns DNS IMAGE COMMAND [ARG...]
```

例
```
$ docker run --rm --dns 192.168.0.254 python:3.7 ping xxx.fujiyama
PING nextcloud.fujiyama (192.168.100.89) 56(84) bytes of data.
64 bytes from nextcloud.fujiyama (192.168.100.89): icmp_seq=1 ttl=63 time=1.49 ms
```
※ 社内ネットワークのホスト名を使いたいときに指定<br>
<br>

- **特権モードでコンテナを起動し、コマンドを実行する**

特権モードとはコンテナで動くメインプロセスがハードウェアなどへのアクセスも可能にしたいときのコマンド．(例えばGPUへのアクセス等)

今ではあんまり使わない．

コマンド
```
docker run --privileged IMAGE COMMAD [ARG...]
```

例
```
$ docker run --privileged ubuntu:18.04
```
※ コンテナ内で mount コマンドを使うときなどに指定する<br>
<br>

- **コンテナをバックグラウンドで起動し、docker デーモンとともに自動起動するようにする**

dockerデーモンとはdockerでコンテナを動かしているとき，各プロセスに区切りを入れてくれているモノ．

--restart オプションはそのオプションを付与したコンテナに対して，dockerデーモンが(再)起動したときにコンテナを(再)起動するかどうかを決める．

alwaysはdockerデーモンが起動したら常に起動する．(つまり，常にバックグラウンドで起動させておきたいコンテナに付与する感じ)

他にもコンテナがエラーで終了してしまったときに再起動するなどのオプションがある．(この場合，コンテナの起動に関してエラーを吐いたらそれは無限ループに陥るので起動しない．あくまでコンテナ内の処理をしている際にエラーでプロセスが強制終了してしまった場合に限る．[再起動ポリシー](https://docs.docker.jp/config/container/start-containers-automatically.html))

この例が終わった後，コンテナを手動で停止しなければ一生動き続ける．

コマンド
```
docker run -d --restart always IMAGE COMMAND [ARG...]
```

例
```
$ docker run -d --restart always ubuntu:18.04 bash -c 'while sleep 1000; do :; done'
```