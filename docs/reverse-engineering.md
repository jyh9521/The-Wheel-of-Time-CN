# 逆向研究索引

## 研究来源与移植

2026-10-02/03 对本地 GOG 安装执行只读扫描、原生反汇编与独立运行验证。本项目无上游研究仓库，前五阶段本地 Python 工具的包解析、逐行 `.int` 处理、CPP64 atlas 方案与基线/斜体修复已全部迁入通用工具链，不再依赖个人目录，可直接由原版游戏重新生成文本索引与包表。仓库不提交完整原脚本源码。

## 结构证据

- **包读取**：128 个 UE 包全部解析成功（0 错误），包含 26 个 `Font` 对象与 1,198 个 `Sound` 对象。
- **目录分布**：`System/` 含 20 个 `.u`、29 个 `.int`；`Maps/` 含 45 个 `.wot`；`Textures/` 含 36 个 `.utx`；`Sounds/` 含 27 个 `.uax`；`Music/` 含 10 个 `.mp3`；`Movies/` 含 17 个 `.mov`。
- **界面字体使用**：`menuWOT.DrawHelpPanel` 用 `Reg14`，`menuLong` 用 `Reg30`，`BaseHUD` 消息用 `Reg14`；`InventoryInfoWindow` 用 `Reg30` 标题、`Reg14` 正文、`Ita14` 引文、`Reg14` 提示与 `F_Element` 元素标签。
- **低分辨率字体分支**：`LegendCanvas` 仅在 `Canvas.SizeX < 512` 时切换 `_S` 替代字体；当前目标分辨率 `>= 1366`，该分支不属于常规验收路径。
- **资源兼容**：当前字体工具保留原 Legacy 映射与其余原导出正文，v68 格式细节见 [FILE_FORMATS.md](FILE_FORMATS.md)。

## 原生机制定位（仅作研究参考）

历史反汇编将 `WrappedPrint` 定位在 `Engine.dll` RVA `0x693E0`，`UFont` 对象的 `CharactersPerPage` 字段位于 `+0x28`，页相关字段位于 `+0x2C`/`+0x30`。这些偏移仅对应本地研究的样本，不能直接套用于其他引擎版本；资源重读与实机显示已独立证实 CPP 页/槽机制，发布方案无需修改 `Engine.dll`。

## 字幕与视频研究边界

- `Sound` 包名/对象名可直接定位字幕 key；原版 `WoTsubtitles.int` 的 897 条（817 空）并非完整对白库。曾对比 OldUnreal 关联语言文件（英语 80 非空，德语 321、西语 332、意语 630 非空），仅作结构参考，未据此自动生成英文原文。
- 17 个 `.mov` 中有 14 个包含意大利语/西班牙语 legacy QuickTime `text` 轨（共 28 轨），`Mission_10.mov` 无字幕轨（后续完整观看确认无对白）。视频对白不经过 `WoTsubtitles.int`。

## 复现入口

- `python build.py extract`：生成全部 `.int` 目录索引、编码信息与重复值分组。
- `tools.pack.ue1.Package`：UE1 包表解析；`tools.font.build_font`：字库重建与结构断言。
