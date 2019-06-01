## ローカルのウェブブラウザでwebページを確認する方法
1. Gitリポジトリをclone

2. 以下手順に基づきDockerを実行する
https://github.com/sarcastic555/comfort_transport/wiki/Docker%E4%BD%BF%E3%81%84%E6%96%B9

3. frameworkを実行
```
cd webapp
python framework.py
## Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)と出るのを確認
```

4. ブラウザを立ち上げ、検索窓に`http://localhost:5000`と打ち込む
Webページが表示されて何か文字が出れば成功
