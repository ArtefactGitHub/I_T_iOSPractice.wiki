### プロジェクト作成
http://www.kuma-de.com/blog/2011-08-08/2746  
を参考に、「Cocoa Touch Static Library」を選んで作成。  

〜.h と 〜.m が作成されるが、  
https://kerry.lothrop.de/c-libraries/  
を参考に、h と cpp へ置き換える。  

### 設定の変更
http://nerd0geek1.hatenablog.com/entry/2013/09/23/205246  
を参考に、Derived Dataを"Default"から"Relative"に変更する。  

### ビルド
ビルドすると、プロジェクト下に DerivedData/〜/〜.a ライブラリが作成される。  

Fat ライブラリ作成について  
https://www.youtube.com/watch?v=_lqSXKOH5g8  

## リンクエラー
```
was built for newer iOS version (11.2) than being linked (11.0)
```
https://qiita.com/mo12ino/items/cc0b7929653640dc3117 
を参考に、Info.plist「iOS Deployment Target」を11.2に変更。  

```
Undefined symbols for architecture arm64:
      "_clib_add", referenced from:
         -u command line option
         (maybe you meant: _clib_add_internal)
```
https://ez-net.jp/article/0A/7RrII9dI/1LhpEKH-QiM8/  
を参考に、Build Active Architecture Only で、Debug に設定されているYes をNo に変更。  

http://monogusa.hatenablog.com/entry/2014/06/30/204940  
を参考に、ectures -> Architectures の値を「$(ARCHS_STANDARD)」から「armv7, armv7s」に変更。　　　

```
Showing Recent Issues Invalid iOS deployment version '-miphoneos-version-min=11.2', iOS 10 is the maximum deployment target for 32-bit targets
```
http://korechipostit.hatenablog.com/entry/2017/10/31/203952  
ターゲットを iOS11.2 にしていたので、むしろ arrmv7 が入れたのがまずいということで arm64 だけに変更。  
エラー解消せず。  

「リンカーの動作」を全てに変更しても解消せず。  

https://qiita.com/iseebi/items/36c4fe2bd0c996163db5  
バインディングライブラリーの作成が必要なのか？  

--- 

## バインディングライブラリーの作成
http://mattsudev.hatenablog.com/entry/2015/09/26/140222  
作成について  

https://msdn.microsoft.com/ja-jp/library/ez524kew.aspx  
公式の「プロジェクト間参照」について  

https://www.youtube.com/watch?time_continue=280&v=ZUoPLcmnf1o　　
公式Youtube動画  
・アプリのプロジェクトに lib~.a を配置し、ビルドアクションを「Bundle Resource」に設定する。  
　　（アプリ側はライブラリ配置するだけ）  
・アプリのソリューション下にバインディング用プロジェクトを配置する。  
　　バインディングライブラリー作成後、アプリプロジェクトの「参照」＞「プロジェクト」で指定する。  


#### VS上から端末に直接ビルド実行出来ない
デバイス配置時に、provisioning が正しくないみたいなログが出力される。  
Fastlane では問題無い。  
→ 構成のプロビジョニングに、AdHoc と AppStore ２種類あって、指定が「自動」になっていたのが問題っぽい。  
　直接 AdHoc を指定して再ビルドすると端末へ流せた。  
**ネイティブの処理が行われたことを確認出来た！**  

--- 

## 最小限、何が必要か検証
・Binding プロジェクトへの参照無しで実行可能  
　ネイティヴ呼び出しのシグニチャを、どこかで正しく定義出来ていれば大丈夫そう？  

・ライブラリをプロジェクトに配置しなくて良い  
　構成の mtouch 引数で指定出来ていれば問題無い。  
　ビルドアクションを Bundle Resource にしなくても問題無い。  
　（プロジェクトに含めていないので指定すらしていない）  
　"-cxx"のオプションも不要（C++）の場合は必要？  
```
// プロジェクトには含めていませんが、プロジェクトと同階層に静的ライブラリ生成用の
// Xcode プロジェクト（Native以下）を配置しています。
// デバッグビルド用
-gcc_flags "-L${ProjectDir}/Native/CLib/DerivedData/CLib/Build/Products/Debug-iphoneos -lCLib -force_load ${ProjectDir}/Native/CLib/DerivedData/CLib/Build/Products/Debug-iphoneos/libCLib.a"
// リリースビルド用
-gcc_flags "-L${ProjectDir}/Native/CLib/DerivedData/CLib/Build/Products/Release-iphoneos -lCLib -force_load ${ProjectDir}/Native/CLib/DerivedData/CLib/Build/Products/Release-iphoneos/libCLib.a"
```











--- 
memo  
https://github.com/lothrop/XamarinNative/blob/788628c3187c68634df526c8398d0963912fd6ea/iOS/iOS.csproj  
<MtouchExtraArgs>-gcc_flags "-L${ProjectDir} -lCLib.iOS -force_load ${ProjectDir}/libCLib.iOS.a"</MtouchExtraArgs>
