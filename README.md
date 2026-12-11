# DS 查看器 Android 版

基于 WebView 的安卓安装包，内置本地 DeepSeek 查看器。

## 下载安装

仓库 Actions 构建成功后，可在 Artifacts 里下载 APK。
安装时允许「未知来源」。

## 本地构建

需要 Android SDK + Gradle：

```
./gradlew assembleDebug
```

APK 在 `app/build/outputs/apk/debug/`。
