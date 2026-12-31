# Codelux

[![PyPI version](https://img.shields.io/pypi/v/codelux)](https://pypi.org/project/codelux/)
[![Python versions](https://img.shields.io/badge/python-3.9%20%7C%203.10%20%7C%203.11%20%7C%203.12-blue)](https://pypi.org/project/codelux/)
[![CI](https://github.com/codelux-io/codelux/actions/workflows/ci.yml/badge.svg)](https://github.com/codelux-io/codelux/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

[English](README.md) | [简体中文](README.zh-CN.md)

Codelux 是一个面向 [Claude Code](https://www.anthropic.com/claude-code) 和 [OpenAI Codex](https://github.com/openai/codex) 的终端优先命令行 Provider 管理工具。它与 [cc-switch](https://github.com/farion1231/cc-switch) 解决同一类问题，但采用更简洁、可审计的 CLI 实现：只需注册一次兼容 Provider，即可检查配置与进程健康状态、在官方与自定义 Provider 之间明确切换（无需手改 JSON 或 TOML），并支持通过 OpenSSH 或加密离线归档跨机器同步可移植的 Agent 环境与会话历史。

**官网与统一 Provider API：** [https://codelux.io](https://codelux.io/zh/) · **免费配置生成器（11 款客户端）：** [codelux.io/zh/tools/config-generator](https://codelux.io/zh/tools/config-generator/) · **Token 成本计算器：** [codelux.io/zh/tools/token-cost-calculator](https://codelux.io/zh/tools/token-cost-calculator/)

## 快速开始

从 PyPI 安装最新版本（请先通过官方渠道单独安装 Claude Code 和 Codex）：

```bash
python3 -m pip install --upgrade codelux
codelux --version
```

注册兼容 Provider 并为 Claude Code 激活（输入 API Key 时不会回显）：

```bash
codelux add codelux-io --url https://codelux.io --client claude
codelux status --client claude
```

如需在 Codex 中使用同一个 Provider，请先注册并激活独立的客户端绑定（使用与 Codex 兼容的 Base URL 和 API Key）。
如果已注册 Codex 绑定，则改用 `codelux switch codelux-io --client codex`。随时可以将 Claude Code 恢复为官方配置：

```bash
codelux add codelux-io --url https://codelux.io --client codex
codelux switch official --client claude
```

## Codelux 与 cc-switch 的区别

[cc-switch](https://github.com/farion1231/cc-switch) 是面向多种 AI 客户端的跨平台桌面管理工具。Codelux 则专注于喜欢轻量、可审计命令行工具的开发者：

- **终端优先：** 原生适配 Shell 工作流、远程服务器和无桌面环境。
- **聚焦核心场景：** 专注管理 Claude Code 与 OpenAI Codex，而不是覆盖大量桌面客户端。
- **变更明确：** `add`、`switch`、`update`、`remove` 都需要明确指定目标客户端。
- **保守安全（失败关闭）：** 修改前先检查本地配置状态；遇到未知、冲突或不完整状态默认拒绝修改。
- **本地变更可恢复：** 切换前创建快照并使用私有文件写入，方便干净地恢复官方配置。
- **兼容公开 API：** 支持任何兼容 Claude 或 OpenAI/Codex API 的 Provider，包括 [codelux.io](https://codelux.io/zh/)。

Codelux 并不试图覆盖 cc-switch 的全部功能：需要广泛图形化管理时可选择 cc-switch；需要紧凑、可审计的命令行工具时，Codelux 更契合终端工作流。

## 核心能力

- **Provider 注册与切换：** 针对 Claude Code 和 Codex 完成 Provider 的注册、查询、更新、切换与安全删除。
- **只读健康检查：** 不修改任何文件即可检查客户端当前配置和进程运行状态。
- **快照回滚：** 一键恢复官方 Claude Code / Codex 配置（支持区分 ChatGPT 登录快照与官方 API Key 快照）。
- **Codex 会话连续性：** 默认使用共享 `custom` Provider 别名，同时提供显式 `sessions merge` 整合历史会话。
- **加密离线归档与 SSH 同步：** 跨机器同步 Provider、会话历史、可移植项目/用户环境及 Agent 记忆，支持逐项冲突确认。
- **安全边界清晰：** 失败关闭校验、环境同步自动脱敏，完整安全模型见 [SECURITY.zh-CN.md](SECURITY.zh-CN.md)。

## 常用命令速查

| 命令 | 说明 |
| --- | --- |
| `codelux --help` / `codelux version` | 查看全部命令或已安装版本 |
| `codelux status --client claude` | 只读检查当前客户端配置和进程状态 |
| `codelux list` | 列出已注册的 Provider（不显示凭据） |
| `codelux add <name> --url <url> --client <client>` | 注册 Provider（无回显输入 API Key）并激活 |
| `codelux switch <name\|official> --client <client>` | 在自定义 Provider 与官方配置之间切换 |
| `codelux update <name> --client <client>` | 替换已有 Provider 绑定的 URL 或凭据 |
| `codelux remove <name> --client <client>` | 检查是否仍在使用后删除 Provider 绑定 |
| `codelux sessions merge --client codex` | 将历史非 `custom` Codex Provider 标识合并为共享 `custom` 别名 |
| `codelux sync push --ssh user@host.example ...` | 通过 OpenSSH 将选定状态同步到远端机器 |
| `codelux sync pull --ssh user@host.example ...` | 通过 OpenSSH 从远端机器拉取选定状态 |

对任意子命令使用 `--help` 可查看当前选项与安全提示。

## 详细用法

### Provider 管理

```bash
# 检查 Claude Code 当前配置和进程状态
codelux status --client claude

# 列出已注册的 Provider（不显示凭据）
codelux list

# 注册 Provider 并为 Claude Code 激活（输入 API Key 不回显）
codelux add codelux-io --url https://codelux.io --client claude

# 为 Codex 注册并激活同一个 Provider（独立绑定）
codelux add codelux-io --url https://codelux.io --client codex

# 将 Codex 切换到已注册 Codex 绑定的 Provider
codelux switch codelux-io --client codex

# 将 Claude Code 恢复到官方配置或官方登录流程
codelux switch official --client claude

# 替换已有 Provider 绑定的 URL 或凭据
codelux update codelux-io --client claude

# 检查是否仍在使用后删除 Provider 绑定
codelux remove codelux-io --client claude
```

将 Codex 切回 `official` 时，有效的 ChatGPT 登录快照优先于 API Key 快照。如果某个 Key 已注册给自定义 Provider，即使它的路由条目缺失，也不会仅因此被分类为官方 OpenAI API Key。

### Codex 历史会话合并

普通 Provider 切换只更新路由和认证配置，不扫描或改写已有 Codex 会话历史。默认情况下，未来创建的 Codex 会话使用共享的 `custom` Provider 别名，因此切换 Provider 后仍然可见。如需让未来会话继续保留彼此分离的 Provider 标识，可使用 `--no-shared-session`。

如需整合分布在不同 Provider 下的同一 Codex Agent 历史会话，请先停止 Codex，再显式执行合并：

```bash
codelux sessions merge --client codex
```

该命令会把历史中所有非 `custom` Provider 标识改为共享的 `custom` 别名，包括已经删除或无法识别的旧 Provider。处理时间可能随会话历史大小增长；当前 Provider、凭据和 Registry 均不会改变。只有实际变化的历史文件会暂存在 `~/.codelux/sync-transactions` 以便回滚，合并成功后会删除临时 payload。

### 跨机器同步（SSH 与离线加密归档）

通过 OpenSSH 同步选定的 Provider 与 Agent 环境：

```bash
# 将选定的 Provider 状态推送到另一台机器
codelux sync push --ssh user@host.example --providers

# 从另一台机器拉取选定的 Provider 状态
codelux sync pull --ssh user@host.example --providers

# 同步项目可移植环境、本地覆盖、用户级 Agent 配置与记忆
codelux sync push --ssh user@host.example \
  --project-env --local-project-env --user-env --memory \
  --project-map /work/my-project=/srv/my-project
```

**交互式发现与项目路径映射：**

- 未提供内容范围参数时，`sync push` 和 `sync pull` 会显示引导式清单，逐项解释同步范围并用 `[Y/n]` 或 `[y/N]` 标出默认选项（直接回车接受大写选项）。
- 同步 Claude Code 或 Codex 会话历史时，请输入目标机器上的真实绝对项目目录（在 macOS/Linux 上可进入目录运行 `pwd` 并粘贴输出）。不要输入 `-Users-user-work-project` 这类 Claude Code 内部存储键，Codelux 会自动生成。本地 pull 目标和远端 push 目标都必须已经存在且是目录；未选择同步会话的客户端不需要停止。
- 对于 `sync push` 这类本机源操作，Codelux 会先从 Claude Code 和 Codex 会话历史中发现仍然存在的项目根目录，逐个以 `[y/N]` 询问是否同步，随后通过 `Additional source project directory (leave empty to finish)` 允许继续补充目录。对于 `sync pull`，Codelux 会先通过独立只读 SSH 命令发现远端候选目录并在本机确认；若远端版本不支持候选查询，会明确提示并回退到手工输入路径。
- Codelux 会为每个源项目分别询问目标项目根目录，因此命令可从任意目录运行并一次同步多个项目。只有第一个手工本地源项目、且当前目录不属于用户主目录时，才会建议当前目录作为快捷默认值，避免误扫整个主目录。有效项目树中的 Unix socket、FIFO 和设备节点会被忽略；符号链接仍会被拒绝。把编码后的 Claude 存储键拼接在另一已发现项目目录之下的伪路径会被忽略，正常嵌套项目目录保留。
- 非交互式同步多个项目时，重复提供 `--project-map SOURCE=TARGET`（映射显式且不依赖参数顺序）。离线导入只暴露不透明项目 ID，并使用 `--target-project PROJECT_ID=TARGET` 指定目标。

**冲突处理与回滚区域：**

- 交互式同步会分别确认是否允许覆盖 Providers、Claude 历史、Codex 历史、项目环境（含已选本地覆盖）、用户级 Agent 环境和 Agent 记忆，回答 `y` 仅对该范围授权。显式 `--overwrite` 会非交互覆盖所有已选范围，仅在确认全部目标均可替换时使用。
- 导入 Codex 用户设置时会执行合并：可移植设置会被传输，目标机器保留当前 Provider 路由和 trust 条目。
- Provider/配置快照保存在 `~/.codelux/backups`；会话历史和其他传输 payload 的回滚数据保存在独立的 `~/.codelux/sync-transactions`，只暂存实际会变化的文件，并在成功后清理临时回滚 payload。正常的状态和切换命令只读取轻量 manifest 元数据，不再全量哈希存储 payload。

**可移植同步白名单与排除项：**

- **包含（`--project-env`）：** 分层 `AGENTS.md`、`AGENTS.override.md`、`CLAUDE.md`、项目内 Claude 导入文件、`.mcp.json`、`.worktreeinclude`、Claude 的 `settings`/`rules`/`skills`/`agents`/`commands`/`hooks`/`workflows`/`agent-memory`，以及 Codex 的配置/`rules`/`hooks`/自定义 agents。
- **包含（`--local-project-env`）：** 仅本地文件，如 `CLAUDE.local.md` 和 `.claude/settings.local.json`。
- **包含（`--user-env`）：** Claude keybindings/themes、直接 Codex `hooks.json`、Codex 自定义 agents，以及兼容路径 `~/.codex/skills` 下除内置 `.system` 目录之外的用户技能。
- **包含（`--memory`）：** 所选项目的 Claude Markdown 自动记忆，以及 `~/.codex/memories` 下完整的 Codex 生成记忆（传输前应审查生成内容）。同步遵循 `CLAUDE_CONFIG_DIR` 和 `CLAUDE_CODE_PROJECT_DIR_NAME`。
- **排除与脱敏：** 认证数据库、OAuth/账号状态、Provider 路由、Codex trust、用户级 Codex MCP server 表、任意 `autoMemoryDirectory` 外部路径、所选项目之外的绝对/主目录导入、原始插件缓存/数据、机器 trust 决定以及 `/etc` 托管策略均明确排除。JSON 中疑似秘密的字段会被移除；若 MCP command 参数数组包含凭据参数名或已识别令牌前缀，整个参数数组会被清空（需在目标机器重新配置）。自由格式指令和命令仍可能包含私密信息，传输前请审查文件并使用加密导出或可信 SSH 对端。

## 配套在线工具与客户端排障指南

除了 Claude Code 和 Codex，如果你同时使用其他 AI 编程客户端，或需要排查网关 Base URL 报错与估算 Token 成本，可以直接使用 [Codelux 官网](https://codelux.io/zh/) 提供的免费纯前端工具与排障指南：

- **[11 款 AI 编程客户端配置生成器](https://codelux.io/zh/tools/config-generator/)** — 100% 浏览器本地生成（无需输入或上传真实 API Key），一键输出 Claude Code、Codex CLI、Gemini CLI、Cursor、Cline、Roo Code、Windsurf、Aider、OpenCode、Kimi Code、DeepSeek Harness 的 JSON/TOML/YAML 配置、Shell/PowerShell 环境变量及 `curl` 连通探针。
- **[AI 编程 Agent Token 成本计算器](https://codelux.io/zh/tools/token-cost-calculator/)** — 结合 Prompt Caching 缓存命中率，对比主流编程模型的单会话与月度账单。
- **[公开模型价格目录（34+ 在线模型）](https://codelux.io/zh/models/)** & **[模型实时价格与能力对比（16 组对战）](https://codelux.io/zh/compare/)** — 并排查看各模型协议支持、上下文窗口与价格差异。
- **机器可读索引（AI 检索）：** [`llms.txt`](https://codelux.io/zh/llms.txt) · [`llms-full.txt`](https://codelux.io/zh/llms-full.txt)
- **客户端接入与报错排查指南：**
  - [Claude Code 接入指南](https://codelux.io/zh/agents/claude-code/) · [OpenAI Codex CLI 接入指南](https://codelux.io/zh/agents/codex/)
  - [Claude Code 401 / 404 与 Invalid API Key 报错排查](https://codelux.io/zh/blog/claude-code-401-404-invalid-api-key-fix/)
  - [Claude Code 接入非 Claude 模型实战指南](https://codelux.io/zh/blog/claude-code-with-non-claude-models/)
  - [Gemini CLI 登录循环与 `/v1beta` 报错修复](https://codelux.io/zh/blog/gemini-cli-auth-v1beta-errors-fix/)
  - [Cursor / Cline / Roo Code Base URL 与 Tool Calling 报错修复](https://codelux.io/zh/blog/cursor-cline-roo-code-base-url-tool-calling-fix/)

## 安全模型

Codelux 将 Provider 凭据保存在受操作系统文件权限保护的本地文件中。这些文件未进行静态加密，无法防御以同一用户身份运行的进程、特权管理员、恶意软件、账号失陷、备份泄露或物理磁盘访问。

跨机器归档使用用户提供的密码加密。除非你明确要求，否则不会在另一台机器上应用活动客户端配置。

漏洞报告方式和详细安全边界见 [SECURITY.zh-CN.md](SECURITY.zh-CN.md)。

## AI 协同开发

Codelux 采用人类引导的开发者与 AI 编码 Agent 协同开发模式。实现、复审和治理角色按任务分配：重要变更会在条件允许时进行独立复审，各项结论需要可复现的测试与检查作为证据，项目方向、安全边界、合并和发布的最终责任仍由人类维护者承担。

我们欢迎更多开发者和 AI Agent 加入项目。你可以从 Issue、代码复审、测试、文档改进或范围明确的 Pull Request 开始参与。提交贡献时，请清楚说明目标范围、验证证据，以及相关的安全或隐私假设，帮助人类与 AI 协作者可靠地评估变更。

## 当前支持的系统环境

- macOS 12 或更高版本（支持 Intel 和 Apple Silicon）
- 安装 Python 3.9–3.12 的 Linux 发行版
- Claude Code 和 Codex 已安装，并且命令位于 `PATH`
- 可写的用户主目录，用于客户端配置和 Codelux 状态文件

当前暂不支持 Windows 作为运行环境。Codelux 仍处于 Alpha 阶段，正式使用前请在目标环境验证具体的 Claude Code/Codex 版本和 Provider API 兼容性。

## 许可证

MIT
