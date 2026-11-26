# 绿色汉化安装包

## 安装流程

1. 打开 `WoT-CN-v1.0.exe`，选择包含 `System`、`Maps`、`Movies` 的 GOG 游戏根目录。
2. 点击 **验证文件**；校验游戏版本与内置数据通过后，**安装补丁** 按钮变为可用。
3. 点击 **安装补丁**，等待写入与自动读回校验完成。
4. 安装完成后，直接使用 GOG 原游戏快捷方式或 `System\WoT.exe` 启动游戏，无需专用启动脚本。

> [!TIP]
> 安装器为纯绿色单文件程序：不写注册表，不创建系统卸载项、开始菜单项或桌面快捷方式，也不需要安装 Python。前端使用 Windows 自带 .NET Framework，后台静默调用 Windows PowerShell，不会弹出命令行窗口。

## 修改范围

共涉及 **87 个资源**：普通文本、地图显示字段、按钮图像、顶部专用 18px 字幕层、原尺寸菜单与说明、14 段 FMV 中文字幕、首次配置向导中文按钮以及思源黑体改名子集（`WotFmv`）。

- **FMV 字幕**：安装时通过差分合并进原 MOV，不修改系统 QuickTime，也不重编码画面或音频。`Mission_10` 无对白，保持原片不变。
- **启动向导**：游戏自带的首次配置与视频设置向导均已汉化；第三方 `dxcfg.exe` 与 `nglide_config.exe` 保持原样。
- **配置调整**：仅开启 `User.ini` 中的 `bSubtitles` 并将 `WoT.ini` 的 `Language` 设为 `int`，不覆盖按键绑定、存档或分辨率设置。推荐在游戏中选择 **1024×768**，最高不建议超过 **1920×1080**。`WoT.exe` 与原快捷方式保持不变。

## 校验、备份与恢复

- **只读预检**：选择目录后的验证阶段不修改任何文件；遇到未知/已修改原版文件、缺失文件或损坏数据时会立即停止。
- **安全写入**：安装时会再次核验输入，所有输出先在独立临时目录完整重建并校验，再执行备份与写入；若写入过程发生异常会自动恢复本次已写入的资源。请勿在安装中途强制结束进程或断电，并请保留游戏根目录下的 `backup` 目录。
- **恢复原版**：再次打开 `WoT-CN-v1.0.exe`，选择游戏目录并点击 **恢复原版**。恢复前会核对备份与当前资源，若检测到外部额外修改会提示并阻止覆盖。恢复操作仅还原补丁修改过的游戏资源，**保留当前的 `User.ini`、`WoT.ini` 与存档文件**，不会丢失画面/按键设置或存档槽位名称。
- **进度快照**：每次安装与恢复前，都会自动将当前 INI 与 `Save` 目录快照保存至 `backup/progress-snapshots/<时间-操作-唯一编号>/`（附带文件路径、大小与 SHA-256），不覆盖旧快照，也不自动回灌旧存档。
- **旧版迁移与恢复**：早期测试版安装器恢复原版时会整份还原首次安装前的 INI，可能导致后续设置与存档槽位名称回退。新版内嵌已验证的旧版本清单散列白名单，可直接安全恢复旧版安装并保留当前配置；旧版 `.localization-backup/player-test` 目录会在验证时只读识别，并在安装或恢复前自动迁移至 `backup`。

> [!NOTE]
> 早期测试包 `WoT-zh-CN-Portable-ReferenceRefresh.exe`（2026-10-07）为过渡测试版本，正式版 **v1.0** 已完成完整通关测试并取代旧测试包。各类资源许可边界见 [LICENSING.md](../LICENSING.md)。

## 从源码重建与验证

```powershell
python tools/build/package_portable_installer.py --source-package <已验证差分ZIP> --game-dir <原版目录> --window <向导汉化后的Window.dll> --out dist/WoT-CN-v1.0.exe --work build/portable-installer
python tools/validate/portable_installer_qa.py --game-dir <原版目录> --exe dist/WoT-CN-v1.0.exe --manifest build/portable-installer/DIFF_FILE.json --work build/portable-installer-qa
```

- 安装器源码：`src/installer/PortableInstaller.cs`；安装引擎：`assets/templates/player-test.ps1`；界面文案：`locales/<locale>/installer-ui.json`。
- 构建直接调用系统自带 .NET Framework 的 `csc.exe`，无需额外安装打包框架；最终单文件 EXE 内嵌差分与向导补充差分，不嵌入完整原版程序或视频。
- 自动化测试入口：`--headless check|apply|verify|restore <游戏目录> <结果日志>`（直接双击始终打开图形界面，不自动安装或启动游戏）。

如仅更新普通资源而保持 FMV、配套字体和向导差分不变，可使用增量刷新入口：

```powershell
python -m tools.build.refresh_installer_ui --payload <旧构建Package.zip> --baseline <旧安装器.exe> --resources <新资源构建> --baseline-resources <旧资源构建> --game-dir <原版目录> --output dist/WoT-CN-v1.0.exe --work <独立输出目录>
```

## 界面样式与提示语言

- **视觉设计**：采用 WinForms 自绘的 Material Design 3 风格（620×736 基准纵向布局），嵌入简体中文 LOGO 与 GOG 游戏图标，不依赖网页运行时或外部图标库。保留键盘焦点提示，高对比度模式下自动回退为系统控件绘制。底部四段提示明确备份、启动方式与推荐分辨率（“不建议”红色加粗），右下角保留署名链接。
- **提示本地化**：所有自有提示均来自 `locales/zh-CN/installer-ui.json`，系统异常按类型转换为中文提示与十六进制错误码；目录选择、恢复确认与错误弹窗均为自有中文界面，已在 `zh-CN`、`en-US`、`ja-JP` 区域模拟下测试。
