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

