##概要
development環境のDocker化に伴い、設定ファイルを追加しました。

## 事前準備

### virtual boxの準備
以下のサイトより環境にあったファイルをダウンロードしてインストール

https://www.virtualbox.org/wiki/Downloads

### boot2docker(lightweight-linux-distribution)の準備
https://github.com/boot2docker/osx-installer/releases
上からpkgファイルをダウンロードしてインストールする。
これを記載した時のVerは v1.6.0

※ boot2docker アプリケーションを立ち上げる場合は下記のコマンドは不要

```bash
# 準備
boot2docker init

# 起動
boot2docker start
```

環境設定する
(※ boot2dockerが起動してないとエラーになるので注意)

```bash
$(boot2docker shellinit)
```

### fig(コンテナのオーケストレーションツール）の準備
figが無いといちいちDockerファイルを１つずつ起動しないといけなくなる
今はまだmysqlだけだけど、一つの時でも起動が楽になる。

```bash
# figのインストール
curl -L https://github.com/docker/fig/releases/download/1.0.1/fig-`uname -s`-`uname -m` > /usr/local/bin/fig; chmod +x /usr/local/bin/fig
```

Railsアプリ直下にあるfig.ymlファイルの場所までboot2dockerを起動した時に立ち上がるbashのshellから下記コマンドを実行する
```bash
# 起動
fig up -d
```

終了する場合
```
fig stop
boot2docker stop
```

## ホストの再起動時の手順
以後はboot2dockerを起動後、下記で再スタート出来る

```bash
boot2docker start
$(boot2docker shellinit)
fig start
```

### おまけ：DB確認用ツール
Sequel Proを使っています。

http://www.sequelpro.com/