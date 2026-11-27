---
title: "dnscrypt-proxy"
date: 2026-08-24
draft: false
description: |
  用`dnscrypt-proxy`来配置DoH等加密DNS
tags:
  - Linux
  - DNS
---

# Why？

Linux默认是不支持DoH等加密DNS的

# 安装

```bash
sudo apt install dnscrypt-proxy
```

# 编辑配置文件

```bash
sudo nano /etc/dnscrypt-proxy/dnscrypt-proxy.toml
```

参考

```toml
##############################################
#                 基础设置
##############################################

# 使用 systemd socket（默认监听 127.0.2.1:53）
listen_addresses = []

# 隐私优先服务器
server_names = [
  'cloudflare',
  'cloudflare-security',
  'quad9-doh-ip4-port443-filter-pri',
  'adguard-dns'
]

doh_servers = true
dnscrypt_servers = true
require_dnssec = true
require_nolog = true
require_nofilter = false

timeout = 5000
keepalive = 30
ignore_system_dns = true

cache = true
cache_size = 4096
cache_min_ttl = 600
cache_max_ttl = 86400

##############################################
#              服务器来源（必须）
##############################################

[sources]

  [sources.'public-resolvers']
  urls = [
    'https://raw.githubusercontent.com/DNSCrypt/dnscrypt-resolvers/master/v3/public-resolvers.md',
    'https://download.dnscrypt.info/resolvers-list/v3/public-resolvers.md'
  ]
  cache_file = '/var/cache/dnscrypt-proxy/public-resolvers.md'
  minisign_key = 'RWQf6LRCGA9i53mlYecO4IzT51TGPpvWucNSCh1CBM0QTaLn73Y7GFO3'
  refresh_delay = 72
  prefix = ''
```

# 启动服务

```bash
sudo systemctl restart dnscrypt-proxy
sudo systemctl enable dnscrypt-proxy
sudo systemctl status dnscrypt-proxy
```

检查

```bash
sudo dnscrypt-proxy -config /etc/dnscrypt-proxy/dnscrypt-proxy.toml -list
sudo dnscrypt-proxy -config /etc/dnscrypt-proxy/dnscrypt-proxy.toml -check
```

# 使用

*因为我用的是KDE Plasma，所以没有写其他的*

去KDE Plasma的设置里，然后打开`网络`->`WI-FI 和网络`

将`IPv4`和`IPv6`全都改成`自动(仅地址)`

DNS分别设置为`127.0.2.1`和`::1`

## 检查

输入

```bash
nslookup bilibili.com
```

第一行应该是

```
Server:         127.0.2.1
Address:        127.0.2.1#53
```

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
