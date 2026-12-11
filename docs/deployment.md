# sg-tx-relay 服务器部署文档

版本：v2.12.0 ｜ 更新：2026-12-11

本文说明如何把 sg-tx-relay 部署到一台 Ubuntu 服务器。所有服务器地址、域名、RPC、管理 IP 均为占位符，部署时替换成实际值。

---

## 1. 架构与边界

```text
业务方
  │  HTTPS 443（JSON + Bearer token）
  ▼
Nginx（TLS、/admin IP 白名单）
  │  127.0.0.1:8900
  ▼
sg-relay（Node.js，systemd 服务）
  │  HTTPS
  ├──────────────► RPC 节点（广播、链头、回执）
  │
  ├── /opt/sg/keys.json          客户 token、管理 token 哈希（0600）
  └── /opt/sg/data/tasks.json    任务库（0600，回调 secret 加密）
      /opt/sg/data/tasks.json.key  加密密钥（0600）
```

边界：

- 服务只接收**已签名 raw**，不接触私钥；raw 等同于广播授权，按敏感数据处理。
- 应用只监听 `127.0.0.1:8900`，公网只开 Nginx 的 443。
- `keys.json`、`data/` 不进 Git，不放进代码包，不对外暴露。
- 生产不要开 `--allow-anon`，不要直接把 8900 暴露到公网。

---

## 2. 前置条件

| 项 | 要求 |
|---|---|
| 操作系统 | Ubuntu 22.04 / 24.04，x86_64 |
| 配置 | 2 vCPU / 2 GB 内存 / 20 GB 磁盘起步（按任务量调整） |
| 网络 | 公网 IP；安全组入站 22、80、443；出站 443 可访问 RPC |
| 域名 | 可选；有域名才能签正规 TLS。没有域名可用 SSH 隧道调试 |
| SSH | 有 sudo 权限的账号（脚本默认 `ubuntu`）和私钥 |
| 时钟 | 必须开启 NTP；`targetTs` 按秒发送，时钟偏差直接影响命中 |
| RPC | 至少一个支持所需接口的 HTTPS RPC；建议单独准备链头 RPC |
| Node.js | 18+；一键脚本会安装 Node 20 |

检查时钟：

```bash
timedatectl
# 需要看到 System clock synchronized: yes 和 NTP service: active
sudo timedatectl set-ntp true
```

---

## 3. 目录与文件

部署后服务器上的关键路径：

```text
/opt/sg/
├── server.js
├── admin.html
├── package.json
├── deploy/
├── config/
│   └── keys.example.json
├── keys.json                 # 真实 token，0600，首次部署创建
└── data/
    ├── tasks.json            # 任务库，0600
    └── tasks.json.key        # 回调 secret 加密密钥，0600
```

系统文件：

```text
/etc/systemd/system/sg-relay.service
/etc/nginx/sites-available/sg-relay
/etc/letsencrypt/live/<DOMAIN>/
```

权限建议：

```bash
sudo chown -R sg:sg /opt/sg
sudo chmod 750 /opt/sg /opt/sg/data
sudo chmod 600 /opt/sg/keys.json /opt/sg/data/tasks.json /opt/sg/data/tasks.json.key
```

---

## 4. 一键部署（推荐）

在本地 Mac / Linux 上执行，脚本会打包、上传、安装、启动、配 Nginx、签证书、自检。

```bash
git clone <PRIVATE_REPO_URL> sg-tx-relay
cd sg-tx-relay

./deploy/deploy.sh \
  --host <SERVER_IP> \
  --user ubuntu \
  --key ~/.ssh/<SSH_KEY>.pem \
  --domain <DOMAIN> \
  --admin-ip <ADMIN_IP>
```

参数：

| 参数 | 必填 | 说明 |
|---|---|---|
| `--host` | 是 | 服务器公网 IP 或域名 |
| `--user` | 否 | SSH 用户，默认 `ubuntu` |
| `--key` | 否 | SSH 私钥；不传则用 ssh-agent / 默认密钥 |
| `--domain` | 否 | 域名；不传则只起服务，不配 Nginx |
| `--admin-ip` | 否 | 管理后台允许的出口 IP，强烈建议传 |
| `--rpc` | 否 | RPC 地址，多个用逗号分隔；生产建议显式指定 |
| `--dry-run` | 否 | 只打印将执行的命令，不连服务器 |
| `--no-github` | 否 | 跳过部署前的私有仓库同步 |

脚本做的事：

1. 检查 SSH 连通性。
2. 打包 `server.js`、`admin.html`、`package.json`、`deploy/`、`config/`、`docs/`。
3. 上传到 `/tmp/sg-tx-relay.tgz`。
4. 远端执行 `deploy/server-setup.sh`：装 Node 20、建 `sg` 用户、解压到 `/opt/sg`、写 systemd、起服务、配 Nginx、签证书。
5. 远端 `curl http://127.0.0.1:8900/v1/health` 自检。

说明：

- 脚本是幂等的，可重复执行；升级只覆盖代码，**不会覆盖** `keys.json` 和 `data/`。
- 第一次启动会自动生成管理 token，脚本末尾会打印一次；只打印这一次，立即保存到密码管理器。
- 不带 `--domain` 时，用 SSH 隧道访问：
  ```bash
  ssh -L 8900:127.0.0.1:8900 <user>@<SERVER_IP>
  # 浏览器打开 http://127.0.0.1:8900/admin
  ```
- 脚本会尝试同步私有源码仓库；没有权限或不想同步时加 `--no-github`。

---

## 5. 手动部署

适合不能从本地直连、或需要自己控制每一步的场景。

### 5.1 上传代码

```bash
# 本地打包
tar czf /tmp/sg-tx-relay.tgz \
  --exclude='*.bak*' --exclude='.DS_Store' \
  server.js admin.html package.json deploy config docs

scp /tmp/sg-tx-relay.tgz <user>@<SERVER_IP>:/tmp/
```

### 5.2 建用户和目录

```bash
sudo mkdir -p /opt/sg/data
sudo useradd -r -s /usr/sbin/nologin sg || true
sudo tar xzf /tmp/sg-tx-relay.tgz -C /opt/sg
sudo cp /opt/sg/config/keys.example.json /opt/sg/keys.json
sudo chmod 600 /opt/sg/keys.json
sudo chown -R sg:sg /opt/sg
```

`keys.example.json` 只是格式示例；真实 token 在首次启动后通过管理后台创建，或直接编辑 `keys.json`。

### 5.3 systemd

```ini
[Unit]
Description=SG signed-tx relay
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=sg
Group=sg
WorkingDirectory=/opt/sg
ExecStart=/usr/bin/node /opt/sg/server.js \
  --host 127.0.0.1 --port 8900 \
  --keys-file /opt/sg/keys.json \
  --store /opt/sg/data/tasks.json \
  --rpc <RPC_URL> \
  --head-rpc <HEAD_RPC_URL>
Restart=always
RestartSec=2
Environment=NODE_ENV=production
Environment=TZ=Asia/Singapore
EnvironmentFile=-/etc/sg-relay.env
LimitNOFILE=65535
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/opt/sg

[Install]
WantedBy=multi-user.target
```

```bash
sudo cp deploy/sg-relay.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now sg-relay
```

`/etc/sg-relay.env` 可选，权限设 0600，用来放不适合写进 unit 的配置：

```bash
sudo install -m 600 /dev/null /etc/sg-relay.env
sudo editor /etc/sg-relay.env
```

### 5.4 首次自检

```bash
curl -fsS http://127.0.0.1:8900/v1/health
sudo journalctl -u sg-relay -n 50 --no-pager
```

首次启动日志里会有管理 token，形如 `adm_...`；只出现一次，保存好。

### 5.5 Nginx + TLS

```nginx
server {
    listen 80;
    server_name <DOMAIN>;
    client_max_body_size 4m;

    location ^~ /admin {
        allow <ADMIN_IP>;
        allow 127.0.0.1;
        deny all;
        proxy_pass http://127.0.0.1:8900;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 30s;
    }

    location / {
        proxy_pass http://127.0.0.1:8900;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 30s;
    }
}
```

```bash
sudo ln -sf /etc/nginx/sites-available/sg-relay /etc/nginx/sites-enabled/sg-relay
sudo nginx -t && sudo systemctl reload nginx

sudo apt-get install -y certbot python3-certbot-nginx
sudo certbot --nginx -d <DOMAIN> --redirect
```

签完后确认：

```bash
curl -fsS https://<DOMAIN>/v1/health
curl -s -o /dev/null -w '%{http_code}\n' https://<DOMAIN>/admin
```

管理后台应返回 200（你的出口 IP 在白名单内）或 403（不在）。公网只开 443，80 只做跳转。

---

## 6. 精确模式配置

v2.12.0 的整点精确模式用 `eth_sendRawTransactionConditional` 把交易锁进目标秒 T。开启方式是在 systemd 里加环境变量。

```bash
sudo mkdir -p /etc/systemd/system/sg-relay.service.d
sudo tee /etc/systemd/system/sg-relay.service.d/exact.conf >/dev/null <<'EOF'
[Service]
Environment=SG_EXACT_SECOND=1
Environment=SG_EXACT_START_MS=1200
Environment=SG_EXACT_PRE_T_MS=100
Environment=SG_EXACT_POLL_MS=50
Environment=SG_EXACT_RECEIPT_MS=5000
Environment=SG_HEAD_GATE=1
Environment=SG_FIRE_LEAD_MS=2000
Environment=SG_FIRE_DEADLINE_MS=0
Environment=SG_BLIND_FALLBACK_MS=0
Environment=SG_FIRE_LATE_MS=0
Environment=SG_EMPTY_SLOT_WAIT_MS=0
EOF

sudo systemctl daemon-reload
sudo systemctl restart sg-relay
```

说明：

- `SG_EXACT_START_MS=1200`：T 前 1.2 秒开始尝试提交条件交易。
- `SG_EXACT_PRE_T_MS=100`：T 前 100ms 截止，T 后不再提交；宁可作废，也不落 T+1。
- `SG_EXACT_POLL_MS=50`：条件重试间隔；RPC 延迟低可降到 20，别低于 10。
- `SG_EXACT_RECEIPT_MS=5000`：精确任务只等 5 秒回执，避免拖住 T+1。
- 其余几个 `SG_FIRE_*` / `SG_BLIND_*` 设为 0，是为了确保旧版“补发/盲发”逻辑不会介入。
- 需要 RPC 支持 `eth_sendRawTransactionConditional`；不支持时精确任务会失败，日志里能看到 RPC 返回的错误。

确认已开启：

```bash
curl -fsS http://127.0.0.1:8900/v1/health
# "exact":true
```

---

## 7. 常用配置项

命令行参数与环境变量等价（标 `—` 的只能命令行传）。生产建议把敏感/易变项放 `/etc/sg-relay.env`。

| 参数 | 环境变量 | 默认 | 说明 |
|---|---|---|---|
| `--host` | `SG_HOST` | `127.0.0.1` | 监听地址；不要改成 `0.0.0.0` 直接对公网 |
| `--port` | — | `8900` | 应用端口；仅命令行 |
| `--keys-file` | `SG_KEYS_FILE` | 空 | 客户 token 文件；生产必须显式指定 |
| `--store` | — | `./tasks.json` | 任务库路径；仅命令行 |
| `--rpc` | — | 脚本内置 | RPC 列表，逗号分隔；仅命令行 |
| `--head-rpc` | `SG_HEAD_RPC` | 同 `--rpc` | 链头专用 RPC，隔离 50ms 轮询 |
| `--exact-second` | `SG_EXACT_SECOND` | 关 | 开启整点精确模式 |
| `--exact-start-ms` | `SG_EXACT_START_MS` | `1200` | T 前开始提交的毫秒数 |
| `--exact-pre-t-ms` | `SG_EXACT_PRE_T_MS` | `100` | T 前截止毫秒数 |
| `--exact-poll-ms` | `SG_EXACT_POLL_MS` | `50` | 条件重试间隔 |
| `--exact-receipt-ms` | `SG_EXACT_RECEIPT_MS` | `5000` | 精确任务回执窗口 |
| `--receipt-target-ms` | `SG_RECEIPT_TARGET_MS` | `180000` | 普通定时任务回执窗口 |
| `--receipt-late-ms` | `SG_RECEIPT_LATE_MS` | `900000` | 迟到对账窗口 |
| `--confirmations` | `SG_CONFIRMATIONS` | `1` | 回执确认深度；生产建议 12 |
| `--rate-limit` | `SG_RATE_LIMIT` | `500` | 每租户每秒请求数；0 关闭 |
| `--max-tasks` | `SG_MAX_TASKS` | `200000` | 任务总量上限；0 不限制 |
| `--raw-retention-ms` | `SG_RAW_RETENTION_MS` | `3600000` | 终态任务 raw 保留时长 |
| `--allow-private-targets` | `SG_ALLOW_PRIVATE_TARGETS` | 关 | 允许回环/私网回调；仅受控测试用 |
| `--allow-anon` | — | 关 | 允许无 token；仅命令行，生产禁止 |
| `--max-body` | — | `4000000` | 请求体字节上限；仅命令行 |

管理 token 不要通过命令行传（会出现在 `ps` 里）。用 `/etc/sg-relay.env` 的 `SG_ADMIN_TOKEN`，或走管理后台重置流程。

---

## 8. Token 与数据

### 8.1 两套 token

- **客户 token**：`Authorization: Bearer sk_...`，按租户隔离；存在 `keys.json` 的 `keys` 数组。
- **管理 token**：`adm_...`，只以 scrypt 哈希存在 `keys.json` 的 `adminTokenHash`，不落明文。

首次启动若没有管理 token，会自动生成并在日志打印一次：

```bash
sudo journalctl -u sg-relay | grep -o 'adm_[0-9a-f]*' | tail -1
```

创建客户 key：登录 `/admin`，填客户名、备注、来源域名、有效期；或者编辑 `keys.json` 后重启。删除 key 会先撤销该租户所有未广播任务；同名重建不会继承旧数据。

### 8.2 数据文件

- `keys.json`：权限 0600；内含客户 token 明文（便于后台展示），泄露等于客户 key 泄露。
- `data/tasks.json`：任务库，0600；回调 secret 用 AES-256-GCM 加密，密钥在 `data/tasks.json.key`。
- `data/tasks.json.key`：0600；**丢失后旧任务里的 callback secret 无法解密**，必须和 `tasks.json` 一起备份。

---

## 9. 升级、回滚、备份

### 9.1 升级

```bash
# 本地
git pull
./deploy/deploy.sh \
  --host <SERVER_IP> --user ubuntu --key ~/.ssh/<SSH_KEY>.pem \
  --domain <DOMAIN> --admin-ip <ADMIN_IP>
```

脚本会覆盖代码并重启服务，保留 `keys.json` 和 `data/`。升级后：

```bash
curl -fsS https://<DOMAIN>/v1/health
sudo journalctl -u sg-relay -n 50 --no-pager
```

### 9.2 回滚

保留上一个版本的代码包（`/tmp/sg-tx-relay.tgz` 或本地 tar）。回滚只换代码，不动数据：

```bash
sudo systemctl stop sg-relay
sudo tar xzf /tmp/sg-tx-relay.previous.tgz -C /opt/sg
sudo chown -R sg:sg /opt/sg
sudo systemctl start sg-relay
curl -fsS http://127.0.0.1:8900/v1/health
```

如果新版本改过数据格式，先恢复对应版本的 `data/` 备份，再启动。

### 9.3 备份

建议每天备份，至少保留 7 天；备份文件加密后放另一台机器/对象存储。

```bash
sudo systemctl stop sg-relay
sudo tar czf /root/sg-backup-$(date +%F-%H%M).tgz \
  /opt/sg/keys.json /opt/sg/data
sudo systemctl start sg-relay
```

恢复：

```bash
sudo systemctl stop sg-relay
sudo tar xzf /root/sg-backup-YYYY-MM-DD-HHMM.tgz -C /
sudo chown -R sg:sg /opt/sg
sudo chmod 600 /opt/sg/keys.json /opt/sg/data/tasks.json /opt/sg/data/tasks.json.key
sudo systemctl start sg-relay
```

不要把 `keys.json`、`data/`、`*.pem`、`.env` 提交到 Git。

---

## 10. 监控与日常检查

```bash
# 健康
curl -fsS http://127.0.0.1:8900/v1/health

# 服务状态
systemctl status sg-relay --no-pager

# 实时日志
journalctl -u sg-relay -f

# 最近 100 行
journalctl -u sg-relay -n 100 --no-pager

# 时钟
timedatectl

# 磁盘
df -h /opt/sg
du -sh /opt/sg/data
```

健康检查返回示例：

```json
{"ok":true,"v":2,"tasks":18,"tenants":3,"dryRun":false,"exact":true}
```

关注：

- `ok` 必须为 `true`。
- `exact` 应为 `true`（如果开了精确模式）。
- `tasks` 持续增长但磁盘吃紧时，检查 `--raw-retention-ms` 和任务量，必要时扩容/归档。
- 日志里出现 RPC 超时、`conditional` 错误、回调失败，按第 12 节排查。

RPC 质量对比（在服务器上跑）：

```bash
node tools/rpc-bench.js <RPC_URL> --samples 30 --burst 50
```

---

## 11. 安全清单

部署完成后逐项确认：

- [ ] 应用只监听 `127.0.0.1:8900`，公网只开 443。
- [ ] `keys.json`、`data/*` 权限 0600，目录 0750，属主 `sg:sg`。
- [ ] 管理后台走 HTTPS，并配置 `--admin-ip` 白名单；没有固定出口 IP 时至少用 VPN。
- [ ] 不使用 `--allow-anon`；不使用 `--allow-private-targets`（除非受控测试）。
- [ ] 管理 token 不写进前端、URL、Git、聊天记录；只存密码管理器。
- [ ] 每个客户一个 key；离职/停用先删 key，确认该租户未广播任务被撤销。
- [ ] 备份包含 `keys.json`、`data/tasks.json`、`data/tasks.json.key`，且加密存放。
- [ ] NTP 正常；`timedatectl` 显示 synchronized。
- [ ] 安全组只放 22/80/443；SSH 只允许自己的 IP。
- [ ] 定期 `apt update && apt upgrade`，关注 Node/nginx/certbot 安全更新。
- [ ] 证书到期前续期；`certbot renew --dry-run` 定期演练。

---

## 12. 故障排查

| 现象 | 先查 | 处理 |
|---|---|---|
| `curl 127.0.0.1:8900/v1/health` 失败 | `systemctl status sg-relay`、`journalctl -n 100` | 看端口占用、权限、`keys.json` 解析错误 |
| 浏览器 502 | `ss -ltnp` + `grep 8900`、Nginx error log | 服务没起、端口不对、Nginx upstream 配错 |
| 401 | 请求头是否 `Authorization: Bearer sk_...` | token 错/被删/租户不存在；管理 token 不能当客户 token |
| `/admin` 403 | `--admin-ip` 与出口 IP 是否一致 | 改白名单；确认 Nginx 传了 `X-Real-IP` |
| `/admin` 打不开但健康正常 | Nginx 是否监听 443、证书是否有效 | `nginx -t`、`certbot certificates` |
| 精确任务全部 `missed` | health 的 `exact`、NTP、RPC 是否支持 conditional | 看日志里的 RPC 错误；校时；换支持的 RPC |
| 任务一直 `pending` | `missReason`、`lastHeadTs`、`targetBlockSeen` | 链头/RPC 卡住；查 RPC、时钟、目标块 |
| 回调一直失败 | 回调 URL 是否公网可达、签名头 | 对端 2xx 才算成功；检查 HMAC 和 5 分钟窗口 |
| 磁盘满 | `du -sh /opt/sg/data`、任务量 | 扩容；调低 raw 保留；归档旧任务，不要直接删 live 文件 |
| `keys.json` 解析失败 | 文件是否被手工改坏 | 恢复备份；停止服务后再改 |
| `tasks.json.key` 丢失 | 是否有备份 | 恢复备份；不要重新生成后继续用旧任务库 |
| 证书签不下来 | DNS 是否指向本机、80 端口是否放行 | 修 DNS/安全组后重跑 `certbot --nginx -d <DOMAIN> --redirect` |

---

## 13. 可选：没有域名时的临时入口

没有域名时，可以用 Tailscale Funnel 临时拿到公网 HTTPS 地址。它会把 `/admin` 也暴露到公网，只适合临时联调，不建议长期生产使用。

```bash
sudo tailscale up --hostname <NODE_NAME> --ssh
sudo tailscale funnel --bg http://127.0.0.1:8900
tailscale funnel status
```

地址形如 `https://<NODE_NAME>.<TAILNET>.ts.net`。正式环境仍建议用域名 + Nginx + 管理 IP 白名单。

---

## 14. 版本

- v2.12.0：整点精确模式（`eth_sendRawTransactionConditional`），严格 T 前截止，晚块作废；新增 `voided` / `voidReason` / `conditionalAcceptedOffsetMs`。
- 客户侧字段与状态机见 [客户开发接入文档](customer-integration-v2.12.0.md)。

---

## 15. 脱敏说明

本文所有 `relay.example.com`、`<SERVER_IP>`、`<DOMAIN>`、`<RPC_URL>`、`<HEAD_RPC_URL>`、`<ADMIN_IP>`、`<SSH_KEY>`、`<PRIVATE_REPO_URL>` 均为占位符，不包含真实服务器地址、域名、token 或私钥。
