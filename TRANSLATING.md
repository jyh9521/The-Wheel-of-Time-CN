# 翻译规则

> [!NOTE]
> 共享翻译流程见 [TRANSLATION_STANDARD.md](docs/TRANSLATION_STANDARD.md) 与 [DATA_CONTRACT.md](docs/DATA_CONTRACT.md)；后续中文标点与风格以 [locales/zh-CN/STYLE.md](locales/zh-CN/STYLE.md) 为准；既有数据格式与迁移差异见 [MIGRATION.md](docs/MIGRATION.md)。
>
> 简体中文正式版 **v1.0**（`WoT-CN-v1.0.exe`）已完成完整通关测试，未发现补丁相关问题。下文带日期的章节保留了各阶段的规范演进与历史数据，当前使用说明见 [绿色安装包](docs/PORTABLE_INSTALLER.md) 与 [显示限制](docs/KNOWN_ISSUES.md)。

## 来源、格式与编码

- 原文从合法持有的原版 `.int` 导出；工程 JSON 统一使用 UTF-8，CSV 使用 UTF-8 BOM。
- `locales/<locale>/strings.json` 每条记录包含：`file`、`section`、`key`、`occurrence`、`source_sha256`、`source_length`、`tokens`、`translation`、`status`（`draft`/`reviewed`）。原文散列按解码后的精确 UTF-8 字节计算，保留引号内尾随空格。仓库不提交完整英文导出表。
- 游戏目标编码由 `config.json` 指定；本 GOG 版 `.int` 实测使用 **UTF-16 LE BOM**。无 BOM 的原版高字节英文按 `cp1252` 假定解码（报告中标注 `assumed`）。
- 条目唯一身份为 `(file, section, key, occurrence)`。相同英文可共享翻译建议，但回填时不得合并 ID。空 `translation` 保持原文，在 `--strict` 校验中视为未完成。

## 换行、占位符、控制符与富文本

- 不要在译文中输入实际 CR/LF、NUL 或双引号，当前逐行导入器会拒绝未验证语法。
- 严格保留 `{0}`、`printf`（`%s`/`%d` 等）、`$n`、`^xx`、`<tag>`、`\0`、反斜杠转义、`@Name@` 以及 WoT 的 `%f=2`、`%b` 等标记，默认要求数量与顺序完全一致。
- 遇到未识别的 `%...`、反斜杠、标签或异常控制字符，应先保留原样并记录来源，扩展检测器与测试后再处理，切勿直接删除。
- `\n` 等字面转义原样保留，由游戏 Canvas 自行处理折行。
- `[Public]` 下的 `Object`/`Preferences` 为结构化注册元数据，禁止整值翻译；类名、对象路径、包名、音频对象名、资源引用和输入 alias 均不可作为正文翻译。

## 长度、槽位与 UI 宽度

- 当前 `.int` 回填支持可变长度，不存在固定字节槽限制。BMP UTF-16 下 1 字形对应 1 代码单元，非 BMP 与代理区间会被明确拒绝。默认的 4,096 字符上限仅用于防误输入。
- 可按条目配置 `max_characters`、`max_bytes`（含目标编码 BOM）或 `sync_group`（要求关联条目译文一致）。
- 字宽由生成矩形宽度决定（正体为配置像素尺寸，斜体含剪切余量），非 TTF 比例字宽。长句需在 1080p 实机检查折行与显示，不能仅凭字符数判断；高分辨率下界面偏小属于原版固定像素字体特性。

## 字幕与术语

- 原版字幕按字符 `Len` 计时，构建器可根据配置自动在引号内追加尾随 ASCII 空格以保持原显示时长。**请勿在译文文件中手工补空格。**
- 人名、地名、法器/技能名及所有世界观专有名词均以根目录 [GLOSSARY.md](GLOSSARY.md) 为**唯一术语基准**（旧 `glossary.json` 仅作兼容指针）。翻译、校对和编写发布说明前请先核对术语表；遇到未收录专名或语境冲突时先登记复核，不自行覆盖已定译名。
- 没有英文原文的空字幕键不得凭 key 名称编造对白。

## 添加其他语言

复制 `assets/templates/locale-config.json` 到 `locales/<locale>/config.json`，配置 `locale`、`profile`、`encoding`、字体 padding 与 TTC 索引，再新增 `strings.json` 并提供覆盖目标字符集（BMP 范围内）的字体：

```powershell
python build.py validate --locale ja-JP --font "D:/Fonts/source-font.otf"
python build.py --locale ja-JP --game-dir "D:/GOG Games/The Wheel of Time" --font "D:/Fonts/source-font.otf"
```

同样适用于 `ko-KR`、`zh-TW` 等语言（工具接口通用，但除 `zh-CN` 外均未经实机验证）。审校完成后将 `status` 改为 `reviewed` 并运行 `validate --strict --font <FONT>`。传入 `--game-dir` 时会只读核验全部条目的 ID、原文 hash、长度与控制符元数据。

## 术语校验与全表审计

`config.terminology` 指向唯一 Markdown 术语表与目标语言列。带 `--game-dir` 运行 `build`/`validate` 时会自动核查已译条目的已定术语（匹配时兼容大小写、直/弯引号与常见复数，长专名优先，如 `ter'angreal` 优先于 `angreal`）。

也可单独对已导出的原文目录执行只读术语审计：

```powershell
python -m tools.validate.terminology --glossary GLOSSARY.md --target-column 中文译名 --source-dir ORIGINAL/System --catalog locales/zh-CN/strings.json locales/zh-CN/research/phase5-strings.json --out build/terminology-base.json
```

> [!NOTE]
> 社区字幕与覆写表审计应传入经 profile 核验的合并英文目录。自动匹配仅防术语漂移，不替代人工语义审校。

## 各类专项数据文件说明

### 1. 字形与字幕上边距

不要通过增删空格/换行或裁切单字来凑布局。字形边界由工具按全部实际用字共同计算并适配原行高，字幕上边距由 profile 中的显示坐标字段控制。

### 2. 外部来源字幕与覆写

- `locales/<locale>/subtitles.json`（由 `config.subtitle_rows` 指定）在启用 `--subtitle-source` 时加载，其 `source_sha256`、`source_length` 与 `tokens` 对应合并后的英文来源。
- 2026-10-03 起字幕来源策略统一为**社区优先完整并集**，详见 [COMMUNITY_SOURCE_POLICY.md](docs/COMMUNITY_SOURCE_POLICY.md)。`Tes_01` 开场缺段通过 `subtitle_overrides` 组合，详见 [TUTORIAL_INTRO_FIX.md](docs/TUTORIAL_INTRO_FIX.md)。

### 3. 已确认能力名与语境区分（2026-10-04）

- `Shift`：法器能力译为“瞬移”，键盘 `Shift` 键与普通动词不套用。
- `Sister`：单位/身份译为“两仪师”，对白直接称呼译为“姐妹”。
- `artifact / artifacts`：明确指 `ter'angreal` 译为“特法器”，明确指 `angreal` 译为“法器”，泛指按语境译为“神器/法器/器物/魔法器物”。
- 元素编织固定为“火/风/水/地/魂之力编织”；`Sever` / `Fork` / `Unravel` / `Aura of Unraveling` 固定为“隔断 / 分流 / 解构 / 解构领域”。普通词义触发误报时，在 [GLOSSARY.md](GLOSSARY.md) 登记精确 ID 与 source SHA 例外。

### 4. 已审查的可读 `@` 文本（2026-10-04）

`AngrealInvDistantEye.Description`、`AngrealInvMinion.Description`、`AngrealInvAbsorb.Quote` 中的 `@forget@`、`@grunt@`、`@The flows just... vanished.@` 经源码确认直接交由 `Canvas.DrawText` 显示，非资源 ID。通过逐行 `literal_token_translations` 与 `markup_delimiter_count` 放行这三处，保留原 `source_sha256`/`tokens`，不得用于豁免 `%s`、`{0}` 或其他未知 `@` 标记（负例测试见 `tests/test_literal_spans.py`）。

### 5. 图片按钮标签

仅汉化 `Load`/`Play`/`Roam`/`Save` 对应的 8 张按钮纹理（载入/游玩/漫游/保存），`I`/`M` 配套纹理保持同译文，配置位于 `locales/<locale>/texture-labels.json`（64×64 贴图文字面板 `[10, 19, 54, 40]`，字号 16，超宽直接报错不截断）。

### 6. 原生高级选项、动态设置值与制作人员页

- **原生高级选项**（`locales/<locale>/native-ui.json`）：`Preferences` 仅允许修改 `Caption` 与 `Parent`（须与树根标题联动以保持分类树），禁止修改 `Class`、`Category`、`Immediate`、`Object` 与配置键；普通文案保留占位符与 `&` 助记符。详见 [NATIVE_ADVANCED_OPTIONS.md](docs/NATIVE_ADVANCED_OPTIONS.md)。
- **动态设置值**：布尔开关复用 `WoT.int [menuLong] OnText/OffText`，切勿翻译配置或脚本里的 `True`/`False`、`High`/`Medium`/`Low`。
- **原生属性显示表**（`native-properties.json`）：仅翻译 `value`，`key` 为原生属性/类别标识不可改动；`values` 表仅用于绘制局部缓冲，不影响机器值。
- **制作人员页**（`credits.json`）：按 `slot` 与原文 SHA 绑定，保持原 204 条顺序、` - ` 右侧原贡献者姓名、`@` 标记与空白行；新增汉化署名置于末尾独立行。`Poleine` / `Kyrin` 统一按 [GLOSSARY.md](GLOSSARY.md) 译为波莱恩 / 凯琳。

### 7. 动态键名、地图提示、玩法文本与 FMV 字幕

- **动态键名**（`key-names.json`）：仅改显示值，保留字母、数字、F 键帽与原始 `KEYNAME`/`SET Input` 命令。
- **地图提示**（`locales/<locale>/map-prompts.json`）：按地图、actor、属性与 slot 定位并以 `source_sha256` 校验，`protected` 条目原样保留。`Absynth` → 阿布辛斯、`Lincoln` → 林肯统一遵循术语表。
- **类默认文本与运行时映射**：`package-text.json` 保存类属性译文与原文散列（不改类名/属性名）；`runtime-messages.json` 中 `source` 用于精确匹配不可翻译，`translation` 用于显示。
- **FMV 字幕**（`locales/<locale>/fmv/*.tsv`）：UTF-8 格式，每行为 `零起始样本ID<TAB>译文`，141 个空白样本不填译文，时间轴由 profile 提供。校验器会拦截重复/缺失 ID、空译文、控制字符、无效 Unicode 及超两行文本；换行按 locale 行宽生成并避开行首闭合标点。`Risline` 三处统一为“里斯琳”。详见 [FMV_FULL_QA.md](docs/FMV_FULL_QA.md)。

## 项目文档的写作口吻

公开说明、技术文档、开发记录、QA 与发布说明统一使用客观、简洁、无人物指代的表述，直接陈述事实、条件、操作步骤与结果。引用、版权署名及必须明确责任主体的场景保留原表述；游戏内对白不受此限制。`README.md` 保持精简摘要，详细开发进展统一记录于 [docs/STATUS.md](docs/STATUS.md)。

## 历史批次记录（归档参考）

- **迁移译文保留**：保留早期 19 条正式草稿与 Controls 增补 18 条；旧 `work/phase5/test_translations.json` 的 7 条实验译文归档于 `locales/zh-CN/research/phase5-strings.json`，不自动并入生产构建。
- **教程批次（2026-10-03）**：`Tes_01`～`Tes_80` 全部补齐中文草稿（基础 116 条，启用社区来源 361 条中 128 条已有译文），详见 [TUTORIAL_QA.md](docs/TUTORIAL_QA.md)。
- **全文首轮（2026-10-04）**：核心玩家文本覆盖 1,002 条非空草稿，随后逐步完成剩余专名、可读 `@` 文本、界面可见标识与全文件审计补漏。
