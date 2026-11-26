# 《时光之轮》本地化工程 / The Wheel of Time Localization

## 项目简介

本项目是 **The Wheel of Time（1999，Legend Entertainment）GOG 英文版**的简体中文汉化补丁与可重建本地化工具链。当前目标语言为简体中文（`zh-CN`），底层工具尽量保持语言无关，方便后续扩展其他语言。

## 支持版本与当前状态

- **适用版本**：与项目指纹匹配的 GOG 英文版资源，目标平台为 Windows 10/11。
- **发布状态**：简体中文补丁 **v1.0** 已正式发布，完整通关测试已完成。
- **分辨率建议**：推荐 **1024×768**，最高不建议超过 **1920×1080**；4K 分辨率不做专项适配。

详细开发与测试进展请见 [STATUS.md](docs/STATUS.md)。

## 下载

- **正式版**：前往 [v1.0 发布页](https://github.com/jyh9521/The-Wheel-of-Time-CN/releases/tag/v1.0) 下载 `WoT-CN-v1.0.exe` 与 `Manual.pdf`。
- **源码**：即本仓库。仓库不包含游戏本体、原版程序、整包资源或 Windows 字体。

## 安装 / 使用

1. 运行绿色安装器 `WoT-CN-v1.0.exe`。
2. 选择 GOG 游戏根目录，点击 **验证文件**。
3. 校验通过后点击 **安装补丁**。
4. 安装完成后，直接通过原版游戏快捷方式启动即可。

> [!TIP]
> 安装器为纯绿色工具，不写注册表，不创建系统卸载项，也不需要手动打开命令行窗口。

- **备份与恢复**：安装和恢复前都会自动备份当前的配置文件与存档快照；原始资源与进度快照统一存放在游戏根目录的 `backup` 目录中，请勿删除。执行“恢复原版”时仅还原补丁修改过的游戏资源，不会覆盖当前的设置和存档。
- **显示与视频**：推荐分辨率为 1024×768，最高不建议超过 1920×1080。原版游戏的过场动画（FMV）播放依然依赖可用的 QuickTime 运行时；补丁负责写入中文字幕轨，与系统播放器环境相互独立。

详细安装流程、旧版备份迁移与恢复步骤见 [绿色安装包说明](docs/PORTABLE_INSTALLER.md)。源码构建与差分工具说明见 [BUILDING.md](BUILDING.md)，过场动画完整测试记录见 [FMV 正式测试](docs/FMV_FULL_QA.md)。

## 技术摘要

- **文本与字库**：本版本原版引擎支持 UTF-16 LE BOM 编码的 `.int` 文件；中文字形通过可重复生成的 Unreal 位图字体资源提供。整个工具链按文本提取、校验、字体生成、封包重建与安装差分分层设计，并通过原版 SHA-256 指纹严格限制修改范围。
- **过场字幕（FMV）**：直接利用原生 QuickTime 文本轨与可回滚的播放器轨道选择适配，完整保留原版时间轴，音视频流不做重编码。

更多游戏专属限制与逆向依据见 [TECHNICAL.md](TECHNICAL.md)，FMV 字幕构建细节见 [FMV 正式测试说明](docs/FMV_FULL_QA.md)。

## 仓库结构

- `locales/<locale>/`：译文与语言配置（当前为 `zh-CN`）。项目唯一术语基准为根目录的 [GLOSSARY.md](GLOSSARY.md)。
- `profiles/`：已知游戏版本指纹、字体名/尺寸、调色板色彩与引擎约束。
- `tools/{extract,import,font,pack,build,validate}/`：语言无关的提取、回填、字库、封包、构建与校验工具。
- `src/patch/`：差分格式与资源修补逻辑；`src/runtime/` 目前仅包含可选/自有脚本源码，无进程注入 hook。
- `docs/`：工程规范、逆向笔记、踩坑记录、已知问题与 QA 报告。
- `tests/`：不依赖原版游戏资源的合成测试。
- `assets/`：配置模板与字体使用说明（不含未授权字体）。
- `build/`、`dist/`、`out/`：本地生成物目录（已被 Git 忽略）。

## 从源码重建

```powershell
python -m pip install -r requirements.txt
python build.py --locale zh-CN --game-dir "D:/GOG Games/The Wheel of Time" --font "D:/Fonts/source-font.ttf"
```

完整的环境依赖、输入要求、产物清单、可重复构建与测试说明见 [BUILDING.md](BUILDING.md)。

## 参与翻译 / 添加语言

编辑结构化译文与术语后，可运行以下命令校验译文数据：

```powershell
python build.py validate --locale zh-CN
```

如需扩展其他语言（如 `ja-JP`、`ko-KR` 或 `zh-TW`），在 `locales/<locale>/` 下新增对应的数据与配置即可复用现有工具链，但需要自行提供覆盖目标字符集的字体并完成实机验收（目前仅 `zh-CN` 经过游戏内验证）。

更多说明见 [TRANSLATING.md](TRANSLATING.md) 与 [TECHNICAL.md](TECHNICAL.md)。共享维护入口与工程规范均已纳入版本管理，个人路径、凭据和私有输入请继续留在本地。

## 译名与翻译参考

本汉化的《时光之轮》世界观、人名、地名、组织名及魔法体系等专有名词，主要参考中文出版版的既有译名体系，并借助时光之轮中文 Wiki（灰机 Wiki）整理的中文资料进行检索、核对与统一。其中正传中文译本译者为李镭，前传《新春》译者为王密；游戏原创内容在既有译名体系基础上另行翻译。

中文出版版提供了既有译名体系；灰机 Wiki 为粉丝维护的中文资料库，用于核对和统一既有译法，并非官方 Wiki 或官方译名来源。

项目根目录的 [GLOSSARY.md](GLOSSARY.md) 是本项目的**唯一术语基准（single source of truth）**，翻译与校对均以此为准，不再另设平行术语表。

参考链接：

- [时光之轮中文 Wiki](https://twot.huijiwiki.com/wiki/首页)
- [《时光之轮1·世界之眼》中文出版信息](https://book.douban.com/subject/2061650/)
- [项目内部术语表](GLOSSARY.md)

## 已知问题

完整通关测试已完成，未发现补丁引入的功能问题。高分辨率下界面文字偏小属于原版固定像素字体的固有显示特性，推荐 1024×768 分辨率，最高不建议超过 1920×1080。详见 [已知问题与显示限制](docs/KNOWN_ISSUES.md)。

## 更多开发与测试进展

更详细的开发记录、测试结论、字幕覆盖、教程翻译、迁移审计与专项 QA，请查阅：

- [文档索引](docs/README.md)
- [开发与测试进展](docs/STATUS.md)
- [QA 记录](docs/qa.md)
- [字幕覆盖报告](docs/SUBTITLE_COVERAGE.md)
- [教程 QA](docs/TUTORIAL_QA.md)
- [迁移审计](docs/MIGRATION_AUDIT.md)

## 许可

自编工具采用 MIT 许可，原创译文采用 CC BY-SA 4.0 许可，第三方字体与依赖各自遵循其原有许可；原版游戏原文与资源不在上述授权范围内。详见 [LICENSING.md](LICENSING.md)。

## 致谢

感谢 Legend Entertainment 打造的原作与 GOG 提供的发行版本；研究过程中参考了同时代 Unreal / Unreal Tournament 的标准 localization 与 Font 机制；字形处理使用了 Pillow 与 fontTools。本项目无上游研究仓库，现有本地阶段研究的发现与失败记录均保留原有归属。

## 维护规范

本项目已接入汉化基准 **2.1**（该次接入仅整理工程文档，不改变上述补丁版本、发布内容或验证状态）。参与维护前请先阅读 [AGENTS.md](AGENTS.md) 与 [规范迁移记录](docs/MIGRATION.md)，再按任务查阅 [工程规范](docs/LOCALIZATION_STANDARD.md)、[验收标准](docs/ACCEPTANCE.md)、[README 写作规范](docs/README_STANDARD.md) 与 [中文风格](locales/zh-CN/STYLE.md)。
