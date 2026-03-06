# V2Ray + Nginx WebSocket 部署配置

## 服务端配置

### 1. 安装 V2Ray
```bash
bash <(curl -L https://raw.githubusercontent.com/v2fly/v2ray-core/master/install-release.sh)
```

### 2. V2Ray 配置文件
`/usr/local/etc/v2ray/config.json`

```json
{
  "log": {
    "access": "/var/log/v2ray/access.log",
    "error": "/var/log/v2ray/error.log",
    "loglevel": "warning"
  },
  "inbounds": [
    {
      "port": 10086,
      "listen": "127.0.0.1",
      "protocol": "vmess",
      "settings": {
        "clients": [
          {
            "id": "b1cfe046-2de6-416e-b317-f9155cd058c1",
            "alterId": 0,
            "security": "aes-128-gcm"
          }
        ]
      },
      "streamSettings": {
        "network": "ws",
        "wsSettings": {
          "path": "/index",
          "headers": {
            "Host": "YOUR_SERVER_IP"
          }
        },
        "sockopt": {
          "tcpFastOpen": true,
          "tcpNoDelay": true
        }
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom",
      "settings": {}
    },
    {
      "protocol": "blackhole",
      "settings": {},
      "tag": "blocked"
    }
  ],
  "routing": {
    "domainStrategy": "IPIfNonMatch",
    "rules": [
      {
        "type": "field",
        "ip": ["geoip:private"],
        "outboundTag": "blocked"
      }
    ]
  }
}
```

### 3. Nginx 配置
`/etc/nginx/sites-enabled/default`

```nginx
server {
    listen 12443 default_server;
    listen [::]:12443 default_server;

    server_name YOUR_SERVER_IP;

    access_log off;
    error_log /var/log/nginx/v2ray_error.log warn;

    location /index {
        proxy_redirect off;
        proxy_pass http://127.0.0.1:10086;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_connect_timeout 60s;
        proxy_read_timeout 60s;
        proxy_send_timeout 60s;

        proxy_buffering off;
        proxy_request_buffering off;
    }
}
```

### 4. 开启 BBR 加速
```bash
modprobe tcp_bbr
sysctl -w net.ipv4.tcp_congestion_control=bbr
sysctl -w net.core.default_qdisc=fq
```

加入开机自启 `/etc/rc.local`：
```
modprobe tcp_bbr
sysctl -w net.ipv4.tcp_congestion_control=bbr
sysctl -w net.core.default_qdisc=fq
```

### 5. 重启服务
```bash
systemctl restart v2ray
nginx -s reload
```

---

## 客户端配置

```json
{
  "outbounds": [
    {
      "tag": "proxy",
      "protocol": "vmess",
      "settings": {
        "vnext": [
          {
            "address": "YOUR_SERVER_IP",
            "port": 12443,
            "users": [
              {
                "id": "b1cfe046-2de6-416e-b317-f9155cd058c1",
                "alterId": 0,
                "security": "auto"
              }
            ]
          }
        ]
      },
      "streamSettings": {
        "network": "ws",
        "wsSettings": {
          "path": "/index",
          "headers": {
            "host": "YOUR_SERVER_IP"
          }
        },
        "security": "none"
      },
      "mux": {
        "enabled": false,
        "concurrency": 8
      }
    }
  ]
}
```

---

## 优化说明

| 优化项 | 说明 |
|--------|------|
| TCP Fast Open | 减少TCP握手延迟 |
| TCP No Delay | 禁用Nagle算法，减少延迟 |
| proxy_buffering off | 关闭代理缓冲，提升响应速度 |
| BBR加速 | 提升带宽利用率 |
| Nginx超时优化 | 600s → 60s |

---

## 常见问题

**访问慢？**
- 服务器线路是关键，推荐 CN2 GIA / IPLC
- 可尝试换用 VLESS + Reality 协议
