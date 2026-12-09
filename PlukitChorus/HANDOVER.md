# Plukit Chorus 交接文档

> 最后更新：2026-12-08
> 源码仓库：<https://github.com/Embryo-X/Plukit-Chorus>（`origin/main` = `b4d1ed7`）
> 技术栈：ESP-IDF **v5.5.4** + ESP32-S3（8 MB Flash），一套工程两套 Kconfig 变体
> 硬件：打击板 `Embryo-Perc`（COM11）、弦乐板 `Embryo-Str`（COM12）

---

## 1. 项目是什么

Plukit Chorus 是两台 ESP32-S3 硬件乐器，由同一份固件以两个变体编译：

| | 打击板 | 弦乐板 |
|---|---|---|
| 广播名 | `Embryo-Perc` | `Embryo-Str` |
| Role / trackTag | `0x01` / `1` | `0x02` / `2` |
| 输入 | 3×3 矩阵键盘 = 9 键 | 8 路电容触摸 GPIO7–14 |
| 灯带 | 3 条 × 3 灯（GPIO20/21/35） | 1 条 × 8 灯（GPIO38） |
| 功放 | MAX98357A，BCLK48/LRCLK45/DIN47 | MAX98357A，BCLK5/LRCLK6/DIN4，SD15 |
| 屏幕 | NV3007 428×142，SCLK2/MOSI1/CS42/DC41/RES40，BLK 接 3V3 | NV3007，SCLK20/MOSI21/CS45/**DC40**/RES47，BLK35 |
| 音量 | 电位器 GPIO10（ADC1_CH9） | 无，固定音量 |
| 模式键 | GPIO39 → GND | GPIO39 → GND |

两台都带 BLE `Embryo Conductor` 服务（Role/SongData/Control/Status/Meta），
以及板内时间轴 `song_guide`（按曲目亮灯）。

> 旧仓库 `Multi-person-collaborative-instrument`、`ESP32-Piano-With-LED-And-OLED`
> 是**旧的/已编译版本**，引脚与功能都已过时；当前唯一源码在 Plukit-Chorus。

---

## 2. 本次修复了什么

| 现象 | 根因 | 处理 |
|---|---|---|
| 触摸/敲击时屏幕闪烁、花屏 | 每次按键都整屏重绘 428×142（约 24 ms SPI） | UI 保留帧缓冲，只刷新**变化的矩形**（`nv3007_ui_text_box` + `nv3007_ui_refresh`） |
| 同时按多个键只响一个音 | 单键读取 / voice 互相顶掉 | 输入统一返回**位掩码**，每个按住的键独立 voice，最多 8 音 |
| 按住不放会反复重触发 | 电平触发（每轮循环都 note-on） | 掩码**边沿检测** + 每键消抖/迟滞，按住只发一次 |
| 按住时声音会断 | 采样只播一遍 | 钢琴 voice **循环交叉淡化窗口**，并按衰减补偿增益，直到松手才 release |
| 打击板开机 BLE 报 NVS 未初始化 | 未调用 `nvs_flash_init()` | `app_main` 先初始化 NVS 再起 BLE |
| 弦乐板触摸阈值写不进去 | 传感器使能时不允许 reconfig | 先 `disable` → 写阈值 → `enable` → 连续扫描 |

鼓音色仍是一次性（打击乐不适合延音）；`PIANO`/`STRINGS` 模式才延音。

---

## 3. 代码结构

```text
Plukit-Chorus/
├── README.md
└── firmware/
    ├── CMakeLists.txt              # EXTRA_COMPONENT_DIRS=components
    ├── sdkconfig.defaults          # 共用：8MB flash、BLE、4MB app、240MHz
    ├── sdkconfig.defaults.perc     # CONFIG_PLUKIT_ROLE=0
    ├── sdkconfig.defaults.str      # CONFIG_PLUKIT_ROLE=1
    ├── partitions.csv              # nvs / phy_init / 0x3F0000 factory
    ├── main/
    │   ├── Kconfig.projbuild       # 角色 + 全部引脚（改引脚只改这里）
    │   ├── main.c                  # 模式、复音、UI、BLE 初始化
    │   └── CMakeLists.txt
    └── components/
        ├── audio/                  # 8 voice 引擎 + 延音循环 + 鼓采样
        ├── nv3007/                 # SPI 屏 + 脏矩形 UI
        ├── led_bar/                # WS2812，1 或 3 条
        ├── keypad/                 # 3×3 矩阵（打击板）
        ├── touch/                  # 电容触摸（弦乐板）
        ├── button/                 # 模式键
        ├── ble_app/                # Embryo Conductor GATT
        └── song_guide/             # 板内时间轴
```

关键实现：

```text
audio.c      voice 状态机 0=idle 1=attack 2=sustain 3=release；
             piano 在 [30%,90%] 采样区间做 2048 点交叉淡化循环，
             循环增益按 loop 首尾 RMS 比计算（上限 3×）
main.c       mask/new/rel 边沿检测 → key_down/key_up；
             每 8 ms 轮询；模式键单击切换
nv3007.c     ui_set 记录脏矩形；refresh 只发脏区（整宽时整块发）
touch_input.c ESP32-S3 touch v2：6 次 oneshot 取 benchmark，
             阈值 = benchmark×2%（下限 40），迟滞 50%，连续扫描轮询
```

---

## 4. 构建与烧录

本机环境：IDF `E:\esp\esp-idf`，工具 `E:\esp\espressif`，Python 3.12。

```powershell
$env:IDF_TOOLS_PATH='E:\esp\espressif'
$env:IDF_PYTHON_ENV_PATH='E:\esp\espressif\python_env'
cd E:\esp\esp-idf; . .\export.ps1
cd E:\Desktop\InnoX\Plukit-Chorus\firmware

# 打击板
idf.py -B build-perc -D SDKCONFIG=sdkconfig.perc `
       -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.perc" set-target esp32s3
idf.py -B build-perc -p COM11 flash

# 弦乐板
idf.py -B build-str -D SDKCONFIG=sdkconfig.str `
       -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.str" set-target esp32s3
idf.py -B build-str -p COM12 flash
```

两套 `sdkconfig`/构建目录互相独立，可反复切换。镜像约 3.6/3.8 MB，4 MB 分区剩 12%。

> 重新装环境（换机器）：
> `git clone -b v5.5.4 --depth 1 --shallow-submodules --recursive https://github.com/espressif/esp-idf.git E:\esp\esp-idf`
> 然后 `py -3.12 tools/idf_tools.py install --targets=esp32s3` 与 `install-python-env`
> （必须先建 `E:\esp\espressif\python_env` 目录，否则会报 WinError 3）。

---

## 5. 现场验证

串口 115200，每按键打印一行：

```text
I (xxxx) main: keys mask=0x003 new=0x001 rel=0x000
```

- `new` 一次出现多个 bit = 同时按下被正确识别（复音）。
- 按住某键期间 `new` 不应再出现同一个 bit（不重触发）。
- `rel` 出现后才松开对应音。

弦乐板开机还会打印 8 个触摸通道的 baseline/threshold：

```text
I (2050) touch: pad 0 GPIO7 baseline=56269 thresh=1125
```

当前两台实测：均正常启动，`Embryo-Perc` / `Embryo-Str` 广播正常，触摸 8 通道校准通过。

---

## 6. 调试记录（2026-12-09 现场）

| 现象 | 根因 | 修复 |
|---|---|---|
| 屏幕灰屏/花块 | ① DC 引脚应为 GPIO40（不是 48，从旧固件反汇编得到）② 帧缓冲在 DMA 还在读时被原地字节交换 ③ 一个窗口的数据被拆成多次 SPI 事务 | 按旧固件恢复引脚；帧缓冲预交换；每个窗口一次 `tx_color`；用完成信号量串行化 |
| 按 Do/Re/Fa 后声音永不停止 | `pos_fixed` 是 32 位 16.16，样本长度 65664 > 65536，位置在 65536 处溢出回绕，声音在样本尾部无限循环 | 位置改 **uint64**，混音块内快照全部字段并做下标越界检查 |
| 快速连点同一个垫会卡几秒 | 触摸滤波跑在主循环里，而主循环会被显示刷新阻塞；IIR 需要很多次循环才降到释放门限 | 触摸扫描移入**独立 10 ms 任务**；直接用驱动平滑值；固定 10%/6% 门限；基线慢速跟踪 |
| 用一段时间后某个垫"失灵" | 噪声底采用 2 秒窗口最大值，串扰/靠近会把阈值一路棘轮抬高 | 删除自适应噪声项，改固定比例门限 |
| 键盘鬼键 | 上一行按下的键把列放干，下一行读成按下 | 每行扫描前对所有列预充电 |
| 和弦像两个音先后响 | 两指落下相差 20–100 ms，各自起音 | **25 ms 起音对齐窗口**，窗口内的键同一音频块起音 |
| 叠音/换音时“吱吱” | 混音硬削波、最近邻取样、音符在非零处截断、音量过大 | 32 位累加 + 软拐点限幅、线性插值、样本尾 6 ms 淡出、默认音量降到 65% |
| 轻点后要 0.5–1.5 s 才释放 | 触摸 `SMOOTH` 滤波拖尾长，释放等绝对门限 | 改读 **RAW**，峰值骤降一半即释放 |
| 输入偶尔“失灵” | 显示刷新/串口日志在主循环里阻塞 | UI 延后合并（≤12 次/秒）、去掉触摸任务内日志、按键路径不碰 SPI/UART |

---

## 7. 已知限制 / 下一步

- 延音是循环录音，不是物理建模；低音长按可能听到轻微的循环拍频。
- 打击板固件同时打包钢琴/鼓/GM 三套采样以保留 BLE 时间轴，分区余量 12%。
- 触摸阈值开机标定；开机时手压着触摸条会导致阈值偏高，需复位重来。
- `song_guide` 目前两板都用打击轨数据；弦乐轨（`song_data_*_str.h`）尚未接入。
- BLE 的 SongData 分包、CRC、keymap 发音仍是后续工作（协议见旧仓 `ble-protocol.md`）。
- 弦乐板原厂固件已备份在本机 `E:\Desktop\InnoX\backup\str_original_4MB.bin`（未入库）。

---

## 8. 相关链接

- 源码：<https://github.com/Embryo-X/Plukit-Chorus>
- GUIDE 模式说明：[GUIDE-MODE.md](GUIDE-MODE.md)
- 问题档案（按原理整理）：[Problem-Solving-Documentations/](Problem-Solving-Documentations/README.md)
- 旧参考（仅历史价值）：`Multi-person-collaborative-instrument`、`ESP32-Piano-With-LED-And-OLED`
- 本交接仓库：<https://github.com/Ender-Drate/Introduction>
