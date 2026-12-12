# 03 · 部署与 Nextin 兼容：真实环境踩坑记录

> 时间：2026-12-12
> 线上拓扑：`api.builddream.top`（数据面 8443/udp、兼容面 8444/tcp、订阅 HTTPS）+ `dashboard.builddream.top`（管理后台，nginx 反代 8081）
> 结论先行：**自签证书 + 自定义协议 + 反代，三者叠加时，排障必须先分清"哪一层拒绝"。**

---

## 3.1 订阅导入报"不是有效 Clash 配置"

### 现象

Nextin 导入订阅链接，提示不是有效的 Clash 配置。

### 根因

服务端有两个端点，返回内容完全不同：

| URL | 返回 | 用途 |
| --- | --- | --- |
| `/api/v1/sub/<token>` | StellaVC 客户端 profile（`server:`、`pin:`、`cert_pem:`、`key_pem:`） | 只给 `stellavc-client` |
| `/api/v1/sub/<token>/clash` | Clash/Mihomo YAML（`proxies:`/`proxy-groups:`/`rules:`） | Nextin / mihomo |

把第一个导入 Nextin，必然"不是有效 Clash 配置"。

另外，`/clash` 在**没有配置任何兼容出口**时返回 409 与提示文本：

```
no Nextin target configured: set trojan_enable or clash_bridge
```

### 修复与验证

1. `config.yaml` 开启兼容平面（注意不要和 nginx 抢 443）：

```yaml
trojan_enable: true
trojan_listen: 0.0.0.0:8444
trojan_password: "<32 位以上随机串>"
```

2. 重启服务，放行 8444/tcp；
3. Nextin 里使用 `/clash` 结尾的链接；
4. 用 curl 验证返回是 YAML：

```bash
curl -sS -i "https://api.builddream.top/api/v1/sub/<token>/clash" | head -40
```

期望：`200`、`text/yaml`、`type: trojan`、`server: api.builddream.top`、`port: 8444`、`sni: api.builddream.top`、`fingerprint: <证书 SHA-256>`、`udp: true`。

### 教训

- 订阅端点要按客户端类型区分，文档写清"给谁用"；
- 409/404 的错误文本不要暴露内部配置开关（已列为低危发现）。

---

## 3.2 节点显示 Failed：先分清"端口不通"还是"TLS 不兼容"

### 现象

Nextin 里节点存在但测速 Failed；同时 DIRECT 也 Failed（说明测速目标直连本来就不通，别被误导）。

### 排查顺序

1. **外网**测端口（不要在服务器上测，回环/回流会假通）：

```powershell
Test-NetConnection api.builddream.top -Port 8444
```

2. 服务器确认监听地址：

```bash
ss -ltnp | grep 8444
```

必须是 `0.0.0.0:8444` 或 `[::]:8444`；`127.0.0.1:8444` 外网不可达。

3. 云安全组 / ufw / firewalld 放行 TCP 8444；
4. 服务端 `--debug` 启动，在客户端点节点，看 `compat:` 日志：
   - `TLS handshake failed`（提到 curve/group）→ 客户端 Go 版本太旧，不支持 `X25519MLKEM768`；
   - 有 TCP 但无 `compat` 日志 → 包没到（防火墙）；
   - 认证失败 → 口令不一致。

### 教训

- `nc`/`Test-NetConnection` 在服务器本机跑没有意义；
- 兼容平面继承全局 `hybrid-required`，与"Nextin 内置 Go 版本"强耦合，发布前要写进兼容性说明。

---

## 3.3 验证 TLS 组与证书指纹确实生效（可复现实验）

用 OpenSSL 3.5 对兼容平面做两向验证：

```bash
# 混合客户端：应成功并显示 Negotiated TLS1.3 group: X25519MLKEM768
openssl s_client -connect api.builddream.top:8444 -tls1_3 -groups X25519MLKEM768 -servername api.builddream.top

# 纯经典客户端：应握手失败（alert handshake failure），证明没有静默降级
openssl s_client -connect api.builddream.top:8444 -tls1_3 -groups X25519 -servername api.builddream.top
```

证书固定：`/clash` 里的 `fingerprint` 是**证书 DER 的 SHA-256（大写冒号分隔）**；用 mihomo v1.19.34 实测可正常校验并连通（本地 compat-harness 对照实验：带 fingerprint 与 `skip-cert-verify` 均能过）。

### 教训

- 抗降级不能只写在文档里，要用"经典客户端必须失败"的实验证明；
- 自签证书场景，指纹固定与 `skip-cert-verify` 是两种取舍，优先指纹。

---

## 3.4 升级不丢配置：只换二进制，不动 `state/`

`state` 目录（`/var/lib/stellavc`）包含 `config.yaml`、`master.key`、`pki/`、`db/`，升级时**一个都不碰**：

```bash
systemctl stop stellavc-server            # 或 kill 当前进程
cp -a /var/lib/stellavc "/var/lib/stellavc.bak.$(date +%F-%H%M)"
# 解包新版本、sha256sum -c 校验
install -m 0755 stellavc-<ver>-linux-amd64/stellavc-{server,ctl,client,bridge} /usr/local/bin/
stellavc-server serve --config /var/lib/stellavc/config.yaml
```

- **不要**重新 `init`（会重建 CA/master.key，全部设备与订阅作废）；
- 回滚只需换回旧二进制；
- 推荐 `/opt/StellaVC/releases/<ver>/` + `current` 软链，切换即升级/回滚。

### 教训

- 配置与二进制解耦后，升级风险主要来自"忘记停服"和"顺手 init"；
- 升级前备份 `state`，升级后核对 `admin plane listening ... origin=...`。

---

## 3.5 nginx 反代管理面：三个必须对齐的值

- `admin_origin` = 浏览器地址栏的 scheme+host+port（无尾斜杠、无 path）；
- `admin_rpid` = `admin_origin` 的父域或同域（例：`dashboard.builddream.top` 的父域 `builddream.top`）；
- WebAuthn 只在 HTTPS 或 `localhost` 下可用。

另外两个反代侧注意：

1. **Origin 头必须透传**（nginx 默认透传；不要写 `proxy_set_header Origin ""`）；
2. 应用**不信任** `X-Forwarded-For`，反代后所有请求源 IP 为 `127.0.0.1`，应用内按 IP 限速会合并成一个全局桶——限速应放在反代层。

### 教训

- "登录页能打开"不代表反代正确，POST 的 Origin/CSRF 才是验收点；
- 把 `origin` 写进启动日志，能在 5 秒内判断运行态。

---

## 3.6 安全测试发现的部署问题

- 管理面仍启用 **TLS 1.2**（nginx 默认），建议 `ssl_protocols TLSv1.3;`；
- 订阅的 404/405 响应缺少 `Cache-Control: no-store`；
- 日志中 `admin plane listening` 已含 origin，建议纳入部署检查清单。

（完整测试结论见 [04-security-testing.md](04-security-testing.md)。）
