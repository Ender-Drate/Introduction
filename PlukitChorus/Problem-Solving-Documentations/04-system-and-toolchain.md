# 04 · 系统交互与工程/工具链

## 4.1 UI 刷新阻塞输入（“按几次就卡”）

**现象**
连续按键时，输入会“反应不过来”，甚至几秒不响应；日志同时出现断档。

**根本原理**
按键处理里同步调用 `show_value()` → 3 次 `nv3007_ui_refresh()`。每次刷新要等 SPI 传输（早期 25 ms 超时 ×3 = 75 ms，最坏 1.5 s）。主循环在等显示时：
- 不再读输入；
- 不再跑 12 ms 消抖；
- 连续按键的事件被合并/丢弃。

主循环周期 = 输入采样周期。**把显示放进输入路径，就等于把输入频率降到显示刷新频率。**

**修复**
- 按键只记录 `ui_request(note,key,stat)`，不碰 SPI；
- 主循环里最多每 80 ms 画一次（`g_ui_pending` + 时间闸门）；
- 三个文本框合并为一次刷新。

**验证**
按键到显示的延迟 ≤80 ms，但输入采样始终 8 ms；快速连点不再丢事件。

**教训**
UI 是“消费者”，输入是“生产者”，二者必须在时间上解耦。

---

## 4.2 串口日志阻塞任务（没有读端就卡死）

**现象**
接着串口监控时一切正常；关掉监控/拔掉 USB 后，过一会儿输入“失灵”，甚至整机无响应。

**根本原理**
ESP-IDF 的 `ESP_LOGx` 最终走 `vprintf → uart_write`。当 UART TX 缓冲满（对端不读），**写操作会阻塞调用它的任务**。原实现里：
- 触摸扫描任务在掩码变化时打 250 字节的日志；
- 主循环每 200 ms 打遥测。

没有读端 → 触摸任务阻塞 → `g_mask` 停止更新 → 输入彻底失效。

**修复**
- **触摸任务内禁止任何日志**；
- 遥测由主任务低频率输出（`mon` 1 次/500 ms，`T` 1 次/1 s）；
- 热路径（按键处理）只打一行 `ON/OFF`。

**验证**
不接串口监控也能连续演奏；`loops` 心跳持续增长。

**教训**
> 日志是 I/O，不是 printf。任何可能没有消费者的输出都不允许出现在实时路径。

---

## 4.3 Kconfig 必须放在组件目录

**现象**
`sdkconfig.defaults` 里写的 `CONFIG_PLUKIT_ROLE=1` 被忽略，日志提示 `unknown kconfig symbol 'PLUKIT_ROLE'`，生成的 `sdkconfig` 里完全没有 `PLUKIT_*`。

**根本原理**
ESP-IDF 的 Kconfig 收集逻辑（`tools/cmake/kconfig.cmake`）只对**组件目录**做：

```cmake
file(GLOB kconfig "${component_dir}/Kconfig")
file(GLOB kconfig "${component_dir}/Kconfig.projbuild")
```

项目根目录的 `Kconfig.projbuild` 不会被 `COMPONENT_KCONFIGS_PROJBUILD` 收录。放在 `main/`（也是一个组件）才会生效。

**修复**
`Kconfig.projbuild` 移到 `firmware/main/`。

**验证**
`idf.py ... set-target esp32s3` 后 `sdkconfig.perc` 出现完整的 `CONFIG_PLUKIT_*`，引脚/角色正确。

**教训**
ESP-IDF 里“项目级”配置也是组件级的；根目录不是组件。

---

## 4.4 一套代码两个变体：sdkconfig 隔离

**做法**

```powershell
# 打击板
idf.py -B build-perc -D SDKCONFIG=sdkconfig.perc `
       -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.perc" set-target esp32s3

# 弦乐板
idf.py -B build-str -D SDKCONFIG=sdkconfig.str `
       -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.str" set-target esp32s3
```

- `SDKCONFIG` 指定各自的生成文件，互不覆盖；
- `sdkconfig.defaults.<role>` 只写角色（`CONFIG_PLUKIT_ROLE=0/1` 与设备名），引脚默认值由 `Kconfig` 按角色给出；
- 两个 `build-*` 目录独立，切板不用清 build。

**坑**
`sdkconfig.perc/.str` 是生成物，不要提交（已在 `.gitignore`）。改了 Kconfig 后如果旧的 `sdkconfig.*` 还在，新符号会取默认值，必要时删除重生成。

---

## 4.5 ESP-IDF 安装踩坑

| 现象 | 原因 | 处理 |
|---|---|---|
| `install-python-env` 报 `WinError 3: python_env 不存在` | 工具在创建前先 `os.listdir()` 检查目录 | 先 `mkdir E:\esp\espressif\python_env` |
| `git clone --recursive` 卡几十分钟 | 每个子模块拉完整历史 | `--depth 1 --shallow-submodules --recursive` |
| Python 3.14 下装环境/工具异常 | IDF 5.5 官方支持到 3.13 | 用 `py -3.12` |
| `idf.py` 找不到 | 每个 pwsh 进程都要先 `. export.ps1` | 在同一条命令里 source + build |
| 工具链很大 | 约 1.9 GB | 放 `E:\esp\espressif`（C 盘只剩 17 GB） |

---

## 4.6 编译错误：`-Werror=format-truncation`

**现象**

```
main.c:119: error: '%d' directive output may be truncated writing between 1 and 11 bytes into a region of size 8
```

**根本原理**
`snprintf(buf[8], "%d", idx+1)` 里 `idx` 是 `int`，编译器按最坏情况（11 字符）判断可能截断；IDF 默认 `-Werror=all`。

**修复**
缓冲区给足：`char keybuf[16]`。

**教训**
`-Werror` 下，格式化字符串要按类型的最坏宽度留空间。

---

## 4.7 烧录 / 串口占用

| 现象 | 原因 | 处理 |
|---|---|---|
| `could not open port 'COM12': PermissionError` | 监控脚本/串口助手仍占用 | 先停监控（或 `job_kill`），再 `idf.py flash` |
| 烧录后行为像旧固件 | 改了代码但没重新 build（只 flash 了旧 bin） | `idf.py -B build-x build` 再 flash，看启动日志里的 `App version` |
| 屏/音频引脚改了没生效 | 改的是 Kconfig 默认值，但已有 `sdkconfig.str` 覆盖 | 改 `sdkconfig.str` 或删掉重新生成 |

**快速确认版本**

```
I (776) app_init: App version: 6301921
```

---

## 4.8 Flash 分区与 PSRAM

- 8 MB flash，自定义分区：`nvs 0x9000/0x5000`、`phy_init 0xe000/0x1000`、`factory 0x10000/0x3F0000`。
- 应用含 10 个钢琴采样 + 鼓采样 ≈ 3.6 MB，4 MB 分区余量 **12%**。
- 弦乐板 `platformio.ini` 的 `qio_qspi` 说明是**四线 PSRAM**；若换成八线 PSRAM（N16R8），GPIO33–37 被 PSRAM 占用，而弦乐板用 GPIO35（BLK），会直接不工作。换模组前先确认 PSRAM 类型。
