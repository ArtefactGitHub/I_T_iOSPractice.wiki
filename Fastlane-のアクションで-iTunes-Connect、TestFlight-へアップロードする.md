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

---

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

```
ERROR ITMS-90171: "Invalid Bundle Structure - The binary file 'PracticeOpenGL.app/libSystem.dll.dylib' is not permitted. Your app can’t contain standalone executables or libraries, other than a valid CFBundleExecutable of supported bundles. Refer to the Bundle Programming Guide at https://developer.apple.com/go/?id=bundle-structure for information on the iOS app bundle structure."
```
https://qiita.com/hkomo746/items/3f659f961a02ec8ceafd  
とあるが、自分のケースでは "AdHoc_Debug" だと上記エラーになり、"AdHoc_Release" だと問題無かった。  
（恐らくデバッグ（シンボル）ビルド時に出力されるデバッグ情報ファイルとかか？）  

```
"Redundant Binary Upload. You've already uploaded a build with build number '1.0' for version number '1.0'. Make sure you increment the build string before you upload your app to iTunes Connect.
```
同一のビルドバージョンのアプリが既に存在しているのが原因なので、バージョンを変更してアップロードする必要がある。  
基本 increment_build-number で問題無い。  
直接指定する場合は、increment_build_number(build_number: "1.1.1.2") とすれば良さそう。  
https://docs.fastlane.tools/actions/increment_build_number/  

```
Apple Generic Versioning is not enabled in this project.
Before being able to increment and read the version number from your Xcode project, you first need to setup your project properly
```
Xcode プロジェクトじゃないとバージョンをインクリメンタル出来ない。  
```
_build_version = get_info_plist_value(path: PLIST_FILE_PATH, key: "CFBundleVersion")
_new_version = _build_version.succ
set_info_plist_value(path: PLIST_FILE_PATH, key: "CFBundleVersion", value: _new_version)
```
バージョンの指定がない場合、↑で対応。  
**※1.0.0.9 の次は 1.0.1.0 になってしまうので注意。**  

--- 

### 「輸出コンプライアンスがありません」と表示され、テストが行えない
iTunes Connect の TestFlight ページで、ビルド情報に「輸出コンプライアンスがありません」と出るだけで、  
テストまでの手続きが行えなくなった。  
時間が解決したのか（提出から１時間以上経過）、新しいビルドをアップロードしたからか、  
新しく AppStore 用のを提出したからなのか、何が影響したのか分からないが、  
該当アイコンで「輸出コンプライアンス情報の提出」が出るようになった。  
提出して「テスト中」にステータスが更新された。  
  ↓ ↓ ↓  
http://d.hatena.ne.jp/ishikawam/20170331/p1  
直接 Info.plist に「<key>ITSAppUsesNonExemptEncryption</key><false/>」を追加する、  
Visual Studio 開き、下部の source タブで key-value で追加する、で対処可能。  

※Xcode 上だと「App Uses Non-Exempt Encryption」で表示される。  




push_to_git_remote  
https://qiita.com/takecian/items/1b33c8dcb26db70e917e  