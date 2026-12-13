<div align="center">

<img src="assets/banner.png" alt="Takigawa Launcher" width="100%">

# Takigawa Launcher

**把「装一个 Minecraft」压缩成一次点击。**

单文件、免安装、双布局可切、四种语言的 Windows 启动器。

![version](https://img.shields.io/badge/version-1.6.3-7C6CF0?style=flat-square)
![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0A7CFF?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square)
![license](https://img.shields.io/badge/license-Proprietary-9AA0A6?style=flat-square)
![downloads](https://img.shields.io/github/downloads/LongChuan-hub/TakigawaLauncher/total?style=flat-square&color=7C6CF0)

[下载最新版](https://github.com/LongChuan-hub/TakigawaLauncher/releases/latest) · [全部版本](https://github.com/LongChuan-hub/TakigawaLauncher/releases) · [版本历史](#版本历史) · [常见问题](#常见问题)

</div>

---

## 1.6.3：双层皮肤画全了

1.6.3 只改一件事：**皮肤与披风页面的预览**。以前只画第一层，帽子、外套、袖子、裤腿这些第二层全都不显示；现在按 64×64 结构补齐六块叠加，并加了按像素的 alpha 合成，半透明帽檐、渐变外套能正常混出来，小头像也一起叠上帽子层。64×32 的老皮肤照旧。顺带把 exe 文件属性里一直停在 `1.3.0.0` 的版本号改回真实值。

**1.6.2 的登录修复都还在**：旧版读错了 Xbox 返回的 `DisplayClaims`，拿不到用户哈希 `uhs`，拼出的令牌被 Minecraft 一口回绝（401 UNAUTHORIZED）。修好之后用内置编号就能直接登录，玩家侧依旧零配置。

**1.6.1 的多语言补齐都还在**：安装设置、资源详情、模组管理、登录与皮肤窗口、横版首页和设置里的残留中文全部翻成四种语言，状态栏与更新日志也跟着切。顺带修了英文 / 日文下标签挤压、披风下拉显示类名的两个小毛病。

**1.6.0 的界面重做都还在**：主界面是手机式的**竖版逐级页面**——窄窗口、顶部返回键、底部四个快捷图标，版本和资源都是「列表 → 详情」两级推进。1.5.11 的**横版布局完整保留**，第一次打开时自己选，之后在设置里随时换。

<div align="center">
<img src="assets/shot-16-home.png" width="34%">
<img src="assets/shot-16-settings.png" width="34%">
</div>

<p align="center"><sub>竖版首页与设置：新闻、启动、账号一屏放下；语言和版本信息收在设置里</sub></p>

<div align="center">
<img src="assets/shot-16-classic.png" width="88%">
</div>

<p align="center"><sub>横版（1.5 经典）：顶部标签 + 左右分栏，也补上了官方新闻与最新版本更新日志</sub></p>

## 第一次打开

三步引导，选完才进主界面：

1. **语言** — 简体中文 / 繁體中文 / English / 日本語，之后在设置 → 外观里也能改
2. **账号** — 登录微软正版，或直接「先离线游玩」，之后随时补
3. **界面布局** — 竖版（新版）或横版（1.5 经典），带示意图，选错也能改

<div align="center">
<img src="assets/shot-16-guide.png" width="46%">
</div>

升级上来的老用户也会正常看到这一次引导；跑过一次后不再打扰。

## 它解决什么

原版启动器要你手动挑 Java、手动装 Forge、手动把 mod 丢进文件夹，一步错就进不去游戏。Takigawa 把这些都收进一个 63 MB 的 exe 里：

- **下载即用** — 自包含 .NET 运行时，不装任何环境，双击就是完整界面。
- **加载器只出一个版本** — 装 Forge / NeoForge / Fabric 时把原版 JSON 真正合并，列表里不会出现「原版 + 加载器」两条，存档与模组按版本隔离。
- **Java 自己找、自己装** — 按版本要求匹配 8 / 17 / 21 / 25，本机缺失时自动拉取 Temurin JRE，不再对着 `UnsupportedClassVersionError` 发愁。
- **资源就在启动器里** — 内置 Modrinth 搜索，模组、光影、材质包、整合包直接装进指定版本；`.zip` / `.mrpack` 拖进窗口也能装。
- **官方新闻与更新日志** — 首页直接读 Mojang 的 `news.json` 和 `javaPatchNotes.json`，断网时用本地缓存。
- **配置跟着 exe 走** — 配置、缓存、Java、日志都在 exe 同级目录，整个文件夹拷走就能带走账号和设置。

## 下载

只提供 Windows x64 单文件，下载即用，不写注册表。建议放在**非系统盘的空文件夹**里，它会就地生成 `.minecraft`（也可以在设置里指向已有的游戏目录）。

| 版本 | 说明 | 文件 |
| --- | --- | --- |
| **1.6.3** ★ | 当前推荐：双层皮肤预览补齐（帽子 / 外套 / 袖子 / 裤腿） | [TakigawaLauncher_v1.6.3.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.6.3/TakigawaLauncher_v1.6.3.exe) |
| 1.6.2 | 修好微软正版登录（401） | [TakigawaLauncher_v1.6.2.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.6.2/TakigawaLauncher_v1.6.2.exe) |
| 1.6.1 | 四语言补齐：安装页 / 资源详情 / 模组 / 登录全本地化 | [TakigawaLauncher_v1.6.1.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.6.1/TakigawaLauncher_v1.6.1.exe) |
| 1.6.0 | 竖版界面 + 横版可切，四语言、引导与官方新闻 | [TakigawaLauncher_v1.6.0.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.6.0/TakigawaLauncher_v1.6.0.exe) |
| 1.5.12 | 按游戏版本 + 加载器检索模组 | [TakigawaLauncher_v1.5.12.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.5.12/TakigawaLauncher_v1.5.12.exe) |
| 1.5.10 | 资源详情可跳 Modrinth，模组可跳 MC百科 | [TakigawaLauncher_v1.5.10.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.5.10/TakigawaLauncher_v1.5.10.exe) |
| 1.4 | 加载器真正单版本（1.4.2） | [TakigawaLauncher_v1.4.exe](https://github.com/LongChuan-hub/TakigawaLauncher/releases/download/v1.4/TakigawaLauncher_v1.4.exe) |

更早的版本在 [Releases](https://github.com/LongChuan-hub/TakigawaLauncher/releases) 里。所有安装包都是单文件、已做字符串加密，校验值见每个 Release 的说明。

## 界面

<div align="center">
<img src="assets/shot-16-install.png" width="34%">
<img src="assets/shot-16-resource.png" width="34%">
</div>

<p align="center"><sub>版本安装设置与资源详情：底部固定操作栏，装什么、下哪个文件都在一屏里选完</sub></p>

<div align="center">
<img src="assets/shot-mod-manager.png" width="62%">
</div>

<p align="center"><sub>模组管理：按版本列出 mods 里的 jar，带模组自己的图标和真实名称，启用、禁用、删除都不用开文件夹</sub></p>

<div align="center">
<img src="assets/shot-deps.png" width="62%">
</div>

<p align="center"><sub>前置依赖标在项目下方，点一下就能跳过去；缺前置时下载前会提醒</sub></p>

## 能做什么

**装游戏**
官方源 / BMCLAPI 镜像自动择优；正式版、快照、远古版本都能装；断点续传，失败自动换源。

**管版本**
已装版本列表、一键删除、打开版本目录、刷新列表；每个版本独立存档、独立模组、独立光影；启动前自检游戏文件、Java 版本、玩家名。版本类型、所需 Java、安装时间、目录这些信息收在设置的「当前版本信息」里。

**找资源**
Modrinth 搜索模组 / 光影 / 材质 / 整合包，搜索条上选游戏版本与加载器，直接按 Modrinth facets 检索（103 个正式版 + 对应加载器）；名称与简介自动翻成中文、和原文一起显示；每个项目都标出前置与附属关系，缺前置时下载前会弹窗提醒并可一键跳过去；选中项目后简介下方有「在 Modrinth 打开」，模组另有「MC百科」直达搜索。整合包支持 `.mrpack` 与 CurseForge 导出的 `.zip`，解压做了越界拦截。

**管模组**
按版本列出 mods 文件夹，直接读 jar 里的图标、真实名称和版本号；启用 / 禁用 / 删除都在窗口里点，批量操作也不用开资源管理器。

**账号**
离线模式自定义名字与 UUID；微软正版登录按提示在浏览器确认即可，令牌只留本机；多账号切换、皮肤与披风换装。

**外观**
五套配色（经典浅灰、海蓝、森林绿、深色、午夜紫），液态玻璃面板，标签选中块在页签间柔软滑动，背景极光缓慢漂移；竖版 / 横版两套布局，简中 / 繁中 / 英 / 日四种语言。

## 常见问题

**打开时 Windows 提示「已保护你的电脑」？**
单文件自解压程序的常见现象。点「更多信息 → 仍要运行」，或在文件属性里勾选「解除锁定」。

**第一次启动要等十几秒？**
单文件包首次运行会把运行时解压到临时目录，之后启动是秒开。

**配置存在哪？**
1.6.0 起全部在启动器 exe 同级：`config.json`、`cache\`、`java\`、`logs\`。首次启动会自动迁移 `%APPDATA%\TakigawaLauncher` 里的旧数据。exe 目录不可写（如 `Program Files`）时回退到 `%APPDATA%`。

**提示缺 Java？**
什么都不用做。启动器会按所选版本需要的版本号自动下载 Temurin JRE；想用本机已有的 Java，在设置里指定路径即可。

**正版登录报 401 UNAUTHORIZED？**
1.6.1 及更早会有这个问题：Xbox 那一步已经通过，但启动器读错了返回结构，令牌里少了用户哈希，Minecraft 登录服务直接回 401。1.6.2 起已修正，内置编号也已在 Mojang 的 API 白名单里，正常情况下不会再碰到。如果 1.6.3 仍报 401：点登录窗口的「复制诊断信息」看服务端原文；确认系统时间准确；自己填过「设置 → 账号 → 登录服务编号」的可以清空回内置编号；也可以用同一个账号在 HMCL / PCL2 登录一次，排除账号本身的问题。离线模式不受影响。

**为什么不提供源码了？**
1.0 时期是开源的，从 1.3 起转为闭源发布：只分发单文件 exe，仓库不再包含源代码。

## 版本历史

| 版本 | 主题 |
| --- | --- |
| 1.6.3 | 皮肤预览补齐第二层：帽子 / 外套 / 袖子 / 裤腿，半透明像素正确混合 |
| 1.6.2 | 修正 Xbox 用户哈希（uhs）读取，微软正版登录不再 401；令牌缺失时给出明确提示 |
| 1.6.1 | 四种语言补齐到底：安装设置、资源详情、模组管理、登录、皮肤、横版首页与设置；修标签列与披风下拉显示 |
| 1.6.0 | 竖版逐级界面 + 横版可切，三步引导、四语言、官方新闻与更新日志，配置移到 exe 目录 |
| 1.5.12 | 搜索条按游戏版本 + 加载器检索，详情只负责选文件 |
| 1.5.10 | 资源详情加 Modrinth 跳转，模组额外加 MC百科 |
| 1.5.9 | 401 诊断说明、设置页可填自定义登录编号，内置编号默认隐藏 |
| 1.5.7 | 资源中英双名、模组缩略图、前置依赖标注与下载前检查 |
| 1.5.6 | 简称 TMCL，关于页精简，新增模组管理 |
| 1.5.0 | 外观重做：液态玻璃、极光背景、扫光按钮 |
| 1.4 | 加载器合并为单版本，修单版本选不中 |
| 1.3 | 登录零参数化、单文件、闭源 |
| 1.2 | Java 自动下载、整合包、主题 |
| 1.1 | 改名 Takigawa、接入微软登录 |
| 1.0 | 从零实现：下载、安装、启动 |

## 校验

每个 Release 的说明里都带 SHA256。在 PowerShell 里核对：

```powershell
Get-FileHash .\TakigawaLauncher_v1.6.3.exe -Algorithm SHA256
```

## 声明

本项目与 Mojang Studios、Microsoft 无关联，未获其背书。Minecraft 是 Mojang 的商标。启动器只做下载、安装、启动的编排，不分发游戏本体。

<div align="center"><sub>Built with C# / .NET 8 / WPF · 界面用 XAML 手写，没有第三方 UI 框架</sub></div>
