# DS 查看器 Android 版

把 DeepSeek 对话导出（ZIP）放在手机上本地查看的工具。基于 WebView，内置完整查看器页面，**不用联网也能打开和导入 ZIP**。

## 直接安装（推荐）

1. 打开 [Releases](../../releases/latest)，下载下面的 **app-debug.apk**（直接就是 APK 文件，不用解压、不用登录）。
2. 传到安卓手机上点开安装。安装时按提示允许「安装未知应用」。
3. 打开应用，导入 DeepSeek 导出的 ZIP 文件即可查看。

要求：Android 7.0 或以上。第一次安装后如果提示「应用未安装」，先把手机上已有的旧版 DS 查看器卸载掉再装（每次构建的 debug 签名可能不同，旧版不卸载会冲突）。

## 这个应用是干什么的

- 打开 DeepSeek 网页版导出的对话 ZIP，在手机上本地渲染成可读页面（Markdown 渲染、代码高亮、按对话浏览）。
- 查看器页面和 jszip、marked、DOMPurify 三个库都打包在应用里，导入和查看都不需要联网。
- 只读本地文件，不上传任何内容。

## 仓库说明

- `app/src/main/assets/`：完整查看器页面 `index.html`（约 29KB），以及 `manifest.json`、`sw.js`、`icon-192.png`、`icon-512.png`；三个 JS 库（jszip 3.10.1、marked 15.0.12、DOMPurify 3.0.8）也在本地引用。
- `app/src/main/java/com/local/dsviewer/MainActivity.java`：WebView 壳，加载 `file:///android_asset/index.html`，支持文件选择器导入 ZIP。
- `app/src/main/res/mipmap-*/`：启动图标，由 `assets/icon-512.png` 生成（48/72/96/144/192，五档，方形与圆形各一）。
- `.github/workflows/build.yml`：推送到 main 后自动构建，产物是 `ds-viewer-apk`；构建后会用 apksigner 校验签名（v1 + v2 都要通过）。

## 本地构建

需要 Android SDK + JDK 17：

```
./gradlew assembleDebug
```

APK 在 `app/build/outputs/apk/debug/app-debug.apk`。这是 debug 包，不用签名，直接装。

## 版本

- v1.2：单条消息可编辑（点编辑改文本，保存后写回本地存储）、删除（删一条消息会连同其下面的回复一起删，确认框里写明条数）、复制（一键复制整条消息文本，手机上也可长按选中部分文本复制）；单条消息可收藏（☆/★），工具栏「多选」可一次收藏多条；修了一个旧 bug：点「收藏」页签会报 JS 错（页签 id 写错）。
- v1.1：删除功能（导入记录里删整个 ZIP，会话列表里删单个会话，均需确认，相关收藏一并清理）+ 界面重做（暖纸底色、墨蓝主色、卡片式列表、消息头像）+ 手机适配（长链接/代码/表格不再撑出屏幕，代码自动换行）。
- v1.0：第一个可安装版。Gradle Wrapper、完整页面、本地 JS 库、启动图标、签名校验都已就绪。
