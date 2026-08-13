<p align="center">
  <img src="Sources/TuckPup/Resources/BichonMenuIcon.png" width="112" alt="TuckPup Bichon mascot">
</p>

<h1 align="center">TuckPup</h1>

<p align="center">
  A lightweight, privacy-friendly menu bar organizer for macOS,<br>
  watched over by a tiny Bichon.
</p>

<p align="center">
  <a href="https://github.com/scoinmind-oss/TuckPup/releases/latest">Download</a>
  ·
  <a href="#中文">中文说明</a>
</p>

## English

TuckPup 0.8.8 keeps a crowded macOS menu bar tidy. Open Settings to organize
icons into three sections—Shown, Collapsed, and Hidden—and drag icons to set
their category and order.

### Highlights

- Use Settings to drag menu bar icons between Shown, Collapsed, and Hidden,
  and to reorder them within each section.
- Left-click the Bichon to natively expand or collapse the Collapsed section.
- Hidden icons do not appear during normal expansion. Move them out of Hidden
  in Settings, or temporarily open them from the right-click **Permanently
  Hidden Icons** submenu.
- Use the scroll wheel over the Bichon to control the Collapsed section.
- Rehide icons automatically after a configurable delay.
- Launch automatically when you sign in to your Mac.
- Follow the macOS language automatically, or choose English, Simplified
  Chinese, or Japanese in Settings.
- Native AppKit app with no account, analytics, ads, or network access.
- Accessibility is used to recognize, move, and temporarily open menu bar
  icons. Screen Recording is used only to improve previews of their real
  icons.

### Requirements

- macOS 13 Ventura or later
- Apple Silicon Mac

### Install

1. Download the latest `TuckPup` ZIP from
   [GitHub Releases](https://github.com/scoinmind-oss/TuckPup/releases/latest).
2. Unzip it and move `TuckPup.app` to your Applications folder.
3. Open TuckPup.

TuckPup is locally signed but not yet notarized by Apple. If macOS blocks the
first launch, right-click `TuckPup.app` and choose **Open**. You can also allow
it from **System Settings → Privacy & Security → Open Anyway**.

### First-time setup

1. Launch TuckPup and choose **Start Setup**.
2. Open **Settings**.
3. Drag icons into **Shown**, **Collapsed**, or **Hidden**, then drag them into
   the order you want.

### Controls

| Action | Result |
| --- | --- |
| Left-click the Bichon | Natively expand or collapse the Collapsed section |
| Scroll over the Bichon | Control the Collapsed section |
| Right-click the Bichon | Open the TuckPup menu |
| Right-click → **Permanently Hidden Icons** | Temporarily open Hidden icons |

### Build from source

Install Xcode Command Line Tools, then run:

```sh
chmod +x scripts/build-app.sh
./scripts/build-app.sh
```

The app will be created at `dist/TuckPup.app`.
The build script requires an Apple Development or Developer ID signing
certificate in your login keychain so macOS permissions remain stable across
updates.

### Privacy

TuckPup does not connect to the internet, read your files, or collect analytics.
Accessibility is used to recognize, move, and temporarily open original menu bar
icons. Screen Recording is used only to improve previews of their real icons.

### How it works

macOS does not provide a public API for hiding another app's menu bar item.
TuckPup uses an `NSStatusItem` separator as an anchor and changes its width to
move the icons on its left outside the visible menu bar area.

The core geometry technique was informed by the MIT-licensed
[Hidden Bar](https://github.com/dwarvesf/hidden) project. See
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for details.

---

## 中文

TuckPup 0.8.8 是一款由小比熊守着的原生 macOS 菜单栏收纳工具。打开“设置”，
即可把图标拖入“显示区”“收起区”或“隐藏区”，并调整各区中的顺序。

### 主要功能

- 在“设置”中拖动菜单栏图标，在“显示区”“收起区”“隐藏区”之间分类，
  并调整每个分区中的排序。
- 左键点击比熊，只会原生展开或收起“收起区”。
- “隐藏区”中的图标不会随普通展开出现；只能在“设置”中将其移出“隐藏区”，
  或从右键菜单的“永久隐藏图标”子菜单临时打开。
- 在比熊上滚动鼠标滚轮，控制“收起区”的展开或收起。
- 支持按设定时间自动收起。
- 支持登录 Mac 时自动启动。
- 支持自动跟随 macOS 系统语言，也可在设置中手动选择 English、简体中文或
  日本語。
- 原生 AppKit 应用，无账户、无广告、无统计、无网络访问。
- 辅助功能权限用于识别、移动和临时打开菜单栏图标；屏幕录制权限只用于改善
  原生图标真实外观的预览。

### 系统要求

- macOS 13 Ventura 或更高版本
- Apple Silicon Mac

### 下载安装

1. 从 [GitHub Releases](https://github.com/scoinmind-oss/TuckPup/releases/latest)
   下载最新的 TuckPup 压缩包。
2. 解压后把 `TuckPup.app` 拖进“应用程序”文件夹。
3. 打开 TuckPup。

TuckPup 采用本地签名，尚未经过 Apple 公证。第一次启动若被系统拦截，请右键
点击 `TuckPup.app` 并选择“打开”，或前往“系统设置 → 隐私与安全性”选择
“仍要打开”。

### 首次设置

1. 启动 TuckPup，选择“开始设置”。
2. 打开“设置”。
3. 将图标拖入“显示区”“收起区”或“隐藏区”，再拖动调整顺序。

### 操作方式

| 操作 | 效果 |
| --- | --- |
| 左键点击比熊 | 原生展开或收起“收起区” |
| 在比熊上滚动鼠标滚轮 | 控制“收起区” |
| 右键点击比熊 | 打开 TuckPup 菜单 |
| 右键 → “永久隐藏图标” | 临时打开“隐藏区”图标 |

### 从源码构建

安装 Xcode Command Line Tools 后运行：

```sh
chmod +x scripts/build-app.sh
./scripts/build-app.sh
```

构建结果位于 `dist/TuckPup.app`。
构建脚本要求登录钥匙串中存在 Apple Development 或 Developer ID 签名证书，
以便应用更新后继续保持稳定的 macOS 权限身份。

### 隐私

TuckPup 不联网、不读取用户文件、不收集数据。对“隐藏区”图标的识别、移动和临时
打开会使用辅助功能权限；屏幕录制权限只用于改善图标真实外观的预览。

### 实现说明

macOS 没有公开 API 可以直接隐藏其他应用的菜单栏图标。TuckPup 使用一个
`NSStatusItem` 分隔锚点，通过改变它的宽度，把锚点左侧的图标移出可视区域。

核心几何思路参考了 MIT 许可的
[Hidden Bar](https://github.com/dwarvesf/hidden) 项目，详情见
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。
