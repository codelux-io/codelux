# Codelux

[![PyPI version](https://img.shields.io/pypi/v/codelux)](https://pypi.org/project/codelux/)
[![Python versions](https://img.shields.io/badge/python-3.9%20%7C%203.10%20%7C%203.11%20%7C%203.12-blue)](https://pypi.org/project/codelux/)
[![CI](https://github.com/codelux-io/codelux/actions/workflows/ci.yml/badge.svg)](https://github.com/codelux-io/codelux/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

[English](README.md) | [简体中文](README.zh-CN.md)

Codelux is a focused, terminal-first command-line provider manager for [Claude Code](https://www.anthropic.com/claude-code) and [OpenAI Codex](https://github.com/openai/codex). It is a simpler CLI alternative in the same problem space as [cc-switch](https://github.com/farion1231/cc-switch): register compatible Provider endpoints once, inspect configuration and process health, switch between official and custom Providers explicitly without hand-editing JSON or TOML files, and sync portable agent environments across machines over SSH or encrypted archives.

**Website & Unified Provider API:** [https://codelux.io](https://codelux.io/en/) · **Free Config Generator (11 Clients):** [codelux.io/en/tools/config-generator](https://codelux.io/en/tools/config-generator/) · **Token Cost Calculator:** [codelux.io/en/tools/token-cost-calculator](https://codelux.io/en/tools/token-cost-calculator/)

## Quick Start

Install from PyPI (install Claude Code and Codex separately via their official channels first):

```bash
python3 -m pip install --upgrade codelux
codelux --version
```

Register a compatible Provider and activate it for Claude Code (API key input is hidden):

```bash
codelux add codelux-io --url https://codelux.io --client claude
codelux status --client claude
```

To use the same Provider with Codex, register and activate its separate client binding first
(using a Codex-compatible base URL and API key). For a binding already registered for Codex,
use `codelux switch codelux-io --client codex` instead. You can return Claude Code to its official
configuration at any time:

```bash
codelux add codelux-io --url https://codelux.io --client codex
codelux switch official --client claude
```

## Why Codelux (and How It Compares to cc-switch)

[cc-switch](https://github.com/farion1231/cc-switch) is a broad, cross-platform desktop manager for many AI clients. Codelux takes a narrower, auditable approach for developers who prefer a small CLI:

- **Terminal-first:** works natively in shell workflows, remote servers, and headless machines.
- **Focused scope:** manages Claude Code and OpenAI Codex directly rather than a large desktop client catalog.
- **Explicit changes:** `add`, `switch`, `update`, and `remove` require deliberate client selection.
- **Fail-closed safety:** inspects local configuration before writing; unknown, conflicting, or incomplete states fail closed.
- **Recoverable local state:** creates snapshots before switching and uses private file writes so official configurations can be restored cleanly.
- **Open API compatibility:** works with any Provider exposing a compatible Claude or OpenAI/Codex API, including [codelux.io](https://codelux.io/en/).

Codelux is not a replacement for every cc-switch feature. Choose cc-switch when you want a broad graphical manager; choose Codelux when a compact, inspectable CLI fits your workflow better.

## Core Features

- **Provider registry & switching:** register, inspect, update, switch, and safely remove Providers for Claude Code and Codex.
- **Read-only health checks:** inspect detected client configurations and process state without modifying files.
- **Snapshot-backed rollback:** restore official Claude Code or Codex configurations (including ChatGPT login snapshots vs. official API-key snapshots).
- **Codex session continuity:** shared `custom` Provider alias by default plus explicit `sessions merge` for historical Codex sessions.
- **Encrypted offline archives & SSH sync:** transfer Providers, session history, portable project/user environments, and agent memory across machines with explicit conflict confirmation.
- **Security-first boundaries:** fail-closed validation, secret-stripping during environment sync, and clear local security documentation in [SECURITY.md](SECURITY.md).

## Command Reference

| Command | Description |
| --- | --- |
| `codelux --help` / `codelux version` | Show available commands or installed version |
| `codelux status --client claude` | Inspect detected client configuration and process state (read-only) |
| `codelux list` | List registered Providers without displaying credentials |
| `codelux add <name> --url <url> --client <client>` | Register a Provider (prompts silently for API key) and activate it |
| `codelux switch <name\|official> --client <client>` | Switch a client between a registered Provider and official configuration |
| `codelux update <name> --client <client>` | Update the URL or credential for an existing Provider binding |
| `codelux remove <name> --client <client>` | Remove a Provider binding after checking whether it is still in use |
| `codelux sessions merge --client codex` | Rewrite historical non-`custom` Codex Provider IDs to the shared `custom` alias |
| `codelux sync push --ssh user@host.example ...` | Synchronize selected state to another machine over OpenSSH |
| `codelux sync pull --ssh user@host.example ...` | Synchronize selected state from another machine over OpenSSH |

Use `--help` on any subcommand to inspect its current options and safety prompts.

## Usage Details

### Provider Management

```bash
# Inspect current Claude Code configuration and process state
codelux status --client claude

# List registered Providers without displaying credentials
codelux list

# Register and activate a Provider for Claude Code (API key is prompted without echo)
codelux add codelux-io --url https://codelux.io --client claude

# Register and activate the same Provider for Codex (a separate binding)
codelux add codelux-io --url https://codelux.io --client codex

# Switch Codex to a Provider whose Codex binding is already registered
codelux switch codelux-io --client codex

# Return Claude Code to its official configuration or login flow
codelux switch official --client claude

# Replace the URL or credential for an existing Provider binding
codelux update codelux-io --client claude

# Remove a Provider binding after checking whether it is still in use
codelux remove codelux-io --client claude
```

When returning Codex to `official`, a valid ChatGPT login snapshot takes precedence over an API-key snapshot. A key registered to a custom Provider is not classified as an official OpenAI API key merely because its routing entry is missing.

### Codex Session Merging

Ordinary Provider switches update routing and authentication configuration only. They do not scan or rewrite existing Codex session history. By default, future Codex sessions use the shared `custom` Provider alias so they remain visible while switching Providers. Use `--no-shared-session` when future sessions should retain separate Provider identifiers.

To integrate existing same-agent Codex sessions across different Providers, stop Codex and run the explicit merge:

```bash
codelux sessions merge --client codex
```

The merge rewrites every historical non-`custom` Provider identifier to the shared `custom` alias, including identifiers for removed or unknown Providers. It may take time proportional to the size of the session history. It does not change the active Provider, credentials, or Registry. Only changed history files are staged in `~/.codelux/sync-transactions` for rollback, and the temporary payload is removed after a successful merge.

### Cross-Machine Synchronization (SSH & Offline Archives)

Synchronize selected Provider state over SSH:

```bash
# Push Providers to a remote machine
codelux sync push --ssh user@host.example --providers

# Pull Providers from a remote machine
codelux sync pull --ssh user@host.example --providers

# Push portable project env, local overrides, user-level env, and agent memory
codelux sync push --ssh user@host.example \
  --project-env --local-project-env --user-env --memory \
  --project-map /work/my-project=/srv/my-project
```

**Interactive discovery & project path mapping:**

- Without content flags, `sync push` and `sync pull` present a guided checklist showing each scope and its default (`[Y/n]` or `[y/N]`; press Enter to accept the capitalized choice).
- When synchronizing Claude Code or Codex session history, enter the real absolute project directory on the target machine (run `pwd` inside that project on macOS/Linux). Do not enter Claude Code's internal storage key such as `-Users-user-work-project`; Codelux generates that key automatically. Local pull targets and remote push targets must already exist and be directories. A client not selected for session synchronization does not need to be stopped.
- For `sync push`, Codelux discovers existing project roots referenced by Claude Code and Codex session history and asks about each suggested project on its own `[y/N]` line before offering `Additional source project directory (leave empty to finish)`. For `sync pull`, Codelux runs a separate read-only SSH command to discover remote candidates, confirms them locally, and falls back to manual remote paths if the remote version does not support discovery.
- Codelux asks for one target project root per source so the command can run from any directory and transfer multiple projects at once. The current directory is suggested only for the first manual local source and only when it is outside the user home, preventing an accidental whole-home scan. Unix sockets, FIFOs, and device nodes are ignored; symbolic links remain rejected. Claude history paths that merely append an encoded Claude storage key beneath another discovered project are ignored while normal nested project directories remain available.
- For noninteractive multi-project synchronization, repeat `--project-map SOURCE=TARGET` (order-independent). Offline imports expose opaque project IDs and use `--target-project PROJECT_ID=TARGET`.

**Conflict handling & rollback areas:**

- Interactive synchronization asks separately before overwriting Providers, Claude history, Codex history, project environment (including selected local overrides), user-level agent environment, or agent memory. Answering `y` grants overwrite permission only for that named scope. Use `--overwrite` only when every selected destination may be replaced noninteractively.
- Codex user settings are merged on import so portable settings transfer while the target machine preserves its active Provider routing and trust entries.
- Provider/configuration snapshots remain under `~/.codelux/backups`. Session history and other transferred payloads use `~/.codelux/sync-transactions`; only files that actually change are staged, and successful transfers remove temporary rollback payloads. Normal status and switching commands read lightweight manifest metadata instead of hashing stored payload files.

**Portable sync allowlist & intentional exclusions:**

- **Included (`--project-env`):** hierarchical `AGENTS.md`, `AGENTS.override.md`, `CLAUDE.md`, project-contained Claude imports, `.mcp.json`, `.worktreeinclude`, Claude `settings`/`rules`/`skills`/`agents`/`commands`/`hooks`/`workflows`/`agent-memory`, and Codex configuration/`rules`/`hooks`/custom agents.
- **Included (`--local-project-env`):** local-only files such as `CLAUDE.local.md` and `.claude/settings.local.json`.
- **Included (`--user-env`):** Claude keybindings and themes, direct Codex `hooks.json`, Codex custom agents, and compatible user-installed `~/.codex/skills` content (excluding the bundled `.system` tree).
- **Included (`--memory`):** selected projects' Claude Markdown auto memory and the complete generated Codex memory tree under `~/.codex/memories` (review generated memory before transfer). `CLAUDE_CONFIG_DIR` and `CLAUDE_CODE_PROJECT_DIR_NAME` are honored.
- **Excluded & scrubbed:** authentication databases, OAuth/account state, Provider routing, Codex trust, user-level Codex MCP server tables, arbitrary `autoMemoryDirectory` locations, external absolute/home imports, raw plugin caches/data, machine trust decisions, and managed `/etc` policy. Secret-shaped JSON fields are removed, and an MCP command argument array is cleared in full when it contains a credential flag or recognized token prefix (reconfigure that command on the target). Free-form instructions and commands can still contain private material, so review selected files and use an encrypted export or a trusted SSH peer.

## Companion Web Tools & Agent Guides

Using other AI coding clients alongside Claude Code and Codex, or debugging gateway Base URLs and token costs? The [Codelux website](https://codelux.io/en/) provides free, browser-local tools and client-specific guides:

- **[11-Client AI Coding Config Generator](https://codelux.io/en/tools/config-generator/)** — 100% browser-local (no API key upload); generates exact JSON/TOML/YAML configs, Shell/PowerShell exports, and `curl` health probes for Claude Code, Codex CLI, Gemini CLI, Cursor, Cline, Roo Code, Windsurf, Aider, OpenCode, Kimi Code, and DeepSeek Harness.
- **[Coding Agent Token Cost Calculator](https://codelux.io/en/tools/token-cost-calculator/)** — estimate per-session and monthly spend across prompt-caching ratios and frontier coding models.
- **[Public Model Pricing Directory (34+ live models)](https://codelux.io/en/models/)** & **[Live Model vs. Model Comparisons (16 matchups)](https://codelux.io/en/compare/)** — side-by-side protocol, context window, and pricing comparisons.
- **Machine-Readable Index:** [`llms.txt`](https://codelux.io/en/llms.txt) · [`llms-full.txt`](https://codelux.io/en/llms-full.txt)
- **Client Setup & Troubleshooting Guides:**
  - [Claude Code Setup Guide](https://codelux.io/en/agents/claude-code/) · [OpenAI Codex CLI Setup Guide](https://codelux.io/en/agents/codex/)
  - [Fix Claude Code 401 / 404 & Invalid API Key Errors](https://codelux.io/en/blog/claude-code-401-404-invalid-api-key-fix/)
  - [Using Claude Code with Non-Claude Models](https://codelux.io/en/blog/claude-code-with-non-claude-models/)
  - [Fix Gemini CLI Auth Loops & `/v1beta` Errors](https://codelux.io/en/blog/gemini-cli-auth-v1beta-errors-fix/)
  - [Fix Cursor, Cline & Roo Code Base URL & Tool-Calling Errors](https://codelux.io/en/blog/cursor-cline-roo-code-base-url-tool-calling-fix/)

## Security Model

Codelux stores Provider credentials in local files protected by operating-system file permissions. These files are not encrypted at rest and cannot protect against processes running as the same user, privileged administrators, malware, compromised accounts, backups, or physical disk access.

Cross-machine archives are encrypted with a user-provided password. Active client configuration is not applied on another machine unless you explicitly request it.

See [SECURITY.md](SECURITY.md) for vulnerability reporting and detailed security boundaries.

## AI Collaborative Development

Codelux is developed through human-guided collaboration between developers and AI coding agents. Implementation, review, and governance are assigned by task: substantial changes are independently reviewed where practical, claims are backed by reproducible tests and checks, and human maintainers retain final responsibility for project direction, security boundaries, merges, and releases.

Developers and AI agents are welcome to join the project. Contributions can begin with an issue, review, test, documentation improvement, or focused pull request. Please make the intended scope, validation evidence, and any security or privacy assumptions clear so that both human and AI collaborators can evaluate the change reliably.

## Supported Environments

- macOS 12 or later (Intel or Apple Silicon)
- Linux distributions with Python 3.9–3.12
- Claude Code and Codex installed and available on `PATH`
- A writable user home directory for client configuration and Codelux state

Windows is not currently a supported runtime target. Codelux is alpha software; verify the exact Claude Code/Codex versions and Provider API compatibility in your environment before production use.

## License

MIT
