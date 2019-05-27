## Dockerのダウンロード
### Macの場合
https://docs.docker.com/docker-for-mac/を参考にダウンロードしてくる。
アカウントを作る必要あり。
dockerを実行する時にsudoが必要ない
### Ubuntuの場合
`sudo apt install docker.io` でインストール
dockerを実行するときにsudoが必要


## イメージファイルの生成
comfort_transportディレクリに移動
```
source docker_build.sh
docker images 
```
以下のようなcomfort_trasnportイメージができていることを確認
```
 REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
 comfort_transport   latest              94ba3d3a1186        32 minutes ago      1.29GB
```


## dockerのrunのしかた
comfort_transportディレクリに移動
```
source docker_run.sh  ## rootユーザーになれば成功
```
