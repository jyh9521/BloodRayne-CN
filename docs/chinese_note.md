# *BloodRayne: Terminal Cut* 汉化技术笔记与开发日志

本文档记录项目在逆向分析、引擎机制验证、工具开发与问题排查过程中的实测结论与历史变更。变更记录按时间倒序排列（最新记录位于最上方）。

---

## 一、引擎机制速查

以下结论均由游戏文件实测及 `rayne1.exe` 反汇编确认，可直接作为工程依据。

### POD3 封包格式

```text
0x000  "POD3"
0x004  u32       文件头 CRC = crc32_mpeg2(file[0x008:0x120])
0x008  char[80]  注释
0x058  u32       文件数
0x05C  u32       审计记录数
0x060  u32       revision
0x064  u32       priority
0x108  u32       索引偏移
0x10C  u32       用途不明，原样保留
0x110  u32       名字表字节数   ★ 增删文件或改名时必须重算
0x120  ...       文件数据（按索引顺序连续排列）
<idx>  索引项 × N，每项 20 字节：名字偏移 / 大小 / 数据偏移 / 时间戳 / crc32_mpeg2(数据)
<名字表>  以 NUL 分隔
<审计区>  每条 312 字节，纯开发期记录，引擎不读
```

- **校验算法**：`CRC-32/MPEG-2`（多项式 `0x04C11DB7`，初始值 `0xFFFFFFFF`，不反射，末尾不异或）。
- **往返一致性**：`podtool.py` 对六个语言包执行“解包 → 重打包”后，输出与原文件逐字节一致。

### 文本与双字节支持

- 各语言对应独立 POD，其中 `ENGLISH.POD` 仅 405 KB。
- 43 个关卡/剧情 `.txt` 文件采用 `键, 说话人, 正文` 格式。
- `MSGLIST.TXT` 为 UI 字符串表，采用 `"英文原文", "译文"` 成对格式，前 6 行为元数据：第 4 行是双字节开关，第 6 行是字体名标记。
- 英文基准导出总计 **2243 条 / 约 15,000 词**（`voice` 1342、`hud` 405、`ui` 496）。
- `CreateFontA` 调用位于 `0x578C14`，传入 `fdwCharSet = 1`（`DEFAULT_CHARSET`），未硬编码 Shift-JIS，无需修改 exe；实测在中文 Windows 下可直接运行，**无需 Locale Emulator**。

### 位图字体格式

- `0x446457` 按语言 ID 分发字体资源：`6` 走 `dbcsfont.fnt`（双字节路径）。
- **`.TEX`**：792 字节头 + 亮度平面 + Alpha 平面（两个 8-bit 平面）；头部 u32 为 `[2, 2, width, height, 0, 0, 0xFF000000, 0xFFFFFFFF]`。
- **`.FNT`**（v1001 纯文本）：`码位,x,y,宽,高,顶部间距,u0,v0,u1,v1`，其中码位为多字节编码的大端整数值。
- 原版日文图集仅包含译文实际用到的 1221 个字形，并非全量字库。

### 语言 ID 映射

跳转表位于 `0x4E79B0`：**1=EN, 2=FR, 3=IT, 4=ES, 5=DE, 6=JP, 7=RU**。

汉化复用 **JP 槽位（ID 6）**，因为引擎的双字节字体路径已在该槽位完整打通；对应 `rayne1.ini` 中的 `language=JP`。

### 过场动画与内置 SRT 残留

- 游戏 `video\` 目录下全部为 Bink1 格式（`BIKi`，`1280 × 960`，`29.97 fps`）。
- 六个语言版本的视频画面流逐帧哈希完全一致，仅音轨不同；原版采用多语配音，全片无内嵌字幕。
- 仅 `INTRO`（2:51）与 `OUTRO5`（0:28）包含实质对白，其余视频无语音（`TRANS` 仅极少语音，确认不翻）。
- 硬编码视频基名位于 `0x4CE4E9`：`video\ziggurat`、`video\logos`、`video\intro`、`video\demo`；脚本触发的包括阿根廷篇结尾的 `queueVideo(trans)` 与最终 Boss 后的 `queueVideo(Outro1~5)`。
- **编码限制**：`ffmpeg` 仅能解码 Bink，无法编码；硬字幕压制必须使用 RAD Video Tools。
- **Terminal Cut 新增的 SRT 残留逻辑**：
  - 命名规则：`<视频基名>_<语言后缀>.srt`（如 `video\intro_JP.srt`）。
  - 路径拼装点在 `0x57D2C4`，于 BIK 打开函数 `0x57D6F7` 中无条件调用，不受 `subtitleMode` 控制；通过引擎虚拟文件系统（`..\ENGINE\DOSIO.C`）读取，而非 `fopen`。
  - 期望格式：① 序号行（`%d\n`，返回值必须为 1）；② 时间码行 `%d:%d:%d,%d --> %d:%d:%d,%d`（必须正好 8 个字段）；③ **仅限单行文本**；④ 跳过一个空行。
  - 单个视频上限 200 条（`cmp eax, 0xc8`）；每条结构占 `0x408` 字节：`+0` 起始时间（float）、`+4` 结束时间（float）、`+8` 文本（上限 `0x3FF`）。
  - 渲染循环位于 `0x57D989`，按时间戳倒序匹配条目，但实际未实现屏幕绘制（详见下文排查记录）。

---

## 二、发布架构与玩家工具设计

### 1. 发布组件清单

- `JAPANESE.POD`：中文文本与中文字库
- `WORLD.POD`：已修复 `DE_C1CASTLE` 机甲关卡 `dbConversation` 缺字幕问题
- 硬字幕版 `.bik`：针对 `INTRO` / `OUTRO5`（英文语音与日文语音版分别压制，因体积较大单独发布）
- `dist_tool\BloodRayneCNTool.exe`：单文件 Win32 GUI 玩家工具（文本 / 语音 / 视频字幕 / 游戏字体切换 + 高 DPI 鼠标修复）
- 玩家说明（提醒在游戏内选择 Japanese 语言）
- 可选组件 `winmm.dll`（*BloodRayne tweaks 1.7*）：早期计划封装，后在核心包中移除，改为可选外部组件

### 2. 双语音与双基准文本架构

#### 硬约束：中文文本必须运行在 JP 槽位

`0x4463ED` 处调用 `0x57ADC0` 获取当前语言 ID 存入 `esi` 后分发字库：

```text
cmp esi, 7  → fnte_pfd      (RU)
cmp esi, 6  → dbcsfont.fnt  (JP) ★ 双字节字库硬编码绑定在 ID 6
else        → brfont.fnt
```

因此不能通过切换为 EN 槽位来实现“中文字幕 + 英文语音”（会回退到单字节 `brfont.fnt` 导致中文完全无法显示）。无论何种语音组合，游戏本身均需保持 `language=JP`。

#### 语音与过场音轨重定向原理

- `PCVOX.POD` 包含 `SOUND\EN`（3325）、`SOUND\JP`（3313）及其他语种目录。
- 语音与口型路径在三处调用点按 `'%s\%s'` 拼接：`0x550FB7`、`0x50F028`、`0x513705`，均执行 `call 0x57ADC0`（取语言 ID）→ `push eax` → `call 0x4E79B0`（ID 转后缀）。
- 过场视频同理，由 `0x57D68E` 决定加载 `INTRO_JP.bik` 或 `INTRO_EN.bik`。

| 组合模式 | 文本 | 字库 | 语言 ID | 游戏内语音 | 过场音轨 |
| --- | --- | --- | --- | --- | --- |
| 日文语音版 | 中文 | `dbcsfont` | JP | `SOUND\JP` | `INTRO_JP.bik` |
| 英文语音版 | 中文 | `dbcsfont` | JP | 重定向至 `SOUND\EN` | 重定向至 `INTRO_EN.bik` |

对比两种重定向方案：

- **方案 A：可执行文件补丁（采用）**：将语音相关调用点的 `call 0x57ADC0`（5 字节）原地替换为 `mov eax, 1`（`B8 01 00 00 00`，同样 5 字节）。等长覆盖、无需重定位且完全可逆；唯一代价是会触发 Steam 文件完整性校验。
- **方案 B：文件复制（弃用）**：过场视频虽可复制重命名，但游戏内语音封装在 1.8 GB 的 `PCVOX.POD` 中，重打包成本过高。

#### `rayne1.exe` 补丁位点表

以下文件偏移均已与 Steam 原版 exe 校验一致：

| 文件偏移 | 虚拟地址 (VA) | 用途 | 原始字节 | 补丁字节 |
| --- | --- | --- | --- | --- |
| `0x1503B1` | `0x550FB1` | 游戏内语音 | `E8 0A 9E 02 00` | `B8 01 00 00 00` |
| `0x10E422` | `0x50F022` | 口型同步 `.LIP` | `E8 99 BD 06 00` | `B8 01 00 00 00` |
| `0x17CA88` | `0x57D688` | 过场 `.bik` 音轨 | `E8 33 D7 FF FF` | `B8 01 00 00 00` |
| `0x112AFF` | `0x5136FF` | **中文文本加载路径** | `E8 BC 76 06 00` | **守卫位点，严禁修改** |

- 口型 `.LIP` 必须与语音同步切换，否则会出现英语配音对日语口型的问题。
- 最后一行指令与前三处完全相同，一旦误改会导致中文文本全部失效。工具将其设为**守卫位点**，写盘前后均会校验，任何不符都会中止并拒绝落盘。

早期命令行出包示例（后续已演进为文本、语音、视频字幕三维独立切换）：

```powershell
# 1. 构建文本包
python zh_cn_tools\build_release.py . zh_cn_tools\翻译表.tsv --install

# 2. 切换语音
python zh_cn_tools\patch_exe.py . --voice en    # 英语语音
python zh_cn_tools\patch_exe.py . --voice jp    # 日语语音
python zh_cn_tools\patch_exe.py . --status      # 查看当前状态
```

### 3. 玩家一键配置工具（`BloodRayneCNTool.exe`）

`zh_cn_tools\dist_tool\BloodRayneCNTool.exe` 为原生单文件 Win32 GUI，不依赖 Python、PowerShell 或 .NET。放入游戏根目录或其子目录可自动定位游戏，未识别时弹出目录选择框。

- **切换页**：三个下拉选项 +「应用切换」按钮。
  - **文本**：`基于英文` / `基于日文`，从 `zh_cn_tools\variants\text_en\JAPANESE.POD` 或 `text_jp\JAPANESE.POD` 覆盖根目录 `JAPANESE.POD`（不内嵌大文件）。
  - **语音**：`英文语音` / `日文语音`，修改 `rayne1.exe` 的游戏内语音与口型同步位点。
  - **视频字幕**：`基于英文` / `基于日文`，仅修改 `rayne1.exe` 的过场视频选择位点以指向 `_EN.bik` 或 `_JP.bik`（硬字幕 BIK 需另行安装，该选项不会凭空生成字幕）。
- **游戏字体页**：支持枚举系统已安装 TrueType 字体或临时加载外部 `.ttf/.otf/.ttc`，实时预览并比对三个 `JAPANESE.POD` 中的全部 GBK 双字节用字；若缺字则列出缺字数与示例并阻止应用，不缺字时用 Win32 GDI 原生重建 `DBCSFONT.TEX` / `.FNT` 并重打包。
- **高 DPI 鼠标修复页**：启用或恢复当前用户注册表 `AppCompatFlags\Layers` 中的 `HIGHDPIAWARE` 标记。

实现细节：

- 语音修改与还原完全依赖精确字节表校验，不写冗余备份或临时文件，状态不匹配直接拒绝操作。
- 为确保在非中文系统上正常显示简体中文界面，exe 内嵌仅含工具用字的 `Noto Sans SC` 子集字体，启动时通过 `AddFontMemResourceEx` 私有加载并在退出时释放，不向系统安装字体。
- 若玩家使用 Steam「验证游戏文件完整性」，exe 会被还原为默认日语语音，重新运行工具应用一次即可。

---

## 三、变更与排查日志

### 2026-07-28 · 语音字幕单行长度边界实测（76 GBK 字节规则）

进一步排查 `LA_GRAVEYARD.TXT` 闪退原因时，确认触发条件并非单纯汉字数量或字段总长度，而是**语音字幕中单个连续无断点显示行的 GBK 字节长度**（英文可按空格自动换行，中文长句无空格时容易触碰引擎缓冲区上限）。

#### 1. 像素宽度初测与风险线

以当前 `DATA\DBCSFONT.FNT` 下按字面 `\n` 拆分的像素宽度统计：

- 崩溃样本合并后：`830px`（`LA_GRAVEYARD.TXT` / `a1s4_mynce18a`）
- 拆行修复后两段：`367px` / `461px`
- 参考正常长句：`681px`

初步分级线：`>= 800px` 高危优先人工加 `\n`；`700–799px` 可疑建议检查；`< 700px` 暂按低风险处理。扫描命令：

```powershell
python zh_cn_tools\scan_text_widths.py --pod JAPANESE.POD --sheet zh_cn_tools\翻译表.tsv --limit-px 700 --out zh_cn_tools\long_chinese_segments_over_700px.tsv
```

#### 2. 实机字节边界二分测试

使用开头第一句 `LA_CHURCH.TXT` / `a1s1_Rayne1.wav` 进行实机边界验证：

| 测试构造 | 实机结果 |
| --- | --- |
| 连续 `75` GBK 字节 | 正常显示 |
| 连续 `76` GBK 字节 | 正常显示 |
| 连续 `78` GBK 字节 | **闪退** |
| 连续 `80` / `83` / `84` / `85` / `86` / `87` GBK 字节 | **闪退** |
| `76` GBK 字节内插入 4 个字面 `\n` | 正常显示 |
| 7 行、每行 `76` GBK 字节（行间/末尾共 7 个字面 `\n`） | 正常显示 |

**确立发布硬规则**：`kind=voice` 文本按字面 `\n` 拆分后，**每个显示行不得超过 76 GBK 字节**（字面 `\n` 不计入行宽，字段总长不受此单行上限约束）。超出条目需人工插入 `\n`。

边界测试包位于 `zh_cn_tools\engine_limit_tests\voice_token\`（`start_line\T075` / `T076` / `T078` / `T080` 等目录仅替换首句便于快测）。扫描超限条目的结果保存在 `voice_tokens_over_76_en_base.tsv`（英文基准 50 条）与 `voice_tokens_over_76_jp_base.tsv`（日文基准 1 条），对应命令：

```powershell
python zh_cn_tools\scan_voice_token_lengths.py --sheet zh_cn_tools\翻译表.tsv --limit 76 --out zh_cn_tools\voice_tokens_over_76_en_base.tsv
python zh_cn_tools\scan_voice_token_lengths.py --sheet zh_cn_tools\japanese_text_export.tsv --limit 76 --out zh_cn_tools\voice_tokens_over_76_jp_base.tsv
```

### 2026-07-28 · 日文基准文本成品、四视频正式硬字幕与字体/闪退修复

#### 字体字重与工具新增字体页

- **可变字体字重修复**：`NotoSansSC-VF.ttf` 在 Pillow 默认加载时会回落到 Weight 100（Thin），在暗色半透明菜单上笔画过细。`mkdbcsfont.py` 新增 `--variation` 参数，先调整为 `Bold`，经实机反馈略粗后定稿为 **`Noto Sans SC Medium`、字号 19**，继续坚持开源可再分发字体路线。
- **玩家工具新增「游戏字体」页**：支持系统字体与外部 `.ttf/.otf/.ttc` 预览、全量缺字校验及 Win32/GDI 原生重建三大 `JAPANESE.POD`；外部字体仅通过 `AddFontResourceEx(..., FR_PRIVATE)` 私有加载。窗口高度已同步拉高并将说明文字移入标签页内防止越界。

#### 字体名标记与实机闪退定位

- **修复 `Can't load texture dbcsfont.tif`**：英文基准曾将 `WORLD\JP\MSGLIST.TXT` 第 6 行改为 `"黑体"`，实测触发启动报错，说明该字段并非纯展示名而参与引擎字体分发。`textio.py` 已改为统一保留原版 `"ＭＳ Ｐゴシック"`。
- **排查 `0xc0000417` 闪退**：一次实机卡死闪退的 WER 记录为 `rayne1.exe` 异常码 `0xc0000417`、偏移 `0x0018acd0`。最初怀疑根目录第三方 `WINMM.dll`（*BloodRayne_tweaks 1.7.0.0*），将其重命名为 `winmm.dll.disabled_by_codex_20260728_2300` 做 A/B 验证，并从后续核心包中移除 `winmm.dll`。
- **确认真正诱因**：实测该闪退与 `winmm.dll` 无关，触发点在 `LA_GRAVEYARD.TXT` 第 58/59 号语音附近——`dbSay(a1s4_Rayne12)` 结束后进入 `dbSay(a1s4_mynce18a)` 卡死。原版日文 `a1s4_mynce18a` 中间带有显式 `\n`，而中文版曾合并为单行。将该句拆分为两行后恢复正常，并同步重建了全部 `JAPANESE.POD` 变体：
  ```text
  明斯：也许吧，也可能是这一次的情况更糟。\n这些生物很像是昆虫，似乎每隔三十年就会成群出现。
  ```

#### 双文本变体与四视频正式成品

新增 `zh_cn_tools\build_release_from_japanese.py`，从 `JAPANESE.POD.bak` 解包并按日文源表的 `file/line` 回填 `chinese` 列。检查到 110 条空译文行对应的日文原文同样为空（属原包空白/拟声占位，非漏翻）。日文基准表同步追加了 34 条 `line=+` / `kind=ui-exe` 补项，确认 `Off (Faster)`、`On (Slower)`、`Normal (Faster)`、`High (Slower)` 均命中中文译文。

两套文本变体均通过 `podtool.py verify` 与字形闸门（`mkdbcsfont.py` 探测优先级已调整为优先 `zh_cn_tools\fonts\NotoSansSC-VF.ttf` 与 `C:\Windows\Fonts\NotoSansSC-VF.ttf`）：

| 变体 | 文件路径 | 大小 (字节) | SHA-256 |
| --- | --- | ---: | --- |
| 基于英文 | `zh_cn_tools\variants\text_en\JAPANESE.POD` | 2,336,530 | `E1446775B7E50320B836BE93057F576CC9159F676E125CE1937102355D11124E` |
| 基于日文 | `zh_cn_tools\variants\text_jp\JAPANESE.POD` | 2,332,805 | `BA42131EAFCF15A1E47D259A25CF672B1A2D0CBC323E6B3CDDB93D63DAF1C014` |

新增 `zh_cn_tools\generate_hardsub_ass_from_tsv.py`，从 `video_subtitles_to_translate.tsv` 生成四份独立 ASS（`INTRO_EN.ass`、`INTRO_JP.ass`、`OUTRO5_EN.ass`、`OUTRO5_JP.ass`），`build_hardsub_bik.py` 新增 `--ass-dir` 参数并基于原版 BIK 重新压制：

| 文件路径 | 大小 (字节) | SHA-256 |
| --- | ---: | --- |
| `zh_cn_tools\hardsub_dist\INTRO_EN.bik` | 309,248,992 | `20B064F90EC2BFD0B4A64CDE90F22822D9F21707C408E21314002FDF35C11E62` |
| `zh_cn_tools\hardsub_dist\INTRO_JP.bik` | 309,262,444 | `251A4962C952209C231B43ACA76F89F14A6F2432496A3E1A20B42A0D8B70CE0C` |
| `zh_cn_tools\hardsub_dist\OUTRO5_EN.bik` | 47,994,700 | `F993D44D45E46C8612FBD53BBC5B2E29318FB026E89D7007C9C54D9994DCE8FD` |
| `zh_cn_tools\hardsub_dist\OUTRO5_JP.bik` | 47,922,088 | `0ECA2B9555620DB7E83956BD6AC228D2F79F386809C0881D70D871AA540C81BE` |

抽帧验证（`verify_final/` 下的 12s / 20s 截图）确认四份视频的字幕均位于有效画面内、未落入黑边，且英/日基准台词各自匹配翻译表。随后已覆盖至本地测试目录 `video\`。

### 2026-07-28 · 确认 `TRANS` 不制作硬字幕

虽然 `TRANS_EN.bik` / `TRANS_JP.bik` 带有少量语音并曾备份原片与提取听辨片段（`TRANS_*.source.srt`、`trans_clips/*.wav`），但确认无实质剧情内容，正式版不翻译、不压制硬字幕。`video_subtitles_to_translate.tsv` 恢复为 30 行（`INTRO_EN` 11、`INTRO_JP` 13、`OUTRO5_EN` 3、`OUTRO5_JP` 3），各字幕脚本默认目标同步恢复为上述四部视频。

### 2026-07-28 · 玩家工具升级为三维组合切换

将 `release_tool.c` 首个标签页从「语音切换」升级为「切换」，提供 `文本`、`语音`、`视频字幕` 三个独立下拉框。同步从宽字符串中重新抽取 213 个字符更新 `tool_ui_noto_sc_subset.ttf`，重新编译 `BloodRayneCNTool.exe` 并通过启动/退出烟测。

### 2026-07-28 · 日英双语字幕源稿与日文原版文本导出

确认英文版与日文版的过场台词及游戏内文本均存在差异，无法共用同一份译文，遂分别建立源稿导出链路：

- **视频字幕源稿**（`extract_bik_subtitle_drafts.py`）：生成 `video_subtitles_to_translate.tsv`（30 条，字段含定位列与 Whisper ASR 整理后的 `source_text`，翻译时仅填 `zh_text`）及四份 `.source.srt`。
- **日文游戏内文本**（`extract_japanese_text.py`）：按 CP932 解码 `JAPANESE.POD.bak` 导出 UTF-8-BOM 格式 `japanese_text_export.tsv`（共 2479 条：`hud` 399、`voice` 1348、`ui` 732）。其中 7 条日语语音 key 在英文包无对应项，已标注 `note=missing matching English key`。

### 2026-07-28 · `INTRO` / `OUTRO5` 硬字幕首版试压（已废弃）

> [!NOTE]
> 本节记录早期共用英文草稿的硬字幕试压流程与参数探索；确认双语台词不同后该批产物已废弃，正式成品见上方“四视频正式硬字幕”一节。

- 使用 7z（密码 `RAD`）免安装解包官方 RAD Video Tools 获取 `radvideo64.exe`；结合 `imageio-ffmpeg` 将 Bink 解码烧录 ASS 为中间 MP4，再以 `radvideo64.exe binkc <输入> <输出.bik> /#` 重压为 Bink1（脚本压制前会先删除旧输出以避免弹窗卡住）。
- **字幕边距修正**：首版字幕落在 `1280 × 960` 容器下黑边（约 190px，有效画面约为 `y=189..770`），缩放时易被裁切；遂将 ASS 的 `MarginV` 从 `86` 调整为 `220`。
- 解码复检确认四份试压输出均保持 `BIKi`、`1280 × 960`、`29.97 fps`，英语版保留 `48000 Hz mono`、日语版保留 `44100 Hz stereo`。该批废弃试压版的历史尺寸与 `MarginV=220` 哈希记录留档如下：

| 文件 | 首次试压大小 | `MarginV=220` 试压版 SHA-256（已废弃） |
| --- | ---: | --- |
| `INTRO_EN.bik` | 309,249,408 | `6967FA95AAAE3730C59D62B418ABC038065436C4CB7F6DD86181F2ADA22CD5CB` |
| `INTRO_JP.bik` | 309,262,308 | `5801462E7D694F81709D13BCB74CE13F5EDFF58488EEADCE6676D5C49B5EDE1E` |
| `OUTRO5_EN.bik` | 47,943,384 | `2273B4BC35B7FACD016DDA17B73CC9724060C495DD4B4B3A13DE8F4BC691CEF2` |
| `OUTRO5_JP.bik` | 47,958,788 | `5666233ED3F51AAB878CDA53B25CFADBF19D22222EB6B1A1ADE1EE7A73CAB447` |

### 2026-07-28 · `DE_C1CASTLE` 机甲关卡缺字幕修复与单文件 GUI 合并

- **问题根因**：对应 Steam 社区讨论（`app/1373510/discussions/0/4904953131461150114`）。经排查，`WORLD\JP\DE_C1CASTLE.TXT` 第 5–63 行译文完整，问题源自原版脚本 `WORLD\DE_C1CASTLE.SCB` 中 51 处机甲对话调用了 `dbConversation(...)`（在 Terminal Cut 中只播语音不显示字幕）。
- **原地修复**：将 51 处 `dbConversation(` 原地替换为等长的 `dbStartSay    (`（后补 4 个空格），无需重排 SCB 内部表或 `WORLD.POD` 布局，仅重算条目 CRC 即可通过 `podtool.py verify WORLD.POD`。配套工具为 `patch_castle_subtitles.py`（支持 `--apply` / `--restore` / `--status`）。
- **高 DPI 鼠标失效修复**：原版 `rayne1.exe` manifest 未声明 DPI aware，在非 100% 缩放下触发 Windows DPI 虚拟化导致鼠标左右键失灵（微软 KB 2907016）。改为写入当前用户注册表：
  ```text
  HKCU\Software\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers
  <rayne1.exe 绝对路径> = ~ HIGHDPIAWARE
  ```
  等价于属性面板中设置「高 DPI 缩放替代：应用程序」，不改 exe、不影响 Steam 校验。
- **GUI 合并与非中文系统适配**：将早期分散的 `dist_switch` 与 `dist_dpi`（及 bat/PowerShell 脚本）合并为单文件 `BloodRayneCNTool.exe`。针对旧版 `DEFAULT_GUI_FONT` 在非中文系统显示方块的问题，改为内嵌 `Noto Sans SC` 子集（从 17.8 MB 精简至约 182 KB，最终 exe 约 347 KB），`PrintWindow` 截图验证正常；编译脚本为 `zh_cn_tools\build_release_tool.bat`。

### 2026-07-28 · 过场字幕路线定案与内置 SRT 排查留档

**最终结论**：游戏引擎并未完整实现 `.bik` 字幕渲染——虽然 exe 中残留了 SRT 加载、VFS 打开与时间轴解析代码，但播放循环中始终没有绘制文本。因此正式版放弃内挂 SRT，统一改为**硬字幕 `.bik`**，`build_release.py` 不再将 `subtitles\*.srt` 纳入字形集或写入 `JAPANESE.POD`（SRT 仅保留为打轴素材）。

#### 排查阶段已确认正常工作的部分

使用 DebugView 捕获 `OutputDebugStringA`（注意：`console.txt` 输出不全，不可仅看日志文件），确认三份测试字幕均成功解析，时间码与源文件完全一致：

```text
Line : 1   Start 0.500000   End 3.000000     ← ziggurat
Line : 1   Start 1.000000   End 6.000000     ← logos
Line : 2   Start 6.500000   End 12.000000
Line : 1   Start 2.000000   End 7.000000     ← intro
Line : 2   Start 8.000000   End 13.000000
```

#### 已排除的假设（均有实证）

| 假设 | 实证结果 |
| --- | --- |
| `subtitleMode` 未开启 | 已排除：`ini` 中 `subtitleMode=1`（改 `2` 同样无效） |
| 语言槽位不匹配 | 已排除：`language=JP`，且解析器确实读取了 `_JP.srt` |
| 行尾符必须为 CRLF | 已排除：读行函数 `0x55CA20` 跳过 `\r`、按 `\n` 断行，LF/CRLF 均兼容 |
| POD 查找区分大小写 | 已排除：比较函数 `0x554690` 第三参数为 `0`（不区分大小写） |
| 文件未打包或路径错误 | 已排除：曾同时测试 `VIDEO\INTRO_JP.SRT`、`INTRO_JP.SRT`、`video\intro_JP.srt` 三种路径，且解析器成功读出内容 |
| 中文字库加载过晚 | 已排除：`dbcsfont.tif` 在 `t=36.23` 载入，早于视频播放（`38.4 / 41.4 / 44.4`）两秒以上 |
| 中文字形缺失 | 已排除：换成纯 ASCII 测试字幕同样不渲染 |

#### 相关逆向地址与未竟线索（供后续研究者参考）

| 地址 | 作用 |
| --- | --- |
| `0x57D280` | SRT 加载/解析入口 |
| `0x57D2C4` | 拼接 `%s_%s.srt` 文件名 |
| `0x57D2F5` | 通过引擎 VFS（`0x55CD80`）打开文件 |
| `0x57D315` | 读取序号行（`%d\n`，返回值须为 `1`） |
| `0x57D32D` | 调试输出 `Line : %d` |
| `0x57D395` | `sscanf` 解析时间码（`%d:%d:%d,%d --> %d:%d:%d,%d`，须为 8 字段） |
| `0x57D3C4` | 写入条目数组 `0x1FBD1F0`（步长 `0x408`） |
| `0x1FEF830` | 已解析字幕条数 |
| `0x57D6F7` | BIK 打开函数内无条件调用 SRT 加载 |
| `0x57D989` | 播放循环中按时间戳倒序匹配字幕条目 |

未查明部分：`0x57D989` 循环算出条目指针 `edx` 后在 `0x57D9C7` 结束，未在 `0x57D750`–`0x57D960` 的视频四边形渲染代码中找到读取 `+8` 文本并绘制的分支；该区域线性反汇编易失步（如 `0x57D3BE`、`0x57D999` 的 `imul ..., 0x408` 难以线性交叉引用），若需深挖建议使用 IDA / Ghidra；此外 `subtitleMode`（位于 `[0x62D6D0]+0xC`，写入点 `0x495019`）与 `0x449470` / `0x55CD80` 虚表 `+0x2C` 的完整语义亦未进一步追查。

*注：探索期曾生成 640×480、29.97fps 代理片（12 MB，位于 `zh_cn_tools\proxy\`）方便在 Aegisub / Subtitle Edit 中直接打轴，且 `build_release.py` 曾短暂将 `subtitles/` 纳入造字流程，改走硬字幕后均已解耦。*

### 2026-07-28 · exe 界面字符串查表补齐

发现 `MSGLIST.TXT` 本质上是以英文原文为键的查表：exe 将硬编码 UI 字符串传入 `0x4E7840`，命中则替换为译文，未命中则回显英文。因此界面残留英文大多只需在 `MSGLIST.TXT` 补全条目，不必修改 exe。

通过遍历全部 `call 0x4E7840` 调用点并回溯参数，共找出 **244 条查表字符串，其中 27 条在原 `MSGLIST.TXT` 中缺失**（包括 `Walk`、`Run`、`MouseB1~5`、`MWheel fwd/back`、`Monitor\t%d`、`Antialiasing\t%s`、`Texture detail\t%s`、`Water reflections\t*` 等）。这些条目在翻译表中标记为 `kind=ui-exe`、`line=+`，由 `textio` 自动追加至 `MSGLIST.TXT`。

- **唯一例外**：语言选项的值（`English`、`Japanese`、`Italiano`、`Español`、`Russian`）在 `0x4C969C` 处直接由 `sprintf` 拼接，不经过查表。虽然 GBK 中文更短可原地覆盖，但仅影响设置项中的一行值，暂不打二进制补丁。

### 2026-07-28 · 早期基础工具与引擎 Bug 修复汇总

- **TSV 支持**：`textio.py` 支持按扩展名自动识别 `.tsv` / `.csv` 并新增 `convert` 命令；转换时若单元格含真实制表符或换行则直接报错拦截，避免撕列（实测正文中的 `\t` 均为字面转义而非 tab 字节）。
- **字形集判定标准统一**：修复破折号 `—`、中文引号 `“ ”`、省略号 `…` 不显示的问题。根因是 `mkdbcsfont.py` 原先用 Unicode 区段白名单漏掉了 General Punctuation，而 `build_release.py` 闸门按“能否 GBK 编码”判断。统一标准后彻底解决；同时对无 GBK 码位的 `™`、`©`、`®`、`€` 显式降级为 `(TM)` 等可读形式并输出日志，避免静默变成 `?`。
- **`.FNT` 槽位数修复**：发现 `.FNT` 头部第二个数字实际为闭区间上界 `first + 条目数 - 1` 而非原版注释误写的 `charCount`（5 套原版字体均满足 `second - first + 1 == 实际条目数`：DBCSFONT `33..1253 → 1221`，其余 4 套 `33..255 → 223`）。修正后消除码位靠后汉字空白的问题，并在生成后逐字自检像素。
- **POD3 `0x110` 名字表长度修复**：修正头部 `0x110` 字段未随文件增删重算导致 `Cannot mount RUSSIAN.POD` / `Line: 148` 的隐蔽问题（CRC 全通过但引擎拒挂），并在 `podtool.py verify` 加入结构校验；同时记录了引擎 `0x4F4E48`/`0x4F4E55` 处将 `JAPANESE.POD` 误报为 `RUSSIAN.POD` 的原版 Bug（以行号区分：`145` 为 `RUSSIAN.POD`，`148` 为 `JAPANESE.POD`）。
- **英文原文 CP1252 高位字节降级**：原版英文含 `ß`、`é`、`î` 及弯引号等非 ASCII 字节，在双字节模式下会被误判为前导字节吃掉后续字符。已改为音译降级（如 `ß` → `ss`、`é` → `e`），确保未翻译回退行正常可读。
- **大字库与最小验证包实机通过**：
  - 最小验证包（12 条中文 UI + 内置字库）实机确认「分辨率」「显卡」「恢复默认设置」「开始游戏」正常显示。
  - 压力测试确认字号 17 + `2048 × 2048` 图集可容纳 GB2312 一级全量 3755 字（仅占 646px 高度），顶/中/下/底 4 行 24 字探针全部正常显示，验证引擎接受 `2048 × 2048` 图集且 `y=20..628` 的 V 坐标计算准确。

---

## 四、常用维护脚本与约束

| 脚本 | 用途 |
| --- | --- |
| `podtool.py` | POD3 解包 / 打包 / 校验 |
| `extract_font.py` | 从 `PCART.POD` 提取字体资源 |
| `mkdbcsfont.py` | 按用字生成中文 `DBCSFONT.TEX` / `.FNT`（容量不足自动扩展图集） |
| `textio.py` | 文本导出 CSV/TSV、回填、进度统计与格式互转 |
| `build_release.py` | 一键构建英文基准发布包（含字库与字形闸门，不打包 SRT） |
| `stress_test.py` | 生成大字库容量压力测试包 |

日常开发循环（在游戏根目录执行，路径参数传 `.`）：

```powershell
python zh_cn_tools\build_release.py . zh_cn_tools\翻译表.tsv --install
python zh_cn_tools\textio.py stats zh_cn_tools\翻译表.tsv
```

原版 `JAPANESE.POD` 备份位于 `zh_cn_tools\backup\`。维护时需注意：

1. 游戏内 SRT 路线已废弃，过场字幕统一采用硬字幕 `.bik`。
2. GBK 无法编码生僻字与 CJK 扩展 B 区汉字，回填时工具会告警并列出受影响条目。
3. 请勿修改 CSV / TSV 中的 `file` 与 `line` 定位列，回填逻辑依赖这两列精确写回。
