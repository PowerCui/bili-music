# bili-music v1.14.0-cd-wallpaper

> 基于分支 `feat/cd-wallpaper-v2` 的构建产物（最终验证版本 `cd-wallpaper-24`）。
> 本 Release 面向**个人使用与验证**；安装包未签名，首次运行会有 SmartScreen 提示。

## 本次新增

### 1. CD 光盘播放页（应用内）

- 播放器新增「光盘视图」，与默认视图一键切换；选择写入 `player.view_mode`，重启后保持。
- 视觉为 Flutter 原创实现：银底盘面 + 封面为芯 + 环形沟槽 + 高光扫过，播放时旋转、暂停停在当前角度并在恢复时续转。
- 交互：点击盘面播放/暂停，上一首/下一首，进度条可点击与拖动（拖动中本地预览，松手才提交 seek），歌词随播放高亮（复用 `flutter_lyric`）。
- 歌词来源与默认歌词页一致：B 站字幕优先，其次元数据歌词；字幕会转换为 LRC 供统一渲染。

### 2. Windows 桌面壁纸（WorkerW 置底）

- 把 CD 壁纸放进桌面图标层之下的 `WorkerW`，无任务栏图标、不抢焦点，随主窗口生命周期启停。
- 由**纯 Win32 + WebView2 宿主**承载交互式 CD 壁纸页面：虚拟主机映射本地素材目录（`https://wallpaper.assets/index.html?offline=1`），页面加载前注入垫片（shim）提供 Wallpaper Engine 媒体桥的整套全局函数，从而**不改动壁纸前端本体**即可驱动旋转 CD、歌词、色晕与视差。
- 状态由主引擎单向推送（`bilimusic/desktop_wallpaper` 通道）：标题、歌手、封面（本地缓存字节，HTTP 魔数嗅探后转 data URL）、进度（1Hz）、播放状态、LRC 歌词（变化才发送）。
- 韧性：WebView2 `ProcessFailed` 自动重载；资源管理器重启（`TaskbarCreated`）后 3 秒重建；30 秒巡检父窗口失效重建；WebView2 运行时缺失时不崩溃，自动关闭开关并写日志。

### 3. 设置项

设置 → 桌面壁纸（仅 Windows 显示）：开关 + 显示器选择。持久化键：`desktop.wallpaper.enabled`、`desktop.wallpaper.monitor`、`player.view_mode`。
侧边栏也新增了桌面壁纸入口。

## 主要修复

- **壁纸窗口始终不出现（`0x80070002`）**：`CreateCoreWebView2EnvironmentWithOptions` 的 `TargetCompatibleBrowserVersion` 误传 SDK 版本号，改为先查询已装 Evergreen 运行时版本再设置。
- **壁纸歌词不跟随**：可渲染歌词（QRC）统一转换为 LRC 后再下发；外部歌词锁通过 `lyrics.js` 补丁实现；切歌时发送空歌词以清除旧行。
- **CD 页进度条越界错误**：`Alignment` 使用 `double.infinity` 导致越界，改为拖动预览 + 提交式 seek。
- **暂停恢复从 0° 重转**：记录旋转偏移量续转，并用 `Transform.rotate` 规避动画边界跳变。
- 构建链路：Android 固定 JDK 17；analyze 采用 `--no-fatal-infos`；清理新增 info 级告警。

## 产物

| 文件 | 说明 |
| --- | --- |
| `bilimusic-*-windows-setup.exe` | Windows x64 安装包，**未签名**（首次运行会有 SmartScreen 提示）。内含壁纸素材，仅个人使用，素材不随源码分发。 |
| `bili-music-cd-wallpaper-*-debug.apk` | Android debug 构建，用于验证移动端不回归（CD 视图可用，桌面壁纸功能仅 Windows）。 |

## 安装与使用

1. Windows：运行安装包 → 完成安装 → 打开应用 → 设置 → 桌面壁纸 → 打开「在桌面显示光盘」。
2. 需要系统已安装 **Microsoft Edge WebView2 Runtime**（Windows 10/11 通常随 Edge 预装）。
3. 壁纸效果与 CD 播放页共用同一播放状态：在应用内切歌/暂停，桌面壁纸会同步。

## 已知限制

1. **桌面图标层会挡住壁纸的鼠标交互**：WorkerW 布局中图标层在壁纸窗之上，因此桌面上无法直接点击/拖动光盘；应用内的 CD 播放页不受影响。后续可通过宿主轮询光标并合成指针事件解决。
2. 依赖 WebView2 Runtime；缺失时壁纸开关自动关闭，应用本体不受影响。
3. 极端桌面环境找不到 WorkerW 时退化为普通置底窗口（不做巡检重建）。
4. 壁纸素材来自第三方工坊作品，仅个人使用：素材不进 git 历史、也不进公开 release；从源码直接构建得到的 Windows 包不含素材（壁纸页会 404）。
5. 仅 Windows 提供桌面壁纸；其他平台构建不受影响。

## 验证

- 构建流水线：`.github/workflows/cd-wallpaper-build.yaml`，三个阶段 `Analyze & Test` → `Build Windows Installer` / `Build Android APK` 均通过。
- 对应构建运行：`CD Wallpaper Build` run #（见本 Release 的创建记录）。
