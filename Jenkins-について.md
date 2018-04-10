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

---

### シェルスクリプト実行と、環境変数の設定
下記のようにCIで設定せず、「.env.default」ファイルで設定する方法もある。  
（.envファイルは Git の監視から除外する）  
https://docs.fastlane.tools/best-practices/keys/#dotenv

```
# 環境変数を設定しておく
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8

export DELIVER_ITMSTRANSPORTER_ADDITIONAL_UPLOAD_PARAMETERS="-t DAV"
export SLACK_URL="https://hooks.slack.com/services/XXXXXXXX"
export USER_NAME="XXXX@gmail.com"
export APP_IDENTIFIER="com.artefact.PracticeOpenGL"
export PLIST_FILE_PATH="./PracticeOpenGL/Info.plist"
export SOLUTION_FILE_PATH="./PracticeOpenGL.sln"

export XCODE_PROJECT_PATH="PracticeOpenGL/Native/CLib/"
export RETURN_PATH_FROM_XCODE_PROJECT="../../../"
export XCODE_BUILD_OUTPUT_PATH="PracticeOpenGL/Native/CLib/_Output/"
export XCODE_PROJECT_NAME="CLib.xcodeproj"
export XCODE_WORKSPACE_NAME="project.xcworkspace"
export XCODE_CREATED_LIB_PATH="PracticeOpenGL/Native/CLib/DerivedData/CLib/Build/Intermediates.noindex/ArchiveIntermediates/CLib/BuildProductsPath/"


# Fastlane
bundle install --path=vendor/bundle
bundle update fastlane
bundle exec fastlane BuildLib
bundle exec fastlane devAdHoc
```