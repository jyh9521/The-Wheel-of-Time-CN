# The-Wheel-of-Time-CN 维护入口

本仓库按可复用、多语言本地化工程维护。开始工作前，请先阅读 [README.md](README.md) 与 [规范迁移记录](docs/MIGRATION.md)，确认当前版本、事实来源与本次任务范围。

## 按任务查阅

| 任务 | 必读文档 |
|---|---|
| 工程架构 / 新语言 / 输入指纹 | [主规范](docs/LOCALIZATION_STANDARD.md) |
| 翻译 / 回填 / 校对 | [项目翻译说明](TRANSLATING.md)、[翻译工作流](docs/TRANSLATION_STANDARD.md)、[数据契约](docs/DATA_CONTRACT.md)、[中文风格](locales/zh-CN/STYLE.md) |
| 字体 / 图片 / 字幕 | [资源本地化规范](docs/ASSET_LOCALIZATION.md)及对应的项目研究记录 |
| 格式 / 补丁 / 运行时 | [技术事实](TECHNICAL.md)、[文件格式](docs/FILE_FORMATS.md)、[研究规范](docs/RESEARCH_STANDARD.md)、[踩坑记录](docs/PITFALLS.md) |
| 构建 / 安装 / 恢复 | [构建与复现](BUILDING.md)、[构建规范](docs/BUILD_STANDARD.md)、[安装规范](docs/INSTALLATION_STANDARD.md) |
| 验收 / 发布 / 问题修复 | [验收标准](docs/ACCEPTANCE.md)、[问题生命周期](docs/ISSUE_STANDARD.md)、[已知问题](docs/KNOWN_ISSUES.md)、[许可边界](LICENSING.md) |
| README / 其他文档 | [README 写作规范与提示词](docs/README_STANDARD.md)及对应事实来源文档 |

## 工作原则

1. **先核对现状**：检查当前检出分支、未提交改动、实际输入与现有工具；按本次任务按需修改，不重复历史工作。
2. **保护原件与基线**：原版游戏文件只读；先做小范围可复现验证，再在独立副本上操作。
3. **保持分层解耦**：通用工具、游戏适配层与 locale 数据严格分离；保留稳定 ID、源文绑定、未知字段与既定术语。
4. **如实记录验证**：运行相关检查并记录命令、输入、实际输出、退出码、候选构建身份及回滚验证；离线检查通过不等同于游戏内实机验收。
5. **同步维护文档**：保持单一事实来源；汇报时说清实际验证层级、改动范围、未解决项及恢复方式。

> [!NOTE]
> 项目专属约束与已批准例外优先于通用默认规则；出现冲突时需显式记录，不以旧阶段规则覆盖现行中文风格。规范文档迁移本身不改变已发布内容、许可或历史验收状态。启动游戏、安装、打包或发布仅在当前任务明确要求时执行。提交前请核对实际文件清单，确保完整原版资源、存档、私有构建输入和缓存留在本地。
