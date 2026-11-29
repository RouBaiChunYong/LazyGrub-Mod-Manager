# LazyGrub-Mod-Manager
懒虫 · LazyGrub。支持 XXMI 与 Aurora 的 Windows 模组管理器。

当前版本：**0.1.0-preview.1**

## 演示

https://github.com/user-attachments/assets/5567f51b-0509-4c4d-92f2-3b4ae800dfe2


前往 [Releases 发布页面](../../releases)，根据电脑环境选择其中一个 ZIP：

| 版本 | 适用情况 | 下载 |
| --- | --- | --- |
| 完整版（推荐） | 自带 .NET 桌面运行时，解压后即可使用 | [下载完整版](../../releases/download/v0.1.0-preview.1/LazyGrub-0.1.0-preview.1-win-x64.zip) |
| 轻量版 | 电脑已安装 .NET 10 桌面运行时（x64） | [下载轻量版](../../releases/download/v0.1.0-preview.1/LazyGrub-0.1.0-preview.1-win-x64-lightweight.zip) |

发布文件适用于 **Windows x64**。校验值见发布页面中的 `CHECKSUMS.txt`。

## 快速开始

1. 下载并**完整解压** ZIP，不要直接在压缩包内运行。
2. 双击解压目录中的 `LazyGrub.exe`。
3. 首次使用可以点「先看看演示库」，熟悉启停、改名和导航。
4. 在「设置 → 游戏与目录」中关联自己的 **Mods 文件夹本身**。
5. 导入 Mod 后，点击卡片启用或停用；回到游戏后按 F10 重载。

两个 ZIP 内均附有详细的 `使用说明.md`。

## 主要功能

- 按游戏独立管理 Mods 目录，支持内置游戏与自定义游戏。
- 图库和列表浏览、角色分组、搜索、筛选、收藏与排序。
- 导入 ZIP、7Z、RAR 或已解压文件夹，也支持拖入导入。
- 整体启停、重命名、移动、分类整理与批量操作。
- 查看和编辑 Mod 按键与备注。
- 浅色、深色与跟随系统主题，支持自定义强调色和卡片大小。

## 使用提醒

- 软件全程使用 AI 制作，由个人完成基本测试。
- 管理真实 Mod 前，请备份重要的 mod 文件。
- 启停功能使用 `DISABLED_` 文件夹前缀；如果现有加载器配置不同，请先核对设置。
- 「移除记录」只隐藏管理器中的条目，不等于删除文件或停用 Mod。
- 如遇到界面、导入或目录识别问题，请通过 [Issues](../../issues) 反馈，并说明系统版本、使用的导入器及复现步骤。

## 第三方说明

发布包包含 .NET 与 SharpCompress 的许可证和声明文件，相关文本随 ZIP 一并提供。
