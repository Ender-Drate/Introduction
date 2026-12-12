# StellaVC 问题解决记录（索引）

本目录记录 StellaVC 开发与上线过程中真实发生、定位并修复的问题，重点写**根因与方法**，而不是"改了哪一行"。

| 文档 | 内容 | 关键词 |
| --- | --- | --- |
| [01-ci-and-packaging.md](01-ci-and-packaging.md) | SHA-256 仓库的 CI checkout 失败、原生构建、Linux 包漏文件、`pipefail` + `grep -q` 假失败 | GitHub Actions、SHA-256、SIGPIPE、归档断言 |
| [02-admin-auth-and-csrf.md](02-admin-auth-and-csrf.md) | 引导流程越阶、CSRF 拒绝缺 Origin、`Origin: null` 回退、运行态配置未重载 | 状态机、可观测性、双提交、双因素 |
| [03-deployment-and-nextin.md](03-deployment-and-nextin.md) | 订阅导入不是 Clash、8444 外网不通、TLS 组验证、无痛升级、反代三要素 | Nextin、Trojan、nginx、自签证书 |
| [04-security-testing.md](04-security-testing.md) | 只读安全测试矩阵、发现与优先级、未测项 | CSRF 矩阵、TLS 降级、SSRF、fuzz |

## 复用这些经验的前提

- 服务端版本 ≥ v1.0.5（含 `Origin: null` 回退、审计记录 Origin、引导阶段校验）；
- 部署方式为"state 目录 + 反代 + systemd/tmux 常驻"；
- 客户端为 Windows/Linux 的 `stellavc-client`，或 Nextin（走 `/clash` + Trojan 兼容平面）。

每个问题都按同一结构记录：**现象 → 根因 → 修复 → 验证 → 教训**，便于直接套用到下一个项目。
