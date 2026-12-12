# 01 · CI 与发布打包：4 个真实故障与修法

> 时间：2026-12-12
> 相关 issue/PR：#1/#2、#3/#4、#5/#6、#11/#12、#13/#14
> 结论先行：**发布流水线要能证明"包里有什么"，而不是"应该有什么"。**

---

## 1.1 仓库是 SHA-256 对象格式，`actions/checkout` 直接失败

### 现象

首次 tag 构建在 Checkout 步骤失败：

```
fatal: couldn't find remote ref 55aa9e45d81eccc202e4bd476f42df18d3f0d7be9246ba46a9a17e4eaff833bc
```

按提示加 `fetch-depth: 0` 后变成：

```
fatal: mismatched algorithms: client sha1; server sha256
```

### 根因

- 该仓库是 **SHA-256 对象格式**（commit id 64 位十六进制）；
- `actions/checkout@v4` 内部用 `git init` 初始化工作区，**默认 SHA-1**，随后向 SHA-256 远端 fetch，git 直接以算法不匹配拒绝；
- 第一次报"找不到 ref"是 checkout 按**裸 SHA** 浅取，GitHub 对 SHA-256 仓库不接受这种 refspec。

### 修复

放弃 `actions/checkout`，改为显式初始化：

```yaml
- name: Checkout (SHA-256 object format)
  run: |
    set -euo pipefail
    git init --object-format=sha256 .
    git remote add origin "https://github.com/${GITHUB_REPOSITORY}.git"
    git fetch --depth=1 --no-tags origin "+refs/heads/*:refs/remotes/origin/*"
    git fetch --depth=1 --tags origin "+refs/tags/*:refs/tags/*" || true
    git checkout --detach "${GITHUB_SHA}"
```

### 教训

- 2025 年后新建仓库可能是 SHA-256；主流 action 的兼容性要单独验证；
- 失败信息里的 `client sha1; server sha256` 已经把答案写在脸上，**先读 git 对象格式**，不要反复调 `fetch-depth`。

---

## 1.2 Linux 发布包缺 `stellavcctl`（管理 CLI）

### 现象

用户下载 `stellavc-1.0.x-linux-amd64.tar.gz` 后发现没有 `stellavcctl`；Windows zip 里有。

### 根因

打包脚本用了通配符：

```bash
cp dist/linux-amd64/stellavc-* "$LROOT"/
```

`stellavcctl` **不含连字符**，`stellavc-*` 匹配不到；Windows 侧用的是 `*.exe`，所以没漏。v1.0.0/v1.0.1 的 Linux 包都缺它。

### 修复

1. 显式列出四个二进制复制；
2. 打包后对 `tar -tzf` / `unzip -l` 做**归档断言**，缺任何一个就 `exit 1`；
3. 打印归档内容到 CI 日志，便于人工复核。

### 教训

- 发布产物必须有**机器可验证的清单**；
- 命名规则（连字符/大小写/前缀）是打包脚本的经典陷阱。

---

## 1.3 归档断言在 `pipefail` 下假失败（SIGPIPE）

### 现象

修好 1.2 后重新构建，Package 步骤又失败：

```
tar: stdout: write error
ERROR: missing stellavc-server in linux archive
```

实际归档是完整的。

### 根因

断言写成了：

```bash
tar -tzf archive | grep -qx ".../stellavc-server"
```

`grep -q` 命中即退出并关闭管道，`tar` 收到 SIGPIPE 以非零退出；脚本开了 `set -o pipefail`，整条管道被判失败。

### 修复

先捕获清单到变量，再用 here-string 匹配（不产生管道）：

```bash
LINUX_LIST="$(tar -tzf "dist/stellavc-${VERSION}-linux-amd64.tar.gz")"
grep -qx "stellavc-${VERSION}-linux-amd64/${bin}" <<< "$LINUX_LIST" || exit 1
```

并用正例 + 负例（故意缺一个文件）在本地验证断言确实会失败。

### 教训

- `pipefail` + `grep -q` 是经典组合坑；要么去掉 `-q`，要么避免管道；
- 断言本身也要测试，否则可能"永远失败"或"永远通过"。

---

## 1.4 发布资产替换策略

- v1.0.0 资产（Windows 交叉编译）在 v1.0.1 发布后**删除并标注取代**，避免有人下到未在 Linux 验证的包；
- 之后每次修复都用新 tag（v1.0.2 → v1.0.5），旧版本保留说明，不覆盖 tag；
- 版本号注入尚未实现（二进制 `version` 仍是硬编码 `1.0.0`），核对版本请用 `sha256sum` 与包名，而不是 `--version`。

### 教训

- "发版"与"合并"是两件事：合并只进 main，tag 才产出资产；
- 覆盖已发布的 tag 会造成不可复现，宁可发 v1.0.x。
