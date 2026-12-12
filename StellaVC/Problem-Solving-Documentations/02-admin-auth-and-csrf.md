# 02 · 管理后台认证与 CSRF：从"每个操作都 403"到根因

> 时间：2026-12-12
> 相关 issue/PR：#15/#16、#17/#18、#19/#20
> 结论先行：**审计里没有记录的信息，等于不存在；先把"拒绝原因"变成可观测数据，再谈修复。**

---

## 2.1 引导流程越阶：没设密码也能 `totp-begin`

### 现象

运维在尚未设置密码的引导阶段，直接 POST `action=totp-begin` 得到 302，服务端生成了待确认 TOTP 密钥；Passkey 注册接口同样不检查前置阶段。会话不会被建立（`finish` 有校验），但流程可以乱序。

### 根因

`bootstrapSubmit` 的 `totp-begin` / `totp-confirm` 只校验引导令牌，**没有校验 `bootstrapStage`**；顺序只由页面 UI 保证。

### 修复

服务端按数据库状态强制：

| 动作 | 允许阶段 |
| --- | --- |
| `password` | `password` |
| `totp-begin` / `totp-confirm` | `secondfactor`（密码已设） |
| `finish` | `finish`（密码 + 第二因素） |
| Passkey 注册 | `secondfactor`，否则 409 |

越阶请求写审计 `auth.bootstrap.stage_reject`，返回明确错误；新增测试覆盖四类越阶 + 正确顺序回归。

### 教训

- **UI 顺序不是安全边界**；任何状态机都要在服务端按持久状态校验；
- 越阶操作即使"最终建不了会话"，也会造成误导与潜在资源浪费（pending secret）。

---

## 2.2 CSRF 拒绝日志不含 Origin，无法定位

### 现象

线上后台"任何操作都 403"，审计只有：

```
reason=origin mismatch ip=127.0.0.1
```

不知道浏览器实际发的是哪个 Origin，只能猜（端口？www？http？null？）。

### 修复

在拒绝审计中追加收到的 Origin（仅可打印 ASCII、截断 120 字符、缺失写 `<missing>`），不记录 token/cookie：

```
reason=origin mismatch origin=https://dashboard.builddream.top:8443 ip=127.0.0.1
```

### 教训

- 安全拒绝要记录"为什么拒绝"的**判定输入**（不泄露秘密的前提下）；
- 可观测性不是"锦上添花"，没有它排障就是盲猜。

---

## 2.3 `Origin: null`：浏览器的不透明来源导致全站 403

### 现象

审计最终给出：

```
reason=origin mismatch origin=null ip=127.0.0.1
```

用户 `location.origin` 明明是 `https://dashboard.builddream.top`，但浏览器提交表单时把 Origin 发成了字面量 `null`（不透明来源：sandbox 文档、注入 UI、特殊代理环境）。

### 根因

`checkCSRF` 要求 Origin 与 `admin_origin` 精确相等，`null` 永远不匹配。

### 修复（v1.0.5）

`Origin: null` 时不直接拒绝，**回退到双提交校验**，全部满足才放行：

1. 有 `X-CSRF-Token` 头或 `csrf` 表单字段；
2. 与 CSRF Cookie 恒定时间相等；
3. 已登录会话还需 `sha256(token) == session.csrf_hash`。

通过后写审计 `security.csrf.null_origin_allowed`；缺失 Origin 与其它任意不匹配值仍然 403。

### 安全权衡

- 攻击者页面读不到受害者的 CSRF Cookie，无法伪造匹配 token，双提交仍然有效；
- `SameSite=Strict` 让跨站请求不携带 Cookie，进一步限制；
- 残余风险：若页面被 XSS 控制，Origin 层不再提供额外保护（依赖 CSP 与 HttpOnly 会话）。

### 教训

- 浏览器兼容问题要靠**观测数据**（3 个 value 的差异）定位，不要靠猜代码；
- 放宽安全校验必须**只放宽必要条件**（这里仅 `null`），并留下审计痕迹。

---

## 2.4 运行态配置未重载：改了 `config.yaml` 但进程还是旧值

### 现象

配置文件和 `grep admin_origin` 都显示 `https://dashboard.builddream.top`，但后台仍报 origin mismatch。更早的 `stellavcctl admin init` 打印的引导链接是 `http://localhost:8081/...`——这是关键线索。

### 根因

配置文件在服务启动后被修改，**进程没有重启**；进程内仍是旧的 `admin_origin`（`http://localhost:8081`），导致：
- 生成的引导链接用旧 origin；
- 浏览器用 https 访问时 Origin 不匹配。

### 修复与预防

- 改配置后必须重启；
- 启动日志里 `admin plane listening ... origin=... rpid=...` 是核对运行态的可靠依据；
- 排障顺序：先看进程日志的 origin，再做 curl origin 测试，最后才怀疑浏览器。

### 教训

- "文件是对的"不等于"运行态是对的"；
- CLI 输出（如引导链接的 host）经常是运行态配置的第一手证据。

---

## 2.5 CSRF 排障的可复用阶梯

1. `stellavcctl audit tail` 读 `reason=`（不要猜）；
2. 需要时升级到 v1.0.4+，读 `origin=` 真值；
3. 用带 cookie+csrf 的 curl 复现：`401` = CSRF 通过、认证失败；`403` = CSRF 拒绝；
4. 只有到这一步才去看浏览器扩展/代理/标签页；
5. 若 `origin=null`，确认是浏览器不透明来源，再评估 2.3 的回退是否适用。
