# 止川的 REA 工作流（商单 / 项目用）

> 本文件是 fork 的本地说明，不修改上游 README。
> fork：<https://github.com/mjciywrgqdbqwdj4y718937/rea>
> 上游：<https://github.com/morluto/rea>（MIT，Reverse Engineer Anything）
> 建立日期：2026-12-23

## 1. 本机装了什么

| 项 | 位置 / 值 |
|---|---|
| 源码（fork 浅克隆，约 145MB） | `D:\Apps\REA\repo` |
| Node 26（便携，不替换系统 Node） | `D:\Apps\node-v26.15.1\node-v26.15.1-win-x64\node.exe` |
| REA CLI / MCP 包（7.2.0） | `D:\Apps\REA\tool\node_modules\rea-agents` |
| CLI 入口 | `D:\Apps\REA\tool\node_modules\.bin\rea.cmd` |
| DSH MCP 注册 | `C:\Users\MN\.dsh\cordis.patch.yml` → `id: rea-mcp` / `serverName: rea` |
| DSH 里的工具 | `mcp__rea__*`（288 tools / 6 prompts） |
| 安装日志 | `D:\Apps\REA\install.log` |

注册由 `rea setup --client dsh --yes --skill=false` 生成，REA 官方支持 DeepSeek Harness 的 home patch（对每个 profile 生效）。DSH 已热加载成功：

- `mcp__rea__binary_session` 返回 `rea@7.2.0`、288 工具；
- `mcp__rea__inspect_desktop_application(D:\lume)` 返回 1806 文件 Evidence；
- `mcp__rea__inspect_windows_shortcut(CC Switch.lnk)` 返回完整 LNK Evidence。

> 本机 npm 的 postinstall（prebuild-install 可选原生组件）曾长时间卡住，已终止；CLI、MCP、Windows 原生辅助、桌面应用/LNK/PE 等只读能力已验证可用。若以后需要 Frida 等可选组件，再单独补装。

## 2. 能做什么、不能做什么（Windows x64）

**已可用**：本地文件/目录清点、PE/Windows 快捷方式、.NET 程序集、JavaScript/Electron 应用、网页（CDP）、桌面应用识别、artifact 图、LNK/PE 导入/资源、Evidence 导出、Unknown 记录、对比/验证工具。

**需要额外安装**：

- 原生二进制反编译：Ghidra（Windows 上为**实验性只读**，需 JDK 25+ / Ghidra 12.x 并设 `GHIDRA_INSTALL_DIR`）或 IDA（需上游 IDA MCP）；**Hopper 不支持 Windows**。
- Android：JADX（需 JDK + 设置 `REA_JADX_MCP_JAR`）。
- Frida / GDB / Rizin / 抓包(pcap) / 固件(Unblob) 等大量能力在 Windows 上受限或不可用，走 WSL2/Linux 更稳。

先用 `mcp__rea__binary_session` 或 `rea doctor` 看当前能力，不要假设某个 provider 已就绪。

## 3. 商单项目标准流程

### 第 0 步：授权与合规（不通过就不开工）

- 只分析**客户自有/已获授权/开源许可允许**的目标；商业软件先看 EULA/ToS。
- 不破解、不绕过付费/会员/DRM/授权校验，不窃取个人数据，不制作恶意代码。
- 输出是**清室重写**：不复制目标源码、素材、图标、商标、数据库；使用自己的实现与授权素材。
- 合同/邮件里写清：目标、问题清单、允许的分析方式、交付物、禁止事项、证据保密与销毁。

### 第 1 步：建项目

复制 `D:\DSH视频\REA-Projects\_TEMPLATE` 为 `D:\DSH视频\REA-Projects\<日期>-<客户>-<项目名>`，先填 `00-授权与范围.md`。

### 第 2 步：用 REA 取证（只读优先）

1. 明确**一个具体问题**（例如“这个快捷键如何触发保存？”“这个请求由哪个模块发出？”），不要一上来问“整个软件怎么实现”。
2. 选择入口：
   - 目录/安装目录：`inspect_desktop_application` → `inspect_artifact` → `inspect_pe_*` / `inspect_windows_shortcut` 等；
   - JS/Electron：`analyze_javascript_application`（静态，不执行）；网页：`inspect_web_page` / `analyze_web_bundle`（CDP，需目标浏览器/端点）；
   - 原生反编译：`open_binary` → `analyze_function` / `decompile`（需 Ghidra/IDA）；
   - 运行观测/抓包：按 provider 就绪情况使用，先审授权与数据敏感度。
3. 每个结论保留 Evidence ID；未知项用 `record_unknown` 记录，别把猜测写成事实。
4. 阶段结束：`export_evidence_bundle` 到项目 `02-证据/`；保留 `snapshot_path`（若适用）。

### 第 3 步：写规格

在 `03-规格.md` 写：行为、输入输出、边界条件、错误处理、兼容要求、**未确认的 Unknown**、验证用例。规格只基于 Evidence，不脑补。

### 第 4 步：清室实现

在 `04-实现/` 独立写代码/界面/素材；可以看证据和伪代码理解逻辑，但不直接搬运目标实现、资源、文案、商标。需要协议/接口时，注明来源与授权。

### 第 5 步：验证与交付

- 用 `05-验证.md` 对照规格逐条测试（必要时用原程序行为做黑盒对照，只测授权范围）；
- 交付：源码/构建产物 + 规格 + 验证记录 + Evidence 包（按合同脱敏）+ 许可说明；
- 证据与客户资料按 NDA 保存/销毁；不要把客户目标上传到第三方。

## 4. 常用 REA 入口（DSH）

- 先看能力：`mcp__rea__binary_session`、`mcp__rea__guided_workflows(action="list")`；
- 搜索内置方法：`mcp__rea__search_guidance(query="...")` → `read_guidance_section`；
- 只读清点：`inspect_desktop_application`、`inspect_artifact`、`inspect_windows_shortcut`、`inspect_pe_imports`、`inspect_managed_artifact`、`inspect_file_strings`；
- 打开原生目标：`open_binary` → `binary_overview` / `search_procedures` / `analyze_function` → `close_binary`；
- 证据：`export_evidence_bundle`、`get_evidence_bundle`、`inspect_analysis_view`、`record_unknown`、`list_unknowns`；
- 一次性 CLI：用上面的 `rea.cmd`，或把便携 Node 目录加入 PATH 后 `npx rea-agents@latest ...`。

## 5. 更新

- REA：用便携 Node 运行 `rea setup --client dsh --yes` 刷新注册；改配置前会备份。
- 上游同步：
  ```powershell
  git -C D:\Apps\REA\repo remote add upstream https://github.com/morluto/rea.git
  git -C D:\Apps\REA\repo fetch upstream
  git -C D:\Apps\REA\repo merge --ff-only upstream/main
  git -C D:\Apps\REA\repo push origin main
  ```
- 商单前跑一次 `rea doctor --json`、`rea mcp doctor --json`，确认 provider 与注册都健康。

## 6. 许可与边界

- REA 本身 MIT；REA 不改变被分析目标的许可与合同约束。
- 证据可能含目标内容/路径/字符串：按客户 NDA 与数据最小化处理；不要公开上传。
- 本仓库 fork 仅用于止川的项目工作；上游商标/名称按上游 README 与 AGPL/MIT 条款保留。
