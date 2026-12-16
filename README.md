# bilimusic

flutter 制作的 B站音乐客户端

> ## 本分支特性（`feat/cd-wallpaper-v2`）
>
> 在原有播放器之上新增两件事：
> 1. **可交互 CD 光盘播放页**（应用内，Flutter 原创视觉，播放时旋转、歌词高亮）；
> 2. **Windows 桌面壁纸播放**：把交互式 CD 壁纸挂到桌面图标层之下的 `WorkerW`（纯 Win32 + WebView2 宿主），
>    随主窗口生命周期启停、切歌同步、无任务栏图标，**不依赖 Wallpaper Engine**。
>
> 快速入口：
> - 🧩 实现说明（架构 / 数据流 / 方案取舍 / 已知限制）：[`CD_WALLPAPER.md`](CD_WALLPAPER.md)
> - 📝 版本说明与安装指引：[`RELEASE_NOTES.md`](RELEASE_NOTES.md)
> - 📦 交付物索引（验收报告 + 实机截图）：[`deliverables/README.md`](deliverables/README.md)
> - 🛠 维护指南（目录约定 / 环境要求 / 构建与发版流程）：[`PROJECT_MAINTENANCE.md`](PROJECT_MAINTENANCE.md)

- 播放,搜索
- 同步收藏夹
- 元信息匹配
- 外部歌单导入
- 动态取色
- 多平台支持
- etc...

## 图片

![showcase](https://github.com/AprDeci/bili-music/blob/main/pics/mobileShowcase.webp)

![showcase_desktop](https://github.com/AprDeci/bili-music/blob/main/pics/desktop/v1.5.0.jpeg)

## 支持平台
📱 Android

🍎 iOS

🪟 Windows

🐧 Linux

🍎 macOS


## 声明

本项目的所有功能都是基于互联网上公开的资料开发，无任何破解、逆向工程等行为。

本项目仅用于学习交流编程技术，严禁将本项目用于商业目的。如有任何商业行为，均与本项目无关。

如果本项目存在侵犯您的合法权益的情况，请及时与开发者联系，开发者将会及时删除有关内容。
