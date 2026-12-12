# StellaVC 交接文档

> 最后更新：2026-12-12
> 当前版本：`1.0.5`
> 源码仓库：<https://github.com/Ender-Drate/StellaVC>
> 发布页：<https://github.com/Ender-Drate/StellaVC/releases>
> 本文档只写架构、操作与经验，**不包含任何私钥、令牌、口令、TOTP/Passkey 秘密**。

---

## 1. 项目是什么

StellaVC 是一套自研协议 + 完整实现的 VPN 系统：

- **协议 `StellaVC/1`**：QUIC v1（UDP）承载，TLS 1.3 + 标准混合后量子密钥交换 `X25519MLKEM768`（ML-KEM-768，FIPS 203）；数据面使用 TLS 1.3 AEAD（AES-GCM / ChaCha20-Poly1305）。
- **双向认证**：服务端 Ed25519 证书 + 客户端 SPKI 固定；客户端证书由部署 CA 签发（mTLS），吊销/过期在握手期校验。
- **三种密钥交换策略**：`hybrid-required`（默认推荐）、`hybrid-preferred`、`classical-only`（兼容模式，显著告警）；曾用混合组的设备回退经典必须管理员授权（防静默降级）。
- **客户端**：Windows/Linux，提供 SOCKS5 / HTTP 代理；UDP 走 QUIC DATAGRAM（不支持时回退长度前缀流）；重连、撤销即断链。
- **管理后台**：仅 Passkey（WebAuthn，UV 必需）或 密码(Argon2id)+TOTP 两条路径；CSRF 双提交 + Origin 校验、限速、哈希链审计、安全响应头。
- **订阅**：高熵令牌仅存 SHA-256、可撤销/轮换、`Cache-Control: no-store`；提供 Nextin/Clash 格式。
- **Nextin 兼容**：局域网 SOCKS5 桥（`stellavc-bridge`）与可选的标准 Trojan-over-TLS 1.3 兼容平面（TLS 组跟随策略，已用 mihomo v1.19.34 实测互通）。

核心边界：**内容保密 ≠ 流量隐藏**。服务端必须知道目标地址；单服务器架构不对服务端/托管商隐藏流向；未做 ECH、流量混淆与多跳。

---

## 2. 架构与部署拓扑

```
客户端(Windows/Linux)               服务器(Linux)
┌───────────────────────┐          ┌────────────────────────────────────┐
│ 应用 → SOCKS5/HTTP     │  QUIC    │ stellavc-server                    │
│ stellavc-client        │─────────▶│  · 8443/udp 数据面(TLS1.3+mTLS)    │
│  · 流复用/控制帧       │  UDP     │  · 127.0.0.1:8081 管理后台         │
│  · TLS1.3 X25519MLKEM768│         │  · 127.0.0.1:8082 订阅             │
└───────────────────────┘          │  · /run/.../control.sock 本机 CLI  │
                                   │  · 0.0.0.0:8444 可选 Trojan 兼容面 │
                                   └────────────────────────────────────┘
                                               ▲
                                     nginx(TLS) │ 反代 8081/8082
                                     dashboard.* / sub.*
```

线上部署（维护者实例，仅作参考）：

- 数据面：`api.builddream.top:8443/udp`（需放行 UDP 8443）
- 管理后台：`https://dashboard.builddream.top` → `127.0.0.1:8081`
- 订阅：`https://api.builddream.top/api/v1/sub/<token>` 与其 `/clash`
- 兼容平面：`api.builddream.top:8444/tcp`（Trojan/TLS1.3，需放行 TCP 8444）
- `admin_origin=https://dashboard.builddream.top`、`admin_rpid=builddream.top`

主要组件：

| 组件 | 路径 | 职责 |
| --- | --- | --- |
| `cmd/stellavc-server` | 服务端 | QUIC 监听、认证、转发、订阅、管理面、控制通道、兼容平面 |
| `cmd/stellavc-client` | 客户端 | 会话、SOCKS5/HTTP、UDP、重连 |
| `cmd/stellavc-bridge` | 局域网桥 | 给无法直接跑 StellaVC 的设备（如 Nextin）提供 SOCKS5 |
| `cmd/stellavcctl` | 本机 CLI | 初始化管理员、重置 TOTP/Passkey、撤销会话、设备/订阅轮换 |
| `internal/wire` | 协议帧 | HELLO/HELLO_ACK、OPEN/OPEN_REPLY、DATAGRAM 编码 |
| `internal/svccrypto` | 证书/策略 | CA、证书签发、SPKI 固定、策略强制 |
| `internal/server` | 服务端核心 | 认证、会话、转发、订阅、指标、控制 API |
| `internal/client` | 客户端核心 | 会话、代理、UDP |
| `internal/admin` | 管理后台 | WebAuthn/TOTP/CSRF/限速/审计 |
| `internal/compat` | 兼容平面 | 标准 Trojan-over-TLS1.3 |
| `internal/sub` | 订阅渲染 | Clash/Mihomo YAML |
| `internal/store` | 存储 | SQLite、哈希链审计、静态加密 |

---

## 3. 版本与发布

| 版本 | 内容 |
| --- | --- |
| v1.0.0 | 首个版本；二进制为 Windows 交叉编译 |
| v1.0.1 | 改由 GitHub Actions 在 ubuntu 原生构建；v1.0.0 资产移除并标注取代 |
| v1.0.2 | 修复 Linux 包缺 `stellavcctl`；打包加归档断言 |
| v1.0.3 | 引导流程加服务端阶段校验 |
| v1.0.4 | CSRF 拒绝审计记录收到的 Origin |
| v1.0.5 | `Origin: null` 时回退双提交校验 |

发布流水线：`.github/workflows/release.yml`，tag `v*` 触发；构建前跑 `go vet` + `go test ./...`，产出 linux/amd64、windows/amd64、`SHA256SUMS`，自动挂 Release。

**重要坑**：本仓库是 **SHA-256 对象格式**，`actions/checkout` 默认初始化 SHA-1 工作区会失败，必须手动 `git init --object-format=sha256`（详见问题解决文档 01）。

---

## 4. 关键设计决策

1. **不自研密码学**：密钥交换/加密全部交给 Go 标准库 TLS 1.3；混合组是标准化的 `X25519MLKEM768`，shared secret 由 TLS key schedule 与完整 transcript 绑定。
2. **身份与会话分离**：混合 KE 只保护会话密钥；长期身份是 Ed25519 证书（非后量子），迁移到 ML-DSA 需要成熟互操作方案，未实现。
3. **默认 `hybrid-required` 部署**，`hybrid-preferred` 作为可观察的过渡，`classical-only` 仅显式启用。
4. **订阅令牌单次可撤销**：只存哈希、前缀展示、轮换即失效；profile 内含设备私钥属于设计取舍（令牌泄露=设备身份泄露）。
5. **管理面默认环回**，只能通过本机 CLI 或 HTTPS 反代访问；Passkey/TOTP 缺一不可建立会话。
6. **兼容平面只做兼容**：Trojan 共享口令，弱于 mTLS，默认关闭；不因兼容放弃 TLS 组策略。

---

## 5. 部署与运维要点

- **初始化一次**：`stellavc-server init --state-dir /var/lib/stellavc ...`；之后**绝不要**再次 `init`（会重建 CA/master.key，所有设备与订阅作废）。
- **升级只换二进制**，`state/`（`config.yaml`、`master.key`、`pki/`、`db/`）不动；推荐版本目录 + `current` 软链，回滚切链。
- **反代**：admin/sub 由 nginx/Caddy 终止 TLS；`admin_origin` 必须与浏览器地址逐字符一致；`admin_rpid` 必须是其父域/同域；WebAuthn 只允许 HTTPS 或 localhost。
- **端口**：UDP 8443（数据面）、TCP 443（反代）、TCP 8444（可选兼容平面）；云安全组三处都要放行。
- **改配置必须重启**，日志里的 `admin plane listening ... origin=...` 是核对运行态的唯一可靠方式。
- **备份**：停服后 `cp -a /var/lib/stellavc`；恢复时连 `master.key` 一起，否则密文无法解开。

---

## 6. 已知限制与风险

- 未做独立第三方安全审计；自测不等于安全证明。
- 无 TUN/系统级接管与 kill switch，只有走了 SOCKS5/HTTP 的流量进隧道。
- 长期身份非后量子；无 ECH/流量混淆/多跳，SNI、ALPN、时序对 ISP 可见。
- 服务端为转发必须知道目标；无出口 ACL（已认证设备可让服务端访问 loopback/RFC1918，存在 SSRF/开放中继面）。
- 重新握手（rekey）会中断在途 TCP 流；兼容平面为共享口令、无设备级吊销。
- 安全测试发现（见文档 04）：管理面仍启用 TLS 1.2、订阅 404 缺 `no-store`、`/clash` 409 暴露配置状态。

完整清单：仓库 `docs/08-limitations.md`。

---

## 7. 问题解决与 Bug Fix 文档

| 文档 | 内容 |
| --- | --- |
| [01-ci-and-packaging.md](Problem-Solving-Documentations/01-ci-and-packaging.md) | SHA-256 仓库的 checkout 失败、原生构建、Linux 包漏 `stellavcctl`、`tar \| grep -q` 假失败 |
| [02-admin-auth-and-csrf.md](Problem-Solving-Documentations/02-admin-auth-and-csrf.md) | 引导流程越阶、CSRF 审计缺 Origin、`Origin: null` 回退、运行态配置未重载 |
| [03-deployment-and-nextin.md](Problem-Solving-Documentations/03-deployment-and-nextin.md) | nginx origin/rpid、订阅导入"不是 Clash"、8444 防火墙、Trojan 兼容面、无痛升级 |
| [04-security-testing.md](Problem-Solving-Documentations/04-security-testing.md) | 只读安全测试矩阵、发现与优先级、未测项 |
