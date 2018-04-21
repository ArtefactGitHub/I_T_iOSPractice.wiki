[環境構築メモ](環境構築メモ)



--- 
### 手順
https://developer.xamarin.com/ja-jp/guides/cross-platform/getting_started/installation/windows/  

xamarin 起動  
OpenGLプロジェクト作成  
AppleId追加  
fastlane入れろと言われる  
ダウンロード、ターミナルでインストール  
キーチェーンが求められた場合、ログイン時のパスを入れる  
  
---
・Apple ID を作成する。  
・Apple Developer Program へ登録する（有料１２０００円弱）  
　（個人として登録する場合も、身分証明のため、免許証の写メを送る必要がある）  
・VSメニュー＞ユーザー設定＞「Apple Developerのアカウント」の下側＋ボタンでアカウントの追加  
・Xcodeの代替として fastlane を用いて、証明書の作成やらプロビジョニングファイルの管理やらを行う。  
　https://developer.xamarin.com/ja-jp/guides/ios/deployment,_testing,_and_metrics/provisioning/fastlane/match/

・fastlane match adhoc エラー  
 「could not read Username for 'https://github.com': terminal prompts disabled」  
 一度 fetch して git の username （ArtefactGitHub）入力して、再度試すと通った。  
  AppleID の入力  
  keychain にアクセスするためログイン時パスワードの入力  
  パスフレーズの設定（el1）  
  アプリ identifier の入力（VS の info.plist の「バンドル識別子（com.~.~）」  

---
・iOSバンドル署名　iPhone Simulator > iPhone
・配布（distribution?) > Adhoc でビルド
・「codesignは、キーチェーンに含まれるキー"〜〜"へアクセスしようとしています。」でログインパス入力。
・端末で起動を確認

---
・CocoaPods のインストール  
　 https://qiita.com/satoken0417/items/479bcdf91cff2634ffb1  
　　→ 「ERROR: While executing gem ... (Errno::EPERM) とかのエラーが出てる」  
  　　http://www.project-unknown.jp/entry/cocoapods-high-sierra  
・bundler のインストール  
  同様に「sudo gem install -n /usr/local/bin bundler」  
・fastlane の初期化  
　　「bundle exec fastlane init」するも Xcode プロジェクト上で実行しろとなる  
  諦める  
・match の初期化  
  「bundle exec fastlane match init」  
  「./fastlane/Matchfile」が作成されるので、それぞれ設定する。  
```
  "git_url"："https://github〜〜.git"
  "type":"development"
  "app_identifier":"com.〜〜"
  "username":"〜〜@gmail.com"
```
・match の実行  
 「bundle exec fastlane match adhoc」  
 ※パスフレーズを求められる。"e1"    

## Match は出来るが、ビルド出来ないっぽい
・「bundle exec fastlane test_adhoc」とビルドやってみたが、  
　「Error setting value 'MyApp.xcworkspace' for option 'workspace」と出る。  
　Xcode をサポートしているだけなので、Visual Studio for Mac では出来ないっぽい？  

## Fastlane 公式で Xamarin サポートしていないって言ってる
　サポートしてないし、ロードマップも無い。  
　サードパーティのプラグイン試してみたら、と。  
　https://github.com/fastlane/fastlane/issues/9857    

## Fastlane で Xamarin ビルド用のサードパーティのプラグイン
・https://github.com/punksta/fastlane-plugin-xamarin_build  
　※まだ試していない  
　→ 「更に別のプラグイン」がそれにあたる  

## 別のプラグイン
・「fastlane-plugin-souyuz」  
　https://www.bountysource.com/issues/16730220-using-fastlane-with-xamarin  
　https://github.com/voydz/souyuz  
　エラー出て結局分からず「Not able to find any project in solution, that matches the platform `ios`」  

# 更に別のプラグイン
・https://github.com/punksta/fastlane-plugin-xamarin_build  
・Git 更新入っていないようで、Xamarin Studio でビルドしようとしているので  
　「bundle exec fastlane update_plugins 〜〜」やるも更新されない。  
　しょうがないので Git クローンして lib 以下を取得して置き換えたところ、ビルド成功！    
・  

# 再度 souyuz
・結論から言うと、コマンド打ち間違いとライブラリの仕様バグ  
・コマンド打ち間違い  
　　×：「bundle exec souyuz example」  
　　○：「bundle exec fastlane ios example」  

・プロジェクト名に "ios" などプラットフォーム名が入っていないとエラーになる  
　カレントディレクトリの "*.sln" でソリューションファイルを検知し、  
　ファイル１行ずつ走査して "Project" で始まる行を " で split した配列を取得し、  
　配列[3] をプロジェクトファイル名とし、その名前に "ios" などプラットフォーム名が入っていないとエラーになる。  
　https://github.com/voydz/souyuz/blob/ee6e13d21197bea5d58bb272988e06027dd358cb/lib/souyuz/detect_values.rb  


## メモ
・スタティックリンクライブラリ
　　プロジェクト設定＞iOSビルド＞追加のmtouch引数、で  
 「-lnative $(ProjDir)../〜〜/libnative.a」のような感じだったか  

・MS Build? でビルド
　Visual Studio Team services　　
　http://noranuk0.hatenablog.com/entry/2016/11/09/003200　　


---
画像が読み込めない
xamarin 上でドラッグドロップして含めないとダメっぽい