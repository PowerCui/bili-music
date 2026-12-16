# bili-music（含 CD 播放页 + Windows 桌面壁纸）— 项目维护说明

> 本目录是 bili-music 的**长期维护副本**，创建于 2026-12-16。
> 上游：https://github.com/AprDeci/bili-music ｜ 个人分支远端：https://github.com/PowerCui/bili-music

## 1. 这是什么

Flutter 编写的 B 站音乐客户端（Riverpod + Freezed + Hive CE + go_router + media_kit）。
本分支 `feat/cd-wallpaper-v2` 在其之上实现了两项特性：

1. **可交互 CD 光盘播放页**（应用内，Flutter 原创视觉）；
2. **Windows 桌面壁纸播放**（纯 Win32 + WebView2 宿主，把交互式 CD 壁纸挂到桌面图标层之下的 `WorkerW`）。

实现细节见 [`CD_WALLPAPER.md`](CD_WALLPAPER.md)；版本说明见 [`RELEASE_NOTES.md`](RELEASE_NOTES.md)。

## 2. 目录约定

```
bili-music/
├─ lib/ windows/ android/ assets/ ...   源码（常规 Flutter 工程布局）
├─ scripts/                             构建/发布辅助脚本
│   └─ patch_wallpaper_lyrics.cjs       CI 中对壁纸 lyrics.js 注入「外部歌词锁」
├─ .github/workflows/cd-wallpaper-build.yaml  CI：Analyze&Test → Windows 安装包 / Android APK（可选草稿 Release）
├─ deliverables/                        📦 交付文档与验收截图（**入库**，便于回溯）
│   ├─ README.md                        交付物索引
│   ├─ delivery-2026-11-18.md           本次交付的验收报告
│   ├─ handoff-2026-11-18.md            交付过程中的交接/排障记录（历史）
│   └─ screenshots/                     默认页 / CD 页 / 桌面壁纸 验收截图
├─ artifacts/                           🗄 构建产物（**不入库**，见 .gitignore）
│   ├─ installers/v24/                  当前版本安装包 + Android APK
│   ├─ installers/archive/              历史版本安装包（v21–v23）
│   └─ logs/                            现场日志（如 wallpaper.log 片段）
└─ docs/                               上游原有文档目录（上游 .gitignore 忽略）
```

## 3. 环境要求

| 项 | 要求 |
|---|---|
| Flutter | 3.44.0（stable，CI 固定此版本） |
| Dart | 随 Flutter 附带 |
| Windows 构建 | Visual Studio 2022 + "Desktop development with C++" |
| 运行期 | Microsoft Edge WebView2 Runtime（Win10/11 通常已预装） |
| 壁纸素材 | **不随源码分发**：CI 从 fork 的草稿 Release `wallpaper-assets` 拉取 zip（需 secret `WALLPAPER_ASSETS_TOKEN`）。本地直接构建不含素材，壁纸页会 404。 |

## 4. 常用命令

```powershell
flutter pub get
dart run build_runner build --delete-conflicting-outputs   # 改过 @riverpod/@freezed 后
flutter analyze --no-pub
flutter test
flutter build windows --release                            # 产物在 build/windows/x64/runner/Release
```

## 5. 分支与远端

```
origin  https://github.com/AprDeci/bili-music.git   （上游，只读参考）
fork    https://github.com/PowerCui/bili-music.git  （个人仓库，推送目标）
当前分支 feat/cd-wallpaper-v2  → 跟踪 fork/feat/cd-wallpaper-v2
```

## 6. 发版流程

1. 确认分支干净、CI 绿：push 到 `fork/feat/cd-wallpaper-v2`；
2. 方式 A（推荐、可复现）：在 Actions 手动运行 **CD Wallpaper Build**，填 `release_tag`，会创建**草稿 Release** 并附 Windows/Android 产物；核对后 `gh release edit <tag> --draft=false` 发布；
3. 方式 B：本地 `gh release create <tag> --notes-file RELEASE_NOTES.md <安装包> <apk>`；
4. 发布前更新 `RELEASE_NOTES.md` 与 `pubspec.yaml` 的 `version`。

## 7. 已知限制（详见 CD_WALLPAPER.md / RELEASE_NOTES.md）

- 桌面图标层（`SysListView32`）位于壁纸窗口之上，桌面上无法直接鼠标交互；应用内 CD 页不受影响。
- 依赖 WebView2 Runtime；缺失时开关自动关闭并写日志。
- 壁纸素材属第三方工坊作品，仅个人使用，不入 git、不入公开 Release 正文附件之外的源码分发。
- 仅 Windows 提供桌面壁纸，其他平台不受影响。

## 8. 关键实现位置速查

| 功能 | 位置 |
|---|---|
| 播放状态单一数据源 | `lib/feature/player/domain/now_playing.dart`、`lib/feature/player/logic/display/now_playing_provider.dart` |
| 壁纸推送与桥接 | `lib/feature/player/logic/wallpaper/desktop_wallpaper_controller.dart`、`wallpaper_bridge.dart` |
| 壁纸 payload（含 QRC→LRC 还原） | `lib/feature/player/domain/desktop_wallpaper_payload.dart` |
| 原生壁纸窗口 | `windows/runner/wallpaper_window.cpp`、`wallpaper_webview.cpp` |
| 页面垫片（WPE 桥模拟） | `assets/wallpaper_host/shim.js` |
| CD 播放页 | `lib/feature/player/ui/cd/` |
| 设置项/入口 | `lib/feature/setting/ui/desktop_wallpaper_page.dart`、`lib/feature/profile/ui/desktop_profile_sidebar.dart` |
