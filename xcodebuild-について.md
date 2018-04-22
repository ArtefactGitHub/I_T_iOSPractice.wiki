https://developer.apple.com/legacy/library/documentation/Darwin/Reference/ManPages/man1/xcodebuild.1.html  

```
lane :BuildLib do |options|
    #sh("cd ../#{XCODE_PROJECT_PATH}")

    # Clean
    xcclean(project: "./XXXX/CLib.xcodeproj")

    clean_build_artifacts

    # Debug のビルド構成を指定
    xcodebuild(
      archive: false,
      scheme: 'XXXX',
      project: "./XXXX/CLib.xcodeproj",
      configuration: "Debug",
      derivedDataPath: "XXXX/"
    )
  end
```

#### 利用可能な SDK の取得
```
xcodebuild -showsdks
```

#### 利用可能なターゲット、ビルド構成の取得
```
xcodebuild -list
```