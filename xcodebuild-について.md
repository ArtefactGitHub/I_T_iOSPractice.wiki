### ビルド
・公式  
　https://developer.apple.com/legacy/library/documentation/Darwin/Reference/ManPages/man1/xcodebuild.1.html  

ビルドしたいプロジェクトへ行き、
cd path/to/xcode_project

sdk の種類は -showsdks を指定すると
xcodebuild -showsdks

-list を指定するとプロジェクトで定義されている configuration や target を確認

```
lane :BuildLib do |options|
    #sh("cd ../#{XCODE_PROJECT_PATH}")

    # Clean the project
    xcclean(project: "./PracticeOpenGL/Native/CLib/CLib.xcodeproj")

    clean_build_artifacts

    xcodebuild(
      archive: false,
      scheme: 'CLib',
      project: "./PracticeOpenGL/Native/CLib/CLib.xcodeproj",
      configuration: "Debug",
      derivedDataPath: "__Output/"
    )

  end
```