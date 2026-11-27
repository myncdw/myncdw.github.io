---
title: "将文件配置为系统服务（systemd）"
date: 2026-08-27
draft: false
description: |
  把自定义脚本、二进制程序或常用命令封装成 systemd 服务，可以实现开机自启、统一管理（启动/停止/重启）、日志记录和依赖控制。本教程以最常见的 `.service` 单元为例，教你快速创建并启用一个用户服务或系统服务。
tags:
  - Linux
  - systemd
---

# Why？

- 开机自动运行：无需手动执行，服务随系统启动。
- 统一管理：使用 `systemctl` 命令轻松控制，支持重启、状态查看、开机自启等。
- 日志集成：自动将标准输出/错误写入 journald，方便查看和排查。
- 依赖管理：可设置服务间的启动顺序和条件，例如网络就绪后再启动。

# 快速上手

## 1. 编写 service 文件

在 `/etc/systemd/system/`（系统服务）或 `~/.config/systemd/user/`（用户服务）下创建 `myapp.service`。例如要把 `/home/user/run.sh` 脚本变成服务：

```ini
[Unit]
Description=My Custom Application
After=network.target

[Service]
ExecStart=/home/user/run.sh
Restart=always
User=your_username
Group=your_group

[Install]
WantedBy=multi-user.target   # 系统服务用 multi-user.target
# 用户服务用 default.target
```

常用参数说明：

| 参数                               | 含义                                                 |
| ---------------------------------- | ---------------------------------------------------- |
| `ExecStart`                        | 启动时执行的命令（绝对路径）                         |
| `Restart`                          | 异常退出时自动重启（`always` / `on-failure` / `no`） |
| `User` / `Group`                   | 以指定用户/组运行（建议避免 root）                   |
| `WorkingDirectory`                 | 设置工作目录                                         |
| `Environment`                      | 设置环境变量，如 `Environment="ENV=prod"`            |
| `StandardOutput` / `StandardError` | 日志输出方式，默认 journal                           |

## 2. 加载并启动服务

```bash
# 重新加载 systemd 配置（添加或修改 service 后必做）
sudo systemctl daemon-reload

# 启动服务（系统服务）
sudo systemctl start myapp

# 设置开机自启
sudo systemctl enable myapp
```

如果是用户服务（放在 `~/.config/systemd/user/`），则不加 `sudo`：

```bash
systemctl --user daemon-reload
systemctl --user start myapp
systemctl --user enable myapp
```

## 3. 查看状态和日志

```bash
# 查看运行状态
sudo systemctl status myapp

# 查看实时日志（相当于 tail -f）
sudo journalctl -u myapp -f

# 查看最近 50 行日志
sudo journalctl -u myapp -n 50
```

# 常见场景示例

## 运行一个 Web 服务（如 Node.js 应用）

`/etc/systemd/system/myapp.service`：

```ini
[Unit]
Description=My Node.js App
After=network.target

[Service]
ExecStart=/usr/bin/node /opt/app/server.js
WorkingDirectory=/opt/app
Restart=on-failure
User=nodeuser
Environment="NODE_ENV=production"

[Install]
WantedBy=multi-user.target
```

## 运行一个定时脚本（一次性或常驻）

如果是常驻脚本（如循环任务），直接 `ExecStart` 即可。若希望定期执行，可用 systemd timer，但不在本教程范围。

## 使用虚拟环境或指定解释器

```ini
ExecStart=/path/to/venv/bin/python /path/to/script.py
```

# 常见问题与提醒

- **路径必须使用绝对路径**：systemd 不会解析相对路径，所有命令、目录、文件都要写绝对路径。
- **修改 service 文件后必须 `daemon-reload`**：否则 systemd 不会识别变更。
- **权限问题**：确保服务指定的用户对可执行文件和依赖目录有读取/执行权限。
- **启动超时**：若服务启动慢，可添加 `TimeoutStartSec=300` 等参数调整。
- **开机自启失败**：检查依赖目标是否正确（`multi-user.target` 适用于大多数系统服务）。

# 进阶小技巧

- **使用环境变量文件**：在 `Service` 段添加 `EnvironmentFile=/etc/myapp/env.conf`，统一管理变量。
- **服务间依赖**：使用 `Requires=` 或 `After=` / `Before=` 控制启动顺序。
- **重启动态**：`Restart=always` 加上 `RestartSec=5` 可设置重启等待时间。
- **调试**：临时前台运行服务（不守护）可使用 `ExecStart=` 配合 `Type=simple` 并查看终端输出，但通常通过 `journalctl` 更安全。

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
