---
title: "APT配置代理"
date: 2026-08-24
draft: false
description: |
  给APT配置代理
tags:
  - Linux
  - APT
---

# Why？

国内访问默认源不稳定，又不想要使用镜像源

# 配置代理

```bash
sudo nano /etc/apt/apt.conf.d/99proxy
```

HTTP代理

```
Acquire::http::Proxy "http://192.168.31.158:7890";
Acquire::https::Proxy "http://192.168.31.158:7890";
```

SOCKS
```
Acquire::http::Proxy "socks5h://192.168.31.158:7890";
Acquire::https::Proxy "socks5h://192.168.31.158:7890";
```

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
