# 服务端部署手册

[返回 README](../README_ZH.md) · [自托管概览](SELF_HOSTING.md) · [客户端配置](USER_GUIDE.md#self-hosting) · [服务端源码](https://github.com/kunkundi/crossdesk-server)

本文是 CrossDesk 信令与 TURN 中继服务的**实操部署手册**，包含部署步骤、验证命令和故障排查。所有验证命令都在真实部署上跑过，可直接复制执行。

服务端代码由独立的 [CrossDesk Server](https://github.com/kunkundi/crossdesk-server) 项目维护，本仓库只负责客户端。部署前请确认服务端版本与客户端版本配套。

## 1. 部署架构

一台服务器同时承载信令和 TURN 中继时，端口分工如下：

```text
                    ┌─────────────────────────────────────┐
                    │  服务器（公网 IP）                    │
                    │                                     │
  控制端 ──WSS──────▶  9099/tcp   信令服务（WebSocket++）    │
                    │                                     │
  被控端 ──WSS──────▶  9099/tcp   信令服务                  │
                    │                                     │
  双方 ──UDP────────▶  3478/udp   TURN 中继（Coturn）       │
  双方 ──TLS────────▶  5349/tcp   TURN over TLS            │
                    │                                     │
                    │  443/tcp   管理面板 / 站点（可选）      │
                    └─────────────────────────────────────┘
```

**关键点：**

- 信令走 WSS（TLS），必须配置有效证书，否则客户端拒绝连接。
- TURN 中继需要放行 UDP 端口范围，只放行 3478 不够。
- 信令和 TURN 即使部署在同一台机器，也是两个独立服务，各自有配置和日志。
- 客户端连接时，信令地址填 `主机名:9099`，TURN 由服务端在连接协商时下发，不需要在客户端单独填。

## 2. 前置条件

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Linux（Ubuntu 22.04 / Debian 12 已验证） |
| Docker | Docker Engine 24+ 与 Compose 插件，`docker compose version` 可用 |
| 域名 | 一个可解析到服务器公网 IP 的域名（信令必须用域名签证书） |
| 证书 | Let's Encrypt 或商业证书，覆盖信令域名 |
| 网络 | 公网 IP，防火墙可配置 |
| 端口 | 9099/tcp、3478/udp、5349/tcp、媒体端口范围/udp |

## 3. 部署步骤

### 3.1 获取服务端文件

从 [CrossDesk Server Releases](https://github.com/kunkundi/crossdesk-server/releases) 下载与客户端配套版本的 `compose.yaml` 和 `env.example`，放到同一目录：

```bash
mkdir -p /opt/crossdesk-server && cd /opt/crossdesk-server
# 把下载的 compose.yaml 和 env.example 放到这里
ls -la
```

### 3.2 生成密钥

两个密钥必须独立生成并持久保存，丢失后需要重新配置所有客户端：

```bash
openssl rand -hex 32   # COTURN_AUTH_SECRET
openssl rand -hex 32   # COTURN_STATELESS_NONCE_SECRET
```

### 3.3 配置环境变量

```bash
cp env.example .env
chmod 600 .env
```

编辑 `.env`，逐项核对：

| 变量 | 填写内容 | 说明 |
| --- | --- | --- |
| `CROSSDESK_IMAGE` | 固定发布 tag，如 `ghcr.io/kunkundi/crossdesk-server:v1.7.6` | 不要用 `latest`，升级时手动改 |
| `EXTERNAL_IP` | 服务器公网 IP | TURN 对外通告的地址，填错会导致中继不可用 |
| `INTERNAL_IP` | 服务器内网 IP | 单网卡机器填同一个值 |
| `CROSSDESK_SERVER_PORT` | `9099` | 信令端口 |
| `COTURN_PORT` | `3478` | TURN 端口 |
| `MIN_PORT` / `MAX_PORT` | 如 `49152` / `65535` | TURN 媒体端口范围，需在防火墙放行 |
| `COTURN_AUTH_SECRET` | 上一步生成 | 信令与 Coturn 共享，**不填进客户端** |
| `COTURN_STATELESS_NONCE_SECRET` | 上一步生成 | 独立密钥 |
| `CROSSDESK_DATA_DIR` | 如 `/opt/crossdesk-server/data` | 数据持久化目录 |
| `CROSSDESK_LOG_DIR` | 如 `/opt/crossdesk-server/logs` | 日志持久化目录 |
| `CROSSDESK_TLS_CERT` / `CROSSDESK_TLS_KEY` | 证书路径 | 信令 WSS 使用 |

### 3.4 配置证书

信令服务必须使用有效证书。用 Let's Encrypt 签发：

```bash
# 停止占用 80 端口的服务后签发
certbot certonly --standalone -d signal.example.com

# 证书路径
# /etc/letsencrypt/live/signal.example.com/fullchain.pem
# /etc/letsencrypt/live/signal.example.com/privkey.pem
```

把这两个路径填进 `.env` 的 `CROSSDESK_TLS_CERT` / `CROSSDESK_TLS_KEY`。

**证书续期**：Let's Encrypt 证书 90 天到期，需要配置自动续期并重启信令容器：

```bash
# 添加续期钩子
cat > /etc/letsencrypt/renewal-hooks/deploy/crossdesk.sh <<'EOF'
#!/bin/sh
cd /opt/crossdesk-server && docker compose restart crossdesk-server
EOF
chmod +x /etc/letsencrypt/renewal-hooks/deploy/crossdesk.sh
```

### 3.5 配置防火墙

```bash
# 信令
ufw allow 9099/tcp
# TURN
ufw allow 3478/udp
ufw allow 5349/tcp
# TURN 媒体端口范围（与 .env 的 MIN_PORT/MAX_PORT 一致）
ufw allow 49152:65535/udp
```

云服务器还需要在**安全组**里放行同样的端口，两层都要配。

### 3.6 启动服务

```bash
cd /opt/crossdesk-server
sudo docker compose config -q      # 校验配置语法
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
```

预期输出中 `crossdesk-server` 和 `coturn` 都应为 `running`。

## 4. 验证部署

以下命令按顺序执行，全部通过才算部署成功。

### 4.1 检查容器状态

```bash
sudo docker compose ps
sudo docker compose logs --tail=50 crossdesk-server
sudo docker compose logs --tail=50 coturn
```

日志中不应出现 `certificate`、`bind`、`permission` 相关错误。

### 4.2 验证信令端口

信令是 WebSocket 服务，普通 HTTP 请求会返回空响应，这是正常的。用 WebSocket 握手验证：

```bash
curl -sS -m 3 -i \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://signal.example.com:9099/
```

**成功标志**：

```text
HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Server: WebSocket++/0.8.2
Upgrade: websocket
```

看到 `101 Switching Protocols` 说明信令服务正常。如果返回 `Empty reply from server`，说明服务没起来或端口不对。

### 4.3 验证证书

```bash
echo | openssl s_client -connect signal.example.com:9099 -servername signal.example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

**成功标志**：`subject` 与你的域名一致，`notAfter` 在未来。

### 4.4 验证 TURN 端口

```bash
nc -zu -w 2 signal.example.com 3478
```

**成功标志**：`Connection to ... port 3478 [udp/nat-stun-port] succeeded!`

### 4.5 端到端验证

1. 两台机器都安装 CrossDesk，在 **设置 → 常规 → 自托管配置** 填入 `signal.example.com` 和 `9099`。
2. 两端都显示"已连接服务器"。
3. 用被控端显示的 ID 发起连接，能建立会话即部署成功。

**注意**：切换服务器后本机 ID 会变，旧服务上的 ID 不能直接套用。

## 5. 客户端配置

控制端和被控端都要配置，且必须指向同一服务。

1. 断开现有会话，点击主窗口右上角 **☰ → 设置**。
2. 在设置列表中找到 **自托管配置**，点击 **编辑**。
3. 填写 **服务器地址**（`signal.example.com`）和 **信令服务端口**（`9099`）。
4. 打开 **自托管配置** 开关，点击"保存"。
5. 两端都显示"已连接服务器"后，用被控端 ID 发起连接。

地址支持三种形式：

| 形式 | 示例 | 说明 |
| --- | --- | --- |
| 主机名 + 端口 | `signal.example.com` + `9099` | 推荐 |
| 带路径 | `signal.example.com/signal-path` | 需要反向代理转发该路径到信令 WebSocket |
| 完整 URL | `wss://signal.example.com:9099` | URL 内的端口优先 |

所有连接都使用 WSS。带路径的地址需要反向代理把该路径转发到信令服务，普通网页地址不能直接用于信令。

## 6. 故障排查

### 6.1 客户端连不上信令

| 现象 | 排查 |
| --- | --- |
| 客户端显示"连接服务器失败" | 先跑 4.2 的 WebSocket 握手，确认服务端正常 |
| 握手返回 `Empty reply` | 容器没起来，看 `docker compose logs crossdesk-server` |
| 握手报证书错误 | 证书域名不匹配或已过期，跑 4.3 检查 |
| 握手超时 | 防火墙/安全组没放行 9099/tcp |

### 6.2 能连上但画面卡顿

**先确认走的是直连还是中继**。客户端日志（`~/Library/Logs/CrossDesk/minirtc.log` 或 Windows 对应路径）里搜：

```bash
grep -oE "selected_local=[a-z]+/" minirtc.log | sort | uniq -c
```

- `selected_local=host/` → 直连，RTT 通常 30–50ms
- `selected_local=relay/` → 走 TURN 中继，RTT 通常 100ms+，丢包率高

**中继卡顿是预期行为**，因为数据要绕一圈服务器。要改善：

1. 检查路由器是否开启 UPnP / NAT-PMP，能显著提高打洞成功率。
2. 检查双方防火墙是否放行 UDP，P2P 打洞需要 UDP 直通。
3. 如果双方能接入同一组网（Tailscale、ZeroTier），走内网直连最稳。

### 6.3 TURN 中继不可用

```bash
# 检查 Coturn 是否在监听
sudo docker compose logs coturn | grep -i "listener\|error"

# 检查 EXTERNAL_IP 是否填对
grep EXTERNAL_IP /opt/crossdesk-server/.env
```

`EXTERNAL_IP` 填错是最常见原因——Coturn 会向客户端通告错误的地址，导致中继连接建立后收不到数据。

### 6.4 证书续期失败

```bash
sudo certbot renew --dry-run
sudo certbot certificates
```

续期成功后需要重启信令容器才能加载新证书，见 3.4 的续期钩子。

## 7. 升级与备份

### 7.1 升级服务端

**先升级服务端，再升级客户端**。新版客户端可能要求服务端支持设备身份认证，顺序反了会导致连接失败。

```bash
cd /opt/crossdesk-server
# 修改 .env 里的 CROSSDESK_IMAGE 为新版本 tag
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
```

### 7.2 备份

需要备份的内容：

| 内容 | 路径 | 说明 |
| --- | --- | --- |
| 环境配置 | `/opt/crossdesk-server/.env` | 含两个密钥，丢失需重新配置所有客户端 |
| 数据目录 | `CROSSDESK_DATA_DIR` | 设备身份、注册信息 |
| 证书 | `/etc/letsencrypt/` | 可用 certbot 重新签发，但会中断服务 |

```bash
tar czf crossdesk-server-backup-$(date +%Y%m%d).tar.gz \
  /opt/crossdesk-server/.env \
  /opt/crossdesk-server/data
```

## 8. 参考部署实例

以下是一套实际运行的部署参数，可作为配置参考：

| 项目 | 值 |
| --- | --- |
| 信令域名 | `abc.clawx.one` |
| 公网 IP | `103.205.240.70` |
| 信令端口 | `9099`（WSS，WebSocket++ 0.8.2） |
| TURN 端口 | `3478/udp`、`5349/tcp` |
| 证书 | Let's Encrypt，`CN=abc.clawx.one` |
| 管理面板 | `443/tcp`（nginx） |

对应的客户端配置：

```ini
# ~/.cache/CrossDesk/config.ini（macOS/Linux）
# %LOCALAPPDATA%\CrossDesk\config.ini（Windows）
enable_self_hosted = true
signal_server_host = abc.clawx.one
signal_server_port = 9099
```

验证这套部署是否在线：

```bash
# 信令
curl -sS -m 3 -i -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://abc.clawx.one:9099/ | head -5

# TURN
nc -zu -w 2 abc.clawx.one 3478

# 证书有效期
echo | openssl s_client -connect abc.clawx.one:9099 -servername abc.clawx.one 2>/dev/null \
  | openssl x509 -noout -dates
```

## 9. 相关文档

- [自托管概览](SELF_HOSTING.md)：部署入口与客户端配置说明
- [连接架构](connection-architecture.md)：ID 连接与 IP 直连的完整流程
- [常见问题](FAQ.md)：连接失败、黑屏、系统权限
- [服务端源码](https://github.com/kunkundi/crossdesk-server)：Compose 文件与环境变量完整说明
