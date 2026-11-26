# 技术实现与证据层级

> [!NOTE]
> 新增研究记录请按 [RESEARCH_STANDARD.md](docs/RESEARCH_STANDARD.md) 组织；本页保留本作已验证的技术事实、版本指纹、推断层级与阶段性记录。
>
> 简体中文正式版 **v1.0**（`WoT-CN-v1.0.exe`）已完成完整通关测试，未发现补丁相关问题。下文带日期的章节保留了当时的开发与研究状态，其中的历史待办和中间产物名称不代表正式版状态。当前发布说明见 [绿色安装包](docs/PORTABLE_INSTALLER.md) 与 [显示限制](docs/KNOWN_ISSUES.md)。

## 已验证事实

本地研究对象的 `WOT.u` 为 UE 包版本 68（原版 SHA-256 与大小见 `profiles/gog-v68.json`），包含 5,550 个名称、8,377 个导出，大小 9,588,318 字节。只读扫描全部 128 个 UE 包（版本 61/63/68）未出现包表解析错误。工具链完全基于标准 UE1 名称/导入/导出表、compact index 与 Font/Texture 结构实现，本地未发现需要修改游戏主程序（EXE）才能显示中文的证据。

### 1. 文本存储与范围

| 内容 | 位置 |
|---|---|
| 主菜单 / Options / 帮助 / HUD / 任务目标 | `System/WoT.int` 的对应类节；包内 `localized` 默认值与部分字面量仍在 `WOT.u` |
| New Game | `WoT.int` → `menuSinglePlayer.MenuList[2]`（不在主菜单第一层） |
| Inventory 法器说明 | `Angreal.int`；兵种在 `WoTPawns.int`；陷阱在 `WoTTraps.int` |
| 语音字幕 | `WoTsubtitles.int`，以 Sound 外层包名为节、对象名为 key |
| 地图实例剧情 / 锁门 / 教程提示 | `Maps/*.wot` 的 actor 实例属性（扩展名为 `.wot`，而非 `.unr`） |
| 浏览器 / 原生窗口 / 渲染器配置 | `WoTBrowser`/`UBrowser`/`Core`/`Window`/`Engine`/`D3DDrv` 等 `.int` |
| 图形文字 / 预渲染字幕 | Texture 资源与 `Movies/*.mov`，无法靠 `.int` 统一覆盖 |

扫描 29 个 `.int` 共得 2,345 条键值（含注册元数据与空值），并非全部是待翻正文。地图只读分析得到 579 个非空字符串属性，正文候选含 203 个 `Messages`、48 个 `Title`、8 个 `Content`、7 个 `Message`（URL 与路径需排除）。脚本硬编码候选 129 处需人工筛选，`BattleScoreBoard.DrawHeader` 中的 `Game Type`/`Map Title`/`Author`/`Ideal Player Load` 字面量已定位。

### 2. 文件格式与编码

- `.int` 是 INI 风格的 localization 配置，除字符串表外还包含 `[Public]` 下的 `Object`/`Preferences` 注册元数据。
- 早期 UE 包名称字符串使用有符号 compact 长度：正值为字节字符串，负值为 UTF-16 长度。
- 原版 `.int` 大多为纯 ASCII，含高字节英文按 `cp1252` 假定解码。
- 实机测试确认 **UTF-16 LE BOM** 可直接显示中文；工程数据统一使用 UTF-8 存储，构建时转码。无需 CP936、GBK、非 Unicode 系统区域设置或双字节引擎补丁。

### 3. 字体、映射、metrics 与渲染

- 游戏 Canvas 文字主要读取 `WOT.u` 内的 `Font` 对象，而非 Windows GDI；`UWindowFonts.utx` 也包含 Font，但不覆盖全部 WOT 界面。
- Font 页引用 Texture 对象，每个字符矩形 `(x, y, w, h)` 为 4 个 little-endian `int32`。字符由原生路径按 `codepoint // CharactersPerPage` 与余数索引。
- 原版字体 `CharactersPerPage`（CPP）为 256，仅有一页，缺少中文映射；因此只替换 UTF-16 `.int` 时中文显示空白而 ASCII 正常。
- 新字库改为 `CPP=64`：完整保留 Page 0 的 256 条原记录，并追加 3 个指向同一原贴图的 64 记录切片页，确保原字符 `0–255` 语义不变；高 Unicode 页按需生成 64 槽记录，无需修改字符索引函数。
- 当前只处理 BMP（`U+0100..U+FFFF`）中的实际用字，不支持代理对、动态全 Unicode 或复杂连写。
- 6 套字体沿用游戏原字号：`Reg14=14`、`Reg30=30`、`Reg14_S=7`、`Reg30_S=15`、`Ita14=14`、`Reg08=8`（取消了早期面向 320×240 的 12px 调整），不改符号/按键专用 Font。`Ita14` 斜体使用 `0.22` 剪切并扩宽矩形，其余字体为正体方格字宽。
- 字形生成器计算全部实际用字的共同 bbox，保留完整源墨迹与标点纵向 bearing，再按共同比例适配原版行高（旧 `baseline_anchor` 仅作覆盖兼容检查）。
- Texture 使用原调色板的 P8 像素，共享透明索引并将抗锯齿映射到游戏金色调色板。单 mip atlas 严格限制在 `≤256×256` 并自动分页（超过此限且缺少 mip 链曾导致实机崩溃）。详见 [FILE_FORMATS.md](docs/FILE_FORMATS.md) 与 [PITFALLS.md](docs/PITFALLS.md)。

### 4. 字幕结构、长度与覆盖

调用链：`WOTPlayer.ClientHearSound` → `bSubtitles` → 声音外层包名/对象名 → `Localize(package, sound, WOTSubtitles, true)` → `SubtitleMessage` → `BaseHUD` → `Canvas`。原版字幕单槽会被后续声音覆盖，部分路径过滤 `WOT`/`Angreal` 声音。原版 `WoTsubtitles.int` 有 897 键（80 非空、817 空），其中 567 键与 Sound 对象精确匹配。

`Tes_01` 对应 `DialogA.Tes_01`，教学开场自动触发，显示时长按文本 `Len` 而非音频时间码计算。早期 PoC 中原句 350 字符、中文 90 字符时在引号内补 260 个 ASCII 空格以保持显示时长（统计按 UTF-16 代码单元，BMP 下与字符数一致）。

### 5. 封包与相关字段

生成器复制原包，追加 Font/Texture 数据与新的名称/导出表，同步更新表偏移、计数与最后一代 `generation` 计数。Texture 的 `lazy_end` 为绝对文件偏移，必须随 `export.offset` 同步计算。原包的 GUID、imports、原名称字节与 flags 保持不变；字体生成阶段其余 8,371 个原导出逐字节验证，叠加字幕坐标补丁后最终 8,370 个原导出逐字节保持。`FONT_DIFF.json` 的 `bytecode_unchanged` 仅表示字体阶段，最终包的字段修改记录在 `BUILD_REPORT.json` 的 `resource_edits` 中。详见 [FILE_FORMATS.md](docs/FILE_FORMATS.md)。

### 6. EXE / DLL / hooks

早期资源阶段不修改任何 EXE/DLL；后续为原生高级选项窗口增加了受版本号与 SHA-256 守卫的 `Window.dll` 显示适配，以及为 FMV 增加了 `WinDrv.dll` 轨道选择与私有字体加载适配。全程无 `WoT.exe` 修改，无进程注入 hook。`src/runtime/` 仅包含脚本源码与说明。

## 高可信推断

同一套 BMP 字符映射方案可复用于繁体中文、日文假名与韩文，前提是字体覆盖、槽位容量与 UI 宽度满足要求（目前仅完成简体中文实机验证）。标准 UE1 localization 机制（如 `Language=zht` + `WoT.zht`）在本地曾实测生效，但当前工程为延续多界面兼容，直接重建 `.int` 资源。

## 待验证 / 未实现（早期研究边界记录）

- 独立非 `.int` 语言扩展覆盖全部包与地图实例的自动回退。
- 更大 atlas 的 mip 链生成、动态矢量字体、复杂文本 shaping 与高 DPI UI 缩放。

> [!NOTE]
> 以下为按时间顺序保留的各阶段技术实现与验证记录，供开发者追溯历史设计演进。

## 主菜单 / Controls PoC 补充

原脚本确认 `menuMain` 第 3 项 Controls 进入 `menuOptions`（标题 `CONTROLS`），因此 `options` 测试视图对应操作设置页，而非 Hardware 硬件页。`menuOptions` 先按 `Default.MenuList` 绘制左列标签，再覆写同一数组为运行时布尔/数值绘制右列，因此右列 `TRUE`/`FALSE` 并非 `.int` 漏翻。

## 工作区迁移记录

迁移复用提交 `dee6e61` 的已验证工具链，旧游戏根目录 `phase1–5` 研究归档于 `docs/research/game-root/`，路径与散列见 `docs/migration-manifest.json`。历史低分辨率、12px 小字和 277/277 结论仅对应当时实验。详见 [MIGRATION_AUDIT.md](docs/MIGRATION_AUDIT.md)。

## Controls 完整标签/帮助草稿与实机验收（2026-10-03）

`WoT.int / menuOptions` 共 23 个独立 `localized` 字段（`MenuTitle`、`MenuList[1..11]`、`HelpMessage[1..11]`）。离线回填后，原/改版本分别在 `1366×768`、`1920×1080`、`2560×1440` 各运行一次，1080p 修改版 11 条帮助逐帧人工审查，其余两分辨率抽查第 1/2/3/5/10/11 行，未见乱码、空白或截断。详见 [CONTROLS_QA.md](docs/CONTROLS_QA.md) 与 `docs/CONTROLS_QA_RESULTS.json`。

## 字形边界与字幕上边距修复（2026-10-03）

- **字形边界**：微软雅黑 14px 下“汉” `top=4`、“重” `top=2`，以单字“汉”作为原点会裁掉“重”的顶部。新方案计算全部实际用字的共同 bearing/边界，与 64px 边框参考画布核对源墨迹后，再以 Lanczos 整体缩放至原槽位行高，保留 ASCII 原映射与原行高，避免双列错位或 `StrLen` 单行判定回归。
- **字幕上边距**：修改 `WOT.u / BaseHUD.DrawMessages`（Function 导出 5095、2,614 字节）的 `body+1979`（原包绝对偏移 992,669）处 `float32-le`，由 `0` 改为 `24`（固定 24 原生像素）。修改前校验原游戏 hash、目标 Function 完整 hash、上下文与原值，等长修改不影响跳转与函数长度。详见 [GLYPH_LAYOUT_FIX.md](docs/GLYPH_LAYOUT_FIX.md)。

## 全字幕专项与社区来源策略（2026-10-03）

- 早期 49 条阶段补译教程 `Tes_02`～`Tes_13`，随后接入 `--subtitle-source` 可选来源层。
- 2026-10-03 起统一采用**社区优先完整并集**策略：同 key 冲突采用社区值，原版独有 key 保留。详见 [SUBTITLE_COVERAGE.md](docs/SUBTITLE_COVERAGE.md) 与 [COMMUNITY_SOURCE_POLICY.md](docs/COMMUNITY_SOURCE_POLICY.md)。

## 单音频多段字幕与独立时钟实验（2026-10-03）

`Tes_01` 社区完整文本一次性显示会提前剧透后段台词。实验性 `LocalePlayer` 继承 `AesSedai`，按 `Level.TimeSeconds` 分段调度字幕。实机测试发现原 `Player.Tick` 方案未触发后半段，改由独立 `LocaleSubtitleClock` Actor 的 `Tick` 推进后在专用 `Game`+`Class` 入口验收通过。同时确认听音回忆中的句子实为 `Be steadfast`（“坚定你的意志”），不存在独立的 `Please stand back`。详见 [SUBTITLE_SEGMENTS.md](docs/SUBTITLE_SEGMENTS.md)。

## 已审查的可读 `@` 文本（2026-10-04）

源码确认 `Legend.WOTInventory` 的 `Description` 与 `Quote` 直接交由 `Canvas.DrawText`（`native(465)`）绘制，脚本层不对 `AngrealInvDistantEye.Description`、`AngrealInvMinion.Description`、`AngrealInvAbsorb.Quote` 中的 `@forget@`、`@grunt@`、`@The flows just... vanished.@` 做变量或资源查找。

通过逐行 `literal_token_translations` 声明已审核的带 `@` 片段，并用 `markup_delimiter_count` 校验整行 `@` 数量，源文 `source_sha256`、`source_length` 与 `tokens` 均保持原值，其他未知 `@` 标记继续受保护。负例测试见 `tests/test_literal_spans.py`。

## 界面可见标识文案收尾（2026-10-04）

修订 4 个本地化字段：`Windows.EditCommand`（`&使用关卡编辑器编辑`，保留 `&` 助记符）、`WOTPlayer.CantPlaceResourceStr`（`部署失败 `，保留末尾拼接空格）、`MissionObjectives.Title`（通用基类改为“任务目标”）、`MyrddraalSwordAngreal.PickupMessage`（改为“警告：你发现了魔达奥剑的伤害效果！”）。

## 图片文字审计与八张按钮纹理回填（2026-10-04）

只读解码 101 个资源包中的 3,581 张 Texture 首级 mip（详见 [TEXTURE_TEXT_AUDIT.md](docs/TEXTURE_TEXT_AUDIT.md)）。最终仅汉化 `Load`/`Play`/`Roam`/`Save` 对应的 8 张 64×64 P8 单 mip 按钮纹理（挂毯、书页与品牌标志保留原样），仅在文字面板区域内重新量化像素，完整保留包表、对象引用、属性、调色板与像素数组长度。

## 原生高级选项补翻（2026-10-04）

原生高级选项窗口由 `WinDrv`/`Window` 模块绘制。新增 31 条 `Preferences` 显示字段与 48 条普通窗口文案，同步更新 `Caption`/`Parent` 以维持分类树连通，保持 `Class`/`Category`/`Immediate` 与配置键不变。详见 [NATIVE_ADVANCED_OPTIONS.md](docs/NATIVE_ADVANCED_OPTIONS.md)。

## 操作设置布尔值显示修复（2026-10-04）

`menuOptions.DrawValues` 中 6 处（槽位 2/4/5/6/9/11）原通过 `BoolToString`（`0x54`）直接输出 `True`/`False`，绕过了 `menuLong.GetOnOffStr`。`src/patch/display_expressions.py` 按 `profiles/gog-v68.json` 的指纹与偏移将其改为调用 `GetOnOffStr`，复用 `WoT.int [menuLong] OnText/OffText`（开/关），原配置值不变。`DrawValues` 序列化体 `240→258` 字节，`ScriptSize` `293→323`，经自编 UCC 夹具 `tests/fixtures/LocaleDisplayProbe.uc` 验证通过。

## 设置深层属性与制作人员页（2026-10-04）

- **纹理细节**：`GetTextureDetailLevelStr` 保留控制台读取与原配置值，返回值接入 `GetLowMediumHighStr`（`Low`/`Medium`/`High` 映射 `0`/`1`/`2`，VM 大小 `82→122`）。
- **制作人员页**：`Credits` 为 `WOT.u` 类默认属性。保留原 204 行位置与贡献者姓名，新增第 204 空行与第 205 署名行；`FString` 改为 UTF-16 序列化，同步更新 `CreditsText.StrProperty` 的 `ArrayDim`（导出体 `+4`，`204→206`）与 `PostRender` 两处 `ArrayCount` 常量（标签流从 Class 体 `+339` 起，索引 `≥128` 用双字节）。
- **原生属性窗口**：`Window.dll` 的 `FPropertyItem.GetCaption`、`FCategoryItem.GetCaption` 与 `FPropertyItem.Draw` 存在独立 `FName` 显示路径。在 SHA 校验后的 `Window.dll` 副本中追加位置无关 `.locale` 段，映射 274 个显示名与 7 个显示值，行高设为 32，最小列分隔宽设为 320（允许拉宽）。原 FName、属性键、配置与 `SetValue` 不变，602 项双基址 x86 CPU 模拟验证通过。

## 动态提示、设置值补漏与 FMV 研究（2026-10-04～10-05）

- **键名与设置补漏**：包裹 `menuKeyboard.DrawValues` 的 3 个读取操作数并重定位 6 个分支；补齐循环竞技场关卡与高级选项下拉列表的显示、查找和反向回写适配（159 项测试、730 项 CPU 模拟与 UCC 加载通过）。详见 [UI_TEXT_FOLLOWUP.md](docs/UI_TEXT_FOLLOWUP.md) 与 [SETTINGS_VALUES_FIX.md](docs/SETTINGS_VALUES_FIX.md)。
- **FMV 完整字幕与私有字体**：旧 QuickTime 仅带 BOM 的 UTF-16 会乱码，需补充 `encd=0x100` 与 `media language=33`（中文），并将 GWorld 背景设为黑色消除白条。`WinDrv.dll` 在 RVA `0xFC97` 将语言索引减 3 改为选择第一文字轨（音轨与 `Language=int` 不变），并在 QuickTime 初始化前通过 `AddFontResourceExW(FR_PRIVATE)` 加载改名思源黑体子集 `WotFmv`（同时校验 cmap 与 OS/2 脚本标记）。14 段带文本轨剧情视频共 769 样本（628 非空、141 空白）全部回填，仅追加一个 `mdat` 并更新 `stsz`/`stco`/`tkhd`/`mdhd`，原始音视频与 `stts` 时间轴不变；特别处理了 `Mission_05` 的双 `stsd` 描述切换。详见 [FMV_SUBTITLES.md](docs/FMV_SUBTITLES.md)、[FMV_GAME_QA.md](docs/FMV_GAME_QA.md)、[FMV_FULL_QA.md](docs/FMV_FULL_QA.md) 与 [FMV_LOCAL_FONT.md](docs/FMV_LOCAL_FONT.md)。

## 原生高级设置范围限制

原字节属性编辑器统一允许 `0–255`，但整体细节（`0–2`）、最大细节（`0–4`）、血腥效果（`0–3`）在原版菜单中存在明确上限（如 `MasterDetailLevel=255` 会触发断言崩溃）。版本守卫的 `Window.dll` 适配按属性声明所有者限制滑块与数值输入，不影响其他字段。详见 [ADVANCED_SETTINGS_RANGES.md](docs/ADVANCED_SETTINGS_RANGES.md)。

## 地图实例文本、字幕专用 HUD 与全文件审计（2026-10-05）

- **地图实例显示文本**：`MessageTrigger.Messages` 存储在地图 actor 序列化属性中，普通启动不经过可选 `LocalePlayer`。默认工具链直接按白名单重建 FString 属性，仅追加改动 actor body 与导出表并更新头部 `ExportOffset`，其余导出逐字节保持。详见 [MAP_TEXT_COVERAGE.md](docs/MAP_TEXT_COVERAGE.md)。
- **字幕专用 HUD 与字体**：新增 18px `SubtitleFont`（不改原有 Font），通过 `SubtitleRuntime.SubtitleHUD` 单独绘制并发字幕队列并恢复 Canvas 状态；同步修改 `giWOT.HUDType` 默认属性以及 `EditorHUD`/`BattleHUD` 的 `SuperField` 与导出表 `super`（共用按 Owner 关联的 `CaptionState` 队列）。门锁与钥匙等 8 项类默认字符串按散列约束重建。详见 [SUBTITLE_DISPLAY.md](docs/SUBTITLE_DISPLAY.md)。
- **全文件审计与分层回填**：扫描类默认 FString、编译字面量与原生 PE 字符串候选，并在最终安装文件上逐条读回核验；修复了原生窗口导入覆盖前序 `.int` 译文的问题（改用 `preserve_existing=True`）。详见 [FULL_TEXT_AUDIT.md](docs/FULL_TEXT_AUDIT.md)。

## 启动配置向导与绿色安装器

- **启动配置向导**：GOG 正常启动与 Video Setup 均指向 `System/WoT.exe`（后者附加 `-changevideo`）。`Startup.int` 与 `Window.int` 负责向导文案，`Window.dll` 的 `RT_DIALOG 104` 替换 4 个硬编码向导按钮回退文本（保留控件 ID、样式、坐标与字体，通过资源填充防止 `UpdateResource` 移动 `.locale` 段 RVA）。
- **绿色安装器**：WinForms 图形前端内嵌 SHA-256 清单与 `COPY`/`LITERAL` 差分，后台静默调用系统 PowerShell。选目录后的 `check` 阶段只读不写入；`apply` 阶段先在独立临时目录完整重建并校验全部输出，再备份、写入并读回核验。不写注册表，不创建系统卸载项；已有配置仅调整 `Language` 与 `bSubtitles`；恢复原版保留存档与当前设置，并拦截外部修改冲突。
