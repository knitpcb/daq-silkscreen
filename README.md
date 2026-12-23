# DAQ 千兆采集板 · 丝印位号重叠

[English version](#english)  ·  [**下载改前和改后工程 · Download both Altium projects**](./daq-silkscreen.zip?raw=true)  ·  [核对结果](expected.txt)

同一处的 R85 和 R86，Knit 把字分开了。录屏里 224 项写回读一致，离线丝印检查仍有 84 项。另附同起点的独立改版，14 对同面同点降至 0。投板前另跑 AD 规则检查。

压缩包内有改前和改后两个独立的 AD 工程、两种语言的指令、对照数据和本地校验脚本。请保留文件夹结构，先在工程副本上试用。

## 自己试一次

1. 下载并解压上方的 `daq-silkscreen.zip`。复制一份 `before` 文件夹，在 Altium Designer 打开副本中的 `DAQ_1G_Ethernet.PrjPcb`，打开同目录的 PCB。安装并连接 [Knit](https://knitpcb.com) 后，在新对话中核对选择的工程。
2. 使用下面这条要求。核对本次改动范围再执行。保留原件，避免同时打开多个同名工程。
3. 核对 R85 和 R86 的文字是否分离、对应器件有无移动、可见位号是否仍为 222。目标是两行可读，位置和数量可能因工具版本而异。再查 F1、底面 RF2、残留方向、字形和 DRC。
4. 在未修改的解压目录运行 `python verify.py`，将输出与 [expected.txt](expected.txt) 比较。脚本使用 Python 3.9 或更高版本的标准库，只读固定的两份文件，先核对文件摘要，不连接服务。你自己保存过的副本不适用原摘要。

> 请只调整正反两面的丝印文字和必要的位号引线，让位号清晰易认、同组方向和字号统一，字高至少 0.60 mm、笔画至少 0.10 mm，保留接口、电源和极性标记的原意。

## 数值怎么来的

**打开文件。** 下载版的工程文件名去掉了原录屏里的 `04-` 前缀。解压后复制 `before` 文件夹，在副本中打开 `DAQ_1G_Ethernet.PrjPcb` 和 `DAQ_1G_Ethernet.PcbDoc`。运行完请在 Altium Designer 里确认副本保存状态，关闭前按需保存，重新打开后再检查位号。

原始录屏与本仓库共用同样的初始丝印数据。核对了 241 条可见文字的内容、面别、位置、方向和字号。其中 222 条是器件位号，其余是其他标记。试验特意设置了错位。

- **录像中的那一次**　Knit 报告写入并读回 224 项，包含 222 项文字更新和 2 条位号引线。离线检查提示从 396 项降到 84 项，C111 等位号的朝向仍要核对。当时没有运行 AD 原生 DRC。面板上的 223 是操作分组数，224 是回读项数。面板的写入状态和对话区对保存的描述不同，单凭该回执无法判断文件最终有没有保存。
- **下载的参考改版**　`after` 是另一次运行的结果。两块板都保留了 222 个可见位号，器件位置未变。只统计同一面、定位点坐标完全相同的位号，14 对降到 0 对。这组数据可以在 [labels.csv](labels.csv) 中逐条核对。请另外检查字形间距和可读性。参考改版新增 19 条顶层丝印线段，字高以 1.0 mm 为主。线段数量与引线数量的统计口径不同。

| 位号 | 初始定位点 X / Y（mm） | 参考改版 X / Y（mm） |
|---|---|---|
| R85 | 75.34620 / 40.89653 | 76.47120 / 41.34864 |
| R86 | 75.34620 / 40.89653 | 76.47120 / 40.03588 |

坐标表以板框外接矩形左下为原点，单位为毫米，X 向右，Y 向上。底层保持顶视投影。此工程用于教学，实际投产请独立完成规则、电气连接和工艺复核。界面、安装和操作以使用的版本为准。

## English

The download includes both projects, the instructions, comparison data and the verification scripts. Keep the folder structure intact.

**DAQ Gigabit Ethernet board · Silkscreen labels**

Download and extract [`daq-silkscreen.zip`](./daq-silkscreen.zip?raw=true). Duplicate `before`, open the copy of `DAQ_1G_Ethernet.PrjPcb` in Altium Designer and select its PCB. Choose the copy in a new [Knit](https://knitpcb.com) chat. Check the scope before applying this request.

> Adjust only the silkscreen text on both sides and any necessary designator leaders. Make the labels legible. Keep size and orientation consistent within groups. Use a minimum text height of 0.60 mm and stroke width of 0.10 mm. Preserve the meaning of connector, power and polarity markings.

**What to check.** Look between the pair of resistors R85 and R86 and the corresponding labels. The test deliberately placed their top-side text anchors at the same point. The two placements must not change. The downloadable boards are a separate result from the recorded run. Use the live recording to understand the operation, not to identify the exact letter sizes, leader count or offline issue count in the attached result.

| Measurement in the archived files | before | after |
|---|---:|---:|
| Visible designators, top + bottom | 172 + 50 | 172 + 50 |
| Same side and exact same anchor | 14 pairs | 0 pairs |
| Anchor outside board bounding box | 8 | 0 |
| Text below the height or stroke minimum | 16 | 0 |

Compare the actual text extents and component bodies on both sides. A clean anchor test says nothing about glyph overlaps. Check mask, polarity, pin 1 and clearance in Altium.

**Open the right file.** The recorded project name starts with `04-`. The download omits this prefix. In the copied folder open `DAQ_1G_Ethernet.PrjPcb` and `DAQ_1G_Ethernet.PcbDoc`. The recording uses the prompt in [try-zh.txt](try-zh.txt). [try-en.txt](try-en.txt) is the English translation. The report shows 223 operation groups and 224 readback items. Its save status and the chat reply differ. Verify the saved file in Altium Designer and check the labels again after reopening it.

Use `python verify.py` in a pristine copy of the extracted project to reproduce the archived measurements. Requires Python 3.9 or later, standard library only. No network access or board writes. The input files are identified by fixed SHA-256 hashes. The coordinate tables use mm from the lower-left corner of the board bounds, top-view projection on both sides. Keep your run separate from the reference files. Results may change with software versions. This is a training example and requires an independent engineering review before fabrication.
