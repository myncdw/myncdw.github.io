---
title: "完整ISO安装后移除本地源改为官方源"
date: 2026-08-27
draft: false
description: |
  移除APT中的本地光盘源，改为官方源
tags:
  - Linux
  - APT
---

# Why？

使用完整ISO（如DVD镜像）安装Debian/Ubuntu时，安装程序会自动将光盘添加为APT源。  
这会导致：
- 每次`apt update`尝试读取光驱，若光盘未挂载则报错
- 软件包默认优先从光盘安装，版本可能过旧
- 网络源被忽略，无法获取最新安全更新

# 移除本地源

## 方法一：编辑源列表（推荐）

```bash
sudo nano /etc/apt/sources.list
```

找到以 `deb cdrom:` 开头的行，在行首添加 `#` 注释掉，或直接删除：

```
# deb cdrom:[Ubuntu 22.04 LTS _Jammy Jellyfish_ - Release amd64]/ jammy main restricted
```

保存后更新缓存：

```bash
sudo apt update
```

## 方法二：使用图形工具（桌面环境）

打开“软件和更新”（Software & Updates） → “Ubuntu 软件”选项卡 → 取消勾选“光盘/CD-ROM”源 → 关闭并重新加载。

## 方法三：彻底禁用（不删除条目）

在 `/etc/apt/apt.conf.d/` 下创建配置文件，忽略光盘源：

```bash
sudo nano /etc/apt/apt.conf.d/99ignore-cdrom
```

写入：

```
Acquire::AllowCDROM "false";
```

---

# 验证

执行 `sudo apt update`，不再提示“无法挂载 /dev/cdrom”或类似错误，且所有软件包从网络源获取。

在之前的“完整ISO安装后移除本地源”基础上，补充**Debian 13（代号Trixie）配置官方源**的步骤。

---

# 配置Debian 13官方源

移除本地光盘源后，需要配置官方网络源以获取软件包更新。Debian 13（Trixie）支持两种源配置格式，建议优先使用新版DEB822格式。

---

## 方法一：DEB822格式（推荐，适配Debian 13默认）

自Debian 12起，APT推荐使用DEB822结构化格式，配置文件位于 `/etc/apt/sources.list.d/` 目录下，后缀为 `.sources`。

编辑官方源配置文件：

```bash
sudo nano /etc/apt/sources.list.d/debian.sources
```

写入以下内容：

```
Types: deb
URIs: http://deb.debian.org/debian
Suites: trixie trixie-updates
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: http://security.debian.org/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```

如果系统是从旧版本升级而来，可先执行转换命令：

```bash
sudo apt modernize-sources
```

## 方法二：传统One-Line格式（兼容旧版）

若习惯使用传统格式，编辑 `/etc/apt/sources.list`：

```bash
sudo nano /etc/apt/sources.list
```

写入：

```
# Debian 13 "Trixie" - 主仓库
deb http://deb.debian.org/debian trixie main contrib non-free non-free-firmware
deb-src http://deb.debian.org/debian trixie main contrib non-free non-free-firmware

# 安全更新
deb http://security.debian.org/debian-security trixie-security main contrib non-free non-free-firmware
deb-src http://security.debian.org/debian-security trixie-security main contrib non-free non-free-firmware

# 修复更新
deb http://deb.debian.org/debian trixie-updates main contrib non-free non-free-firmware
deb-src http://deb.debian.org/debian trixie-updates main contrib non-free non-free-firmware
```

---

# 组件说明

| 组件 | 说明 |
|------|------|
| `main` | 完全符合DFSG（Debian自由软件准则）的自由软件 |
| `contrib` | 自由软件但依赖非自由软件包 |
| `non-free` | 不符合DFSG的非自由软件 |
| `non-free-firmware` | 硬件固件（Debian 12起单独分离） |

---

# 生效与验证

配置完成后更新索引：

```bash
sudo apt update
```

验证源已生效：

```bash
apt-cache policy
```

---

# 完整流程回顾

将移除本地源与配置官方源结合，完整操作如下：

```bash
# 1. 移除本地光盘源
sudo nano /etc/apt/sources.list
# 注释掉 deb cdrom: 开头的行

# 2. 配置官方源（二选一）
# 推荐：DEB822格式
sudo nano /etc/apt/sources.list.d/debian.sources
# 粘贴DEB822配置

# 或传统格式
sudo nano /etc/apt/sources.list
# 粘贴One-Line配置

# 3. 更新索引
sudo apt update
```

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
