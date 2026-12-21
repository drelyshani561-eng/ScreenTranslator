# 随屏译（Android 屏幕翻译项目）

这是一个可导入 Android Studio 的 Kotlin 项目起始版本，包含：
- Android MediaProjection 屏幕捕获（系统每次授权）
- 全局悬浮球与翻译结果浮层
- ML Kit OCR 文字识别
- ML Kit 离线翻译模型下载与翻译

## 重要的当前限制
1. 已加入 ML Kit Language Identification，自动识别常见语言并翻译为简体中文；识别失败时回退英文。ML Kit 仅支持其语言列表中的语言。
2. “覆盖原文”目前以底部翻译浮层实现，不会逐字精准覆盖原文字块。要做到定位覆盖，需要基于 OCR boundingBox 绘制独立 overlay。
3. Android MediaProjection 会显示系统授权提示；Android 14+ 对每次会话授权有额外限制。
4. 离线模型需先下载。首次下载需要网络；之后在模型可用时可离线翻译。
5. 部分 DRM/安全窗口（FLAG_SECURE）应用无法捕获；某些应用也会限制截图。

## 构建 APK
- 使用 Android Studio 打开本目录。
- 安装 JDK 17、Android SDK 35。
- 等待 Gradle Sync。
- Build > Build Bundle(s) / APK(s) > Build APK(s)。
- 安装 `app/build/outputs/apk/debug/app-debug.apk`。

## 下一步完善
建议下一步增加 OCR 区域级文本覆盖、截图手动翻译入口、多语言模型缓存与更完善的后台生命周期处理。悬浮球已加入基础拖动。

## 构建环境说明
本交付环境没有 Android SDK、Gradle 或 Android 构建工具，因此没有在此处编译或验证 APK。源码包不是 APK 安装包。请使用 Android Studio/JDK 17 与 Android SDK 35 构建；若 Gradle 依赖无法下载，请先联网同步。
