---
title: "docker安装"
date: 2026-08-25
draft: false
description: |
  如何安装docker
tags:
  - Linux
  - Docker
---

# Why？

docker适合跑一些服务，例如SearXNG

并且与宿主机环境隔离，不会产生依赖冲突等问题

# 安装

> [安装教程(菜鸟教程)](https://www.runoob.com/docker/debian-docker-install.html) [官方教程](https://www.docker.com/products/docker-sandboxes/#get-started) [APT安装](https://docs.docker.com/engine/install/debian/)

或使用下方方法

## 安装脚本

```bash
curl -fsSL https://get.docker.com | sudo -E sh
```

如果网络有问题，指定一个代理

```bash
HTTP_PROXY=http://127.0.0.1:7890 \
HTTPS_PROXY=http://127.0.0.1:7890 \
curl -fsSL https://get.docker.com | sudo -E sh
```

在wsl里使用，建议直接用docker desktop

如果一定要用这个脚本来安装，需要等待20秒

## apt安装

设置docker的软件源

```bash
# 添加docker的GPG密钥
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 添加到软件源
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

# 更新
sudo apt update
```

安装最新版的docker

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

# 便于使用

将当前docker客户端的上下文切换回默认的本地环境

```bash
docker context use default
```

将当前用户添加到docker组

```bash
sudo usermod -aG docker $USER
```

# 测试

```bash
docker context ls
docker version
```

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
