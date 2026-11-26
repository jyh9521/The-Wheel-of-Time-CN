# 汉化基准 2.1 迁移记录

- **日期**：2026-11-17
- **仓库**：`The-Wheel-of-Time-CN`（默认分支：`main`）
- **迁移前提交**：`0c2b268c78fdafb2bed0bb40ddde0dade7462667`

## 适用范围

本项目原有 `BUILDING.md`、`TRANSLATING.md`、`TECHNICAL.md`、`LICENSING.md`、`FILE_FORMATS.md`、`PITFALLS.md`、`KNOWN_ISSUES.md` 七份规范与记录，此前 `.gitignore` 排除了 `AGENTS.md` 与 `docs/LOCALIZATION_STANDARD.md`。本次升级将共享工程规范与维护入口纳入 Git 管理，原有游戏原件、生成物和私有数据的忽略边界保持不变。

> [!NOTE]
> 本次属于维护规范的文档迁移，不是新的汉化补丁版本。既有译文、数据结构、程序、测试、构建配置、发布附件、标签、许可与通关反馈均未改动；当前项目状态仍以 [README.md](../README.md) 与 [STATUS.md](STATUS.md) 为准。

## 单一事实来源

| 内容 | 现行入口 |
|---|---|
| 通用工程、输入身份、多语言分层 | [LOCALIZATION_STANDARD.md](LOCALIZATION_STANDARD.md) |
| 验收、覆盖率与完成声明 | [ACCEPTANCE.md](ACCEPTANCE.md) |
| 数据契约与翻译工作流 | [DATA_CONTRACT.md](DATA_CONTRACT.md)、[TRANSLATION_STANDARD.md](TRANSLATION_STANDARD.md) |
| 项目术语、真实数据入口与编辑方式 | [TRANSLATING.md](../TRANSLATING.md) |
| 中文句号规则 | [locales/zh-CN/STYLE.md](../locales/zh-CN/STYLE.md) |
| 构建要求 / 实际命令 | [BUILD_STANDARD.md](BUILD_STANDARD.md) / [BUILDING.md](../BUILDING.md) |
| 安装、升级与恢复要求 | [INSTALLATION_STANDARD.md](INSTALLATION_STANDARD.md) |
| 字体、图像与媒体 | [ASSET_LOCALIZATION.md](ASSET_LOCALIZATION.md) |
| 研究记录要求 / 已有技术事实 | [RESEARCH_STANDARD.md](RESEARCH_STANDARD.md) / [TECHNICAL.md](../TECHNICAL.md)、[FILE_FORMATS.md](FILE_FORMATS.md)、[PITFALLS.md](PITFALLS.md) |
| 问题状态要求 / 真实问题 | [ISSUE_STANDARD.md](ISSUE_STANDARD.md) / [KNOWN_ISSUES.md](KNOWN_ISSUES.md) |
| README 写作、命令与链接验收 | [README_STANDARD.md](README_STANDARD.md) |
| 组件清单要求 / 真实许可与署名 | [LICENSING_STANDARD.md](LICENSING_STANDARD.md) / [LICENSING.md](../LICENSING.md) |

迁移不覆盖既有技术历史，也不强制改动现有数据格式或 locale 名称；新标准字段通过项目适配器映射，项目专属约束与已批准例外继续保留。

## 句号规则与旧检查器

- 后续中文文本编辑按 [STYLE.md](../locales/zh-CN/STYLE.md) 的逻辑句与内容角色判断，旧的“无其他标点”“多句整段豁免”“按排版行切句”表述不再作为现行规范。
- 本项目尚无专用句号检查器（自动化适配状态：`not_run`），旧校验结果仅代表旧规则，不自动等同于 2.1 合规。后续启用新规则时需先补充控制码、混合角色、嵌套引号、小数、换行与多句正反例测试，再接入自动门禁。
- `README.md` 及其他项目说明的解释性正文不受游戏文本句号规则约束；引用的游戏译文示例仍需遵循 `STYLE.md`，且错误/修改前示例须标清。

## 本轮验证与 CI 兼容修正

- 本轮仅验证文档迁移本身：规范可追溯、本地链接有效、旧冲突已标清、非文档与正式许可文件未变。G0–G4 适用于后续实际改动与发布，本次未重新运行游戏测试或重打安装包。
- **CI 兼容修正（2026-11-17）**：迁移提交 `23650e9` 的 [Synthetic tests](https://github.com/jyh9521/The-Wheel-of-Time-CN/actions/runs/44035456766) 因 `README.md` 章节断言未包含“维护规范”而失败。随后更新测试保留原有章节顺序与链接检查，并补充新版维护入口的回归断言。

## 汉化基准 2.1 源文档指纹

以下为本次迁移所读取的汉化基准 2.1 源文档 SHA-256（共享规则按职责迁入，模板占位与假想命令未复制，正式许可未替换）：

| 基准源文件 | SHA-256 |
|---|---|
| `AGENTS.md` | `df23644a0e05a03cf75637fd18bf10c0f40cabf04e20b2ca0e6fcaa99e0378ac` |
| `BUILDING.md` | `1275df2ec0f6ffeb6cea61daa80fe029936e506215817a2c4b5c49d54761d394` |
| `TRANSLATING.md` | `238a1499b008465a38508ef204a05c451741c3b3288e981e04a79b81eea254fa` |
| `TECHNICAL.md` | `115ff100e97c0a9280cd0beb369050c1c82624e11c2ef63e7d6fdd7a30c8b1b6` |
| `LICENSING.md` | `3baa7ac2a9d51fb0c0db7b6b09c63eeb1c860adfd9cc853948a2c8411e272aef` |
| `locales/zh-CN/STYLE.md` | `aaaf61479b726b38e2fbb8f03b1f44b236e34c1804f101bf75951b2c1eb12ca6` |
| `docs/LOCALIZATION_STANDARD.md` | `e9364c20605fc72191265e9d23e2bc13762a2847277ebc65b86dba30b5cf44e7` |
| `docs/ACCEPTANCE.md` | `68d1e7da63be7074b34ad4b4d7dd8f5c5aa9ea43f0c55be4e5beaca9da0b524b` |
| `docs/DATA_CONTRACT.md` | `f24ed1579c346330e0a6e16bfc41273bfd15801e94322de0df2b1a515d48c339` |
| `docs/INSTALLATION_STANDARD.md` | `90299ea6f0d89ce792b6c224ef8c2a1ffcab699c0d3da293f05a0a6cf20b02e5` |
| `docs/ASSET_LOCALIZATION.md` | `bb37be474398f8ac6f41370d745ced4167902d7700c867bcfc1dcd864b080138` |
| `docs/README_STANDARD.md` | `13f08811aa5148dc8c419af9c8932eeadbf005d1b71e108b9a32a7793f8aa63d` |
| `docs/FILE_FORMATS.md` | `44ee525a41821f6a523a983c90bf44026336265ac4983b7d5c822ace08ec705c` |
| `docs/PITFALLS.md` | `3b995fa73cc2d1705b4b535c6c2fbf8c8db06a6a8a58ea4164cb54edd06773ae` |
| `docs/KNOWN_ISSUES.md` | `abc45e1b86946e3680c48757f958e16d7c835463e9d4ab6a764de88a31a6435b` |
| `docs/MIGRATION.md` | `1009093f2399edb417896a3b0b2c361289bad7f1e99f7567497c52f2040bfadd` |
