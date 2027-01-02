# Que 浏览器 · 安装包与更新发布

<p align="center"><b>Que — 为中文用户打造的 AI 原生浏览器</b><br>© 2026 Que. All Rights Reserved.</p>

> 本仓库是 **Que 的公开分发仓**（`https://github.com/qiyue/Que-Browser-Releases`）：只存放已编译的安装包与自动更新元数据（`latest.yml` / `latest-mac.yml` / `.blockmap`），**不包含任何源代码**。源代码仓库为私有。

## 下载安装

前往 **[Releases](../../releases/latest)** 页面下载对应平台的最新安装包：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| macOS（Apple Silicon） | `Que-<版本>-mac-arm64.dmg` | M1 / M2 / M3 / M4 机型 |
| macOS（Intel） | `Que-<版本>-mac-x64.dmg` | Intel 机型 |
| Windows 10 / 11（64 位） | `Que-Setup-<版本>-win-x64.exe` | NSIS 安装包，支持覆盖升级 |

也可以直接打开应用内的 **设置 → 关于 → 检查更新**，Que 会从本仓库的 Releases 自动检测并下载新版本（无需登录 GitHub）。

## 文档

| 文档 | 内容 |
| --- | --- |
| [产品使用说明书](./docs/Que-Browser-产品使用说明书.pdf) | 23 页 A4 完整手册：安装、界面总览、空间 / 标签 / 分屏、地址栏与 Spotlight、阅读视图与转送 Reader、Que AI、知识工作流、浏览记忆、任务卡与技能、页面 Agent 与 Watchers、MCP 桥与 que 命令行、Shields、同步、密码库、设置与 FAQ；附录 D 详解 v2.8 书签 / 密码 CSV 导入、三步引导、Agent 接管浮层与压缩快照；附录 E 详解 v2.9.0 Agent Space 观察台、低 token 增量快照与双端单一 E2EE 规范内核，并附 v3.0.0 七大模块速览（@ 跨标签问答 / Site Boosts / Done·Snooze / Agent 生态 / 高危域隔离 / 平铺与沉浸 / 双端联动） |
| [宣传文案](./docs/Que-Browser-宣传文案.pdf) | 4 屏竖版宣传海报（1080×1350） |

> 文档随版本同步更新；当前对应 Que 浏览器 v3.0.0。

## 未签名安装包提示

当前安装包未购买 Apple Developer ID / Windows 代码签名证书，首次打开时系统会给出安全提示：

- **macOS**：如提示"无法打开，因为无法验证开发者"，请在「访达 → 应用程序」中**右键点击 Que → 打开**，再在「系统设置 → 隐私与安全性」中点「仍要打开」；或执行 `xattr -dr com.apple.quarantine /Applications/Que.app`。
- **Windows**：如出现 SmartScreen 提示"Windows 已保护你的电脑"，点 **更多信息 → 仍要运行** 即可继续安装。

安装包仍受完整性校验保护：应用篡改或拆包后无法启动。

## 隐私声明

- **本地优先**：Que 默认不登录、不联网即可完整使用；不内置广告，不上报浏览历史、书签、密码或账号信息。
- **同步可选**：仅当你在设置中主动配置后，才会连接**你自己选择的 WebDAV 服务（如坚果云）或自建同步服务**；同步内容先在本地端到端加密，再上传密文。
- **本地 AI 可选**：AI 功能默认由你自行填写模型服务商或本机 Ollama；不经过 Que 的服务器。
- **无遥测**：不含埋点、统计或崩溃上报 SDK。

## 使用许可

下载或使用本软件即表示你同意 [EULA.md](./EULA.md)：允许免费个人使用；**禁止反编译、解包、二次打包、再分发或商业转卖**。

## 反馈问题

- 如安装或使用中遇到问题，请在本仓库的 [Issues](../../issues) 中提交，并附上系统版本与 Que 版本号（设置 → 关于）。
- 商务合作与安全反馈：`qiyue@foxmail.com`。

---

© 2026 Que. All Rights Reserved. · 联系邮箱：qiyue@foxmail.com
