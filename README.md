# Cloudflare Tunnel Panel 修复版

[English](README.en.md)

## 示例截图

![面板仪表板示例](images/example.jpg)

## 出处

本目录代码基于开源项目 [eooce/Cloudflare-Tunnel-Panel](https://github.com/eooce/Cloudflare-Tunnel-Panel) 修改而来，不是上游官方版本。

- 上游仓库：`eooce/Cloudflare-Tunnel-Panel`
- 上游基准提交：`8e8f7da4f2eed5df0e89f85ff7f535208f515600`（2026-11-08）
- 上游许可证：GNU General Public License v3.0（GPL-3.0），许可证全文见本目录 `LICENSE`
- 修改日期：2026-12-15
- 修改目的：修复上游版本可伪造登录会话的安全问题，并补齐登录限速、凭据加密、危险操作确认、源站探活和配置导出

上游原有功能保留：Cloudflare Tunnel 多账号管理、新建/编辑/删除隧道、多路由管理、自动配置 DNS、查看/轮换隧道 Token、Telegram 上下线提醒、仪表板、亮暗主题和 PWA。

> 不要直接把上游最新代码覆盖到本目录后部署。覆盖前先核对上游是否已修复下面第 1 项，否则会把会话伪造漏洞带回来。

## 改进了哪些

### 1. 修复可伪造登录会话（最重要）

上游 `_worker.js` 配置区写死了一个公开的 `SESSION_SECRET`，并且代码内默认值会覆盖 Cloudflare 后台设置的环境变量。任何人都能从 GitHub 看到签名密钥、伪造登录 Cookie、绕过面板密码，进而读取隧道 Token、删除隧道、修改 DNS。

修复版：

- 删除写死的 `SESSION_SECRET`，代码内默认为空
- 环境变量 / Worker Secrets 优先，代码内配置只补空缺
- 部署时随机生成 `SESSION_SECRET` 并存为 Worker Secret

### 2. 登录限速与锁定

- 同一 IP 15 分钟内登录失败 5 次，锁定 15 分钟
- 失败计数保存在 D1/KV 中
- 面板密码最低长度由 6 位提高到 12 位
- 登录会话有效期由 7 天缩短到 3 天
- API 增加跨站来源校验，响应增加 `nosniff`、禁止嵌入和 `Referrer-Policy` 安全头

### 3. 存入 D1/KV 的凭据加密

上游把多账号 Cloudflare API Token 和 Telegram Bot Token 明文保存在 D1/KV 中。

修复版改为 AES-GCM 加密后落库，密钥由 `SESSION_SECRET`（未设置时由面板密码）派生；旧版明文数据在首次读取时自动迁移为密文。

注意：轮换 `SESSION_SECRET` 后，旧密文无法解密，面板里添加的其他账号 Token 和 Telegram Bot Token 需要重新填写。

### 4. 危险操作二次确认

删除隧道和轮换隧道 Token 时，API 层强制要求输入完整隧道名确认，只点确认按钮不够。前端删除和刷新 Token 时会弹出输入框。

### 5. 源站探活

新增“探活”按钮。隧道状态 `healthy` 只代表 cloudflared 连上了 Cloudflare，不代表本地服务真通；探活会逐个请求隧道的公开域名，返回状态码和耗时。

### 6. 配置导出备份

新增“导出”按钮，可下载单个隧道的配置 JSON，包含隧道信息、ingress 路由配置和连接器信息，不包含任何 Token。

## 部署方法

本项目是单文件 Cloudflare Worker，不走 GitHub 自动部署时，可直接把 `_worker.js` 部署到 Cloudflare Worker。

### 必需绑定与变量

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| `TUNNEL_DB` | D1 数据库绑定 | 保存提醒状态、账号和活动记录；也可用 KV 绑定 `TUNNEL_STATE` 代替 |
| `CF_ACCOUNT_ID` | 普通变量 | 默认 Cloudflare 账户 ID |
| `CF_API_TOKEN` | Secret | 默认账户的 API Token，权限见下 |
| `PASSWORD` | Secret | 面板登录密码，至少 12 位 |
| `SESSION_SECRET` | Secret | 随机长字符串，会话签名和落库凭据加密都用它 |
| `DEFAULT_SERVICE` | 普通变量，可选 | 新建隧道默认本地服务地址，如 `http://localhost:8001` |

D1 首次使用前建表：

```sql
CREATE TABLE IF NOT EXISTS state (k TEXT PRIMARY KEY, v TEXT NOT NULL);
```

无人值守检查上下线并推送 Telegram 时，给 Worker 添加 Cron 触发器：`*/5 * * * *`。

### API Token 权限

新版 Cloudflare 令牌界面按策略添加：

- 账户策略：只包含目标账户，勾选 `Cloudflare Tunnel` 的编辑权限（摘要显示 `Cloudflare Tunnel Write`）
- 区域策略：包含所有区域，勾选 `DNS` 的编辑权限和 `区域` 的读取权限（摘要显示 `DNS Write`、`Zone Read`）

不要只勾账户策略里的“DNS 设置 / DNS 视图”，那管的不是域名下的 DNS 记录，面板增删路由时会失败。

### 部署后加固

给 Worker 域名再加一层 Cloudflare Access，只允许自己的邮箱用一次性验证码登录。这样即使面板密码泄露，外人也先过不了 Access。

## 文件说明

- `_worker.js`：修复版单文件 Worker（后端 API + 内嵌中文管理页面）
- `wrangler.toml.example`：Wrangler 部署配置示例，复制为 `wrangler.toml` 后填入自己的 D1 数据库 ID
- `LICENSE`：GPL-3.0 许可证全文（沿用上游）
- `README.md`：中文说明（本文件）
- `README.en.md`：英文说明
