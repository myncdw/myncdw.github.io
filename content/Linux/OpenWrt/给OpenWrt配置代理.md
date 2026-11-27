---
title: "给OpenWrt配置代理"
date: 2026-10-17
draft: false
description: |
  我在这里一共试了4个方法，只有最后一个方法能用，但是要求你有另一个电脑来提供HTTP或SOCKS代理
tags:
  - Linux
  - OpenWrt
---

# Why？

给Xbox主机加速用

# X 安装OpenClash来代理

失败原因：性能不够，总是卡死

## 步骤

1. 运行下方的代码

   ```bash
   # [nftables for apk]
   apk update
   apk add bash dnsmasq-full curl ca-bundle ip-full ruby ruby-yaml kmod-tun kmod-inet-diag unzip kmod-nft-tproxy luci-compat luci luci-base
   curl -L --retry 2 https://api.github.com/repos/vernesong/OpenClash/releases/latest -o /tmp/openclash_version
   [ -f "/tmp/openclash_version" ] && download_url=$(cat /tmp/openclash_version | jsonfilter -e '@.assets[*].browser_download_url' | grep '\.apk$') && curl -L --retry 2 "$download_url" -o /tmp/openclash.apk || echo "OpenClash last version get failed"
   [ -f "/tmp/openclash.apk" ] && apk add -q --force-overwrite --clean-protected --allow-untrusted /tmp/openclash.apk || echo "OpenClash download failed"
   ```

2. 刷新后台`etc/init.d/uhttpd restart`

3. 在`服务`->`OpenClash`里进行配置

---

**以下方案均需要另一台电脑**

# X 安装WireGuard

失败原因：太复杂了，没有必要，且用不了

## 步骤

### 服务器

首先在服务器安装WireGuard：`sudo apt install wireguard`

然后生成密钥`wg genkey | tee server_private.key | wg pubkey > server_public.key`

创建配置`/etc/wireguard/wg0.conf`（用WinSCP+VSCode）

输入内容

```bash
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = 服务器私钥

PostUp = sysctl -w net.ipv4.ip_forward=1
PostUp = iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
```

启动`systemctl enable wg-quick@wg0`以及`systemctl start wg-quick@wg0`

### OpenWrt

```bash
apk update
apk add wireguard-tools luci-proto-wireguard kmod-wireguard
```

打开上方的`网络 -> 接口`点击左下角添加新接口，协议选择`WireGuard VPN`

路由器的密钥`wg genkey | tee /tmp/wg_private.key | wg pubkey > /tmp/wg_public.key`

- Name：`vpn`（随意命名）
- Input：`ACCEPT`
- Output：`ACCEPT`
- Forward：`REJECT`
- Masquerading：视情况勾选（见下方说明）
- Covered Networks：选择 `wg0`

`网络 -> 防火墙`里设置

```
lan → vpn：ACCEPT
vpn → wan：ACCEPT（允许 VPN 出口访问公网）
```

# X 更改网关

失败原因：会影响另一台电脑的使用

把这个脚本放到`/www/cgi-bin/proxy.sh`

```sh
#!/bin/sh

PROXY_GW="192.168.2.200"   # 另一台电脑
DIRECT_GW="192.168.2.1"    # 主路由

# 获取当前默认网关
current_gw() {
    ip route show default | awk '{print $3}' | head -1
}

is_enabled() {
    [ "$(current_gw)" = "$PROXY_GW" ]
}

enable_proxy() {
    ip route replace default via "$PROXY_GW"
}

disable_proxy() {
    ip route replace default via "$DIRECT_GW"
}

# 处理 GET 请求
ACTION=$(echo "$QUERY_STRING" | grep -o 'action=[a-z]*' | cut -d= -f2)
if [ "$ACTION" = "enable" ]; then
    is_enabled || enable_proxy
elif [ "$ACTION" = "disable" ]; then
    is_enabled && disable_proxy
fi

# 输出网页
if is_enabled; then
    STATUS="代理中"
    STATUS_COLOR="#4caf50"
    BTN_ACTION="disable"
    BTN_TEXT="关闭代理"
    BTN_COLOR="#f44336"
else
    STATUS="直连中"
    STATUS_COLOR="#888"
    BTN_ACTION="enable"
    BTN_TEXT="开启代理"
    BTN_COLOR="#4caf50"
fi

GW=$(current_gw)

cat <<EOF
Content-Type: text/html; charset=utf-8

<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>OpenWrt 代理设置</title>
<style>
  body { font-family: sans-serif; display: flex; justify-content: center;
         align-items: center; height: 100vh; margin: 0; background: #1a1a2e; }
  .card { background: #16213e; border-radius: 16px; padding: 40px;
          text-align: center; box-shadow: 0 8px 32px rgba(0,0,0,0.3); }
  h1 { color: #fff; margin: 0 0 8px; font-size: 1.4em; }
  .subtitle { color: #666; font-size: 0.8em; margin-bottom: 32px; }
  .status { font-size: 1.1em; font-weight: bold; margin-bottom: 8px;
            color: $STATUS_COLOR; }
  .gw { color: #555; font-size: 0.8em; margin-bottom: 32px; }
  a { text-decoration: none; }
  button { background: $BTN_COLOR; color: #fff; border: none;
           border-radius: 12px; padding: 16px 48px; font-size: 1.1em;
           cursor: pointer; transition: opacity 0.2s; }
  button:hover { opacity: 0.85; }
</style>
</head>
<body>
<div class="card">
  <h1>OpenWrt 代理设置</h1>
  <div class="subtitle">Xbox 网络控制</div>
  <div class="status">● $STATUS</div>
  <div class="gw">当前网关：$GW</div>
  <a href="?action=$BTN_ACTION"><button type="button">$BTN_TEXT</button></a>
</div>
</body>
</html>
EOF
```

访问网址即可

# ✔ redsocks

这是一个最完美的方案

- 可以从浏览器中切换开关，点一下按钮就行
- 占用非常低
- 完全不影响任何其他设备

修改`/etc/redsocks.conf`

核心就是修改：

```json
redsocks {
	ip = 另一台电脑的IP;
	port = 7890;
}
```

把这个脚本放到`/www/cgi-bin/proxy.sh`

```sh
#!/bin/sh

# 定义不需要代理的局域网/保留 IP 集合
BYPASS_IPS="{ 10.0.0.0/8, 127.0.0.0/8, 169.254.0.0/16, 172.16.0.0/12, 192.168.0.0/16, 224.0.0.0/4, 240.0.0.0/4 }"
PROXY_PORT="12345"

enable_proxy() {
    # 清理旧配置
    nft delete table ip redsocks >/dev/null 2>&1

    # 创建新表格
    nft add table ip redsocks

    # 创建链
    nft 'add chain ip redsocks prerouting { type nat hook prerouting priority dstnat; }'
    nft 'add chain ip redsocks output { type nat hook output priority dstnat; }'

    # 使用集合（Set）一条命令搞定所有直连 IP，效率更高
    nft add rule ip redsocks prerouting ip daddr $BYPASS_IPS return
    nft add rule ip redsocks output ip daddr $BYPASS_IPS return

    # 剩余 TCP 流量重定向到 Redsocks 端口
    nft add rule ip redsocks prerouting ip protocol tcp redirect to :$PROXY_PORT
    nft add rule ip redsocks output ip protocol tcp redirect to :$PROXY_PORT
}

disable_proxy() {
    nft delete table ip redsocks >/dev/null 2>&1
}

status() {
    if nft list table ip redsocks >/dev/null 2>&1; then
        echo "ON"
    else
        echo "OFF"
    fi
}

# 解析 CGI 请求
ACTION=""
case "$QUERY_STRING" in
    *action=on*)  ACTION="on"  ;;
    *action=off*) ACTION="off" ;;
esac

[ "$ACTION" = "on" ] && enable_proxy
[ "$ACTION" = "off" ] && disable_proxy

STATE=$(status)

# 输出 HTML
echo "Content-Type: text/html"
echo ""

cat <<EOF
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Redsocks 控制面板</title>
    <style>
        :root {
            --bg-color: #f5f7fa;
            --card-bg: #ffffff;
            --text-main: #333333;
            --text-muted: #666666;
            --primary-on: #2ecc71;
            --primary-off: #e74c3c;
            --btn-hover-on: #27ae60;
            --btn-hover-off: #c0392b;
        }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .container {
            background: var(--card-bg);
            padding: 40px;
            border-radius: 16px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            text-align: center;
            width: 100%;
            max-width: 320px;
        }
        h1 {
            font-size: 24px;
            margin-bottom: 24px;
            font-weight: 600;
        }
        .status-wrapper {
            margin-bottom: 32px;
        }
        .status-label {
            font-size: 14px;
            color: var(--text-muted);
            margin-bottom: 8px;
        }
        .status-value {
            font-size: 32px;
            font-weight: bold;
            text-transform: uppercase;
        }
        .status-on { color: var(--primary-on); }
        .status-off { color: var(--primary-off); }
        
        button {
            width: 100%;
            padding: 14px;
            font-size: 16px;
            font-weight: 500;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s ease;
            color: white;
        }
        .btn-on {
            background-color: var(--primary-off);
        }
        .btn-on:hover {
            background-color: var(--btn-hover-off);
        }
        .btn-off {
            background-color: var(--primary-on);
        }
        .btn-off:hover {
            background-color: var(--btn-hover-on);
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Redsocks 代理</h1>
    
    <div class="status-wrapper">
        <div class="status-label">当前状态</div>
EOF

if [ "$STATE" = "ON" ]; then
    echo "        <div class='status-value status-on'>已开启</div>"
    echo "    </div>"
    echo "    <form method='GET'>"
    echo "        <input type='hidden' name='action' value='off'>"
    echo "        <button type='submit' class='btn-on'>关闭代理</button>"
    echo "    </form>"
else
    echo "        <div class='status-value status-off'>已关闭</div>"
    echo "    </div>"
    echo "    <form method='GET'>"
    echo "        <input type='hidden' name='action' value='on'>"
    echo "        <button type='submit' class='btn-off'>开启代理</button>"
    echo "    </form>"
fi

cat <<EOF
</div>

</body>
</html>
EOF
```

访问网址即可，即`https://<IP地址>/cgi-bin/proxy.sh`

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
