## プラグイン「fastlane-plugin-souyuz」  
https://github.com/voydz/souyuz  

## Visual Studio の設定
・ソリューションの構成を各種追加する  
　- Dev_Debug  
　- Dev_Release  
　　match(type:"development")  
　- Dis_Debug  
　- Dis_Debug  
　　match(type:"distribution")  
```
Development（開発）, Distribution（AdHoc, AppStore, InHouse）の三種類がある
iOS Development 証明書は Member 個人に結びつき、個人で秘密鍵を管理する
iOS Distribution 証明書は Admin が作成し、管理する
```
https://qiita.com/irgaly/items/f6768c7a095f05d2098e

## プラグインの問題点
・プロジェクト名に "ios" などプラットフォーム名が入っていないとエラーになる  
　カレントディレクトリの "*.sln" でソリューションファイルを検知し、  
　ファイル１行ずつ走査して "Project" で始まる行を " で split した配列を取得し、  
　配列[3] をプロジェクトファイル名とし、その名前に "ios" などプラットフォーム名が入っていないとエラーになる。  
　https://github.com/voydz/souyuz/blob/ee6e13d21197bea5d58bb272988e06027dd358cb/lib/souyuz/detect_values.rb  

・Info.plist がプロジェクトルート（コマンド実行階層？）に存在しないとエラーになる  
　https://github.com/voydz/souyuz/blob/ee6e13d21197bea5d58bb272988e06027dd358cb/lib/souyuz/detect_values.rb

・「app_version」のアクションがエラーになる　　
　「dynamically getting the path results in the error `You passed invalid parameters to 'get_info_plist_value'.`
」  
　動的に取得したパスで「get_info_plist_value」実行しようとしているからかもしれない  