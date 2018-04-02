https://qiita.com/eightbeat/items/4b85be7d26f53dc54a9e
https://qiita.com/snumano/items/9db59992b44ab64fec82

・Homebrew を入れる  
・Java 8 を入れる  

```
jenkins: Java 1.8 is required to install this formula.JavaRequirement unsatisfied!
```
と出るので、続きに記載の下記コマンドを実行し、java8 を入れる。  
```
brew cask install caskroom/versions/java8
```

```
To have launchd start jenkins now and restart at login:
  brew services start jenkins
Or, if you don't want/need a background service you can just run:
  jenkins
```
---

![2018-04-01 20 31 17](https://user-images.githubusercontent.com/31361778/38172705-45a3826a-35ec-11e8-9a29-3e783e01300b.png)
ローカルに自動保存されたパスワードの入力を求められる。  

---

## ジョブの作成
https://qiita.com/nadioo/items/919c1a92cc7020c1e64e

### リポジトリがクローンされる場所
```
/Users/artefactmacmini/.jenkins/workspace
```

```
bundle exec fastlane dev_AdHoc
```
やるも、「bundler: command not found: fastlane」とエラー。  
ワークスペースをよく見てみると実行ファイルの vendor/bundle が無い。  
（Git管理下から除外しているため）  

なのでインストール文を追加。
```
bundle install --path=vendor/bundle
```