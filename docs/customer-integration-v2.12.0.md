# SG 中继 · 客户开发接入文档

**服务版本：2.12.0　|　协议版本：v2　|　更新：2026-12-11**

> 本文按 2.12.0 线上行为编写，适用于需要把**已签名交易**在指定时间发到链上的后端系统。
> 当前线上已开启**整点精确模式**：`GET /v1/health` 返回 `"exact": true`。第 6 节是本文最重要的部分，上线前必须读完。

---

## 0. 对接信息

| 项目 | 值 |
| --- | --- |
| 服务地址 | `https://relay.example.com` |
| 链 ID | `6714` |
| 鉴权方式 | `Authorization: Bearer <token>`（token 单独发放，不要放前端） |
| 健康检查 | `GET /v1/health`（不需要鉴权） |
| 提交任务 | `POST /v1/tasks` |
| 查询任务 | `GET /v1/tasks/{taskId}` |
| 当前模式 | 整点精确模式（`exact=true`） |
| 协议版本 | `v2` |
| 服务版本 | `2.12.0` |

> 注意：`x-token` 请求头**不能用于鉴权**，请只使用 `Authorization: Bearer`。
> 生产环境只开放 443（HTTPS）。浏览器直连默认会被 CORS 拦截，接入方式见 3.4。

---

## 1. 一分钟理解

```text
你的后端                         SG 中继                         RPC / 链
   │                              │                              │
   │  1. 本地签名交易              │                              │
   │  2. POST /v1/tasks ─────────▶│  3. 定时/条件广播 ──────────▶│
   │                              │  4. 跟踪回执                  │
   │  5. GET /v1/tasks/{id} ◀─────│                              │
   │     或 callback ◀────────────│                              │
```

你方负责：构造交易、管理私钥、决定 nonce、签名、业务对账。

SG 中继负责：按你方指定的时间广播、跟踪回执、把结果如实告诉你方。

**它不是**：钱包、签名服务、交易构造器，也不是“保证一定上链”的托管方。

四条边界，先记住：

1. 只接收**已经签好名**的 raw 交易，不接触私钥。
2. 不代签、不构造交易、不修改交易内容。
3. raw 交易本身就是**广播授权**，谁拿到都能广播；请按敏感数据处理。
4. 广播成功不等于业务成功；最终以链上回执和你方的成功判定为准。

---

## 2. 接入前准备

- [ ] 已拿到服务地址和 Bearer token（token 按环境单独发放）。
- [ ] 账户私钥由你方自管，服务方不保存私钥。
- [ ] 能构造并签名 EVM 交易：legacy 或 EIP-1559 均可，`chainId = 6714`。
- [ ] 能访问服务地址的 443 端口（出站 HTTPS）。
- [ ] 已决定 nonce 的获取方式：用 `GET /v1/nonces`，或你方自己维护。
- [ ] 如需回调，已准备一个公网可访问的 HTTPS 地址（不能是内网、回环或带账号密码的 URL）。
- [ ] 已阅读第 6 节的时间语义，特别是“晚块也算成功回执、但业务必须按作废处理”。

---

## 3. 鉴权与连通性

### 3.1 鉴权

每个业务请求都带：

```http
Authorization: Bearer <token>
Content-Type: application/json
```

说明：

- token 绑定一个租户（tenant）；你方只能看到自己租户的任务。
- token 无效或过期返回 `401 {"ok":false,"error":"unauthorized"}`。
- 访问别人的任务返回 `404 task not found`，不会泄露任务是否存在。
- token 只放后端，不要写进前端代码、日志或截图。

### 3.2 健康检查

```bash
curl -s https://relay.example.com/v1/health
```

返回示例：

```json
{
  "ok": true,
  "v": 2,
  "tasks": 18,
  "tenants": 3,
  "dryRun": false,
  "exact": true
}
```

`exact: true` 表示当前服务处于整点精确模式。若你方拿到的环境返回 `false`，请以服务方通知为准，不要套用第 6.1 节。

### 3.3 租户隔离

- 任务按 token 所属租户隔离，查询、撤单、列表都只能操作自己的任务。
- 回调只会发给你方提交任务时填写的 URL。
- 同一租户内的任务可以共享 nonce 视图，但不要跨租户复用 token。

### 3.4 浏览器直连（不推荐）

CORS 默认不放开。确实需要浏览器直连时：

1. 把页面的 `Origin`（例如 `https://app.example.com`）报备给服务方登记；
2. 浏览器请求只允许 `Authorization` / `Content-Type` 等必要请求头；
3. 仍然不要把长期 token 放前端。浏览器直连只适合内部工具或临时联调。

---

## 4. 五分钟跑通

以下命令用环境变量，避免把 token 写进历史记录：

```bash
export SG_BASE="https://relay.example.com"
export SG_KEY="<你的 token>"
```

### 4.1 健康检查

```bash
curl -s "$SG_BASE/v1/health"
```

### 4.2 查 nonce（可选，但推荐）

```bash
curl -s -H "Authorization: Bearer $SG_KEY" \
  "$SG_BASE/v1/nonces?from=0xYourAddress&count=3"
```

返回里的 `next` 就是建议使用的下一个 nonce。

### 4.3 提交一笔任务

把 `raw` 换成你方签名后的真实交易；`targetTs` 取未来 10 秒：

```bash
TARGET=$(( $(date +%s) + 10 ))

curl -s -X POST "$SG_BASE/v1/tasks" \
  -H "Authorization: Bearer $SG_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "idempotencyKey": "demo-20261211-0001",
    "targetTs": '"$TARGET"',
    "items": [
      {
        "ref": "w1",
        "raw": "0x02f8...你的已签名交易...",
        "from": "0xYourAddress",
        "nonce": 42
      }
    ]
  }'
```

成功返回：

```json
{
  "ok": true,
  "taskId": "t_1796788800123_a1b2c3d4e5f6a7b8c9d0e1f2",
  "accepted": 1,
  "scheduledAt": 1796788810,
  "expiresAt": 1796788930
}
```

### 4.4 查询结果

```bash
curl -s -H "Authorization: Bearer $SG_KEY" \
  "$SG_BASE/v1/tasks/t_1796788800123_a1b2c3d4e5f6a7b8c9d0e1f2"
```

轮询到 `status` 进入终态（见 7.2），再按 7.4 的规则判定成功。

> 提交时机：至少提前 3 秒，建议提前 5–10 秒。整点精确模式下，服务端从 `T-1.2s` 才开始尝试条件广播，晚交大概率直接作废。

---

## 5. 提交任务：`POST /v1/tasks`

### 5.1 完整请求示例

```json
{
  "idempotencyKey": "order-20261211-0001",
  "targetTs": 1796788810,
  "expiresAt": 1796788930,
  "items": [
    {
      "ref": "w1",
      "raw": "0x02f8...",
      "from": "0x1111111111111111111111111111111111111111",
      "nonce": 42,
      "maxAttempts": 2
    },
    {
      "ref": "w2",
      "raw": "0x02f8...",
      "from": "0x1111111111111111111111111111111111111111",
      "nonce": 43
    }
  ],
  "callback": {
    "url": "https://your-app.example.com/sg/callback",
    "secret": "建议至少 16 位的随机字符串"
  },
  "meta": {
    "orderId": "ORDER-20261211-0001"
  }
}
```

### 5.2 字段说明

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `idempotencyKey` | 是 | 幂等键，同一租户内唯一；重试必须复用同一个 key。 |
| `targetTs` | 二选一 | 目标**链上时间**，整数 Unix 秒。与 `notBefore` 至少给一个。 |
| `notBefore` | 二选一 | 墙钟下限，整数 Unix 秒；到点后才发送，最多提前 300ms。 |
| `expiresAt` | 否 | 过期时间，整数 Unix 秒；默认“触发时间 + 120s”，最长“触发时间 + 3600s”。 |
| `items` | 是 | 交易数组，1–100 笔。 |
| `items[].ref` | 否 | 任务内唯一标识，不填默认 `i0`、`i1`……；撤单和回调用它定位。 |
| `items[].raw` | 是 | 已签名交易，`0x` 开头十六进制，至少 10 字节。 |
| `items[].from` | 建议 | 发送账户地址；填了才能做发送前 nonce 预检。 |
| `items[].nonce` | 否 | 不填则从 raw 解析；显式填写便于 nonce 冲突预检。 |
| `items[].maxAttempts` | 否 | 发送尝试次数，1–5，默认 2。 |
| `items[].allowReplace` | 否 | 默认 false；true 表示允许跳过 nonce 冲突守卫，慎用。 |
| `chain.rpc` | 否 | 自定义 RPC 列表，最多 8 个公网 http(s) 地址；不填用服务方默认。 |
| `callback.url` | 否 | 终态回调地址，必须是公网 http(s)。 |
| `callback.secret` | 否 | 回调签名密钥；服务端加密存储，不会回显。 |
| `meta` | 否 | 自定义 JSON，原样带到任务详情和回调，便于对账。 |

补充：

- `chain.rpc` 只使用 `chain.rpc` 数组；`chain.name`、`chain.chainId` 仅用于你方自描述，服务端不读取。
- `from` 也可以放在 body 顶层或 `meta.from`，但推荐写在每笔 `items[].from`，语义最清楚。
- `targetTs` 用**链上时间口径**，不是时区时间。服务端墙钟只用于接收校验。

### 5.3 成功响应

```json
{
  "ok": true,
  "taskId": "t_1796788800123_a1b2c3d4e5f6a7b8c9d0e1f2",
  "accepted": 2,
  "scheduledAt": 1796788810,
  "expiresAt": 1796788930
}
```

- `accepted` 是本次接收的笔数，不代表已发送。
- `scheduledAt` 是触发时间：有 `targetTs` 时取 `targetTs`，否则取 `notBefore`。
- 重复提交且幂等命中时，返回原任务，并带 `"dup": true`。

### 5.4 幂等规则

服务端对同一租户的 `idempotencyKey` 做指纹比对，指纹只包含：

- `targetTs`、`notBefore`、`expiresAt`
- `items[].ref`（未填时按空串参与）
- `items[].raw`
- `meta`

指纹相同：返回原任务，不重复创建、不重复广播。

指纹不同：`409 {"ok":false,"error":"idempotency_conflict"}`。

三个容易踩的坑：

1. **重试必须发完全相同的请求体**。第一次省略 `expiresAt`、重试时补上默认值，指纹会变，直接 409。
2. **第一次省略 `ref`、重试时显式写 `i0`**，指纹也会变。建议每次都显式写 `ref` 和 `expiresAt`。
3. `callback` 和 `chain.rpc` **不参与指纹**。用同一个 key 重提不会更新回调地址或 RPC；要改只能换新 key。

### 5.5 参数校验（400）

常见 400 错误：

| 错误信息 | 原因 |
| --- | --- |
| `idempotencyKey required` | 没传幂等键。 |
| `targetTs 或 notBefore 至少给一个` | 两个都没传。 |
| `targetTs/notBefore 必须是正整数秒` | 传了小数、字符串或 0。 |
| `触发时间已经过去（服务器时钟）` | 触发时间早于服务器当前时间 60 秒以上。 |
| `expiresAt 必须是正整数秒` | 过期时间不是正整数。 |
| `expiresAt 必须晚于触发时间` | 过期时间不晚于触发时间。 |
| `items required` | 没传或传了空数组。 |
| `items 最多 100 笔` | 单任务超过 100 笔。 |
| `items[i].raw 不是 0x 十六进制` | raw 格式不对，或长度不足。 |
| `ref 重复：w1` | 同一任务里 `ref` 重复。 |
| `items[i].maxAttempts 必须是 1-5 的整数` | 尝试次数越界。 |
| `callback.url 必须是 http(s)` | 回调地址协议不对。 |
| `chain.rpc 不合法` | 自定义 RPC 不是 http(s)。 |
| `chain.rpc 不允许或不可达` | RPC 是私网、回环、带凭据，或 DNS 不可达。 |
| `from 必须是 0x 地址` | 查询 nonce 时地址格式不对。 |
| `body 超过 4000000 字节` | 请求体过大。 |
| `bad json` | 请求体不是合法 JSON。 |

> `targetTs` 比当前时间早 60 秒以内仍可能被接收，但通常已经错过发送窗口，结果会是 `missed`。不要靠这个“补救”。

### 5.6 409：nonce 冲突

提交前，服务端会在你方给了 `from` + `nonce` 时做一次 nonce 预检。命中冲突返回 409，不会创建任务、不会广播。

**nonce 太低**（链上已用过）：

```json
{
  "ok": false,
  "code": "nonce_too_low",
  "error": "nonce 41 低于链上 latest 43",
  "conflicts": [
    {
      "ref": "w1",
      "from": "0x1111111111111111111111111111111111111111",
      "nonce": 41,
      "code": "nonce_too_low",
      "message": "nonce 41 低于链上 latest 43",
      "latest": 43
    }
  ],
  "suggestedNonce": 43,
  "hint": "该 nonce 已被本服务的在途/迟到交易或 txpool 占用；请用 suggestedNonce 重新签名，或等待原交易回执。确需替换请带 items[].allowReplace=true 并提高 gasPrice。"
}
```

**nonce 被占用**（本服务在途交易或 txpool 里同 nonce 的另一笔交易）：

```json
{
  "ok": false,
  "code": "nonce_reserved",
  "error": "nonce 42 已被本服务 sent 的交易占用",
  "conflicts": [
    {
      "ref": "w1",
      "from": "0x1111111111111111111111111111111111111111",
      "nonce": 42,
      "code": "nonce_reserved",
      "message": "nonce 42 已被本服务 sent 的交易占用",
      "existingTxHash": "0xabc...",
      "existingStatus": "sent",
      "existingTaskId": "t_1796788700000_1234567890abcdef12345678"
    }
  ],
  "suggestedNonce": 43,
  "hint": "该 nonce 已被本服务的在途/迟到交易或 txpool 占用；请用 suggestedNonce 重新签名，或等待原交易回执。确需替换请带上 items[].allowReplace=true 并提高 gasPrice。"
}
```

处理方式：

1. 用返回的 `suggestedNonce` 重新签名，并换一个新的 `idempotencyKey` 后重提。
2. 只有明确要替换同 nonce 的旧交易时，才用 `allowReplace: true`，并提高 gas 价格；替换有失败风险。
3. 不要用同一个 raw 反复重试同一个 nonce，节点会返回 already known。

### 5.7 提交时机

- 普通发送（只有 `notBefore`）：提前 1–2 秒即可。
- 整点精确模式（有 `targetTs`）：**至少提前 3 秒，建议 5–10 秒**。
- 服务端在 `T-1.2s` 才开始条件广播，`T-0.1s` 截止；晚于 `T-0.1s` 提交基本必然 `missed`。
- 提交晚于 `T` 也不会报错（只要不超过 60 秒），但结果一定是错过，不要这样做。

---

## 6. 时间语义（最重要）

### 6.1 `targetTs`：整点精确模式

当前线上 `exact=true`，所有带 `targetTs` 的任务都走整点精确模式。

**服务端做什么：**

- 在 `T-1.2s` 左右开始，向 RPC 发送**条件交易**：
  - `timestampMin = T - 1`
  - `timestampMax = T`
- 最多尝试 3 轮，每轮最多 4 个 RPC，单次 RPC 超时 800ms；
- 到 `T-0.1s` 停止提交；`T` 之后不再提交，**绝不退化成无条件交易**。

**什么叫命中：**

只有回执区块的链上时间戳满足 `blockTs === targetTs`，才算 `hit: "hit"`。

- `blockTs > targetTs`：`hit: "late"`，晚了一个块或更多；
- `blockTs < targetTs`：`hit: "early"`，正常不应出现；
- 拿不到区块时间：`hit: "unknown"`，需要你方用 txHash 去链上核对。

**四种结果，必须分清：**

| 情况 | 单笔状态 | `voided` | 业务含义 |
| --- | --- | --- | --- |
| 条件在截止前被接受，回执落在 T 块 | `success` | false | 真正命中，可按成功处理。 |
| 条件没在截止前被接受（父块 T-1 未封、RPC 不支持、网络问题） | `missed` | true | 交易没有发出，需要重新签名。 |
| 条件已接受，但 5 秒内没查到回执 | 先 `missed` | true | 先按作废处理；15 分钟内若查到会修正。 |
| 已接受，回执落在 T+1 或更晚 | `success` + `hit: late` | true | **上链了，但业务必须按作废处理。** |

**5 秒后对账：**

- 服务端会在 15 分钟内继续查这笔交易；
- 若回执其实落在 T 块：自动改回 `success`、`hit: hit`、`voided: false`，任务可回到 `done`，并补一次回调；
- 若回执落在 T+1 或更晚：保持 `success` + `hit: late` + `voided: true`，任务不会算 `done`。

**空槽：**

目标秒没有出块时，条件交易不可能命中，结果同样是 `missed` + `voided`。

**部分接受：**

一个任务多笔交易时，可能一部分被接受、一部分没被接受。已接受的继续等回执；未接受的标 `missed` + `voided`；整单 `voided: true`，`voidReason: "partial_not_accepted"`。

**必须知道的风险：**

`timestampMax` 只在 RPC 接收条件交易时校验，出块阶段不强制。也就是说，**已经被接受的交易仍然可能落到 T+1**。服务端会用 `hit: late` + `voided: true` 如实标记，但无法阻止它上链。

如果业务要求“晚一个块绝对不能执行”，必须在合约里加链上约束，例如把目标时间作为参数传入并 `require(block.timestamp == targetTs)`。不要只依赖中继的 `voided` 标记。

### 6.2 `notBefore`：不早于某时刻

- 只用墙钟，不受整点模式约束。
- 到点后广播，最多提前 300ms（`notBefore*1000 - 300` 开始就绪）。
- 不保证落在某个块，也不保证一定成功；失败按普通发送逻辑重试/对账。
- 没有“错过窗口”的 `missed`；晚发没有副作用，过期由 `expiresAt` 控制。

适合：空投、批量转账、不想早于某个时间点，但不要求精确到秒的场景。

### 6.3 两个都给

`targetTs` 决定触发和精确窗口；`notBefore` 只作为墙钟下限。两者同时给时，以 `targetTs` 的整点逻辑为主。

### 6.4 `expiresAt` 与过期

- 默认：触发时间 + 120 秒；
- 上限：触发时间 + 3600 秒；
- 到点仍未发出：任务 `expired`；
- 有 `targetTs` 的任务通常会更早进入 `missed`，不会等到 `expiresAt`。

### 6.5 `missed` 的判定

有 `targetTs` 的任务，满足任一条件即 `missed`：

- 链头时间已经 `>= targetTs`；
- 当前时间超过 `targetTs + 3 秒`（普通模式）；
- 整点精确模式下，`T-0.1s` 前条件交易还没被接受。

`missed` 不会自动补发。要重发必须重新签名，并换新的 `idempotencyKey`；同一个 key 换请求体会返回 409。

### 6.6 四个最常见的误判

1. **“我提交了，为什么没上链？”** 多半是提交太晚，服务端还没来得及在 `T-0.1s` 前把条件交易送进 RPC。
2. **“为什么 accepted 了还 voided？”** 条件交易被 RPC 接受，不代表它一定进 T 块；父块晚到、出块延迟都会导致晚块。
3. **“为什么 5 秒后显示 missed，过一会又 success？”** 服务端先按 5 秒窗口判 missed，15 分钟内查到回执会修正；以最后一次查询/回调为准。
4. **“success 了为什么业务失败？”** 看 `hit` 和 `voided`。`success + hit: late + voided: true` 是上链了但作废，不能算成功。

### 6.7 给业务的建议

- 成功判定统一用 7.4 的规则，不要只看 `status === "success"`。
- 对 `voided: true` 的交易，链上可能已经发生，业务侧要有补偿/回滚或人工核对流程。
- 关键业务在合约层加时间约束，中继只能尽力而为，不能替代合约保证。
- 不要把 `targetTs` 设得太近；给签名、网络、服务端预热门槛留足时间。

---

## 7. 查询与状态

### 7.1 查询接口

| 接口 | 用途 |
| --- | --- |
| `GET /v1/tasks?limit=50&status=done` | 列出本租户任务，按创建时间倒序；`limit` 最大 200。 |
| `GET /v1/tasks/{taskId}` | 任务详情，含每笔状态、区块、`hit`、`voided` 等。 |
| `GET /v1/tasks/{taskId}?raw=1` | 同上，额外返回每笔 raw（敏感，慎用）。 |
| `GET /v1/nonces?from=0x...&count=16` | 查询地址的 nonce 视图，签名前使用；`count` 默认 16，最大 64。 |

### 7.2 任务状态

| 状态 | 含义 |
| --- | --- |
| `pending` | 已受理，未到触发时间，或还没开始发送。 |
| `running` | 已触发，正在发送/跟踪回执。 |
| `done` | 全部成功，且没有 `voided`。 |
| `partial` | 部分成功，部分失败/作废。 |
| `failed` | 全部失败或全部作废（含晚块 `success + voided`）。 |
| `expired` | 到 `expiresAt` 仍未发出。 |
| `cancelled` | 全部撤单。 |
| `missed` | 目标窗口内没有发出。 |
| `unknown` | 节点说交易已知，但没有回执，需要人工核对。 |

终态：`done`、`partial`、`failed`、`expired`、`cancelled`、`missed`、`unknown`。

> `unknown` 是终态，但 15 分钟内仍可能被迟到对账修正。拿到 `unknown` 后，建议继续查一段时间或用 txHash/from+nonce 去链上核对。

### 7.3 单笔状态

| 状态 | 含义 | 是否终态 |
| --- | --- | --- |
| `pending` | 等待发送。 | 否 |
| `sent` | 节点已接收，等待回执。 | 否 |
| `success` | 回执 `status = 1`。 | 是 |
| `reverted` | 回执 `status = 0`，nonce 已消耗。 | 是 |
| `dropped` | 回执窗口内没查到，且不在 txpool。 | 是（可被迟到对账修正） |
| `unknown` | 节点说已知，但没有回执。 | 是（需核对） |
| `stuck_nonce_gap` | 在 txpool 被前序 nonce 卡住。 | 否，15 分钟内会升级 |
| `failed` | 发送失败，或 nonce 被其他交易消费。 | 是 |
| `expired` | 任务过期，未发送。 | 是 |
| `cancelled` | 已撤单。 | 是 |
| `missed` | 没有发出，需要重新签名。 | 是 |

补充：

- `success` 只代表链上执行成功，不代表“落在目标秒”。必须结合 `hit` 和 `voided` 判断。
- `reverted` 的 nonce 已经被消耗，不能再用同一个 nonce 重发。
- `dropped` 不代表一定失败，15 分钟内可能被迟到对账改成 `success`。
- `stuck_nonce_gap` 不是终态；补上前序 nonce 或等前序交易确认后会继续推进。

### 7.4 成功判定（请照抄这段逻辑）

```js
function itemOk(task, it) {
  if (it.status !== 'success') return false;
  if (it.voided === true) return false;
  if (task.targetTs && it.hit !== 'hit') return false;
  return true;
}
```

解释：

- 有 `targetTs` 时，必须 `hit === "hit"`；
- `voided: true` 一律不算成功；
- 没有 `targetTs` 的普通任务，只看 `status === "success"` 且未 `voided`。

### 7.5 任务详情示例（节选）

```json
{
  "ok": true,
  "taskId": "t_1796788800123_a1b2c3d4e5f6a7b8c9d0e1f2",
  "status": "failed",
  "targetTs": 1796788810,
  "notBefore": null,
  "expiresAt": 1796788930,
  "exactSecond": true,
  "voided": true,
  "voidReason": "not_included_at_target",
  "missReason": "not_included_at_target",
  "counts": { "total": 1, "success": 1, "failed": 0, "missed": 0, "pending": 0 },
  "items": [
    {
      "ref": "w1",
      "status": "success",
      "from": "0x1111111111111111111111111111111111111111",
      "nonce": 42,
      "txHash": "0xabc...",
      "block": 12345678,
      "blockTs": 1796788811,
      "hit": "late",
      "late": true,
      "voided": true,
      "voidReason": "included_late",
      "attempts": 1
    }
  ]
}
```

> 这个例子里单笔是 `success`，任务却是 `failed`：因为 `hit: late`、`voided: true`，整单按作废处理。不要用单笔 `success` 反推任务成功，统一按 7.4 判定。

### 7.6 轮询建议

- 提交后每 500ms–1s 查一次；
- 任务进入终态后停止高频轮询；
- 对 `dropped`、`unknown`、`stuck_nonce_gap`，建议继续查 15 分钟，或直接用 txHash 去链上核对；
- 有回调时，回调是主通道，轮询只做兜底；
- 不要用 `sent` 当作成功，也不要因为 5 秒没回执就立即重发。

### 7.7 对账

推荐顺序：

1. 先看 `items[].txHash`，用 txHash 查链上回执；
2. 没有 txHash 时，用 `from + nonce` 查链上是否已被消费；
3. 如果 nonce 被其他交易消费，`nonceConsumedBy` 会给出线索；
4. 需要重签时，用 `suggestedNonce` 作为参考，但最终以链上 `latest` 和 txpool 为准。

### 7.8 排查字段

| 字段 | 用途 |
| --- | --- |
| `missReason` | 为什么没发出：父块晚、空槽、nonce 断档、条件未接受等。 |
| `voidReason` | 为什么作废：条件未就绪、截止前未接受、5 秒无回执、晚块等。 |
| `hit` / `late` / `blockDelta` | 实际落在哪个块，相对目标晚几个块。 |
| `conditionalAcceptedOffsetMs` | 条件交易被受理的时间相对 T 的偏移（负数=提前，正数=已过 T）。 |
| `lastHeadTs` / `lastHeadLagMs` | 最后一次看到的链头时间和滞后。 |
| `gateOpenMs` / `gateCloseMs` | 条件窗口的起止时间。 |
| `targetBlockSeen` | 是否已经看到目标块。 |
| `emptySlot` | 目标秒是否为空槽。 |
| `attempts` / `attemptLog` | 发送尝试次数和最近错误。 |
| `nonceConsumedBy` | nonce 被哪笔交易消费。 |
| `suggestedNonce` | 建议重签的 nonce。 |

---

## 8. 撤单：`POST /v1/tasks/{taskId}/cancel`

### 8.1 请求

撤全部未发送的项（body 可以为 `{}` 或省略）：

```bash
curl -s -X POST "$SG_BASE/v1/tasks/t_1796788800123_a1b2c3d4e5f6a7b8c9d0e1f2/cancel" \
  -H "Authorization: Bearer $SG_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

只撤指定项：

```json
{ "refs": ["w2", "w3"] }
```

注意：`refs` 为空数组会返回 400 `refs 不能为空数组`；要撤全部，请省略 body 或传 `{}`。

### 8.2 响应

```json
{
  "ok": true,
  "taskId": "t_1796788800123_a1b2c3d4e5f6a7b8c9d0e1f2",
  "status": "cancelled",
  "cancelled": ["w2", "w3"],
  "skipped": [
    { "ref": "w1", "reason": "already_sent", "txHash": "0xabc..." }
  ]
}
```

`skipped.reason` 可能的值：

- `already_sent`：已经广播；
- `in_flight`：正在发送；
- `already_cancelled`：已经撤过；
- `expired`：已过期；
- `missed`：已错过窗口。

### 8.3 限制

- 只能撤**还没广播**的项；已广播或在途的交易撤不回。
- 整点精确模式下可撤窗口很短（大约 `T-1.2s` 之前）；一旦开始条件广播，基本撤不掉。
- 全部撤完后任务状态为 `cancelled`，并触发回调。
- 别人的任务返回 404。

---

## 9. 回调

### 9.1 触发时机

任务进入终态时，服务端向你提交的 `callback.url` 发 `POST`。同一任务可能收到多次回调（迟到对账会补发），业务侧必须按 `taskId` 幂等。

### 9.2 回调体

```json
{
  "event": "task.finished",
  "v": 2,
  "taskId": "t_1796788800123_a1b2c3d4e5f6a7b8c9d0e1f2",
  "tenant": "customer-a",
  "status": "failed",
  "missReason": "not_included_at_target",
  "nonceBlockedBy": null,
  "exactSecond": true,
  "voided": true,
  "voidReason": "not_included_at_target",
  "conditionalAcceptedOffsetMs": -812,
  "meta": { "orderId": "ORDER-20261211-0001" },
  "finishedAt": 1796788812,
  "items": [
    {
      "ref": "w1",
      "status": "success",
      "txHash": "0xabc...",
      "block": 12345678,
      "error": null,
      "attempts": 1,
      "hit": "late",
      "blockDelta": 1,
      "late": true,
      "landedAt": 1796788811,
      "nonceConsumedBy": null,
      "suggestedNonce": null,
      "conditional": true,
      "conditionalAcceptedOffsetMs": -812,
      "voided": true,
      "voidReason": "included_late"
    }
  ]
}
```

注意：回调的 item **不包含 `blockTs`**；需要精确区块时间时，用 `txHash` 或 `block` 去链上查。

### 9.3 签名校验

如果提交时带了 `callback.secret`，回调会带两个头：

- `x-sg-timestamp`：Unix 秒；
- `x-sg-signature`：`sha256=<hex>`。

签名算法：

```text
signature = HMAC-SHA256(secret, timestamp + "." + rawBody)
```

校验步骤：

1. 取原始请求体字符串（不要先 `JSON.parse` 再序列化，空格/顺序会变）；
2. 校验 `x-sg-timestamp` 与当前时间差不超过 300 秒；
3. 用 secret 计算 HMAC，常量时间比较；
4. 校验通过后再解析 JSON。

Node.js 示例：

```js
import crypto from 'node:crypto';

export function verifyCallback(rawBody, headers, secret) {
  const ts = Number(headers['x-sg-timestamp']);
  if (!Number.isFinite(ts) || Math.abs(Date.now() / 1000 - ts) > 300) return false;

  const expected = 'sha256=' + crypto
    .createHmac('sha256', secret)
    .update(`${ts}.${rawBody}`)
    .digest('hex');

  const got = String(headers['x-sg-signature'] || '');
  if (got.length !== expected.length) return false;
  return crypto.timingSafeEqual(Buffer.from(got), Buffer.from(expected));
}
```

### 9.4 重试与幂等

- 首次发送失败后，间隔 1 秒、2 秒再试，共 3 次；
- 单次超时 5 秒；回调返回 3xx 也算失败；
- 不保证一定送达；请用轮询兜底；
- 收到回调后尽快返回 2xx，不要在回调里做耗时业务；
- 同一 `taskId` 可能多次回调，按 `taskId` 幂等更新，最后一次为准；
- 回调地址在提交时已做 SSRF 校验：必须是公网、DNS 可达；内网、回环、带账号密码的 URL 会被 400 拒绝。

---

## 10. 错误码与重试

### 10.1 HTTP 状态码

| 状态码 | 含义 | 是否重试 |
| --- | --- | --- |
| `200` | 成功。 | — |
| `400` | 参数错误、回调地址不合法、RPC 不合法。 | 否，改参数。 |
| `401` | token 无效或过期。 | 否，换 token。 |
| `404` | 任务不存在或不属于本租户。 | 否。 |
| `409` | 幂等冲突、nonce 冲突。 | 否，按 `code` 处理。 |
| `413` | 请求体超过 4MB，或旧接口 items 超过 100 笔。 | 否，拆批。 |
| `422` | 仅旧接口 `/v1/txs`：参数缺失、`sendAt` 已过期等。 | 否。 |
| `429` | 限流，或当日额度用完。 | 退避后重试。 |
| `503` | 任务总量达到上限。 | 稍后重试或联系服务方。 |
| `5xx` | 服务端临时错误。 | 退避后重试。 |

### 10.2 重试规则

**可以重试：**

- 网络超时、连接失败；
- `5xx`；
- `429`（按指数退避，例如 1s、2s、4s）。

**不要重试：**

- `400`、`401`、`404`、`413`；
- `409`，除非你已经按 `code` 修正（nonce 重签 / 幂等换 key）。

**重试必须注意：**

1. 复用同一个 `idempotencyKey`；
2. 请求体保持**逐字节一致**（尤其 `expiresAt`、`meta`、`ref`）；
3. 广播是“至少一次”语义，可能重复广播；你方回调/对账要幂等；
4. 不要对同一个 raw 无限重试，节点会返回 already known。

### 10.3 `429` 的两种来源

- 速率限制：每租户 500 次/秒，突发 1000；
- 每日额度：如果 token 配置了 `dailyLimit`，所有业务请求都会计数，超额返回 `scope: "daily"`。

看到 `scope: "daily"` 时，重试没有意义，需要等服务方调整额度或次日恢复。

---

## 11. 限额与安全

### 11.1 限额

| 项目 | 限制 |
| --- | --- |
| 单任务交易数 | 100 笔 |
| 请求体 | 4,000,000 字节 |
| 自定义 RPC | 8 个 |
| 速率 | 500 次/秒，突发 1000（按租户） |
| 每日额度 | 可选，按 token 配置 |
| 任务总量 | 200,000（全服务） |
| 任务存活 | 触发时间 + 3600 秒 |
| raw 保留 | 1 小时 |
| 回执窗口 | 普通 45 秒；有 targetTs 180 秒；exact 5 秒 |
| 迟到对账 | 15 分钟 |
| 确认数 | 1 |

### 11.2 安全要求

- 只通过 HTTPS 访问，生产只开 443。
- token 只放后端，按环境隔离；泄露后立即联系服务方吊销。
- raw 是广播授权，按敏感数据处理；不要打到公开日志、工单或截图里。
- 服务方不保存私钥、不代签、不构造交易。
- 回调 secret 加密存储，不回显；请使用足够长的随机值。
- 回调验签必须用原始 body；不要用解析后的对象重新序列化。
- 任务按租户隔离；不要跨租户复用 token。
- 浏览器直连需报备 Origin，且不要把长期 token 放前端。

---

## 12. 代码示例

### 12.1 签名并提交（Node.js + ethers v6）

```js
import { JsonRpcProvider, Wallet } from 'ethers';

const BASE = 'https://relay.example.com';
const TOKEN = process.env.SG_KEY;
const PRIVATE_KEY = process.env.PRIVATE_KEY;

const provider = new JsonRpcProvider('https://your-rpc.example', 6714);
const wallet = new Wallet(PRIVATE_KEY, provider);

async function nextNonce(from) {
  const r = await fetch(`${BASE}/v1/nonces?from=${from}&count=1`, {
    headers: { Authorization: `Bearer ${TOKEN}` },
  });
  const j = await r.json();
  if (!r.ok || !j.ok) throw new Error(JSON.stringify(j));
  return j.next;
}

async function submit({ to, value, targetTs, idempotencyKey }) {
  const nonce = await nextNonce(wallet.address);
  const fee = await provider.getFeeData();

  const raw = await wallet.signTransaction({
    type: 2,
    chainId: 6714,
    nonce,
    to,
    value,
    gasLimit: 21000n,
    maxFeePerGas: fee.maxFeePerGas,
    maxPriorityFeePerGas: fee.maxPriorityFeePerGas,
  });

  const res = await fetch(`${BASE}/v1/tasks`, {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${TOKEN}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      idempotencyKey,
      targetTs,
      items: [{
        ref: 'w1',
        raw,
        from: wallet.address,
        nonce,
        maxAttempts: 2,
      }],
    }),
  });

  const body = await res.json();
  if (!res.ok) throw new Error(`${res.status} ${JSON.stringify(body)}`);
  return body;
}
```

说明：

- 如果链不支持 EIP-1559，把交易改成 legacy，使用 `gasPrice`；
- `nextNonce` 只是建议值，最终以链上 `latest` 和 txpool 为准；
- 签名前先确认 `targetTs` 至少比当前时间大 3 秒，最好大 5–10 秒。

### 12.2 等待终态

```js
const TERMINAL = new Set([
  'done', 'partial', 'failed', 'expired', 'cancelled', 'missed', 'unknown',
]);

async function waitTask(taskId) {
  for (;;) {
    const r = await fetch(`${BASE}/v1/tasks/${taskId}`, {
      headers: { Authorization: `Bearer ${TOKEN}` },
    });
    const t = await r.json();
    if (!r.ok) throw new Error(`${r.status} ${JSON.stringify(t)}`);
    if (TERMINAL.has(t.status)) return t;
    await new Promise((resolve) => setTimeout(resolve, 800));
  }
}
```

### 12.3 判定成功

```js
function itemOk(task, it) {
  if (it.status !== 'success') return false;
  if (it.voided === true) return false;
  if (task.targetTs && it.hit !== 'hit') return false;
  return true;
}

const task = await waitTask(taskId);
const allOk = task.items.every((it) => itemOk(task, it));
```

---

## 13. 上线清单

- [ ] `/v1/health` 返回 200，且 `exact` 与服务方通知一致。
- [ ] 用测试 token 成功提交一笔 `targetTs` 在未来 10 秒的任务。
- [ ] 能查到终态，并按 7.4 判定成功（`hit=hit`、`voided=false`）。
- [ ] 用测试环境把 `targetTs` 设到 2 秒内或故意晚提交，确认能看到 `missed`/`voided`，而不是一直 `pending`。
- [ ] 409 nonce 冲突能正确重签，不重复用同一个 raw。
- [ ] 回调验签通过，重复回调不会重复记账。
- [ ] 网络超时/5xx 的重试复用同一个 `idempotencyKey`，且请求体一致。
- [ ] 日志不打印 token 和 raw 全文。
- [ ] 监控已覆盖：提交失败率、`missed` 率、`voided` 率、回调失败率、429/503。
- [ ] 业务侧对 `voided` 有补偿或人工核对流程。
- [ ] 关键业务在合约层有时间约束（不依赖中继保证绝对不晚）。

---

## 14. 常见问题

**Q1：提交后一直是 `pending`？**

还没到触发时间，或服务端还没开始发送。`targetTs` 任务在 `T-1.2s` 左右才开始；提前太多会一直 `pending`。如果过了 `T` 还是 `pending`，查 `missReason`。

**Q2：`missed`、`voided`、`dropped` 有什么区别？**

- `missed`：没有发出，需要重新签名；
- `voided`：任务/交易被判定为作废，可能是没发出，也可能是晚块上链；
- `dropped`：发出去了但回执窗口内没查到，可能仍会上链，15 分钟内会继续对账。

**Q3：为什么 `success` 还是失败？**

看 `hit` 和 `voided`。`success + hit: late + voided: true` 表示上链了但不在目标秒，业务必须按作废处理。

**Q4：返回 `nonce_too_low` / `nonce_reserved` 怎么办？**

用 `suggestedNonce` 重新签名；不要复用同一个 raw。`nonce_reserved` 只有明确要替换旧交易时才用 `allowReplace: true` 并提高 gas。

**Q5：为什么返回 503？**

服务端任务总量达到上限（默认 20 万）。稍后重试或联系服务方扩容。

**Q6：没收到回调？**

回调失败只重试 3 次，不保证送达。用 `GET /v1/tasks/{taskId}` 轮询兜底；同时检查回调地址是否公网可达、是否返回 2xx、验签是否通过。

**Q7：浏览器能直连吗？**

默认不行（CORS）。需要把页面 Origin 报备登记；仍然不要把长期 token 放前端。

**Q8：已经广播的交易能撤吗？**

不能。撤单只能撤还没广播的项；已广播/在途的交易只能等链上结果。

**Q9：你们代签吗？**

不代签。你方本地签名，只把 raw 交给中继；中继不接触私钥。

**Q10：`targetTs` 用时区吗？**

不用。它是链上时间的 Unix 秒，和时区无关。用你方服务器时间计算时，注意服务器时钟同步。

**Q11：能对单笔任务关掉整点精确模式吗？**

不能按任务关闭。当前是服务级配置；不想要精确窗口时，用 `notBefore`，不要传 `targetTs`。

**Q12：怎么核对链上到底有没有这笔？**

用 `txHash` 查回执；没有 `txHash` 时用 `from + nonce` 查 nonce 是否已被消费。`nonceConsumedBy` 和 `suggestedNonce` 可以提供线索。

---

## 15. 附录：旧接口 `/v1/txs`（仅兼容）

新接入请直接用 `/v1/tasks`。旧接口只用于已经上线的老客户端。

### 15.1 提交

```http
POST /v1/txs
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "requestId": "batch-20261211-01",
  "chainId": 6714,
  "sendAt": 1796788810000,
  "mode": "all",
  "items": [
    {
      "id": "w1",
      "from": "0x1111111111111111111111111111111111111111",
      "nonce": 42,
      "to": "0x2222222222222222222222222222222222222222",
      "raw": "0x02f8...",
      "gasPriceGwei": 1.2,
      "note": "order-1"
    }
  ]
}
```

说明：

- `sendAt` 是毫秒时间戳，服务端向下取整为 `targetTs`；
- `mode`：`all` 发全部，`first` 只发第一笔成功；
- `sendAt` 超过发送窗口返回 `422 sendAt 已过期（错过发送窗口）`；
- `items` 超过 100 笔返回 `413`（不是 400）。
- 重复 `requestId` 返回 409，并带当前状态。

### 15.2 查询

```http
GET /v1/txs/{requestId}
```

```json
{
  "ok": true,
  "requestId": "batch-20261211-01",
  "state": "done",
  "results": [
    {
      "id": "w1",
      "hash": "0xabc...",
      "status": "success",
      "block": 12345678,
      "error": null,
      "attempts": 1
    }
  ],
  "serverTime": 1796788812000
}
```

`results[].status`：`pending`、`success`、`reverted`、`dropped`、`unknown`、`missed`、`rejected`、`cancelled`。

### 15.3 重要限制

旧接口的任务同样带 `targetTs`，因此**线上整点精确模式同样生效**。但旧接口响应**不返回 `voided` / `hit`**：

- 晚块上链的交易在旧接口里仍显示 `success`；
- 你方无法从旧接口区分“命中 T 块”和“晚块作废”。

所以：**需要精确判定时，必须用 `/v1/tasks`。** 旧接口只建议维持老客户端兼容，新业务不要接。

---

## 16. 变更记录

| 版本 | 日期 | 变更 |
| --- | --- | --- |
| 2.12.0 | 2026-12-10 | 整点精确模式：条件交易、`voided`/`hit`、5 秒回执窗口、15 分钟迟到对账；新增 `/v1/nonces`、`stuck_nonce_gap`；调度与批量回归修复。 |
| 2.11.x | 2026-11 | 发送时序、链头门控、超时与重试修复。 |
| 2.2.0 | 2026-11 | 多租户、管理后台、任务列表/详情、撤单、回调。 |
| 2.0.0 | 2026-10 | `/v1/tasks` 任务接口、幂等、回调。 |

---

## 17. 支持

报障请提供：

- `taskId`；
- 提交时间、`targetTs`；
- 出问题的 `ref`；
- HTTP 状态码和响应体（可脱敏）；
- 是否收到回调、回调返回码。

不要发送私钥。raw 可以按需提供，但请确认脱敏范围。

服务地址以本文档为准；token 由服务方单独发放，本文档不包含任何真实 token。
