# 下载安装与更新

## 设备要求

当前提供的自动构建安装包面向 **Android 9 或更高版本、ARM64 架构设备**。

iPhone、Windows、macOS 和 Linux 用户请以项目发布页实际提供的安装包为准；Android APK 无法安装到这些系统。

## 首次安装

1. 打开 [Selume 发布页面](https://github.com/MangataYu/selumn/releases)。
2. 阅读该版本的发布说明。日常使用优先选择正式版；标有 **Pre-release** 的是测试预发布版。
3. 展开该版本的 **Assets**，下载文件名包含 `selume`、`android-arm64`，并以 `.apk` 结尾的附件。
4. 下载后打开 APK，按 Android 的提示允许当前浏览器或文件管理器安装应用，然后完成安装。
5. 打开 Selume，按[快速开始](https://github.com/MangataYu/selumn/wiki/Quick-Start)创建一篇记录。

GitHub 提供的 **Source code (zip)** 和 **Source code (tar.gz)** 是源码，不是 Android 安装包。

## 更新已安装的 Selume

1. 更新前先保存一份[本地备份](https://github.com/MangataYu/selumn/wiki/Backup-and-Restore)。
2. 在应用中打开 **设置 → 关于 → 检查更新**。
3. 有更新时，点击 **前往下载**，在发布页面下载安装包。
4. 对同一应用、相同签名且允许升级的版本，直接覆盖安装即可；通常不需要先卸载。
5. 更新后打开应用，检查日记和附件是否正常。

如果系统提示安装冲突，不要为了尝试安装而先卸载唯一保存数据的旧应用。不同来源或自行签名的安装包可能无法互相覆盖，应先确认安装包来源并保存备份。

## 正式版与测试版

应用内的更新检查只提示**版本号更高的正式发行版**。测试预发布版需要手动前往 Releases 下载。

即使发布页出现了新的测试构建，应用也可能显示“当前已是最新版本”；相同版本号下的重新构建，也不一定触发更新提示。测试构建请以发布页的说明为准。

测试版与正式版可能覆盖同一个 Selume 应用，不要把测试版当作天然独立的试用环境。尝试前先备份。

## 从 Moodiary 或旧安装包迁移

Selume 使用自己的应用标识和版本号。不要仅凭版本号大小判断它是否比 Moodiary 新，也不要假设它能直接覆盖原作者的安装包。

先在旧应用导出备份，再按照[备份与恢复](https://github.com/MangataYu/selumn/wiki/Backup-and-Restore)核对支持的格式。成功导入后，检查日记、标签、图片和音视频，确认完整后再处理旧应用。不同版本的备份不保证全部兼容。

[返回帮助首页](https://github.com/MangataYu/selumn/wiki)
