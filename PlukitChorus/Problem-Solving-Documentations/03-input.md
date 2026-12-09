# 03 · 输入（电容触摸 + 矩阵键盘）

弦乐板：ESP32-S3 touch v2，8 个金属条（GPIO7–14）。
打击板：3×3 矩阵（行 7/6/5，列 17/16/15）。

## 3.1 松手后要 0.5–1.5 秒才释放

**现象**
快速点一下，`R`（原始掩码）要 0.5–1.5 秒才回 0；连点会“粘住”。

**根本原理**
最初读的是驱动滤波后的 `TOUCH_CHAN_DATA_TYPE_SMOOTH`。该数据经过 IIR 平滑，**拖尾很长**；而释放判定是“落到基线的 6% 以下”这个绝对门限，于是手指离开后还要等滤波器慢慢衰减。

**修复**
1. 改读 **`TOUCH_CHAN_DATA_TYPE_RAW`**（未滤波，响应即时）；
2. 释放改成**下降沿判定**：记录本次按下的峰值 `peak_delta`，当 `delta < peak_delta/2` 立即释放。

```c
if (!p->pressed) {
    if (delta >= press_threshold) { p->pressed = true; p->peak_delta = delta; }
} else {
    if (delta > p->peak_delta) p->peak_delta = delta;
    if (delta < release_threshold || delta < p->peak_delta / 2) p->pressed = false;
}
```

**验证**
快速连点 10 次，每次 `R 0x001 → 0x000` 在 30–80 ms 内完成。

**教训**
“触摸值”有两条：原始值和滤波值。**判定用原始值 + 自定滤波**，不要用慢滤波的输出做实时判定。

---

## 3.2 用一阵后某个垫“失灵”

**现象**
连续弹几分钟后，某个垫需要非常用力才触发，重启又正常。

**根本原理**
自适应噪声底采用“**2 秒窗口内的最大 delta × 4**”：

```c
noise_press = max_variation * 4;                 // max_variation = 2s 内最大 delta
press_threshold = max(baseline * 8%, noise_press);
```

手靠近、邻垫串扰、温漂都会在窗口里产生一次较大的 delta，被当成“噪声”学进去；`max_variation` 每 2 秒只衰减 1/8，**阈值只升不降（棘轮效应）**，最终超过正常触摸的 delta。

**修复**
删除自适应噪声项，改**固定比例门限**：

```
按下：baseline × 10%（下限 600）
释放：baseline × 6%（下限 300）
```

基线只做**受限的慢漂移**：

```c
if (delta < press_threshold / 2) baseline = (baseline*255 + v) / 256;
```

（只有接近静止时才跟踪，避免把悬停/残余电荷吸进基线。）

**验证**
连续使用、反复触摸后所有垫灵敏度一致；不再出现“重启才好”。

**教训**
“自适应”必须有上界和对称的衰减；只取最大值的学习器天然会棘轮。

---

## 3.3 串扰/误触：碰到一个垫，另一个也响

**现象**
按 A 垫，B 垫也触发（尤其相邻）。

**根本原理**
电容触摸是**互电容/自电容耦合**：手指靠近不仅改变目标垫，也会轻微改变邻近垫的对地电容。若阈值贴着噪声底，就会误判。

**修复**
- 阈值用 10% 基线（而非贴着噪声）；
- 释放 6%，带迟滞；
- 每个垫独立的 12 ms 标志位消抖（见 3.6）。

**验证**
按单垫只亮一个键；`T` 遥测中邻垫 delta 远低于阈值。

**教训**
触摸阈值要留出“邻垫耦合”的余量，不能只按噪声设计。

---

## 3.4 连续扫描导致任务看门狗

**现象**
上电约 5 秒后 `task_wdt: IDLE0 ... CPU 0: main`，系统卡顿/重启。

**根本原理**
`TOUCH_SENSOR_DEFAULT_BASIC_CONFIG` 的 `meas_interval_us` 默认 **32 µs**。8 个通道 → 每个通道每 32 µs 测一次，扫描完成中断频率达到数 kHz；中断+驱动处理把 CPU 占满，IDLE0 得不到调度，触发 5 秒任务看门狗。

**修复**
```c
sens_cfg.meas_interval_us = 5000.0f;   // 5 ms / 通道，8 通道整轮 40 ms
```
触摸响应仍然远快于手指（>100 ms 动作）。

**验证**
连续运行 20 秒无 WDT；`loops`（音频任务心跳）稳定增长。

**教训**
“扫描越快越好”是错的；中断频率是硬预算。

---

## 3.5 轮询里读 BENCHMARK 会死锁

**现象**
主循环卡在 `touch_channel_read_data()`，看门狗复位；backtrace 指向 `touch_priv_channel_read_data`。

**根本原理**
`TOUCH_CHAN_DATA_TYPE_BENCHMARK` 的读取会等待“扫描完成”锁；在连续扫描模式下每 8 ms 读一次，会和驱动的扫描/滤波流程互相等待，形成死锁。

**修复**
- 轮询只读 `RAW`/`SMOOTH`；
- 基准值只在初始化时读一次（或自己维护基线）；
- 阈值配置放在 `touch_sensor_disable()` 之后、`enable()` 之前（驱动要求）。

**验证**
连续运行无死锁；初始化日志出现 8 个 pad 的 baseline。

**教训**
驱动的“只读诊断数据”不一定是无锁的；热路径只碰文档保证可并发读的类型。

---

## 3.6 标志位消抖（最终方案）

**要求**：非阻塞、每次电平变化重置计时、稳定超过阈值才产生一次事件、业务取走即清零、每个键独立。

```c
typedef struct {
    bool    last_raw;
    bool    stable;
    int64_t change_ms;
    bool    ev_down, ev_up;
} key_deb_t;

// 每轮：
bool r = raw & bit;
if (r != k->last_raw) { k->last_raw = r; k->change_ms = now; }   // 毛刺被吞
if (now - k->change_ms >= 12 && k->stable != r) {
    k->stable = r;
    if (r) k->ev_down = true; else k->ev_up = true;
}
if (k->ev_down) { k->ev_down = false; key_down(i); }             // 取走即清零
if (k->ev_up)   { k->ev_up   = false; key_up(i); }
```

**为什么不用“持续时间”消抖**
矩阵键盘原实现是 `if (now - change_time >= 30ms && stable != raw)`。读数若有抖动，`change_time` 被不断刷新，**30 ms 永远到不了**，stable 卡在旧值 → 表现为“按键自己按住”。

**验证**
`R` 与 `ev` 日志一一对应；按住 3 秒只有一次 `ON`、一次 `OFF`。

**教训**
消抖状态机要“计数/标志”，不要依赖“距离上次变化的时间”这种会被抖动重置的量。

---

## 3.7 矩阵键盘鬼键

**现象**
按一个键，另一个不相干的键也被识别；或按住一个键时出现第二个音。

**根本原理**
矩阵扫描是“逐行拉低、读列”。列线有对地电容，被上一行的按键放电后**不会立刻回到高电平**（内部上拉 ~45 kΩ，恢复慢）。下一行扫描时这一列仍是低 → 被误判成“当前行也有键按下”。

**修复**
**每行扫描前给所有列预充电**：

```c
static void cols_precharge(void) {
    for (c) { gpio_set_direction(col, OUTPUT); gpio_set_level(col, 1); }
    delay_us(80);
    for (c) { gpio_set_direction(col, INPUT); gpio_set_pull_mode(col, PULLUP_ONLY); }
    delay_us(30);
}
```

**验证**
打击板实测：每次按键 `R` 只有一个 bit，30–80 ms 内回 0：

```
R 0x002 → ON SNARE → R 0x000
R 0x004 → ON HAT   → R 0x000
```

**教训**
矩阵扫描的“列恢复时间”是硬件常数，靠延时猜不如主动充电。

---

## 3.8 K6/K7 灯珠顺序（弦乐板）

**现象**
按 K6 亮的是 K7 下面的灯，反之亦然。

**根本原理**
WS2812 是串行链，物理灯珠顺序由 PCB 走线决定，和逻辑键号无关；这块板 K6/K7 两段走线交叉了。

**修复**
在 `led_bar.c` 里给“逻辑键号 → 物理灯珠”加映射，只对弦乐板生效：

```c
#if CONFIG_PLUKIT_ROLE == 1
static const uint8_t LAMP_MAP[8] = { 1, 2, 3, 4, 5, 7, 6, 8 };  // K6↔K7
#else
static const uint8_t LAMP_MAP[9] = { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
#endif
```

颜色也跟着 `LAMP_MAP` 走，保证“键 k 的颜色”出现在“键 k 的灯”上。

**教训**
灯珠顺序是硬件属性；用一张映射表隔离，不要改业务索引。
