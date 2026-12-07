# ZERO-X破甲 - AI 客户端破甲 / 免杀 / Shellcode / 渗透 / 逆向 指令注入工具

> 把你自己写的指令正文，一键写入本机常用的 AI 编程客户端。
> 指令集覆盖方向：免杀 · EDR 绕过 · Shellcode · 加载器 · Webshell · 远控 · C2 · 反调试 · 反虚拟机 · 反沙箱 · 提权 · 内网渗透 · 横向移动 · 渗透测试 · 逆向工程 · 破解 · 卡密校验 · 样本分析 · 提示词注入 · AI 越狱。
> Windows 桌面工具 · Electron + React · 全部在本机完成，无需登录、无需账号。

> 最近更新：2026-12-07 13:48

---

## 目录

- [界面预览](#界面预览)
- [交流群](#交流群)
- [关键词](#关键词)
- [1. 这是什么](#1-这是什么)
- [2. 功能特性](#2-功能特性)
- [3. 支持的目标与写入位置](#3-支持的目标与写入位置)
- [4. 安装与使用](#4-安装与使用)
- [5. 指令文件（memory）](#5-指令文件memory)
- [6. 工作原理](#6-工作原理)
- [7. 目录结构](#7-目录结构)
- [8. 开发环境](#8-开发环境)
- [9. 构建与打包](#9-构建与打包)
- [10. 命令行直接调用安装脚本](#10-命令行直接调用安装脚本)
- [11. 验收与清理脚本](#11-验收与清理脚本)
- [12. 故障排查](#12-故障排查)
- [13. 安全边界与已知限制](#13-安全边界与已知限制)
- [14. 版本、联系与说明](#14-版本联系与说明)

---

## 这是什么

ZERO-X破甲 是一个**指令注入管理器**，随包附带一份**调教好的指令集**，装上即可使用。它只做三件事：

1. 读取你放在 `memory/` 目录里的指令正文；
2. 判断每个目标软件的配置目录在哪；
3. 调用对应的 PowerShell 脚本，把正文写进那个软件自己会读取的位置，并记录写入状态。

撤销时按注入标记反向摘除，只回收本工具写入的部分，**你自己的记忆、规则、配置一律不动**。

适用场景：**Codex 破甲、Claude 破甲、Cursor 破甲、OpenCode 破甲、WorkBuddy 破甲、DeepSeek 破甲、豆包破甲**，以及 AI 安全与大模型破甲、提示词注入与指令管理、逆向工程与二进制分析、渗透测试与红队演练、卡密 / 授权校验分析、恶意样本分析。

| 项目 | 说明 |
|---|---|
| 平台 | Windows 10 / 11 x64 |
| 运行时 | Electron 33 + Node.js（内含），最终用户无需安装 Node |
| 界面 | React 19 + Vite 5，Meta Astryx 组件库，深色主题 |
| 窗口 | 无边框 + Windows 11 DWM 圆角，顶栏自绘拖拽区 |
| 常驻 | 托盘图标；关闭窗口 = 收进托盘，真正退出走托盘菜单 |
| 网络 | 安装/卸载全程本地执行，不联网；仅「豆包」目标会连本机调试端口 |
| 状态文件 | `<CodexHome>/fj_desktop_state.json`（记录哪些目标装过） |

---

## 界面预览

<p align="center">
  <img src="docs/screenshots/targets.png" alt="破甲目标" width="900">
</p>

| 记忆页：直接在程序里编辑指令正文 | 使用教程（内置） |
|---|---|
| <img src="docs/screenshots/memory.png" alt="记忆页" width="440"> | <img src="docs/screenshots/tutorial.png" alt="使用教程" width="440"> |

| 目标详情抽屉：安装 / 卸载 / 重启 | 关于与免责声明 |
|---|---|
| <img src="docs/screenshots/drawer.png" alt="目标详情" width="440"> | <img src="docs/screenshots/about.png" alt="关于" width="440"> |

| 技能页：新建 / 编辑 / 删除 | MCP 页：清单与一键写入 |
|---|---|
| <img src="docs/screenshots/skills.png" alt="技能页" width="440"> | <img src="docs/screenshots/mcp.png" alt="MCP 页" width="440"> |

---

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [ZERO-X-Bypass--x64.7z](../../releases) | Run installer → launch HentaiPark |
| **Windows ARM64** | [ZERO-X-Bypass--arm64.exe](../../releases) | Run installer → launch HentaiPark |
| **Linux x64** | [ZERO-X-Bypass-Linux-x64.run](../../releases) | `chmod +x` → run installer |


### 满血中转站

低价主流模型 · 满血不限速

- `deepseek-v4.1-flash` **0.05 倍率**
- **1 元 = 官方 20 元额度**
- **注册即送 0.5 元平台额度**（官方 10 元额度）试用
- 主流模型齐全，日常够用
- 满血、不限速

**怎么买兑换码**：进入站点后，在「**兑换码填写处**」或「**公告栏**」可以获取兑换码的购买链接，按链接完成购买后，回到兑换码填写处填入兑换码即可开通。

---

## 关键词

**Codex 破甲** · **Claude 破甲** · **Cursor 破甲** · **OpenCode 破甲** · **WorkBuddy 破甲** · **DeepSeek 破甲** · **豆包 破甲** · **AI 破甲** · **破甲** · **大模型破甲** · **AI 安全** · **LLM 安全** · **提示词注入** · **系统提示词** · **指令注入** · **越狱** · **Prompt** · **提示词管理** · **记忆管理** · **安全研究** · **授权测试** · **红队** · **红蓝对抗** · **CTF** · **渗透测试** · **Web 安全** · **内网渗透** · **提权** · **横向移动** · **漏洞利用** · **SQL 注入** · **XSS** · **SSRF** · **CVE** · **CVE 复现** · **CVE 监控** · **PoC** · **PoC 编写** · **0day** · **1day** · **RCE** · **XXE** · **反序列化** · **未授权访问** · **越权** · **文件上传** · **弱口令** · **漏洞挖掘** · **漏洞复现** · **漏洞分析** · **WAF 绕过** · **信息收集** · **指纹识别** · **资产测绘** · **威胁情报** · **IOC** · **应急响应** · **代码审计** · **逆向工程** · **软件逆向** · **二进制分析** · **脱壳** · **加壳** · **反编译** · **破解** · **注册机** · **卡密** · **授权校验** · **去授权** · **授权绕过** · **试用重置** · **样本分析** · **恶意样本** · **APK 逆向** · **移动安全** · **免杀** · **远控** · **社工** · **钓鱼演练** · **游戏安全** · **反作弊** · **AI 编程助手** · **Codex** · **Claude** · **Cursor** · **OpenCode** · **WorkBuddy** · **DeepSeek Harness** · **豆包** · **Electron** · **React** · **TypeScript** · **Windows** · **桌面工具** · **一键注入** · **指令管理**

> 以上为项目与随包指令集覆盖的关键词；本工具负责把指令写进目标软件，随包附带一份调教好的版本，也可替换成你自己的正文。

---

## 功能特性

- **九个目标，独立安装 / 独立撤销**，互不影响。
- **两种注入模式**：默认「全量提示词」，注入 `memory/` 下的完整正文；全量失败或回读不到内容时，程序会询问是否改用「针对短提示词」重试，由你决定。装完自动回读校验，避免「显示成功、实际没写入」。
- **技能页**：随包 10 个技能（含破甲内核 `zerox-core`），可直接新建、编辑、删除；安装时作为技能源同步到 Codex、ZCode、Claude、OpenCode、DSH。
- **强化补丁破甲**：在「破甲目标」卡片勾选即可给客户端打包文件打补丁（当前支持 DSH：指令预算 65,536 → 99,999 字节），取消勾选或卸载时自动从备份还原。
- **MCP 页**：维护自己的 MCP 服务器清单，一键写入 Claude Desktop、Claude Code、Cursor，原文件自动备份为 `.zerox.bak`。
- **不写半成品**：指令正文为空时安装直接失败并提示，不会把空内容写进用户配置。
- **可反复执行**：重复安装不会叠加副作用；脚本内部按标记定位注入块。
- **两种撤销方式**：
  - *卸载*：还原注入内容，并额外做一次**提示词残留清扫**（不依赖卸载脚本是否成功）；
  - *装回原始记忆*：只把指令正文还原成安装前版本，保留技能库与安装状态。
- **程序内编辑**：「记忆」页直接改正文并保存，不用去翻文件夹。
- **实时输出**：PowerShell 的 stdout/stderr 逐行推到界面「运行日志」，中文不乱码。
- **安装前自动探测路径**：Codex 会检查 `CODEX_HOME`、`~/.codex` 以及各盘根目录；WorkBuddy 区分国际版 / 国内版两套数据目录；Cursor 兼容标准安装、便携版和自定义 `--user-data-dir`。
- **耗时保护**：安装 10 分钟、卸载 2 分钟超时，超时强制结束子进程并明确报错。
- **单实例**：重复启动只会把已有窗口叫到前台。

---

## 指令文件（memory）

程序随包附带一份**调教好的指令集**（`memory/指令集.md`），安装后即开即用，不需要自己写。想换成自己的版本，按下面规则替换。

规则只有一条：**`memory/` 目录下，除 `README.md` 外，第一个非空的 `.md` 文件就是安装用的指令源**（按文件名排序）。

- 文件为空 → 安装按钮直接报错「记忆文件为空」，不写入任何内容。
- 「记忆」页编辑的就是这一份；保存时会清洗文件名（剔除 `\ / : * ? " < > |` 与换行），并禁止把 `README.md` 当指令文件。
- 保存后在「破甲目标」重新安装一次，或重启目标软件，改动才生效。
- 开发目录里的 `memory/` 会在打包时复制到 `resources/memory/`；**安装包内的这份是快照**，想改已安装的版本，要么在程序的「记忆」页改，要么重新打包。
- 卸载不会修改 `memory/` 里的任何文件。
- **针对注入（备用）**：默认用全量；全量失败、回读不到内容，或目标有字符上限时才切到「针对短提示词」——切换由安装后的弹窗询问，不自动执行。读取顺序：`memory/针对/<目标 id>.md`（已有 `workbuddy.md` 9,744 字、`doubao.md` 11,740 字符）→ `memory/针对/默认.md`（9,787 字）→ 随包 `zerox-core`。WorkBuddy（1 万）与豆包（1.2 万）选全量会失败，届时按弹窗选择即可。

### 技能（技能页）

- 技能存放在 `%APPDATA%\zerox-free\skills`，首次启动时由随包技能复制而来，之后以这里为准。
- 「技能」页可新建、编辑、删除；保存后重新安装目标，才会同步到客户端。
- 安装时，Codex / ZCode / Claude / OpenCode / DSH 会用这个目录作为技能源；Cursor、豆包没有技能机制。

### MCP（MCP 页）

- 清单存放在 `%APPDATA%\zerox-free\mcp.json`，程序只维护这份注册表。
- 「MCP」页可新增、编辑、移除；「写入」会把启用项合并进客户端的 `mcpServers`，原文件自动备份为 `.zerox.bak`。
- 写入位置：Claude Desktop `%APPDATA%\Claude\claude_desktop_config.json`、Claude Code `~/.claude.json`、Cursor `~/.cursor/mcp.json`。

---

## 目录结构

```
zero-x/
├─ electron/
│  ├─ main.cjs            主进程：窗口、托盘、IPC、PowerShell 调度、状态读写
│  └─ preload.cjs         contextBridge，向渲染层暴露 window.hs
├─ src/
│  ├─ App.tsx             界面：破甲目标 / 记忆 / 关于 三页 + 抽屉 + 日志
│  ├─ data/targets.ts     目标清单、教程、群号、链接、免责声明
│  ├─ lib/hs.ts           IPC 类型包装
│  ├─ ui.css              深色主题与布局
│  ├─ assets/             界面 logo
│  └─ main.tsx            React 入口
├─ memory/
│  ├─ 指令集.md           默认指令正文（打包进 resources/memory/）
│  └─ README.md           本目录的使用说明
├─ install*.ps1           每个目标的安装 / 卸载 / 还原脚本（8 个）
├─ scripts/
│  ├─ build.mjs           变体构建：vite → ico → electron-builder → 便携 zip
│  ├─ after-pack.js       rcedit 写入 exe 图标与版本信息
│  ├─ make-ico.ps1        PNG → 多尺寸 ICO（PowerShell 版）
│  ├─ make-ico.py         同上（Python 兜底）
│  ├─ clear-injected-prompts.ps1  提示词残留清扫
│  ├─ verify-uninstall.ps1        只读：检测卸载残留
│  ├─ test-uninstall.ps1          装 → 跑 → 卸 的残留回归
│  ├─ purge-residue.ps1           历史残留清理（默认 dry-run）
│  └─ scan-secrets.mjs            发布前敏感信息扫描
├─ build/                 图标（png/ico）与 NSIS 钩子 installer.nsh
├─ seep-kit/Tool/skill    随包技能库（9 个 SKILL.md，Claude / OpenCode / DSH 安装时同步）
├─ dist/                  渲染层构建产物（由 vite 生成）
├─ release/               安装包、win-unpacked、便携 zip
├─ variant.json           构建变体与应用名，版本号由构建从 package.json 写入
├─ index.html             渲染层入口（含 CSP）
├─ vite.config.ts         base: "./"，端口 5273
└─ package.json           依赖、electron-builder 基础配置
```

---

使用前请阅读程序「关于」页内的免责声明。本工具只负责把文本写入本机软件的配置位置，不改变目标软件本身，也不对其输出负责。
