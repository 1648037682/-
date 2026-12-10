# AI 提示词工程台 (Android 本地 APK 工程)

本工程采用 **Kotlin 原生壳 + 本地离线前端 + 原生 HttpURLConnection 桥接** 架构：
- **零第三方依赖**：编译极快，体积约 2MB。
- **原生网络层绕过 CORS**：所有 API 请求均由 Kotlin 原生层发起，完美兼容 Google 官方接口与各类第三方 Base URL 中转站。
- **内置繁忙自动容灾**：首选 `gemini-3.8-flash`，遇到 `503 繁忙 / 429 限流 / 403 无权限` 自动切换备用模型。

---

## 获取 APK 安装包的两种方式

### 方式一：GitHub Actions 云端免费编译（推荐，无需电脑安装几 GB 的 Android Studio）
1. 在 GitHub 上新建一个仓库（公开或私有均可）。
2. 解压本压缩包，将所有文件（**务必包含隐藏文件夹 `.github`**）上传到该仓库根目录。
3. 打开仓库顶部的 **Actions** 标签页，等待约 1~2 分钟构建完成。
4. 点击构建记录底部的 **Artifacts -> `PromptStudio-debug-apk`**，下载解压即可得到 `app-debug.apk`，传到手机安装即可。

### 方式二：本地 Android Studio 编译
1. 用 **Android Studio** 直接打开解压后的文件夹。
2. 等待 Gradle 同步完成（仅需下载基础 SDK 插件，无额外库依赖）。
3. 点击顶部菜单 **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**，生成的安装包位于 `app/build/outputs/apk/debug/app-debug.apk`。
