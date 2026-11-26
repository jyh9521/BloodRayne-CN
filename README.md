# 《吸血莱恩：终极剪辑版》简体中文汉化

*BloodRayne: Terminal Cut*（Steam 终极剪辑版）的简体中文汉化补丁与可复用构建工程。

本项目同时提供**基于英文原版**与**基于日文原版**两套中文译文，并附带免环境的图形化玩家工具 `BloodRayneCNTool.exe`，支持自由组合切换文本、语音、过场视频字幕与游戏内字体，也可直接编辑译文。

---

## 当前状态与已知边界

- **最新版本**：已发布 **[v1.0](https://github.com/jyh9521/BloodRayne-CN/releases/tag/v1.0)**。
- **测试情况**：英文基准版本已完成完整通关测试；日文基准及更多音视频组合仍欢迎在实际游玩中反馈问题。
- **已知未覆盖项**：目标名单底部的极少数人名和部分德语军衔暂不在现有 TSV / POD 文本导入范围内；其余任务说明、目标完成提示与常规对话、界面文本均已完成汉化。

更多引擎逆向结论与排查记录，请查阅 [技术笔记与历史记录](docs/chinese_note.md)。

---

## 玩家安装与使用

### 下载与安装

1. 前往 **[v1.0 发布页](https://github.com/jyh9521/BloodRayne-CN/releases/tag/v1.0)** 下载 `BloodRayne_CN_v1.0.7z`。
2. 退出游戏，提前备份游戏目录中将被覆盖的同名原版文件（如 `JAPANESE.POD`、`WORLD.POD` 等）。
3. 解压压缩包，按照包内说明将文件放入游戏根目录。
4. 启动游戏并在语言设置中选择 **Japanese**（本汉化复用引擎自带双字节支持通道的日文槽位）。

### 玩家配置工具

安装完成后，可随时运行 `zh_cn_tools\BloodRayneCNTool.exe`（纯 Win32 单文件程序，无需安装 Python 或 .NET）：

- **文本 / 语音 / 视频字幕切换**：自由搭配英文或日文基准文本、英文或日文语音，以及对应过场视频字幕。默认中文采用英文基准。
- **字体更换与译文编辑**：支持更换游戏内中文字体并直接编辑译文。
- **高 DPI 鼠标修复**：一键启用或还原高 DPI 兼容设置。

> [!TIP]
> 如果你通过 Steam 执行了「验证游戏文件完整性」，`rayne1.exe` 会被还原为默认日语语音设置，重新打开 `BloodRayneCNTool.exe` 应用一次即可恢复。

### 卸载与还原

退出游戏后，将安装前备份的原版文件覆盖回去，并删除新增的汉化文件（如 `zh_cn_tools\` 目录）即可。如果后续打算从源码重新构建，请勿将已打过汉化的目录当作干净的游戏输入目录。

---

## 从源码构建

### 环境要求

- Windows 10 / 11
- 干净未修改的 Steam 版 *BloodRayne: Terminal Cut* 游戏目录
- Python 3 与 `Pillow`
- （可选）Visual Studio 2022 C++ Build Tools——若未安装 C++ 编译环境，构建脚本会自动复用 `prebuilt/` 中的预编译玩家工具

### 构建步骤

```powershell
python -m pip install pillow
powershell -ExecutionPolicy Bypass -File .\build.ps1 -GameDir "D:\Games\BloodRayne Terminal Cut"
```

也可以省略 `-GameDir`，让脚本自动查找游戏安装路径。构建前请确认 `JAPANESE.POD` 为原版文件（必要时可先通过 Steam 验证游戏文件完整性）。

### 构建产物

输出目录位于 `dist\BloodRayne_CN_Build`，将其内容复制到游戏根目录即可测试：

- `JAPANESE.POD`：中文文本与中文字库（默认采用英文基准）
- `WORLD.POD`：包含 `DE_C1CASTLE` 机甲关卡原版缺字幕修复
- `zh_cn_tools\`：玩家工具、可编辑 TSV 译文表、默认资源与双基准切换用 POD
- `SHA256SUMS.txt`：产物校验清单

---

## 过场视频硬字幕

过场视频字幕译文保存在 [`translations/video_subtitles.tsv`](translations/video_subtitles.tsv)。如需重新生成 ASS 字幕文件：

```powershell
python .\tools\generate_hardsub_ass_from_tsv.py .\translations\video_subtitles.tsv --out-dir .\dist\_work\ass
```

由于游戏引擎未完整实现 Bink 外挂字幕渲染，正式过场字幕采用硬字幕 `.bik` 方案。自行压制硬字幕视频需要另行准备 RAD Video Tools，配置好 `radvideo64.exe` 或 `RADVIDEO` 环境变量后，运行 `tools\build_hardsub_bik.py` 即可。

> 一键核心构建脚本不包含视频重压；本仓库也不提交原始或重压后的完整游戏视频文件。

---

## 仓库结构与文档

| 路径 | 说明 |
| --- | --- |
| `translations/` | 英文 / 日文基准译文与视频字幕 TSV |
| `tools/` | POD3 封包、文本导入导出、字库与字幕构建脚本 |
| `src/tool/` | Win32 玩家图形工具源码 |
| `prebuilt/` | 无 C++ 编译环境时使用的预编译玩家工具 |
| `subtitles/video/` | 过场视频字幕源稿与整理稿 |
| `docs/` | 引擎格式解析、构建说明与技术排查记录 |

相关文档：

- [工程与引擎格式说明](docs/README.md)
- [技术笔记与变更历史](docs/chinese_note.md)
- [第三方组件声明](THIRD_PARTY_NOTICES.md)
- [可选兼容组件放置说明](third_party/README.md)

---

## 版权与第三方声明

- 原版游戏程序及商业资源版权均归原权利人所有，本仓库不含任何完整原版商业资源。
- 本仓库目前未附带项目级开源许可证（`LICENSE`），公开代码仅供学习与交流，不等同于授予统一开源许可。
- 玩家工具界面内嵌的 Noto Sans SC 子集字体遵循 **SIL Open Font License (OFL)**，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 可选兼容组件 `third_party\winmm.dll` 默认不包含在仓库中；如需随包分发，请自行确认其来源与许可条款，将其放入 `third_party\` 后重新构建即可自动复制。
