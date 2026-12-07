<div align="center">

<img src="assets/banner.png" alt="Takigawa Launcher" width="100%">

# Takigawa Launcher

**把「装一个 Minecraft」压缩成一次点击。**
单文件、免安装、带液态玻璃外观的 Windows 启动器。

![version](https://img.shields.io/badge/version-1.6.0-7C6CF0?style=flat-square)
![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0A7CFF?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square)
![license](https://img.shields.io/badge/license-Proprietary-9AA0A6?style=flat-square)
![downloads](https://img.shields.io/github/downloads/LongChuan-hub/TakigawaLauncher/total?style=flat-square&color=7C6CF0)

[下载最新版](https://github.com/LongChuan-hub/TakigawaLauncher/releases/latest) · [全部版本](https://github.com/LongChuan-hub/TakigawaLauncher/releases) · [常见问题](#常见问题)

</div>

---

## 它解决什么

原版启动器要你手动挑 Java、手动装 Forge、手动把 mod 丢进文件夹，一步错就进不去游戏。Takigawa 把这些都收进一个 64 MB 的 exe 里：

- **下载即用** — 自包含 .NET 运行时，不需要装任何环境，双击就是完整界面。
- **加载器只出一个版本** — 装 Forge / NeoForge / Fabric 时把原版 JSON 真正合并进去，列表里不会再出现「原版 + 加载器」两条，存档与模组按版本隔离。
- **Java 自己找、自己装** — 按版本要求匹配 8 / 17 / 21 / 25，本机缺失时自动拉取 Temurin JRE，不再对着 `UnsupportedClassVersionError` 发愁。
- **资源就在启动器里** — 内置 Modrinth 搜索，模组、光影、材质包、整合包直接装进指定版本；`.zip` / `.mrpack` 拖进窗口也能装。

## 下载

只提供 Windows x64 单文件，下载即用，不写注册表。首次运行建议放在**非系统盘的空文件夹**里，它会就地生成 `.minecraft`（也可以在设置里指向已有的游戏目录）。

| 版本 | 说明 | 文件 |
| --- | --- | --- |
| **1.6.0** ★ | 当前推荐：竖版界面 + 横版可切，四语言与官方新闻 | [TakigawaLauncher_v1.6.0.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.6.0/TakigawaLauncher_v1.6.0.exe) |
| 1.5.12 | 按游戏版本 + 加载器检索模组 | [TakigawaLauncher_v1.5.12.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.5.12/TakigawaLauncher_v1.5.12.exe) |
| 1.5.10 | 资源详情可跳 Modrinth，模组可跳 MC百科 | [TakigawaLauncher_v1.5.10.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.5.10/TakigawaLauncher_v1.5.10.exe) |
| 1.5.9 | 内置登录编号不再显示，留空即用内置 | [TakigawaLauncher_v1.5.9.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.5.9/TakigawaLauncher_v1.5.9.exe) |
| 1.5.7 | 资源中英双名、模组缩略图、前置依赖 | [TakigawaLauncher_v1.5.7.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.5.7/TakigawaLauncher_v1.5.7.exe) |
| 1.5.6 | 简称 TMCL，新增模组管理 | [TakigawaLauncher_v1.5.6.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.5.6/TakigawaLauncher_v1.5.6.exe) |
| 1.4 | 加载器真正单版本（1.4.2） | [TakigawaLauncher_v1.4.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.4/TakigawaLauncher_v1.4.exe) |

更早的 1.0 / 1.1 / 1.2 / 1.3 在 [Releases](https://github.com/LongChuan-hub/TakigawaLauncher/releases) 里，可以拿来对比这几年界面怎么变的。

> 所有安装包都是单文件、已做字符串加密。校验值见每个 Release 的说明，或下方的 [校验](#校验)。

## 界面

<div align="center">
<img src="assets/shot-launch-midnight.png" width="49%">
<img src="assets/shot-settings.png" width="49%">
</div>

<div align="center">
<img src="assets/shot-download.png" width="49%">
<img src="assets/shot-resource.png" width="49%">
</div>

<div align="center">
<img src="assets/shot-mod-manager.png" width="66%">
</div>

<p align="center"><sub>模组管理：按版本列出 mods 里的 jar，带模组自己的图标和真实名称，启用、禁用、删除都不用再开文件夹</sub></p>

<div align="center">
<img src="assets/shot-deps.png" width="66%">
</div>

<p align="center"><sub>资源下载：名称自动翻成中文并列原名，前置模组标在项目下方，点一下就能跳过去</sub></p>

## 能做什么

**装游戏**
官方源 / BMCLAPI 镜像自动择优；正式版、快照、远古版本都能装；断点续传，失败自动换源。

**管版本**
已装版本列表、一键删除、打开版本目录、刷新列表；每个版本独立存档、独立模组、独立光影；启动前自检游戏文件、Java 版本、玩家名。

**找资源**
Modrinth 搜索模组 / 光影 / 材质 / 整合包，搜索条上选游戏版本与加载器，直接按 Modrinth facets 检索（103 个正式版 + 对应加载器）；名称与简介自动翻成中文、和原文一起显示；每个项目都标出前置与附属关系，缺前置时下载前会弹窗提醒并可一键跳过去；选中项目后简介下方有「在 Modrinth 打开」，模组另有「MC百科」直达搜索。整合包支持 `.mrpack` 与 CurseForge 导出的 `.zip`，解压做了越界拦截。

**管模组**
按版本列出 mods 文件夹，直接读 jar 里的图标、真实名称和版本号；启用 / 禁用 / 删除都在窗口里点，批量操作也不用开资源管理器。

**账号**
离线模式自定义名字与 UUID；微软正版登录按提示在浏览器确认即可，令牌只留在本机配置里；多账号切换、皮肤与披风换装。

**外观**
五套配色（经典浅灰、海蓝、森林绿、深色、午夜紫），液态玻璃面板与按钮，标签选中块在页签间柔软滑动，背景极光缓慢漂移。

## 常见问题

**打开时 Windows 提示「已保护你的电脑」？**
单文件自解压程序的常见现象。点「更多信息 → 仍要运行」，或在文件属性里勾选「解除锁定」。程序不联网写系统目录，配置和缓存都放在启动器 exe 同级的文件夹里，整个目录可以直接拷走。

**第一次启动要等十几秒？**
单文件包在首次运行时会解压运行时到临时目录，之后启动是秒开。

**提示缺 Java？**
什么都不用做。启动器会按所选版本需要的版本号自动下载 Temurin JRE；如果你想用本机已有的 Java，在设置里指定路径即可。

**正版登录报 401 UNAUTHORIZED？**
这不是「没买正版」的意思。Xbox 那一步已经通过，卡住的是最后一步：Minecraft 登录服务不认启动器用的登录编号。内置编号还没拿到 Mojang 的 Minecraft API 授权时就会返回 401，和账号本身无关。登录窗口会给出「复制诊断信息」，里面带着服务端原文；填了自己申请的编号可以在「设置 → 账号 → 登录服务编号」里替换；留空就用内置编号，界面上不显示它。验证账号是否正常，最直接的办法是用同一个账号在 HMCL / PCL2 登录一次。离线模式不受影响。

**为什么不提供源码了？**
1.0 时期是开源的，从 1.3 起转为闭源发布：只分发单文件 exe，仓库不再包含源代码。早期版本的源码也不再单独提供。

## 版本历史

| 版本 | 主题 |
| --- | --- |
| 1.6.0 | 竖版逐级界面 + 横版可切，首次引导、四语言、官方新闻与更新日志，配置移到 exe 目录 |
| 1.5.12 | 搜索条按游戏版本 + 加载器检索，详情只负责选文件 |
| 1.5.10 | 资源详情加 Modrinth 跳转，模组额外加 MC百科 |
| 1.5.9 | 401 诊断说明、设置页可填自定义登录编号，内置编号默认隐藏 |
| 1.5.7 | 资源中英双名、模组缩略图、前置依赖标注与下载前检查 |
| 1.5.6 | 简称 TMCL，关于页精简，新增模组管理 |
| 1.5.5 | 高光压平，回到扁平简约 |
| 1.5.4 | 白色分区改半透明，加玻璃高光与亮边 |
| 1.5.3 | 修标签滑块总从左边滑过来的错误 |
| 1.5.2 | 删掉音效，所有动效放慢改柔 |
| 1.5.1 | 液态滑动 + 界面音效 |
| 1.5.0 | 外观重做：液态玻璃 |
| 1.4 | 加载器合并为单版本，修单版本选不中 |
| 1.3 | 登录零参数化、单文件、闭源 |
| 1.2 | Java 自动下载、整合包、主题 |
| 1.1 | 改名 Takigawa、接入微软登录 |
| 1.0 | 从零实现：下载、安装、启动 |

## 校验

每个 Release 的说明里都带 SHA256。在 PowerShell 里核对：

```powershell
Get-FileHash .\TakigawaLauncher_v1.6.0.exe -Algorithm SHA256
```

## 声明

本项目与 Mojang Studios、Microsoft 无关联，未获其背书。Minecraft 是 Mojang 的商标。启动器只做下载、安装、启动的编排，不分发游戏本体。

<div align="center"><sub>Built with C# / .NET 8 / WPF · 界面用 XAML 手写，没有第三方 UI 框架</sub></div>






