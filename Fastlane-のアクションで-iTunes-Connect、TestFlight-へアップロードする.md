## iTunes Connect へのアップロード  
https://docs.fastlane.tools/actions/upload_to_app_store/

```
Verifying the upload via the HTML file can be disabled by either adding
`force true` to your Deliverfile or using `fastlane deliver --force`
```
と出るので force:true を指定した方が良さそう。  

```
To not be asked about this value, you can specify it using 'username'
Your Apple ID Username:
```
と入力を促されてしまうので、 username:~~ とオプション指定した方が良さそう。  

```
Missing Info.plist value - A value for the Info.plist key 'CFBundleIconName' is missing in the bundle 'com.artefact.PracticeOpenGL'. Apps built with iOS 11 or later SDK must supply app icons in an asset catalog and must also provide a value for this Info.plist key.
```
AppIcon が設定されていないと iTunes Connect への deliver アクションが通らない。  
http://d.hatena.ne.jp/kazukingband/20171012/1507810556  
↑を参考に、App Icon など10数種類のアイコンを指定する。  

```
ERROR ITMS-90717: "Invalid App Store Icon. The App Store Icon in the asset catalog in 'PracticeOpenGL.app' can't be transparent nor contain an alpha channel."
```
App Store Icon(1024×1024)に透明部分（アルファチャンネル）が設定されていると起きるエラー  
https://qiita.com/H_Crane/items/10a1be7f4a2809c698cd
透過無くして再 deliver でアクションが通った。  

## TestFlight  
https://docs.fastlane.tools/actions/pilot/
```
# If you are using pilot via the fastlane action, add the following to your Fastfile
ENV["DELIVER_ITMSTRANSPORTER_ADDITIONAL_UPLOAD_PARAMETERS"] = "-t DAV"
```
Firewall 関連？の問題を解消するための設定。  

```
To not be asked about this value, you can specify it using 'username'
Your Apple ID Username:
```
と入力を促されてしまうので、 username:~~ とオプション指定した方が良さそう。  

