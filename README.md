[README.md](https://github.com/user-attachments/files/36084066/README.md)
# 截图助手 · GPTCapture

适用于 Windows 的轻量截图与 AI 助手图片传送工具。全局快捷键框选截图，将缩略图拖到助手名称上，即可尝试唤起助手并粘贴到对话输入区。

## 下载与运行

Windows 10 / 11，64 位，需要系统提供的 .NET Framework 4.x 运行环境。无需 Python、Node.js 或 API Key。

从仓库的 Releases 下载 `GPTCapture-Windows-x64.zip`，解压整个文件夹，双击 `GPTCapture-Fast.exe`。关闭设置窗口后程序留在系统托盘；右键托盘可退出。

## 使用方法

1. 启动截图助手，在设置中确认并保存快捷键。全新配置默认 **Ctrl+Shift+A**，已有用户保留原设置。
2. 按快捷键并拖动选择区域，松开鼠标完成截图；Esc 或右键取消。
3. 在“传送 AI 助手”窗口，将截图缩略图拖到对应助手名称上并松开。
4. 程序尝试恢复或启动目标助手、定位输入区并执行图片粘贴。确认附件预览后，自行输入要求并发送。

列表支持发现部分运行中的助手和开始菜单入口，也可以手动添加程序或快捷方式。新增助手是否能够自动粘贴，取决于其窗口、输入框可访问性及图片粘贴支持。

如果输入框无法识别，右键对应助手栏，选择“绑定聊天输入框（4 秒）”，在倒计时内切换到目标聊天并将鼠标停在输入框中。布局变化后请重新绑定。

**豆包**：部分版本不暴露可识别的输入区，需要先手动绑定一次。程序会尝试恢复隐藏的聊天主窗口，并使用图片剪贴板粘贴；请实际确认附件预览。

拖拽传送模式只执行粘贴，不自动提交消息。设置窗口中的传统目标粘贴模式另有自动 Enter 选项，请按需要开启。

## 源码构建

源码使用 C#、WinForms、Windows UI Automation 和系统 Win32 API，无第三方 NuGet 依赖。默认使用 64 位 .NET Framework C# 编译器。

在 Windows PowerShell 中进入源码根目录：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -Test
```

输出位于 `dist\`：

- `GPTCapture-Fast.exe`：截图助手。
- `GPTCapture-CodexAutoStart.exe`：可选的 Codex 进程检测程序。
- `test-results.txt`：本次内置自检结果，仅用于本地检查。

生成便携发布压缩包：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\package.ps1
```

## 本地数据与兼容性

配置、助手列表、输入框绑定、截图及诊断日志位于 `%LOCALAPPDATA%\GPTCapture\`。源码包和发布包均不包含这些本机数据。投递图片会覆盖当前剪贴板。

工具通过本地窗口交互与剪贴板执行粘贴，不直接调用助手 API。目标助手仍按自身行为处理图片；上传结果以目标应用的附件预览为准。窗口权限、输入框布局、焦点变化和目标应用升级可能影响识别与粘贴。空闲热键恢复已加入重新注册和后台检测，但长期休眠等场景仍需实际验证。

可选的 Codex 联动启动方式见 [docs/Codex自动启动.md](docs/Codex自动启动.md)。

## 上传 GitHub

将本源码目录中的内容上传到仓库根目录，包括 `.gitignore`、`src/`、`docs/` 和构建脚本。将便携压缩包上传到仓库 Releases 的附件中。无需将 `dist/` 或本地截图上传到源码仓库。

此包尚未指定开源许可证；公开发布前请根据自己的授权意图添加 LICENSE。公开源码本身不代表授予任意使用、修改或分发权限。
