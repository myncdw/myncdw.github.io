---
title: "配置docker使用代理"
date: 2026-08-25
draft: false
description: |
  让docker下载镜像使用代理
tags:
  - Linux
  - Docker
---

# Why？

中国大陆无法直接访问了，要么用镜像，要么用代理

# 编辑docker配置

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo nano /etc/systemd/system/docker.service.d/proxy.conf
```

在文件中写入

```systemd
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:7890"
Environment="HTTPS_PROXY=http://127.0.0.1:7890"
Environment="NO_PROXY=localhost,127.0.0.1"
```

重启docker

```bash
sudo systemctl restart docker
```
