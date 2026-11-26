# 工程与引擎格式说明

本文档整理了 *BloodRayne: Terminal Cut* 简体中文汉化工程的实测引擎机制、文件格式规范与核心脚本用法。

> [!NOTE]
> 文中第三、四节保留了项目早期搭建最小验证包时的排查清单与路线规划，供查阅历史背景或复现单步验证使用；完整的最新构建与发布流程请参见根目录 [README.md](../README.md)。

---

## 一、已确认的引擎机制与文件格式

以下结论均来自对游戏文件与可执行程序的实测及反汇编，而非推测。

### 1. POD3 封包格式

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
0x110  u32       名字表字节数  ★ 增删文件或改名时必须重算
0x120  ...       文件数据（按索引顺序连续排列）
<idx>  索引项 × N，每项 20 字节：
         u32 名字偏移（相对名字表起始）
         u32 大小
         u32 数据偏移
         u32 Unix 时间戳
         u32 crc32_mpeg2(数据)
<名字表>  以 NUL 分隔
<审计区>  每条 312 字节，纯开发期记录，引擎不读
```

- **校验算法**：`CRC-32/MPEG-2`（多项式 `0x04C11DB7`，初始值 `0xFFFFFFFF`，输入/输出均不反射，末尾不异或）。
- **逐字节一致性**：`podtool.py` 已对 `ENGLISH`、`JAPANESE`、`RUSSIAN`、`FRENCH`、`ITALIAN`、`SPANISH` 六个语言包做过“解包 → 重打包”往返测试，输出与原文件逐字节一致。

#### 注意事项：`0x110` 名字表字节数

`0x110` 字段早期曾被误认为 build ID，实测为**名字表的字节长度**（六个语言包以及 `PCART`、`STARTUP`、`WORLD` 均完全吻合）。

只要增删包内文件或修改文件名，该字段就必须重新计算。若未更新，虽然**所有 CRC 仍会通过校验**，但引擎会按错误长度读取名字表并直接拒绝挂载，弹出 `Cannot mount ...` / `PODMAIN.CPP`。`podtool.py verify` 已加入该项结构校验。

#### 引擎自带的报错提示 Bug

挂载失败时，引擎弹窗显示的文件名存在硬编码错误：`0x4F4E48` 处实际压入的是 `JAPANESE.POD` 进行挂载，但失败分支 `0x4F4E55` 处压入的却是 `"Cannot mount RUSSIAN.POD"`（原开发复制俄语分支代码时漏改）。

排查挂载失败时请**以报错行号为准，不要轻信弹窗文件名**：

| 行号（Line） | 实际挂载失败的封包 |
| --- | --- |
| `145` (`0x91`) | `RUSSIAN.POD` |
| **`148` (`0x94`)** | **`JAPANESE.POD`** |

### 2. 文本结构

- 各语言分别封装在独立 POD 中，其中 `ENGLISH.POD` 仅 405 KB。
- 剧情与关卡文本分布在 43 个 `.txt` 文件中，格式为 `键, 说话人, 正文`。
- `MSGLIST.TXT` 存放 UI 界面字符串，格式为 `"英文原文", "译文"`。
- 全部待译文本约 **2 万词 / 152 KB**。

### 3. 双字节支持机制

`MSGLIST.TXT` 前 6 行为语言元数据，日文原版内容如下：

```text
Version
0
Double byte support
1                      ← 双字节开关
Double byte font
"ＭＳ Ｐゴシック"        ← 字体名
```

在 `rayne1.exe` 的 `0x578C14` 处调用 `CreateFontA` 时，传入的 `fdwCharSet = 1`（即 `DEFAULT_CHARSET`），未硬编码 Shift-JIS；整个 `.text` 段也不存在 `0x81` / `0x9F` / `0xE0` 一类的 SJIS 前导字节范围判断。因此字符集直接跟随系统 ANSI 代码页，**无需修改可执行文件即可支持 GBK**。

### 4. 位图字体格式（`.TEX` / `.FNT`）

在 `0x446457` 处，引擎按语言/字体 ID 分发字体资源：`7` 走 `fnte_pfd`，`6` 走 **`dbcsfont.fnt`**，其余走 `brfont.fnt`。双字节文本使用预生成的位图图集，而非运行时 GDI 渲染，因此中文需要自行生成字库图集。

- **`.TEX` 文件**：792 字节文件头 + 两个 8-bit 平面。
  ```text
  头 u32: [2, 2, width, height, 0, 0, 0xFF000000, 0xFFFFFFFF]
  平面 0: 亮度（原版恒为 0x01）
  平面 1: Alpha（即字形覆盖率）
  ```
- **`.FNT` 文件**（version `1001`，纯文本）：
  ```text
  // .FNT version
  1001
  // charSpacing, lineHeight, lineSpacing, shadowXOffset, shadowYOffset
  2,79,2,0,0
  // firstChar, charCount
  33,1253
  <码位>,<x>,<y>,<宽>,<高>,<顶部间距>,<u0>,<v0>,<u1>,<v1>
  ```

#### 注意事项：`.FNT` 头部第二个数字是闭区间上界

文件内自带注释写的是 `// firstChar, charCount`，但**原版注释本身是误导性的**。引擎实际按 `second - first + 1` 分配槽位并读取对应条目，因此第二个数字实际含义为 `first + 条目数 - 1`（闭区间上界）。随游戏发布的 5 套字体全部吻合：

| 字体 | `first` | `second` | 实际条目数 | `second - first + 1` |
| --- | ---: | ---: | ---: | ---: |
| `DBCSFONT` | 33 | 1253 | 1221 | 1221 ✔ |
| `BRFONT` | 33 | 255 | 223 | 223 ✔ |
| `BRBIGFONT` | 33 | 255 | 223 | 223 ✔ |
| `FONTCOUR` | 33 | 255 | 223 | 223 ✔ |
| `BRFONT_RU` | 33 | 255 | 223 | 223 ✔ |

如果误填为实际条目数，游戏**不会报错或崩溃**，但超出槽位范围的字形会被静默丢弃；由于条目按码位排序，游戏中表现为码位靠后的汉字全部显示为空白。`mkdbcsfont.py` 已写入正确的上界并在生成后自检每个字形在图集中均有像素。

码位为多字节编码的大端整数值（日文原版为 Shift-JIS，简体中文为 GBK）。原版 `DBCSFONT.TEX` 为 `1024 × 1024`，仅收录日文译文实际用到的 1221 个字形；中文同理，按实际译文用字生成即可。

---

## 二、工具脚本与常用命令

| 脚本 | 用途 |
| --- | --- |
| `podtool.py` | POD3 解包、打包与结构校验（`list` / `unpack` / `pack` / `verify`） |
| `extract_font.py` | 从 `PCART.POD` 提取全部字体资源 |
| `mkdbcsfont.py` | 按译文用字生成中文 `DBCSFONT.TEX` / `.FNT`，容量不足时自动扩展图集 |
| `textio.py` | 文本导出为 CSV / TSV 对照表、进度统计与回填 |
| `build_release_from_japanese.py` | 基于日文源文本表构建 `JAPANESE.POD` |
| `generate_hardsub_ass_from_tsv.py` | 从视频字幕 TSV 生成四份独立 ASS 字幕 |
| `build_hardsub_bik.py` | 为 `INTRO` / `OUTRO5` 烧录简中硬字幕并调用 RAD Video Tools 重压 BIK |
| `build_test_pack.py` | （早期辅助脚本）一键生成最小验证包 |
| `stress_test.py` | （早期辅助脚本）生成大字库容量压力测试包 |

### 文本翻译与回填流程

```bash
# 1. 导出对照表（UTF-8 BOM，可直接用 Excel 打开）
python textio.py export "游戏根目录" 翻译表.csv

# 2. 填写 chinese 列（请勿修改 file / line 等定位列）

# 3. 查看翻译进度
python textio.py stats 翻译表.csv

# 4. 回填译文并打包
python textio.py import "游戏根目录" 翻译表.csv work/
```

表格列结构为：`file, line, kind, key, speaker, english, chinese, note`。其中 `kind` 分为三类：

- `voice`：有配音的对白（1342 条）
- `hud`：任务目标等界面提示（405 条）
- `ui`：设置与系统字符串（496 条）

总计 **2243 条 / 约 15,000 词**。未填写的条目会自动回退为英文原文，方便分批翻译并随时出包测试。

### POD3 封包常用命令

```bash
python podtool.py list   ENGLISH.POD
python podtool.py unpack ENGLISH.POD work/
python podtool.py pack   work/ out.POD --template ENGLISH.POD
python podtool.py verify out.POD
```

`unpack` 会额外生成 `_pod_manifest.txt`（记录原始文件名大小写与时间戳）和 `_pod_audit.bin`（保留原审计区），`pack` 依赖这两项实现与原封包逐字节一致的重打包。

### 过场视频硬字幕构建

```powershell
python zh_cn_tools\build_hardsub_bik.py . --source-dir zh_cn_tools\backup\video_original
```

产物默认输出至 `zh_cn_tools\hardsub_dist\`。检查无误后可追加 `--install` 覆盖安装到 `video\`；脚本会在覆盖前自动将原版 BIK 备份至 `zh_cn_tools\backup\video_original\`。

---

## 三、早期最小验证包参考

项目初期曾使用 `dist/JAPANESE.POD` 最小验证包来验证核心技术链路，包含：

- 12 条通用 UI 字符串的 GBK 简中译文（未翻译条目回退为英文，避免日文乱码干扰排查）
- 双字节开关置 `1`
- 按用字生成的 `ART\DBCSFONT.TEX` 与 `DATA\DBCSFONT.FNT`（53 个汉字 + 逐像素保留的原版 94 个 ASCII 字形）

### 验证方法与检查项

将 `dist/JAPANESE.POD` 备份后覆盖到游戏根目录，启动游戏并在语言中选择 **Japanese**，按以下五项依次验证：

1. **中文正常显示**：设置界面出现「分辨率」「色深」「渲染器」「开始游戏」「恢复默认设置」等词条。
2. **区域设置依赖**：确认是否需要 Locale Emulator 以代码页 936 启动（实测中文 Windows 下无需 LE）。
3. **字体覆盖优先级**：确认语言 POD 内的 `DBCSFONT` 能正常覆盖 `PCART.POD` 里的同名资源，避免重打 477 MB 的 `PCART.POD`。
4. **字形基线与位置**：若中文偏高或偏低，通过调整 `mkdbcsfont.py` 的 `--size` 与裁剪 `bearing` 修正。
5. **长句断行**：检查中文长句在游戏内的换行行为。

重新生成验证包或切换字体示例：

```bash
python build_test_pack.py "游戏根目录"
python build_test_pack.py "游戏根目录" --font C:\Windows\Fonts\msyh.ttc --index 0
```

---

## 四、技术路线总结

- **核心技术闭环**：POD3 封包与校验、文本格式、位图字库结构及无须改 exe 的双字节字符集支持均已打通。
- **字库容量与选型**：实测字号 17 配合 `2048 × 2048` 图集可完整容纳 GB2312 一级全量 3755 字（仅占用 646px 高度，余量充足）。正式发布选用 **Noto Sans SC / 思源黑体**（SIL OFL 开源许可），避免打包不可再分发的系统商业字体。
- **各子项结论**：

| 项目 | 体量 / 状态 | 说明 |
| --- | --- | --- |
| 正文与 UI 翻译 | ~2 万词 / ~250 条 UI | `MSGLIST.TXT` 与各关卡 `.txt` 均已完成首版发布 |
| 字体图集 | 自动生成 | 按实际用字动态构建 `DBCSFONT.TEX` / `.FNT` |
| 过场视频字幕 | 采用硬字幕 `.bik` | 引擎内置 SRT 残留仅解析不渲染，最终发布走硬字幕方案 |
| `DE_C1CASTLE` 缺字幕 | 已修复 | `patch_castle_subtitles.py` 将 51 处 `dbConversation` 原地替换为 `dbStartSay    ` |
| 玩家图形工具 | 已发布 | `BloodRayneCNTool.exe` 整合文本/语音/字幕/字体切换与高 DPI 修复，内嵌 Noto Sans SC 子集 |
| 语言菜单显示「中文」 | 可选未做 | 需修改 exe 中的 `Language\tJapanese` 字符串，仅影响观感 |
