<p align="center"><img src="pictures/floatlens-icon.png" width="96" height="96" alt="FloatLens 应用图标"></p>

# FloatLens 浮镜 — macOS 窗口置顶与画中画工具

**让重要的内容，一直在眼前。**

FloatLens（浮镜）是一款适用于 Mac 的桌面悬浮窗 / 画中画工具。把窗口、整个程序、桌面、显示器或框选区域变成实时浮窗，在写代码、查资料、看教程或关注实时看板时，减少来回切换。

**macOS 15.2+ · Apple Silicon & Intel**

### [下载 FloatLens 1.1.7 for macOS](https://fcwenmingxing.github.io/floatlens/info.html#download)

[查看详细介绍与功能动画](https://fcwenmingxing.github.io/floatlens/info.html) · [安装方法](#安装与开始使用) · [English overview](#english-overview)

> [直接打开在线功能演示](https://fcwenmingxing.github.io/floatlens/info.html)。页面中的动画为原创功能示意，不会采集你的屏幕；下载仓库后也可在本地打开 `info.html`。

![FloatLens 浮镜 macOS 主界面：新建窗口浮窗、区域浮窗、快捷键与浮窗历史](pictures/floatlens-main.png)

*真实主界面截图，拍摄于 1.1.6；本仓库提供的安装包为 1.1.7。*

## 可以用来做什么？

- **边看教程边操作**：把播放器或浏览器窗口缩成置顶小窗，无需反复切换应用。
- **参考资料随手可见**：把文档、设计稿或某一小块内容放在工作窗口旁。
- **关注任务与看板**：让构建进度、运行日志或数据面板留在视野内。
- **跨桌面查看内容**：留在当前桌面，查看另一个 Mission Control 桌面的画面。
- **集中查看一个程序**：平铺该程序可捕获的窗口，自动跟踪窗口新增与关闭。

## 核心功能

| 功能 | 说明 |
| --- | --- |
| 窗口画中画 | 持续显示选中的窗口，不只是截一张图 |
| 整个程序 | 平铺所选程序的可捕获窗口，新窗口自动加入，关闭后移除 |
| 区域浮窗 | 框选局部画面，可跟随窗口或固定在桌面 |
| 桌面与显示器 | 固定桌面按 Mission Control 顺序选择；显示器来源跟随其当前桌面切换 |
| 置顶与跨桌面显示 | 管理浮窗的层级和桌面可见性，也可集中显示或隐藏 |
| 独立内容缩放 | 两指捏合，10%–1,000%；放大内容而不改变浮窗外框大小 |
| 平移与移动 | 放大到 100% 以上时拖动或双指滚动画面；右下角手柄移动浮窗 |
| 显示控制 | 暂停、恢复、透明度、圆角、尺寸、初始位置与外观设置 |
| 帧率选择 | 1、5、15、30、60 fps，按场景平衡刷新频率与资源占用 |
| 历史恢复 | 默认保留最近 10 条来源，可选 5、10、20、50 条或关闭 |
| 全局快捷键 | 新建窗口浮窗、区域浮窗、查看历史、显示或隐藏所有浮窗 |
| 常驻入口 | 菜单栏管理、Dock 显示设置和登录时启动 |
| 更新检查 | 手动检查，或每次启动检查；下载校验后手动安装，不静默替换应用 |

> FloatLens 显示来源画面的实时镜像，并不是把原应用本身变成可直接操作的远程窗口。控制源应用时仍需返回原窗口。

## 安装与开始使用

1. [下载 `FloatLens-1.1.7.dmg`](https://fcwenmingxing.github.io/floatlens/info.html#download)，打开磁盘映像。
2. 把 **FloatLens.app** 拖入 **Applications（应用程序）**，然后启动。
3. 首次采集时，前往 **系统设置 → 隐私与安全性 → 屏幕与系统音频录制**，授予 FloatLens 所需的屏幕录制权限。按系统提示重新打开应用。
4. 在“我的浮窗”选择 **新建窗口浮窗**，选择窗口、程序、桌面或显示器；需要局部内容时使用 **新建区域浮窗**。
5. 把指针移到浮窗上使用控制栏；通过两指捏合缩放、拖动边缘调整大小。

> [!IMPORTANT]
> **首次安装：请先阅读签名说明。**
>
> 1.1.7 使用 ad-hoc（临时）签名，不是 Developer ID 签名发行版。macOS 可能阻止首次启动。请先确认下载来源与下方 SHA-256；若系统提供“仍要打开”选项，可在“隐私与安全性”中按提示操作。不要为安装而关闭系统整体安全保护。如果系统仍不允许打开，请向发布者索取 Developer ID 签名并公证的版本。

### 默认快捷键

| 操作 | 快捷键 |
| --- | --- |
| 新建窗口浮窗 | `⇧⌘F` / Shift + Command + F |
| 新建区域浮窗 | `⇧⌘R` / Shift + Command + R |
| 查看历史 | `⌃⌥H` / Control + Option + H |
| 显示或隐藏所有浮窗 | 默认未绑定，可在“快捷键”中设置 |

### 授权说明

- 个人版最多绑定 **2 台设备**；家庭版最多 **5 台设备**。此处不提供价格或购买链接，请向发布者咨询激活码。

### 作者与联系方式

- 作者：[fcwenmingxing](https://github.com/fcwenmingxing)
- **激活请联系作者，微信号：`warez1`**
- 加微信请备注：**FloatLens**

## 隐私与使用边界

- 采集画面在本机显示，浮窗历史保留在本机；不把屏幕画面上传到授权服务。
- 屏幕录制权限用于画面采集，不代表应用会把画面保存成视频。
- 授权、设备管理和更新请求会联网；本项目不是完全离线的软件。
- 被最小化的窗口、受保护的视频、主动停止绘制的应用及某些系统叠层，可能无法完整显示。
- “尽量保持被遮挡源窗口刷新”为实验性能力。部分桌面与刷新功能使用系统私有接口，兼容性可能随 macOS 更新变化。
- 安装包包含 Intel 架构；本项目的实机验证在 Apple 芯片 Mac 上进行，不等同于所有 Intel Mac 均已实测。

## 版本与完整性

| 项目 | 内容 |
| --- | --- |
| 版本 | 1.1.7（Build 18） |
| 系统要求 | macOS 15.2 或更新版本 |
| 架构 | Universal：arm64 + x86_64 |
| 安装包 | `FloatLens-1.1.7.dmg` |
| 大小 | 1,949,716 bytes，约 1.95 MB |

SHA-256：

```text
f028691f4fc4b6f393f2a96243f374717989a6f2950d4189c6f56959067e54c5
```

在下载目录中核对：

```bash
shasum -a 256 FloatLens-1.1.7.dmg
```

## English overview

**FloatLens is an always-on-top window and picture-in-picture utility for macOS.** Mirror a window, an application's capturable windows, a selected screen region, a desktop Space, or a monitor into floating panels. Keep tutorials, reference documents, logs, and dashboards visible while working in another app.

Features include window pinning, region capture, desktop mirroring, 10%–1,000% content zoom, panning, opacity controls, pause/resume, selectable frame rates, global keyboard shortcuts, and recent-source history. Floating panels mirror content; they do not provide remote control of the source app.

Requires **macOS 15.2 or later**. Universal binary for **Apple Silicon and Intel**; hands-on testing was performed on Apple Silicon. Screen content stays on your Mac; activation, device management, and update checks use an online service. The current DMG is **ad-hoc signed, not Developer ID signed** and may be blocked by macOS on first launch.

[Download FloatLens 1.1.7](https://fcwenmingxing.github.io/floatlens/info.html#download) · [Animated product guide (Chinese)](https://fcwenmingxing.github.io/floatlens/info.html)

## 仓库与在线演示

这是 FloatLens 的**产品介绍和安装包发布仓库**，不包含应用源代码。公开下载不等同于开源许可；应用使用遵循其授权机制。

```text
floatlens/
├── README.md
├── info.html
├── FloatLens-1.1.7.dmg
└── pictures/
    ├── floatlens-demo.css
    ├── floatlens-icon.png
    └── floatlens-main.png
```

`info.html` 为静态页面，无构建工具、CDN、远程字体或分析脚本；保留同目录 DMG 和 `pictures/` 即可离线打开。窗口置顶、区域框选与内容缩放以原创 SVG/CSS 动画自动演示，无需操作模拟控件。动画本身不依赖 JavaScript；启用 JavaScript 后可统一暂停，并在离开视口或切换标签页时暂停以节省资源。系统开启“减少动态效果”时展示静态结果。

### 发布者设置

在线演示已发布至 [FloatLens 产品页面](https://fcwenmingxing.github.io/floatlens/info.html)。GitHub Pages 使用 `main` 分支的仓库根目录部署。

为帮助用户检索，建议在 GitHub 仓库 About 中填写：

- **Description:** `FloatLens 浮镜：macOS 窗口置顶、画中画与区域悬浮窗工具。Always-on-top windows, picture-in-picture, and screen-region mirroring for Mac.`
- **Topics:** `floatlens`, `macos`, `mac`, `picture-in-picture`, `always-on-top`, `floating-window`, `screen-capture`, `productivity`, `desktop-utility`, `apple-silicon`

README 已包含中英文名称、用途和相关检索词；是否及何时被 GitHub 或搜索引擎收录，取决于仓库公开状态和实际索引，不能保证排名或立即被搜到。

**检索词：** 浮镜、FloatLens、Mac 窗口置顶、macOS 悬浮窗、桌面画中画、区域画中画、跨桌面预览、Mac PiP、always-on-top window、floating window、screen region capture。
