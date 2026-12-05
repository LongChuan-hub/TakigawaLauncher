# Takigawa Launcher

**一个单文件、开箱即用的 Minecraft: Java Edition 启动器。由泷川制作。**

![启动页](screenshots/launch.png)

A lightweight, single-file Minecraft: Java Edition launcher for Windows. Players sign in with
their own Microsoft account and launch games they own — nothing else is required.

---

## 特点

- **单文件**：只有一个 exe，双击就能跑，不需要安装 .NET 或 Java。
- **便携**：游戏默认装在 exe 旁边的 `.minecraft` 文件夹里，整个文件夹拷走就能带走存档与配置。
- **正版登录**：三步完成。打开浏览器 → 输入屏幕上的一次性验证码 → 回来即自动登录，不需要填写任何开发者信息。
- **多账号**：正版账号与离线账号可以并存，随时切换；离线模式可自定义 UUID。
- **版本下载**：官方源与 BMCLAPI 镜像可切，支持正式版、快照与远古版本。
- **模组加载器**：Fabric 一键配置；NeoForge / Forge 复刻官方安装器流程（解包、映射、打补丁）。
- **资源下载**：内置 Modrinth 搜索，支持模组、光影、材质包、整合包，可按版本与加载器筛选。
- **整合包**：`.zip` / `.mrpack` 直接拖进窗口即可安装，也可以从资源页一键下载安装。
- **Java 自动匹配与下载**：按版本挑选 Java 8 / 17 / 21 / 25，缺失时自动获取 Temurin JRE。
- **皮肤与披风**：正版账号可直接上传皮肤、切换披风。
- **5 套主题**：含深色模式，切换即时生效。

## 截图

| 版本下载 | 资源与整合包 |
| --- | --- |
| ![版本下载](screenshots/download.png) | ![整合包](screenshots/modpack.png) |

| 设置 | 深色模式 |
| --- | --- |
| ![设置](screenshots/settings.png) | ![深色](screenshots/dark.png) |

## 系统要求

- Windows 10 / 11（x64）
- 无需预装 .NET 运行时

## 关于分发

本启动器自 1.3 版起为**闭源分发**，仅提供可执行文件，不提供源码。
程序集经过字符串加密与符号处理，不含调试信息。

## 免责声明

本启动器由**泷川**制作，仅用于方便地管理 Minecraft 游戏文件与启动游戏，
与 Mojang Studios、Microsoft 无任何关联，也未获得其授权或认可。
Minecraft 是 Mojang Studios 的商标，请通过官方渠道购买正版以支持开发者。
本软件按现状提供，使用本软件产生的任何后果由使用者自行承担。

## 更新日志

### 1.3.0

- 登录流程重做：打开浏览器 → 输入验证码 → 自动完成，不再涉及任何开发者参数
- 打包为单个 exe，游戏默认目录改为 exe 同级 `.minecraft`
- 关于页补充制作信息与更新日志
- 构建改为闭源流程：字符串加密、去除调试符号、单文件压缩

### 1.2.0

- Java 缺失时自动下载对应版本，新增 Java 25
- 整合包安装（`.zip` / `.mrpack` 拖拽）与整合包下载标签
- 皮肤与披风更换窗口
- 正版多账号切换、离线购买提示
- 5 套主题与深色模式，全新的像素图标

---

© 2026 泷川（Takigawa）。保留所有权利。
