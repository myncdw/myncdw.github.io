---
title: "Nginx基础配置"
date: 2026-08-25
draft: false
description: |
  简单的设置Nginx
tags:
  - Linux
  - Nginx
---

# Why？

常用、强大的反代工具

可以给局域网设置一个导航、给项目设置https等

# 安装Nginx

```bash
sudo apt update
sudo apt install nginx
```

一般情况下是不需要额外操作的，遇到问题尝试[官方教程](https://nginx.org/en/linux_packages.html#Debian)

# 配置文件

位于`/etc/nginx`下

Nginx的配置文件是`/etc/nginx/nginx.conf`

新建的配置，应放在`/etc/nginx/sites-available/`

# 新建一个配置

```bash
sudo nano /etc/nginx/sites-available/名称
```

## 示例

### 简单的配置示例

```PHP
server {
    listen 8088;
    server_name <IP地址、主机名>;
    	
    # 设置根目录
    root /WEB;
    index index.html;

    charset utf-8;

    autoindex on;
    autoindex_exact_size off;
    autoindex_localtime on;

    error_page 404 =404 /404.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location = /404.html {
        internal;
    }
}
```

### HTTPS

```PHP
server {
    listen 80;
    server_name _;

    # 强制跳转到 HTTPS（可选）
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name _;

    ssl_certificate <cert.crt 公钥位置>;
    ssl_certificate_key <key.pem 私钥位置>;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # 如果需要 WebSocket 或 SSE 支持，添加以下头
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}


```

# 启用配置

建议使用软链接

```bash
sudo ln -s /etc/nginx/sites-available/名称 /etc/nginx/sites-enabled/
```

后续直接修改`/etc/nginx/sites-available/名称`即可

# 测试+应用

```bash
sudo nginx -t && sudo nginx -s reload
```

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
