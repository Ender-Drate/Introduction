# 04 · 安全测试：stellaVC 的只读测试矩阵与发现

> 时间：2026-12-12
> 方式：本地临时实例（完整黑盒 + 白盒测试）+ 线上只读探测。测试期间**未改动仓库**。
> 结论先行：**没有发现认证绕过/CSRF 绕过/降级绕过；发现 1 个中危配置问题与若干低危/已知风险。**

---

## 4.1 基线

| 检查 | 结果 |
| --- | --- |
| `go vet ./...` | 0 告警 |
| `go test ./... -count=1` | 全绿（admin/compat/store/svccrypto/wire/sub/e2e） |
| `govulncheck ./...` | No vulnerabilities found |
| fuzz（3 目标 × 15s） | 每目标约 1200 万次执行，无崩溃 |
| `-race` | 未测（Windows 工具链无 cgo/gcc） |

## 4.2 测试矩阵（关键结论）

| 类别 | 用例 | 结果 |
| --- | --- | --- |
| 未认证面 | GET /dashboard、/devices、/audit | 302 → /login ✅ |
| 未认证 API | POST /passkeys/begin | 401 ✅ |
| CSRF | 无/错误/`null` Origin × 有/无 token（6 组） | 仅"正确 Origin 或 null + 合法 token"通过 ✅ |
| 限速 | 连续错误口令 | 401×3 → 429（锁定）✅ |
| 订阅 | 有效令牌 | 200、`no-store`、`no-cache` ✅ |
| 订阅 | 无效/撤销令牌 | 404 / 410，无令牌回显 ✅ |
| 审计 | `audit verify`、拒绝记录 | 链完整；拒绝含 `reason=` 与 `origin=` ✅ |
| TLS 组 | 混合客户端 | 协商 `X25519MLKEM768` ✅ |
| TLS 组 | 纯经典客户端 | 握手失败（无静默降级）✅ |
| 线上管理面 | TLS/证书/头部 | TLS1.3 正常、Let's Encrypt 有效；**TLS1.2 仍开放** ⚠️ |

## 4.3 发现

### M-1（中危，配置）管理面仍启用 TLS 1.2

- 证据：`openssl s_client -tls1_2` 连接 dashboard:443 成功（ECDHE-RSA-CHACHA20-POLY1305）；
- 影响：管理面无需兼容旧客户端，减少协议面可降低历史漏洞暴露；
- 建议：`ssl_protocols TLSv1.3;`（或仅保留 AEAD 套件并启用 OCSP stapling）。

### L-1（低危）订阅 404/405 缺少 `Cache-Control: no-store`

- 证据：线上 `GET /api/v1/sub/<bad>` 返回 404，仅 `X-Content-Type-Options`；
- 建议：订阅 handler 所有响应统一 `no-store`。

### L-2（低危）`/clash` 409 暴露配置状态

- 证据：未启用兼容平面时返回 `no Nextin target configured: set trojan_enable or clash_bridge`；
- 建议：错误文本泛化，细节只写服务端日志。

### I-1（已知架构风险）认证设备可让服务端访问任意目标（SSRF/开放中继）

- 证据：e2e 中客户端经隧道访问 `127.0.0.1` 成功；
- 影响：设备凭据泄露后可访问内网/云元数据；
- 建议：出口 ACL（默认拒绝 loopback/RFC1918/`169.254.169.254`）。

### I-2（设计取舍）`Origin: null` 回退

- 现状：仍需双提交 token，跨站无法伪造；残余风险依赖 CSP + HttpOnly；
- 建议：监控 `null_origin_allowed` 频率。

### I-3（已知限制）元数据可见

- SNI/ALPN/端口/时序/握手大小对 ISP 可见；无 ECH/混淆/多跳。

### I-4（运维）反代后按 IP 限速合并

- 应用不信任 X-Forwarded-For（安全上正确），反代后限速退化为全局桶；限速应放反代层。

## 4.4 未测试 / 需要补充

- `go test -race`（Linux CI 加 `CGO_ENABLED=1`）；
- 真实浏览器 Passkey 全流程（单测已覆盖断言校验）；
- DoS/资源耗尽（仅做了上限代码审查）；
- Windows 命名管道 DACL 的越权尝试；
- 第三方依赖之外的供应链（签名/SBOM 未做）。

## 4.5 方法论总结

1. **先看威胁模型**，避免把"已知限制"当新漏洞，也避免漏掉真实边界；
2. 拒绝路径必须可观测（reason/origin），否则排查成本指数级；
3. 抗降级要用"经典客户端必须失败"的实验证明，而不是读代码；
4. 安全测试与功能测试共用同一套本地实例即可，**线上只做只读探测**；
5. 任何放宽（如 `Origin: null`）都要写清条件与残余风险，并留审计。
