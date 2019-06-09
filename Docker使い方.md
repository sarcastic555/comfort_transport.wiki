## Dockerのダウンロード
### Macの場合
[こちら](https://docs.docker.com/docker-for-mac)を参考にダウンロードしてくる。
アカウントを作る必要あり。  
dockerを実行する時にsudoが必要ない
### Ubuntuの場合
`sudo apt install docker.io` でインストールできる  
※dockerコマンドを実行するときにsudoが必要


## イメージファイルの生成
```
cd comfort_tansport
source docker_build.sh
```
`docker images`とやったときに以下のようなcomfort_trasnportイメージができていることを確認
```
 REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
 comfort_transport   latest              94ba3d3a1186        32 minutes ago      1.29GB
```


## dockerのrunのしかた
comfort_transportディレクリに移動
```
source docker_run.sh  ## これを実行しrootユーザーになれば成功
```
