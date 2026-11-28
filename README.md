# LYZMusic

LYZ Music 的 GitHub Releases 发布仓库。源码托管在阿里云 Codeup，本仓库只保存 GitHub Actions 发布流水线。

## 发布流程

1. 在 GitHub 仓库的 **Settings → Secrets and variables → Actions** 中新增 `CODEUP_TOKEN`，填入具备 Codeup 源码仓只读权限的个人访问令牌。
2. 在 Codeup 源码仓打 tag 并推送，例如 `git tag v0.2.0 && git push origin v0.2.0`；也可以在 Actions 页面手动运行 `Release Windows, Ubuntu, macOS` 并填写 tag。
3. 流水线会用 `CODEUP_TOKEN` 把源码克隆到 `demo/`，安装依赖后构建：
   - Windows：`*_x64-setup.exe`（NSIS）
   - Linux：`*.AppImage`
   - macOS：`*.app` 与 `*.dmg`（aarch64 / x86_64）
4. 安装包会自动上传到同一次 Release，桌面端内置「检查更新」会读取其中的 `*_x64-setup.exe`。

## 更新说明

Release 正文按以下优先级生成：

1. 手动触发时填写的 `release_body`；
2. Codeup 源码仓 `docs/RELEASE_NOTES.md` 中与当前 tag 对应的 `## vX.Y.Z` 小节；
3. 都没有时使用 `LYZ Music <tag>`。

如需更丰富的更新说明，请在 Codeup 源码仓添加 `docs/RELEASE_NOTES.md`，并按版本号分节。

## 说明

- 桌面端使用自研更新模块直连 GitHub Releases API，因此流水线关闭了 Tauri 内置 updater 的 `latest.json` 生成。
- Android APK 暂未纳入本流水线：发布签名所需的 keystore 不入库，需要单独配置密钥后可扩展。
