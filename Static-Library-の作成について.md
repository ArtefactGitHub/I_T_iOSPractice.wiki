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



https://github.com/lothrop/XamarinNative/blob/788628c3187c68634df526c8398d0963912fd6ea/iOS/iOS.csproj
<MtouchExtraArgs>-gcc_flags "-L${ProjectDir} -lCLib.iOS -force_load ${ProjectDir}/libCLib.iOS.a"</MtouchExtraArgs>
