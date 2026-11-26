# Git 历史衔接（2026-10-03）

> [!NOTE]
> 本页为历史开发记录，不代表 v1.0 正式版的当前状态。v1.0（`WoT-CN-v1.0.exe`）已完成完整通关测试，最新说明见 [项目主页](../README.md)、[安装说明](PORTABLE_INSTALLER.md) 与 [显示限制](KNOWN_ISSUES.md)。

- 从既有远端 `https://github.com/jyh9521/The-Wheel-of-Time-CN.git` 完整克隆 Git 元数据，以 `origin/main` 的 `dee6e61b6df8d037dbb021cf6b3a0c9db4022a8b` 为基底。
- 工作区位于 `main` 分支并跟踪 `origin/main`；迁移改动直接叠放并暂存，未重建仓库历史、未改写旧 commit、未使用强推。
- 远端主分支与迁移基底一致，无分叉冲突；3 份格式/陷阱/已知问题文档改为大写文件名，Git 识别为重命名。
- `LICENSE` 与 `LICENSE-translations.md` 沿用远端既有归属与许可。
- 原迁移阶段 `.gitignore` 曾将 `AGENTS.md` 与 `docs/LOCALIZATION_STANDARD.md` 留在本地忽略；自 2026-11-17 起这两份共享规范已纳入版本管理。根 `build/`、`dist/`、`out/` 以及原版游戏目录、媒体、程序、字体与缓存继续保持忽略，`/build/` 使用根锚定规则，避免误伤 `tools/build/pipeline.py`。
- 分支历史、忽略矩阵、暂存文件审计、合成测试与独立回滚记录保存在本地 `build/git-link/VERIFICATION.txt`。

## 检查与提交记录

- **提交前检查**：45/45 应排除路径通过，9/9 源码路径保留；46 项合成测试通过。基于 rename 检测为新增 20、修改 5、重命名并更新 3、内容删除 0；`HEAD` 与 `origin/main` 差异为 0/0，9 个历史 commit 一致。
- **提交完成**：迁移成果提交于 `3df21560e62169101f0e2df7460a974e81e18758`（`Standardize project structure and preserve reproducible build workflow`）并普通推送至 `origin/main`。后续 Controls 离线扩充见 [CONTROLS_POC.md](CONTROLS_POC.md)。
