---
title: "简易 Docker 状态监控页面"
date: 2026-08-25
draft: false
description: |
  通过网页实时查看本机 Docker 容器运行状态（运行中 / 已停止 / 端口映射）
  从 Docker 配置、nginx 反代到前端页面
  最终效果：浏览器打开网页即可看到所有容器的卡片列表，每30秒自动刷新
tags:
  - Linux
  - Docker
---

# Why？

Docker 自带命令行查看容器，但想在浏览器里直观地看状态、点端口链接直接访问服务，就需要一个网页。

网页要拿到容器数据，得请求 Docker 的 HTTP API（`/containers/json`），而浏览器有安全限制（跨域 CORS、混合内容、`file://` 拦截），不能直接从网页里 `fetch('http://IP:2375')`。所以需要：**Docker 开 HTTP API + nginx 反向代理成同源路径**

# 下载文件

[在这里下载](https://github.com/myncdw/docker-lite-dash)，只需要`index.html`即可

# 开启 Docker HTTP API

Docker 默认只开本地 socket，需要通过 systemd override 额外监听 TCP 2375。

创建配置文件：

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/api.conf > /dev/null <<'EOF'
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H fd:// -H tcp://0.0.0.0:2375
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker
```

> `ExecStart=` 这一行必须保留（清空原启动命令），否则 override 会直接拼接出错的命令。

验证：

```bash
ss -tlnp | grep 2375                 # 应有 LISTEN 0.0.0.0:2375
curl http://127.0.0.1:2375/version   # 应返回版本 JSON
```

> ⚠️ 暴露 `0.0.0.0:2375` 等于把 Docker 完全开放给局域网，无认证。仅建议在内网使用。

# 安装并配置 nginx

安装 nginx：

```bash
sudo apt install -y nginx
sudo systemctl enable --now nginx
```

把 `<WEB_ROOT>` 换成网页根目录（下文以 `/home/user/Nginx` 为例）：

```bash
sudo mkdir -p /home/user/Nginx
sudo tee /etc/nginx/sites-available/docker-lite-dash > /dev/null <<'EOF'
server {
    listen 8088;
    server_name 127.0.0.1;

    root /home/user/Nginx;
    index index.html;
    charset utf-8;

    autoindex on;
    autoindex_exact_size off;
    autoindex_localtime on;

    location / {
        try_files $uri $uri/ =404;
    }

    # 页面请求 /docker-api/xxx → 转发到本机 Docker API
    location /docker-api/ {
        proxy_pass http://127.0.0.1:2375/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_buffering off;
        proxy_request_buffering off;
        proxy_read_timeout 300s;
    }
}
EOF

sudo ln -sf /etc/nginx/sites-available/docker-lite-dash /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

> `proxy_pass http://127.0.0.1:2375/;` 末尾的 `/` 不能漏：它负责去掉 `/docker-api` 前缀，把 `/docker-api/containers/json` 转成 `/containers/json`。

验证反代：

```bash
curl -i http://127.0.0.1:8088/docker-api/version | head -5   # 应为 HTTP 200 + JSON
```

# 放置页面

```bash
sudo mkdir -p /home/user/Nginx/docker
sudo cp index.html /home/user/Nginx/docker/index.html
sudo chmod 644 /home/user/Nginx/docker/index.html
```

页面本身只依赖三个约定：

1. `const API = '/docker-api';` 走同源路径，由 nginx 转发到 2375，浏览器不触发跨域/混合内容拦截。
2. 端口链接的 host 取自 `location.hostname`，随访问地址自动变化，无需硬编码。
3. 必须通过 nginx 访问（如 `http://127.0.0.1:8088/docker/`），**不能**用 `file://` 直接打开。

# 验收

```bash
curl http://127.0.0.1:2375/version                                            # Docker API 通
curl -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8088/docker-api/version # nginx 反代通 → 200
curl -s http://127.0.0.1:8088/docker/ | grep -q 'DOCKER 状态' && echo page-ok  # 页面可访问
```

浏览器打开 `http://127.0.0.1:8088/docker/`，应看到容器卡片、状态圆点和端口链接；点「刷新」或等待 30 秒自动更新。

# 常见问题

| 现象                                   | 原因                               | 处理                                        |
| -------------------------------------- | ---------------------------------- | ------------------------------------------- |
| 页面提示无法连接 API                   | 反代或 Docker API 未生效           | 按第 4 步的三条 curl 逐段定位               |
| `curl .../docker-api/version` 返回 404 | `proxy_pass` 末尾漏了 `/`          | 补上后 `nginx -t && systemctl reload nginx` |
| 页面空白，控制台报 CORS/混合内容       | 用了 `file://` 打开，或直连 2375   | 改走 nginx 的 `/docker-api` 同源路径        |
| 端口链接打不开                         | 端口未映射到宿主机，或被防火墙拦截 | 确认 `docker ps` 里存在 `0.0.0.0:xxxx->`    |

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
