# GUIDE 模式（LibreLive 风格和弦引导）

> 状态：**代码已完成并编译通过，尚未烧录**（`build-str` / `build-perc` 已就绪）。
> 默认模式仍然是自由演奏；GUIDE 只能通过物理模式键切换进入。

## 1. 它是什么

一个“跟着灯弹和弦”的模式：

1. 目标垫的灯带 **2 Hz 闪烁**（屏幕底部键条同步高亮该键）；
2. 玩家按下该垫 → 播放**整个和弦**（弦乐板：3–4 个音同时；打击板：一组鼓）；
3. 和弦按谱面时长响完 → 灯自动跳到下一个垫；
4. 玩家随时可以按别的垫自由演奏，只有按对目标才推进引导。

## 2. 模式循环

| 板子 | 模式顺序（按一次 GPIO39 切一个） | 默认 |
|---|---|---|
| `Embryo-Str` | STRINGS → BLE → **GUIDE** | STRINGS |
| `Embryo-Perc` | DRUM → PIANO → BLE → **GUIDE** | DRUM |

屏幕顶栏胶囊显示当前模式，GUIDE 为琥珀色。

## 3. 键位 → 和弦 / 鼓组

### 弦乐板（8 个触摸条，4 行 × 2）

物理排布（从左到右、从上到下）：`1 2 / 4 3 / 5 7 / 8 6`

| 键 | 和弦 | MIDI 音 |
|---|---|---|
| K1 | Dsus2 | 62 64 69 74 |
| K2 | Bm7 | 59 62 66 69 |
| K3 | Gsus2 | 67 69 74 |
| K4 | A | 69 73 76 |
| K5 | Dmaj7 | 62 66 69 73 |
| K6 | Bm | 59 62 66 |
| K7 | Gmaj7 | 67 71 74 78 |
| K8 | A7 | 69 73 76 79 |

（K5–K8 是自由演奏用的同调扩展和弦，GUIDE 曲目只走 K1–K4。）

### 打击板（9 个矩阵键）

| 键 | 声音（GM 鼓号） |
|---|---|
| K1 | kick 36 + closed hat 42 |
| K2 | snare 38 |
| K3 | closed hat 42 |
| K4 | open hat 46 |
| K5 | low tom 45 |
| K6 | clap 39 |
| K7 | ride 51 |
| K8 | crash 49 |
| K9 | kick 36 + snare 38 |

## 4. 内置曲目：D 大调和弦谱

**D 大调**（2 个升号），♩=113，每个和弦 **2 小节**（4248 ms），8 步循环：

```
第 1–2 小节   Dsus2   (K1)
第 3–4 小节   Bm7     (K2)
第 5–6 小节   Gsus2   (K3)
第 7–8 小节   A       (K4)
第 9–10 小节  Dsus2
第 11–12 小节 Bm7
第 13–14 小节 Gsus2
第 15–16 小节 A        → 循环
```

> 只内置和弦谱（和声进行），不含原曲录音/旋律；音色用板载钢琴采样实时演奏。

## 5. 操作流程

```
切到 GUIDE
  → K1 灯闪
  → 按 K1：Dsus2 和弦响起，灯常亮
  → 每个和弦 4.2 秒；后半段开始，下一个键的灯**按拍子闪**
     （113 BPM，一拍 531 ms，每拍最后 180 ms 亮，最后一闪正好落在
      下一个和弦进来的那一刻）
  → 拍点上按下一个键，或提前按也可以直接进入下一和弦
  → 8 步后回到 K1，循环
```

- **按拍闪灯**：不是自由闪烁，而是跟着 113 BPM 的拍子，最后一下亮在换和弦的瞬间，方便卡拍。
- **伴奏织体**：每拍一个和弦柱式（531 ms 重击一次，重击前先“抬踏板”释音），每两拍加一次根音低音；和谱面的右手柱式和左手低音走向一致。
- 不按就一直是同一个灯闪（不会自动走）。
- 按错键：那个键自己的和弦会响（自由演奏），但引导不推进。

## 5.1 桌面 App（两机同屏）

`host/app/` 下有一个本地网页应用，把两块板 LCD 上显示的内容（模式、NOTE/KEY/
STATUS、键条、电平条、GUIDE 的 NEXT）同时镜像出来：

```powershell
E:\esp\espressif\python_env\Scripts\python.exe host\app\server.py
# 打开 http://127.0.0.1:8730
```

数据来自固件每 250 ms 输出的一行遥测：

```
UI n=C k=1 s=CHORD m=001 v=3 p=8123 mode=3 mn=GUIDE tgt=5 st=2/36
```

运行 App 时它会占用两个串口，烧录前先关掉。

## 6. 屏幕

| 区域 | GUIDE 内容 |
|---|---|
| NOTE | 刚按下的和弦名（C/Dm/Em/F/G/Am/G7/Cmaj7） |
| KEY | 刚按下的键号 |
| STATUS | `CHORD`，下方 `NEXT n  step/total` |
| 底部键条 | 目标键高亮（按自己的键色），其余暗显 |
| 电平条 | 实时输出电平，削波变红 |

## 7. 代码位置

| 文件 | 作用 |
|---|---|
| `components/guide/guide.c` | 和弦/鼓组表、曲目步骤、引导状态机 |
| `components/guide/guide.h` | API（`guide_start/stop/poll/on_pad/led_mask/...`） |
| `components/audio/audio.c` | `audio_play_chord()` / `audio_stop_chord()` / `audio_play_drum_notes()`，MIDI→频率 |
| `main/main.c` | `MODE_GUIDE`、模式切换、按键分发、LED/屏幕 |
| `components/nv3007/nv3007.c` | 新 UI 图元（圆角卡片、键条、电平条） |

## 8. 改曲目 / 改速度

`guide.c` 里：

```c
#define BAR 2105          /* 一小节毫秒数 = 60000*4/BPM */
#define S(p) { BAR, (p) } /* {时长, 键号} */
static const guide_step_t STEPS[] = { S(1), S(5), S(6), S(4), ... };
```

- 换歌：替换 `STEPS`，长度自动由 `STEP_COUNT` 得出（结尾自动循环）。
- 改速度：改 `BAR`（打击板是 `E`，八分音符时长 = `30000/BPM`）。
- 换和弦：改 `PAD_NOTES` 与 `PAD_COUNT_NOTES`（弦乐板 MIDI 音，打击板 GM 鼓号）。

## 9. 已知限制

- 固定速度、固定 36 小节循环，没有前奏/段落切换。
- 没有节拍器 click、没有判定/打分（只做引导）。
- 打击板的“和弦”是分层鼓组，不是音高和弦。
- 和弦音色 = 钢琴采样；同一个音被两个和弦共用时，松开其中一个会一并释放。

## 10. 构建与烧录（尚未执行）

```powershell
$env:IDF_TOOLS_PATH='E:\esp\espressif'
$env:IDF_PYTHON_ENV_PATH='E:\esp\espressif\python_env'
. E:\esp\esp-idf\export.ps1
Set-Location E:\Desktop\InnoX\Plukit-Chorus\firmware

idf.py -B build-str  build
idf.py -B build-perc build

# 确认后：
idf.py -B build-str  -p COM12 flash
idf.py -B build-perc -p COM11 flash
```
