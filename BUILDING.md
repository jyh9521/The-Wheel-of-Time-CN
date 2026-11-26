# 构建与复现

> [!NOTE]
> 共享构建规范见 [BUILD_STANDARD.md](docs/BUILD_STANDARD.md)、[INSTALLATION_STANDARD.md](docs/INSTALLATION_STANDARD.md) 与 [ACCEPTANCE.md](docs/ACCEPTANCE.md)。本页记录本作的实际输入、命令与阶段性复现记录。
>
> 正式安装包为 `WoT-CN-v1.0.exe`，完整通关测试已完成。玩家安装与当前重建入口见 [绿色安装包说明](docs/PORTABLE_INSTALLER.md)。下文带日期的迁移、PoC 和 ZIP 构建章节属于历史复现记录，其中的历史文件名不再作为正式下载名称。

## 环境要求

- **Python**：3.14（本地验证版本 3.14.2），依赖 `Pillow 12.2.0`、`fonttools 4.63.0`（以及下文提到的 `pefile` / `keystone-engine` 等）。
- **平台**：Windows 10/11 用于原版游戏实机 QA；Linux CI 仅运行合成测试和译文校验。
- **运行参数**：请勿使用 Python `-O` 优化模式，资源完整性断言必须保持启用。
- **额外依赖**：基础构建无需 Unreal SDK、C++ 编译器、QuickTime 重编码工具或预编译补丁 DLL。

## 需自行提供的输入

1. **未修改的 GOG 英文版安装**：基础 4 个必需资源指纹定义在 `profiles/gog-v68.json`（`System/WOT.u`、`WoT.int`、`WoTsubtitles.int`、`Angreal.int`），后续全量构建还需 profile 中登记的其他 `.int`、`.u`、`.wot` 与 `Window.dll`；实机 QA 需要完整游戏副本。
2. **覆盖译文字符的字体文件**：通过 `--font` 指定允许用于目标用途的 TTF/OTF/TTC 字体（TTC 子字体索引由 locale 配置指定）。仓库不捆绑字体；本地 PoC 使用 Windows 自带字体验证，**不代表获得再分发授权**。更换字体后原资源和字符映射仍可重建，但像素与输出散列会变化，需重新验收。
3. **版本指纹校验**：原版文件版本、大小与 SHA-256 必须匹配 profile；遇到未知版本应先研究并新增 profile，不可绕过校验。

## 从全新克隆构建

```powershell
git clone https://github.com/jyh9521/The-Wheel-of-Time-CN.git
cd The-Wheel-of-Time-CN
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt
.venv/Scripts/python build.py test
.venv/Scripts/python build.py validate --locale zh-CN --game-dir "D:/GOG Games/The Wheel of Time" --font "D:/Fonts/source-font.ttf"
.venv/Scripts/python build.py --locale zh-CN --game-dir "D:/GOG Games/The Wheel of Time" --font "D:/Fonts/source-font.ttf"
```

字体与游戏路径均通过命令行参数传入，不依赖历史工作目录、作者备份或手改资源。输出目录必须位于原游戏安装目录之外（默认 `build/<locale>/`，可用 `--out` 指定）。

> [!TIP]
> 生产发布前可运行 `validate --strict` 检查审校状态。早期批次中基础 116 条均为 `draft`（启用社区来源时另含 12 条 `draft` 与 233 条 `pending`），因此严格校验按预期返回失败，不将草稿伪装为已人工审校。

## 构建产物

- `resources/System/`：仅包含发生变化的资源副本（本地使用，不提交完整游戏资源）。
- `FONT_DIFF.json` + atlas PNG：字形映射、矩形/字宽、字体改动清单与预览图。
- `PATCH.json`：版本化 `COPY`/`LITERAL` 差分包，内置安装前后的 SHA-256 校验。
- `BUILD_REPORT.json`：原/改文件大小与散列、字体文件散列、依赖版本、语言配置/译文散列及字幕补偿记录。
- `build/qa/`：可选的实机运行日志、截图和记录（已被 Git 忽略）。

> [!WARNING]
> 差分包与字库产物可能包含字体衍生数据或游戏结构数据，**本地构建成功不代表自动获得再分发许可**。公开发布前需选用可再分发字体、审查差分内容并附带完整许可与玩家说明。

正式安装包为 [WoT-CN-v1.0.exe](https://github.com/jyh9521/The-Wheel-of-Time-CN/releases/download/v1.0/WoT-CN-v1.0.exe)，可前往 [v1.0 发布页](https://github.com/jyh9521/The-Wheel-of-Time-CN/releases/tag/v1.0) 下载。

## 可重复构建与回滚测试

使用相同的 profile、译文、配置、字体 SHA-256/TTC 索引以及 Python 与依赖版本，应生成逐字节一致的资源与差分包。构建报告会记录这些输入指纹，产物中不嵌入私人路径或运行时间戳。

```powershell
python build.py --locale zh-CN --game-dir "D:/GOG Games/The Wheel of Time" --font "D:/Fonts/source-font.ttf" --out build/repeat
python -m tools.validate.integration --game-dir "D:/GOG Games/The Wheel of Time" --build-dir build/zh-CN --out build/rollback-test
```

集成测试会在独立的资源副本中依次执行原始读取、差分安装、逐字节校验与恢复，不启动游戏，也不会改动已构建产物。安装器会拒绝恢复已被外部额外修改过的资源，避免覆盖用户改动。需要注意，回滚测试仅验证资源恢复，不能替代真实游戏内的存档、切图与战斗验收。

## 文本提取与导入工作流

```powershell
python build.py extract --locale zh-CN --game-dir "D:/GOG Games/The Wheel of Time" --out out/extract
# 编辑 strings.csv 的 translation 列；同源重复行可参考 duplicates.json，不可丢失各条目 ID。
python -m tools.import.catalog out/extract/strings.csv out/translation.json
# 评审后将选定条目并入 locales/<locale>/strings.json，切勿将完整原文导出提交进仓库。
python build.py validate --locale zh-CN --font "D:/Fonts/source-font.ttf"
python build.py --locale zh-CN --game-dir "D:/GOG Games/The Wheel of Time" --font "D:/Fonts/source-font.ttf"
```

## 实机 QA（需显式运行）

先将完整原版游戏复制到独立的 `build/runtime/` 目录（脚本会校验目标不是原安装目录或其子目录）：

```powershell
python -m tools.validate.runtime --game-dir "D:/GOG Games/The Wheel of Time" --runtime-dir build/runtime --build-dir build/zh-CN --out build/qa --resolution 1920x1080 --view menu
```

- 开发 QA 默认并仅运行 `1920x1080`；`1366x768` 与 `2560x1440` 延后至汉化完成后抽查；4K 仅保留既有测试证据与已知问题记录，不进入主动适配矩阵。
- 可先离线生成原/改资源对照计划（不启动游戏）：

```powershell
python -m tools.validate.qa_policy --locale zh-CN --out build/qa-plan.json
```

测试矩阵与推荐值统一维护在 `profiles/qa-policy.json` 中（所有语言共用）。支持的视图包括 `main`（主菜单）、`menu`（单人菜单）、`options`（Controls）、`inventory`、`subtitle`；附加 `--original` 可运行未修改原版对照。脚本仅向自己启动的前台窗口发送键盘输入并关闭自身主窗口，测试期间请保持窗口在前台且勿操作其他应用。运行日志中必须出现对应的 `Best-match display mode`（JSON 里的截图尺寸仅表示桌面捕获面积），画面是否有字、裁切、换行、标点与清晰度均需人工目视确认。

## 历史记录：迁移后的独立构建

工作区迁移后，所有构建均从源码树执行 `build.py`，通过 `--game-dir`、`--font` 与 `--out` 显式传参，不再依赖旧游戏根目录的 `backup`/`work` 或现成汉化包。基础构建仅需 `System/WOT.u`、`WoT.int`、`WoTsubtitles.int`、`Angreal.int`；运行时探针另需完整游戏副本（迁移验证阶段未运行探针）。`install.py` 通过 `--target` 指定独立副本，自带备份与严格散列回滚。

旧游戏根目录中的脚本原位保留，不属于正式构建前置步骤。新工作区起初为无 `.git` 的模板目录，随后已从远端 `origin/main` 完整接回提交历史，迁移改动推送于 `3df2156`。详见 [MIGRATION_AUDIT.md](docs/MIGRATION_AUDIT.md)。

## Controls 逐行显示检查

```powershell
python -m tools.validate.runtime --game-dir "GAME" --runtime-dir build/runtime --build-dir build/zh-CN --out build/qa --resolution 1920x1080 --view options --sweep
```

该命令在单次启动内仅通过方向键 `Down` 依次选中并捕获 11 项帮助文案；附加 `--original` 可执行原版对照。行数由语言无关的 `profiles/qa-policy.json` 中的 `menu_item_counts` 配置，未配置的视图禁止 `--sweep`，普通单帧接口保持不变。

## 当前 1080p 策略与字形布局

开发 QA 统一在 `1920x1080` 下执行（10 个原/改视图探针），不再自动运行 `1366x768` 与 `1440p`；历史记录保留，4K 继续作为已知问题。

正常构建流程会自动重建完整字形边界，并按 `profile.font_line_height_policy=preserve-legacy` 保留原版行高；`locale.font` 提供 `collection_index` 与 `top_padding`/`bottom_padding`（当前为 `0`），旧 `baseline_anchor` 仅作覆盖兼容检查，不再控制裁剪边界。随后自动应用 profile 中受版本、导出 SHA 和上下文保护的字幕显示 Y 坐标字段。`FONT_DIFF.json` 中的 `bytecode_unchanged` 仅反映字体阶段状态，最终完整输出以 `BUILD_REPORT.json` 中的 `resource_edits` 与 `bytecode_unchanged` 为准。详见 [GLYPH_LAYOUT_FIX.md](docs/GLYPH_LAYOUT_FIX.md)。

## 历史记录：全字幕专项进展（2026-10-03）

该阶段共 49 条草稿：保留原 37 条，补译教程 `Tes_02`～`Tes_13`。教程原版 80 条英文均非空，该阶段中文覆盖 13/80；其余 817 个空键需分类排查，不能等同于 817 句缺文。详见 [字幕覆盖报告](docs/SUBTITLE_COVERAGE.md)。

## 可选字幕来源审计

社区补全字幕可通过 `tools.import.subtitle_source` 在独立目录进行保守合并（命令与来源见 [SUBTITLE_COVERAGE.md](docs/SUBTITLE_COVERAGE.md)）。该步骤早期仅作研究准备，不自动写入基础 49 条构建，也不会改动原版游戏目录。

## 可选社区字幕来源：生产构建入口

```powershell
python build.py extract --locale zh-CN --game-dir "GAME" --subtitle-source "DOWNLOADED_SUBTITLES" --out build/source-export
python build.py validate --locale zh-CN --game-dir "GAME" --subtitle-source "DOWNLOADED_SUBTITLES" --font "FONT"
python build.py --locale zh-CN --game-dir "GAME" --subtitle-source "DOWNLOADED_SUBTITLES" --font "FONT" --out build/source-enabled
```

社区字幕文件作为外部参数传入，支持的 SHA-256 与 47 个语音资源版本记录在 `profiles/subtitle-source.json`。省略 `--subtitle-source` 时保持基础构建行为；启用时额外读取 `locale.config.subtitle_rows`。早期接入阶段 294 条中有 233 条未译、61 条草稿，因此 `--strict` 失败属于预期。未知或被改动的来源文件会在写入前拒绝；字幕 `Len` 补偿以合并后的真实英文长度为基准。

## 历史记录：教程翻译批次（2026-10-03）

`Tes_01`～`Tes_80` 全部补齐中文草稿（追加 67 条，保留原 49 条），基础译文共 116 条；启用社区来源时 361 条中 128 条已有译文、233 条待译。该阶段仅做离线校验与独立副本安装/回滚验证，测试方法与 80 键清单见 [TUTORIAL_QA.md](docs/TUTORIAL_QA.md)。

## 开场缺段修正

原版 `Tes_01` 虽为非空文本但缺少后半段：该阶段经双 source hash 核验后采用社区完整 432 字符文本，译文由 `subtitle_overrides` 组合，`Len` 补偿按 432 而非 350 计算。完整版教程构建需传入 `--subtitle-source`。详见 [TUTORIAL_INTRO_FIX.md](docs/TUTORIAL_INTRO_FIX.md)。

## 历史记录：当前字幕来源策略（2026-10-03）

字幕合并策略调整为**社区优先完整并集**：同 key 冲突采用社区值，原版独有 key 保留。详见 [COMMUNITY_SOURCE_POLICY.md](docs/COMMUNITY_SOURCE_POLICY.md)。早期保守合并描述仅作历史记录。

## 实验性字幕分段模块

单音频多段字幕的资源级实验模块需要原版 GOG UCC（不随仓库分发），独立构建入口如下：

```powershell
python -m tools.build.subtitle_runtime build --game-dir GAME --locale zh-CN --out build/subtitle-timing-audit/fixed
```

该模块不修改地图、音频、EXE 或 DLL，也不自动替换玩家类或默认构建。专用测试入口、安装/回滚与实机限制见 [SUBTITLE_SEGMENTS.md](docs/SUBTITLE_SEGMENTS.md)。

## 历史记录：全文首轮构建与覆盖审计（2026-10-04）

profile 新增固定原版 `WoTPawns.int` 与 `WoTTraps.int` 的大小与 SHA-256，生成资源增至 6 个，集成验证按实际 manifest 文件数执行。

```powershell
python -m tools.validate.text_coverage --locale zh-CN --game-dir "GAME" --subtitle-source "DOWNLOADED_SUBTITLES" --out build/coverage.json
```

覆盖审计会区分非空草稿、原样保留条目、未纳入文本以及与源文完全相同的条目。该阶段 1,002 条草稿均为 `draft`（`--strict` 按预期失败），165 条保留规则按条目身份与精确源文 SHA-256 绑定。

## 历史记录：图片按钮构建（2026-10-04）

默认 `python build.py --locale zh-CN --game-dir GAME --subtitle-source DOWNLOADED_SUBTITLES --font FONT --out build/zh-CN` 已包含 8 张中文按钮纹理，不依赖手工图片。配置、原对象指纹和构建器分别位于 `locales/<locale>/texture-labels.json`、`profiles/texture-labels.json` 与 `tools/font/build_texture_labels.py`，字体需覆盖全部标签字符。产物额外输出 `TEXTURE_LABEL_DIFF.json` 与 `texture-labels/*.png`；省略 locale 的 `texture_labels` 配置即可跳过该阶段。

可单独验证修改范围：

```powershell
python -m tools.validate.texture_labels --source MODIFIED_WOT --profile profiles/texture-labels.json --manifest TEXTURE_LABEL_DIFF.json --baseline PREVIOUS_WOT
```

`BASELINE` 为同字库/同译文但未修改按钮的 `WOT.u` 副本，范围验证要求其余导出对象、包表与文件大小保持不变。全新构建无需提供该基准副本。

## 历史记录：原生高级选项补翻（2026-10-04）

`locale.config.native_ui` 指向 `native-ui.json`，默认构建接入 `Preferences` 子字段导入器，新增 13 个原版 hash 固定的 `.int` 输入，PATCH 增至 19 资源。省略 `native_ui` 配置可关闭该阶段。原生 UI 使用 Windows 系统字体而非游戏字库，新增译文的字符覆盖仍由 `validate --font` 检查。扩展新语言时需同步翻译树根标题及所有 `Caption`/`Parent`。详见 [原生高级选项](docs/NATIVE_ADVANCED_OPTIONS.md)。

## 操作设置动态值适配

默认构建自动应用 `profiles/gog-v68.json` 中的 `display_expressions`，仅修改构建副本的菜单显示函数，无额外 DLL/EXE 补丁或字体依赖。产物新增 `MENU_VALUE_DIFF.json`，记录函数哈希、字节数、VM 长度与 6 个槽位；其他语言自动复用既有的 `OnText`/`OffText` 译文。

可复现编译格式验证（仅编译自编夹具，不启动游戏，需原版 UCC）：

```powershell
python -m tools.validate.display_compiler --game-dir GAME --out build/display-proof
python -m tools.validate.menu_values modified --reference GAME/System/WOT.u --package build/zh-CN/resources/System/WOT.u
```

普通构建无需运行 UCC，适配所需的指纹与表达式均在仓库中。

## 深层高级选项、纹理细节与制作人员页

该阶段默认构建扩展至 20 资源（新增 `Window.dll` 差分），需要原版 `System/Window.dll`（大小与散列已写入 profile）。`requirements.txt` 包含 `pefile 2024.8.26` 与 `keystone-engine 0.9.2`；CPU 模拟验证需额外安装开发依赖 `python -m pip install -r requirements-dev.txt`（`unicorn 2.1.4`）。

`locales/<locale>/credits.json` 保存制作人员默认数组译文与新增署名，`native-properties.json` 保存原生显示表及布局配置，构建额外输出 `CREDITS_DIFF.json`、`NATIVE_DISPLAY_DIFF.json` 与 `MENU_VALUE_DIFF.json`。如不需要原生显示适配，移除 `locale.config.native_properties` 后重新构建即可。

```powershell
python -m tools.validate.settings_followup modified --game-dir GAME --resources build/zh-CN/resources/System
python -m tools.validate.native_display --dll build/zh-CN/resources/System/Window.dll --report build/zh-CN/NATIVE_DISPLAY_DIFF.json
```

第二条命令仅在 CPU 模拟器中执行自编显示 stub，不启动或注入游戏。安装前需完整退出游戏；从旧 19 文件补丁升级时应先通过旧 manifest 恢复原版，再应用新 20 文件 manifest。

## 历史记录：动态文本补漏与 FMV 提取（2026-10-04）

基础构建新增键名表与 6 条进度文字，字库同时覆盖 35 条教程提示（教程提示早期需另行重建 `LocaleRuntime` 并使用 `Game`+`Class` 入口）。详见 [UI_TEXT_FOLLOWUP.md](docs/UI_TEXT_FOLLOWUP.md)。FMV 参数化只读提取见 [FMV_SUBTITLES.md](docs/FMV_SUBTITLES.md)。

## 设置补漏构建与验证

已补齐循环竞技场关卡与高级选项下拉列表的显示、查找和反向回写适配，原始配置值保持不变。159 项单元测试、730 项 CPU 模拟与 UCC 加载均通过。详见 [设置动态值补漏](docs/SETTINGS_VALUES_FIX.md)。

## 完整 FMV 中文字幕构建

先按上述步骤构建普通汉化资源，再运行以下命令生成独立的完整游戏副本：

```powershell
python -m tools.build.build_fmv build --game-dir "GAME" --runtime-dir "GAME" --resource-build "BUILD_OUTPUT" --out build/formal-game --locale zh-CN
```

原片与播放器均受版本指纹门禁保护，普通资源与 14 段剧情视频的 628 条对白一并导入，音视频流不重编码。详情、核验与独立回滚见 [FMV 正式测试](docs/FMV_FULL_QA.md)。下方保留早期 PoC 入口作为研究历史。

## 独立 FMV 中文字幕实验入口

用于不安装、不启动游戏的原生 QuickTime 离屏/窗口预览构建：

```powershell
python -m tools.build.build_fmv_preview --game-dir "GAME" --locale zh-CN
```

依赖 Windows .NET Framework 4 `csc`（编译为 x86）、Python 与系统已安装的 QuickTime。原版输入仅 `Movies/Intro.mov`（SHA 门禁位于 `locales/zh-CN/fmv_probe.json`），QuickTime 路径默认读取 32 位注册表，也可通过 `--qt-dir` 指定。产物位于 `build/fmv-preview/`，包含 `MODIFIED_FILE.mov`、`DIFF_FILE.json`、`quicktime_player.exe`、`PREVIEW.json`、`PLAY_FMV.ps1` 与 `ROLLBACK.sh`。测试视频仅第 1–7 秒为中文样本。详见 [FMV 研究](docs/FMV_SUBTITLES.md)。

## 游戏内 FMV 隔离测试构建

早期用于在完整翻译前建立游戏内最小验证：

```powershell
python -m tools.build.build_fmv_game_probe build --source "GAME_OR_LOCALIZED_COPY" --locale zh-CN --out build/fmv-game-qa
```

输入需为完整游戏目录，且 `WinDrv.dll` 与 `Intro.mov` 必须匹配原版 SHA。工具会物理复制资源到新输出目录，启动入口为 `build/fmv-game-qa/LAUNCH_GAME.ps1`（运行后在主菜单选择“重播开场”）。详见 [FMV 游戏验证](docs/FMV_GAME_QA.md)。

## FMV 本地字体实验

思源黑体子集与进程私有加载可在独立副本构建，实际游戏内中文字幕显示已确认。源字体版本与指纹、构建命令、额外验证依赖及回滚方法见 [本地字体验证](docs/FMV_LOCAL_FONT.md)。

## 整体文字可读性候选

历史实验：可在完整本地字体游戏副本上生成 1.5 倍或 3 倍 UE 位图文字候选，FMV 保持不变。重建命令、资源分页限制与放弃原因见 [文字可读性专项](docs/SUBTITLE_READABILITY.md)。

## 高级设置范围审计与修复

生产构建的原生窗口阶段会自动应用版本配置中的整型边界，无需手工修改 DLL。只读范围审计额外依赖 `capstone==5.0.7`，CPU 适配验证依赖 `unicorn==2.1.4`（均非运行游戏所需）。独立副本入口如下（输出目录必须尚不存在）：

```powershell
python -m tools.build.build_property_limits build --source-game "D:/GOG Games/The Wheel of Time" --game-dir build/readability-game --out build/property-limits
python -m tools.build.build_property_limits restore-copy --transaction build/property-limits --out build/property-limits/rollback-copy
```

该工具会恢复已有越界等级并同步安装清单，保留有效设置与存档。范围依据与未确认字段见 [范围审计](docs/ADVANCED_SETTINGS_RANGES.md)。

## 地图显示文本构建

默认构建自动读取 `locales/<locale>/map-prompts.json`。构建输入需包含 profile 中列出的原版 `Maps/*.wot`（SHA-256 必须匹配），译文会参与字体覆盖和字库生成，差分包同步包含对应地图。安装、验证与恢复继续使用 `install.py`，完整地图仅留在本地生成物中。详见 [地图文本覆盖](docs/MAP_TEXT_COVERAGE.md)。

## 默认字幕显示层

默认构建追加 18px `SubtitleFont` 与 `SubtitleRuntime.u`/`.int`，并将 `giWOT.HUDType` 指向专用 HUD 子类。构建需要匹配 profile 的原版 UCC，自动在独立目录编译，不启动游戏。新增自有文件由 `owned_additions` 记录，恢复原版时会自动移除。详见 [字幕专用显示层](docs/SUBTITLE_DISPLAY.md)。

## 历史记录：玩法文本与字幕路径补漏（2026-10-05）

构建新增 `profiles/package-text.json` 与 `locales/<locale>/package-text.json`，自动重建 `WOT.u`/`WOTPawns.u` 中的指定字符串属性。运行时精确显示映射位于 `runtime-messages.json`，字幕状态源码位于 `SubtitleRuntime/Classes/CaptionState.uc`。

## 安装产物全文覆盖审计

```powershell
python -X utf8 -m tools.validate.full_text_audit --game-dir <独立测试游戏目录> --locale zh-CN --out build/text-audit
```

该命令对最终产物执行实际文件读回检查，输出逐文件指纹、候选显示文案、FMV 选定文本轨对照与译文不匹配项（完整原文候选仅留在忽略的构建目录）。追加 `--require-complete` 在尚未证实 100% 显示/语音覆盖时会返回退出码 `2`。详见 [全文件审计](docs/FULL_TEXT_AUDIT.md)。

## 独立玩家测试包

完成资源与 FMV/字体运行副本构建后，可打包差分测试包：

```powershell
python tools/build/package_player_test.py --game-dir <原版目录> --resource-build <资源构建目录> --runtime-dir <完整运行副本> --locale zh-CN --out dist/wot-zh-CN-player-test.zip
```

打包依赖 Python，安装端仅依赖 Windows PowerShell/.NET。操作说明见 [测试包说明](docs/PLAYER_TEST_PACKAGE.md)。

## 历史记录：本地直接覆盖测试包

早期直接覆盖方案的复现命令（正式发布已改用绿色 EXE 安装器）：

```powershell
python tools/build/package_overlay_test.py --game-dir <原版目录> --runtime-dir <完整运行副本> --delta-package <已验证差分清单ZIP> --locale zh-CN --out dist/wot-zh-CN-overlay-test.zip --work build/overlay-test-package
```

覆盖包仅作为本地生成物保存在忽略目录，不提交完整资源到 Git 或公开 Release。配置从原版 `Default.ini` 与 `DefUser.ini` 重建；向导资源修改依赖 Windows `UpdateResource` API 和 `pefile`。操作说明见 [直接覆盖测试说明](docs/OVERLAY_TEST_PACKAGE.md)。

## 小体积绿色安装 EXE

当前正式安装器提供图形界面用于选择目录、校验文件、安装补丁与恢复原版，完整构建命令与依赖见 [绿色安装包](docs/PORTABLE_INSTALLER.md)。构建使用系统自带 .NET Framework 的 `csc.exe`（WinForms / Compression / Web.Extensions），安装端仅依赖 Windows 自带 .NET/PowerShell。安装器源码位于 `src/installer/PortableInstaller.cs`，界面文案位于 `locales/<locale>/installer-ui.json`。最终单文件 EXE 内嵌差分与安装引擎，不含完整游戏或视频。

## 仅重建字幕运行资源

如需在不重建字体、地图或视频的情况下单独更新字幕运行时：

```powershell
python tools/build/rebuild_subtitle_runtime.py --game-dir ORIGINAL_GAME --locale zh-CN --out build/subtitle-runtime
```

原版编译输入仍须匹配指纹，输出目录须独立且不存在。该命令生成 `MODIFIED_FILE.u`、编译日志与差异说明；全量构建同样读取仓库内的 `CaptionState`/`SubtitleHUD` 源码。已有测试安装升级可使用 `tools/build/update_subtitle_runtime.py`（仅更新自有字幕包和安装器清单标识，自动备份旧包及 `STATE.json`，支持 `--restore` 精确回滚）。
