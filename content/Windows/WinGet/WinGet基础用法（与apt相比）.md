---
title: "WinGet基础用法（与apt相比）"
date: 2026-10-29
draft: false
description: |
  由于我个人更习惯apt，所以这里与apt做比较会更简单一点
  本文主要由AI生成，核心内容已修改并核对，部分表述可能有误
tags:
  - Windows
  - WinGet
---

# Why？

例如`Windows 11 LTSC`这样的版本是没有微软商店的，自动更新不是很方便

~~好像连WinGet都没有~~

# 如果连WinGet都没有

可以用`irm asheroto.com/winget | iex`

后续使用方式：

- 检查更新`winget-install -CheckForUpdate`
- 延迟脚本退出`winget-install -Wait`
- 强制在执行后暂停脚本`winget-install -NoExit`

或者

```powershell
$ProgressPreference = 'SilentlyContinue'
Install-PackageProvider -Name NuGet -Force | Out-Null
Install-Module -Name Microsoft.WinGet.Client -Repository PSGallery -Force
Repair-WinGetPackageManager -AllUsers
```

# 基础操作

| 操作                         | WinGet（Windows）                      | apt（Debian/Ubuntu）            |
| ---------------------------- | -------------------------------------- | ------------------------------- |
| **安装**                     | `winget install <名称或ID>`            | `apt install <包名>`            |
| **精确安装**（避免名称歧义） | `winget install --id <精确ID>`         | 通常直接用精确包名              |
| **卸载**                     | `winget uninstall <名称或ID>`          | `apt remove <包名>`（保留配置） |
| **彻底卸载**（含配置）       | 无直接对应；卸载行为由安装程序自身决定 | `apt purge <包名>`              |
| **列出已安装**               | `winget list`                          | `apt list --installed`          |
| **搜索**                     | `winget search <关键词>`               | `apt search <关键词>`           |
| **查看包信息**               | `winget show <包名>`                   | `apt show <包名>`               |

WinGet 的 `install` 也接受名称模糊匹配，但同名或近似名较多时会产生交互式选择，因此在脚本或自动化场景中推荐始终使用 `--id`。apt 的 `purge` 会连同配置文件一并删除，而 WinGet 的卸载深度完全取决于所调用的安装程序（MSI 的卸载策略、EXE 的自定义卸载逻辑等），WinGet 本身并不统一管理配置文件的去留。

# 升级与更新

| 操作               | WinGet                                  | apt                                                         |
| ------------------ | --------------------------------------- | ----------------------------------------------------------- |
| **升级单个包**     | `winget upgrade --id <ID>`              | `apt install --only-upgrade <包名>` 或 `apt upgrade <包名>` |
| **升级所有包**     | `winget upgrade --all`                  | `apt upgrade`                                               |
| **检查可用更新**   | `winget upgrade`（列出可升级项）        | `apt list --upgradable`                                     |
| **刷新软件源索引** | 无对应；WinGet 操作时自动拉取最新源数据 | `apt update`                                                |

这是两者差异最明显的一组。**apt 将“刷新索引”和“执行升级”严格分开**：必须先 `apt update` 获取最新的包列表，`apt upgrade` 才能基于新索引进行升级。WinGet 则隐式完成了这一步，每次 `search`、`install`、`upgrade` 都会实时查询配置的源，因此**没有 `winget update` 这个命令**。

另外，`apt upgrade` 和 `apt full-upgrade`（旧称 `dist-upgrade`）的区别在于后者会**主动处理依赖关系变化**，必要时安装新包或移除冲突包；WinGet 的 `upgrade --all` 不做这种系统级的依赖协调，它只是逐个调用各软件的升级逻辑。

WinGet自身更新可以用`winget upgrade Microsoft.AppInstaller`


# 版本锁定与“保持”机制

| 操作                       | WinGet                        | apt                                      |
| -------------------------- | ----------------------------- | ---------------------------------------- |
| **锁定包版本**（阻止升级） | `winget pin add --id <ID>`    | `apt-mark hold <包名>`                   |
| **解除锁定**               | `winget pin remove --id <ID>` | `apt-mark unhold <包名>`                 |
| **列出锁定项**             | `winget pin list`             | `apt-mark showhold`                      |
| **升级时跳过未知版本**     | 视包而定，无统一开关          | `apt upgrade --with-new-pkgs` 等策略选项 |

WinGet 的 `pin` 支持锁定到主版本号范围（如 `--version 18.*`），适合需要控制大版本更新的场景。apt 的 `apt-mark hold` 则是硬性锁定当前版本，更为刚性。两者在“防止意外升级”这一目标上是对应的，但粒度不同。

# 软件源管理

| 操作             | WinGet                           | apt                                          |
| ---------------- | -------------------------------- | -------------------------------------------- |
| **列出源**       | `winget source list`             | `apt policy` 或查看 `/etc/apt/sources.list*` |
| **添加源**       | `winget source add <名称> <URL>` | `add-apt-repository <源>`                    |
| **移除源**       | `winget source remove <名称>`    | `add-apt-repository --remove <源>`           |
| **重置源为默认** | `winget source reset --force`    | 手动恢复源列表文件                           |

WinGet 默认配置了 `winget`（社区清单）和 `msstore`（微软商店）两个源，源管理命令较为完整。apt 的源管理分散在配置文件与 `add-apt-repository` 之间，没有统一的“重置”命令，恢复默认源通常需要手动操作或依赖发行版的工具。

# 备份与迁移

| 操作               | WinGet                       | apt                                          |
| ------------------ | ---------------------------- | -------------------------------------------- |
| **导出已安装列表** | `winget export -o apps.json` | `apt-mark showmanual > packages.txt`（近似） |
| **从文件批量安装** | `winget import -i apps.json` | `xargs apt install < packages.txt`（近似）   |

WinGet 的 `export` / `import` 是一等公民，设计目的就是**在新机器上批量还原开发或工作环境**，导出的是 JSON 格式的包标识列表。apt 没有原生命令级别的“导入/导出”概念，只能通过 `apt-mark showmanual` 获取手动安装的包列表再配合 `xargs` 近似实现，且无法像 WinGet 那样保留版本约束或源信息。

# 关键差异速记

| 维度             | WinGet                                                       | apt                                                 |
| ---------------- | ------------------------------------------------------------ | --------------------------------------------------- |
| **依赖处理**     | 部分包在清单中声明依赖，但**由安装程序自身执行安装**，WinGet 不做系统级依赖解析 | apt 的核心职责就是**解析依赖关系**并自动安装所需库  |
| **卸载残留**     | 取决于安装程序，WinGet **不负责清理配置/缓存**               | `purge` 可清除配置文件，`autoremove` 可清理孤立依赖 |
| **索引刷新**     | 隐式、每次操作时进行                                         | 显式 `apt update`，需单独执行                       |
| **包的实际形态** | MSI / EXE / MSIX / 便携版等**异构安装包**                    | 统一的 `.deb` 格式，由 dpkg/apt 体系管理            |

WinGet 的定位更接近“统一的安装启动器”，而非 apt 那种深入系统底层的包管理系统。理解这一点，就能明白为什么 `apt autoremove`、`apt purge`、`apt dist-upgrade` 这些在 apt 中至关重要的命令，在 WinGet 中找不到一一对应的替代——它们所解决的问题，在 Windows 的安装包生态中**根本不属于包管理器负责的范畴**。

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
