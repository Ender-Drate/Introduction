# 01 · 屏幕（NV3007 428×142）

硬件：2.79" IPS，4 线 SPI，`MADCTL=0x60`，Y 偏移 12，SPI2，20 MHz，模式 0。

## 1.1 弦乐板灰屏：引脚错了

**现象**
弦乐板（COM12）上电后只有背光，整屏均匀灰白，没有 UI。换过两套引脚映射仍然一样。

**根本原理**
NV3007 没有 MISO，ESP32 无法读回“我是谁”。引脚错了也不会报错：`spi_bus_initialize`、`esp_lcd_new_panel_io_spi`、初始化命令全部“成功”，只是信号打到了没有连接的网络。面板停留在上电默认状态（背光亮、无图像），看起来就是灰屏。

**怎么定位**
屏是旧固件能点亮的，说明**旧二进制里一定有正确引脚**。旧固件镜像在 `backup/str_original_4MB.bin`。用反汇编把它挖出来：

```powershell
# 1) 找到日志字符串的虚拟地址（整个 app 段 vaddr = 文件偏移 + 0x3C080000）
#    字符串 "I (%lu) %s: 初始化 NV3007 %dx%d 4-SPI..." 在文件 0x15820
#    → vaddr 0x3C095820
# 2) 在二进制里搜这个地址的 4 字节小端值，得到 l32r 字面量位置 0x200C54
# 3) 反汇编字面量附近，找到引用它的函数
xtensa-esp32s3-elf-objdump -D -b binary -m xtensa --adjust-vma=0x3C080000 `
    --start-address=0x3C281000 --stop-address=0x3C2C2000 str_original_4MB.bin
#   → 3c28c666: l32r a12, 0x3c280c54 (0x3c095820)
# 4) 反汇编这个函数（nv3007_init），读它写进结构体的立即数
xtensa-esp32s3-elf-objdump -D -b binary -m xtensa --adjust-vma=0x3C080000 `
    --start-address=0x3C28C550 --stop-address=0x3C28C7F0 str_original_4MB.bin
```

关键指令（`spi_bus_config_t`）：

```
movi a8, 21      ; mosi_io_num = 21
movi a8, -1      ; miso
movi a9, 20      ; sclk_io_num = 20
```

`esp_lcd_panel_io_spi_config_t`：

```
movi a8, 45      ; cs_gpio_num = 45
movi a8, 40      ; dc_gpio_num = 40     ← 之前以为是 48
l32r a8, 0x1312d00 ; pclk_hz = 20,000,000
```

复位/背光：`a10=47` 走 gpio reset/direction/level（RES），`a10=35`（BLK）。

结论（弦乐板）：**SCLK 20 / MOSI 21 / CS 45 / DC 40 / RES 47 / BLK 35，20 MHz**。
打击板不同：SCLK 2 / MOSI 1 / CS 42 / DC 41 / RES 40，BLK 直接接 3V3。

**修复**
`main/Kconfig.projbuild` 里按角色给默认值，`nv3007.h` 用 `CONFIG_PLUKIT_LCD_*`。弦乐板 `DC=40`。

**验证**
烧录后出现顶部蓝条和三栏文字；`tools/analyze.py` 无关，直接看屏。

**教训**
“初始化日志打印成功” ≠ 屏收到了数据。没有读回通道的外设，只能靠已知可用的固件/示波器确认引脚。

---

## 1.2 花块：DMA 还在读，缓冲区已经被改

**现象**
屏能显示，但局部出现彩色噪点/错位条块，位置随按键变化。

**根本原理**
`esp_lcd_panel_io_tx_color()` 对 SPI 是**异步**的：它把事务排进 SPI 驱动队列就返回，DMA 之后才真正搬运。原始代码在发送前后对 `uint16_t` 缓冲做**原地高低字节交换**：

```c
for (i) data[i] = bswap16(data[i]);
tx_color(...);          // 异步：DMA 还在读这块内存
for (i) data[i] = bswap16(data[i]);   // 立刻改回去 → DMA 读到半新半旧
```

于是面板收到部分正确、部分字节序反了的数据，就是“花块”。

另外，repo 里的注释已经警告过：**同一个窗口的数据不能拆成多次 SPI 事务**，否则 `RAMWR` 会被 CS 时序打断，只写入一部分。

**怎么定位**
- 花块只在大面积/连续刷新时出现 → 怀疑传输期间缓冲被改；
- 把刷新改成“整屏一次 + 发送后不再动缓冲”，花块消失。

**修复**
1. 帧缓冲**永久按面板字节序存储**（`ui_set` 写入时交换一次），发送时不再改内存；
2. 新增 `nv3007_draw_region_raw()`：只设窗口 + `tx_color`，零拷贝；
3. 每次刷新严格 **一个窗口一次 `tx_color`**：整屏直接用 `g_ui_fb`，局部先打包进 `g_ui_tx`（一整块）；
4. 注册 `on_color_trans_done` 回调 + 二值信号量，在复用缓冲前等待完成（超时 8 ms，见 1.4）。

**验证**
清屏、三栏 UI、按键局部刷新均无噪点；连续按 10 次不出现花块。

**教训**
> 交给 DMA 的缓冲区，在完成回调之前不属于你。

---

## 1.3 闪烁：每次按键整屏重绘

**现象**
碰触摸条/敲鼓垫时屏幕“闪一下/雪花”。

**根本原理**
原实现每次按键 `nv3007_ui_clear()` + 全屏重画 + 全屏 `tx_color`。428×142×2 = 121 KB，20 MHz 下约 48 ms；面板扫描与写入重叠 → 肉眼看到撕裂/闪烁，而且主循环被阻塞 48 ms。

**修复**
- 帧缓冲 + **脏矩形**：`ui_set` 记录 min/max x/y，`nv3007_ui_refresh()` 只发变化区域；
- 数值用 `nv3007_ui_text_box()`（先填背景再画字），只脏一小块；
- 三个文本框合并成**一次**刷新（`show_value` 画完再 refresh）。

**验证**
按住/连点屏幕稳定；单次刷新从 48 ms 降到约 10–15 ms。

**教训**
嵌入式 UI 的刷新单位应该是“变化的矩形”，不是“一帧”。

---

## 1.4 传输等待：500 ms 超时把主循环卡 1.5 秒

**现象**
按键后串口 1.5 秒没有任何日志（包括 200 ms 的遥测），之后才恢复；快速连点会丢事件。

**根本原理**
`wait_transfer()` 等待完成信号量，超时设为 500 ms。若回调没有按预期触发（或注册方式不对），一次按键要刷 3 个框 → 3×500 ms = 1.5 s。主循环被卡住，输入自然“失灵”。

后来确认：**SPI panel IO 的完成回调必须在创建时通过 `io_config.on_color_trans_done` 提供**，事后再 `esp_lcd_panel_io_register_event_callbacks()` 不一定被驱动采纳（驱动在创建时把该字段拷进私有结构）。

**修复**
```c
esp_lcd_panel_io_spi_config_t io_cfg = {
    ...
    .on_color_trans_done = on_color_done,   // 创建时就给
    .user_ctx = NULL,
};
```
超时同时从 500 ms 降到 8 ms（一次窗口传输约 4–12 ms）。

**验证**
按键到 `ev` 日志的间隔从 1500 ms 降到 <20 ms；遥测不再断档。

**教训**
超时值不是“保险越大越好”；超时就是最坏情况下的延迟预算。
