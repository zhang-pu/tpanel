# nginx 安全加固配置

> 2026-12-11 新增。TPanel 面板站点的安全响应头与加固配置。

## 包含

- `sec-headers.conf` — 安全响应头 snippet（部署到服务器 `/etc/nginx/snippets/`）
- `tpanel.conf` — 线上面板站点配置参照（展示 snippet 的引用方式）

## sec-headers.conf 安全头一览

| 指令 | 作用 |
|---|---|
| `server_tokens off` | 隐藏 nginx 版本号 |
| `X-Frame-Options SAMEORIGIN` | 防点击劫持（禁止跨域 iframe 嵌入） |
| `X-Content-Type-Options nosniff` | 禁止 MIME 类型嗅探 |
| `Referrer-Policy strict-origin-when-cross-origin` | 限制 Referrer 泄露 |
| `Strict-Transport-Security max-age=31536000` | 强制 HTTPS 一年（HSTS） |

## 用法

1. 把 `sec-headers.conf` 放到服务器 `/etc/nginx/snippets/`
2. 在需要加固的每个 `server { }` 块里加一行：

        include /etc/nginx/snippets/sec-headers.conf;

3. 校验并重载：

        nginx -t && systemctl reload nginx

## 线上现状

`tpanel.conf`（admintp.cn / www.admintp.cn）的两个 server 块（HTTP:80 与 HTTPS:443）
各引用了一次该 snippet——见本目录 `tpanel.conf` 第 2、42 行。
