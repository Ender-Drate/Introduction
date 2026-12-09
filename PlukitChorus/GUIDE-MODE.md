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

### 弦乐板（8 个触摸条）

| 键 | 和弦 | MIDI 音 |
|---|---|---|
| K1 | C | 60 64 67 |
| K2 | Dm | 62 65 69 |
| K3 | Em | 64 67 71 |
| K4 | F | 65 69 72 |
| K5 | G | 67 71 74 |
| K6 | Am | 69 72 76 |
| K7 | G7 | 67 71 74 77 |
| K8 | Cmaj7 | 60 64 67 71 |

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

## 4. 内置曲目：《Last Christmas》和弦进行

114 BPM，4/4，每小节一个和弦（2105 ms），36 小节循环：

```
C  G  Am F   ×4
F  G  Em Am   F  G  C  C
C  G  Am F   ×3
```

> 这里只内置**和弦谱**，不含原曲录音/旋律/歌词——板子只播 PCM 采样，且音频版权不属于本项目。

## 5. 操作流程

```
切到 GUIDE
  → K1 灯闪
  → 按 K1：C 和弦响起，灯常亮
  → 半小节（约 1.05 s）后，灯先跳到下一个 K5（G），让你有时间准备
  → 小节结束，和弦收尾；按 K5 继续
  → 36 小节后回到第 1 步，循环
```

- **提前半个音节亮下一个灯**：每个音节的后半段，灯带/键条就切到下一个目标；
  此时按下它可以直接提前进入下一步（不用等小节结束）。
- 不按就一直是同一个灯闪（不会自动走）。
- 按错键：那个键自己的和弦会响（自由演奏），但引导不推进。
- 每个音节内会自动补 3 次根音+五度（打击板补 hi-hat），让整小节“有内容”，
  不是一下和弦就空着。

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
