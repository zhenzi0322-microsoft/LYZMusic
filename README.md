# LYZMusic

LYZ Music 的 GitHub Releases 发布仓库。源码托管在阿里云 Codeup，本仓库只保存 GitHub Actions 发布流水线。

## 发布流程

1. 在 GitHub 仓库的 **Settings → Secrets and variables → Actions** 中新增以下 Secrets：
   - `CODEUP_TOKEN`：具备 Codeup 源码仓只读权限的个人访问令牌；
   - `ANDROID_KEYSTORE_BASE64`：发布签名 keystore 的 Base64 内容（例如 `base64 -w 0 lyzmusic.jks`）；
   - `ANDROID_KEYSTORE_PASSWORD`：keystore 密码；
   - `ANDROID_KEY_ALIAS`：签名别名。
2. 先确认 Codeup 源码仓的版本号已更新（`src-tauri/tauri.conf.json`、`package.json`、`src-tauri/Cargo.toml`、`src/App.vue`）并推送，再在**本 GitHub 仓库**打 tag 并推送触发流水线，例如 `git tag v0.2.0 && git push origin v0.2.0`；也可以在 Actions 页面手动运行 `Release Windows, Ubuntu, macOS` 并填写 tag 与更新说明。注意：tag 要推到 GitHub 仓库，推到 Codeup 不会触发本流水线。
3. 流水线会用 `CODEUP_TOKEN` 把源码克隆到 `demo/`，安装依赖后构建：
   - Windows：`*_x64-setup.exe`（NSIS）
   - Linux：`*.AppImage`
   - macOS：`*.app` 与 `*.dmg`（aarch64 / x86_64）
   - Android：`app-universal-release.apk`（arm64，已签名）
4. 所有安装包会自动上传到同一次 Release；桌面端内置「检查更新」会读取其中的 `*_x64-setup.exe`。

## 更新说明

Release 正文按以下优先级生成：

1. 手动触发时填写的 `release_body`；
2. Codeup 源码仓 `docs/RELEASE_NOTES.md` 中与当前 tag 对应的 `## vX.Y.Z` 小节；
3. 都没有时使用 `LYZ Music <tag>`。

如需更丰富的更新说明，请在 Codeup 源码仓添加 `docs/RELEASE_NOTES.md`，并按版本号分节。

## 说明

- 桌面端使用自研更新模块直连 GitHub Releases API，因此流水线关闭了 Tauri 内置 updater 的 `latest.json` 生成。
- Android 任务独立于桌面任务，上传前会等待 Release 创建，因此可在 Release 已存在时单独重跑 `Build Android APK` 补传 APK；签名材料只从 Secrets 注入，不写入仓库。
- 发布前请确认三项 Android 签名 Secrets 均已配置且 keystore 密码正确，流水线会在构建前校验并给出明确错误。
