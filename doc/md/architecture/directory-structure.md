# 软件目录结构(第一版 · 概述)

本页给出 Fault 系统(Grok Build)软件目录结构的**大概描述**。它是一个 Cargo workspace,绝大多数代码位于 `crates/` 下,按功能拆分为约 70+ 个小 crate,由 composition-root 的 `xai-grok-pager-bin` 汇聚构建出 `grok` 二进制。

## 顶层布局

```
fk-grok-build/
├── Cargo.toml            # workspace 清单(GENERATED,视为只读;改动请改各 crate 自己的 Cargo.toml)
├── Cargo.lock
├── rust-toolchain.toml   # 固定 Rust toolchain 版本
├── clippy.toml           # 仓库级 clippy 配置
├── rustfmt.toml          # 仓库级 rustfmt 配置
├── bin/
│   └── protoc            # dotslash launcher,供 proto codegen 使用
├── crates/               # 第一方源码主体
│   ├── codegen/          # CLI/TUI/agent 主 crate 闭包(绝大部分代码)
│   ├── common/           # 跨层复用的共享 leaf crate
│   └── build/            # 构建期辅助 crate(proto 生成等)
├── prod/
│   └── mc/               # 少量 product 侧共享 leaf crate
├── third_party/          # vendored 上游源码(Mermaid 图渲染栈)
├── README.md
├── LICENSE / SECURITY.md / CONTRIBUTING.md
└── THIRD-PARTY-NOTICES
```

## 核心闭包(README 点名的主 crate)

这几个是 README「Repository layout」直接点名的主干,构成运行时的骨架:

| Crate | 职责 |
|-------|------|
| `crates/codegen/xai-grok-pager-bin` | composition root,构建出 `xai-grok-pager`(官方发行为 `grok`)二进制 |
| `crates/codegen/xai-grok-pager` | TUI:scrollback、prompt、modal、渲染 |
| `crates/codegen/xai-grok-shell` | agent runtime + leader / stdio / headless 入口 |
| `crates/codegen/xai-grok-tools` | tool 实现(terminal、file edit、search 等) |
| `crates/codegen/xai-grok-workspace` | host filesystem、VCS、执行、checkpoint |

## `crates/codegen` 的功能分组(概述)

`codegen` 目录下的众多 crate 大致可按职责归类如下(为第一版粗分,便于建立整体印象):

- **入口 / 组合根 · Entry & composition**
  `xai-grok-pager-bin`、`xai-grok-shell`(leader/stdio/headless 入口)、`xai-grok-shell-base`、`xai-grok-shell-session-support`

- **TUI / 渲染 · Terminal UI & rendering**
  `xai-grok-pager`、`xai-grok-pager-minimal`、`xai-grok-pager-render`、`xai-grok-pager-pty-harness`、`xai-ratatui-inline`、`xai-ratatui-textarea`、`xai-grok-markdown`、`xai-grok-markdown-core`、`xai-grok-mermaid`、`xai-tty-utils`、`ptyctl` / `ptyctl-cli`

- **Agent 运行时 · Agent runtime**
  `xai-grok-agent`、`xai-agent-lifecycle`、`xai-chat-state`、`xai-prompt-queue`、`xai-grok-subagent-resolution`

- **工具体系 · Tools**
  `xai-grok-tools`、`xai-grok-tools-api`

- **Workspace / 宿主环境 · Host & VCS**
  `xai-grok-workspace`、`xai-grok-workspace-client`、`xai-grok-workspace-types`、`xai-fast-worktree`、`xai-file-utils`、`xai-fsnotify`、`xai-gix-status`、`xai-hunk-tracker`、`xai-codebase-graph`

- **配置 / 环境 / 路径 · Config, env & paths**
  `xai-grok-config`、`xai-grok-config-types`、`xai-grok-env`、`xai-grok-paths`、`xai-grok-shared`

- **模型 / 采样 · Model & sampling**
  `xai-grok-models`、`xai-grok-sampler`、`xai-grok-sampling-types`、`xai-token-estimation`

- **认证 / 密钥 / 网络 · Auth, secrets & HTTP**
  `xai-grok-auth`、`xai-grok-secrets`、`xai-grok-http`

- **扩展生态:MCP / plugin / hook · Extensibility**
  `xai-grok-mcp`、`xai-grok-plugin-marketplace`、`xai-grok-hooks`、`xai-hooks-plugins-types`、`xai-acp-lib`(Agent Client Protocol)

- **记忆 / 持久化 · Memory & persistence**
  `xai-grok-memory`、`xai-sqlite-journal`

- **可观测性 / 遥测 · Telemetry & observability**
  `xai-grok-telemetry`、`xai-mixpanel`、`xai-tracing-macros`、`xai-crash-handler`

- **沙箱 / 系统 · Sandbox & system**
  `xai-grok-sandbox`、`xai-system-power`

- **周边 / 基础设施 · Misc & infra**
  `xai-grok-announcements`、`xai-grok-update`、`xai-grok-version`、`xai-grok-voice`、`xai-grok-test-support`

## `crates/common`(跨层共享 leaf crate)

`xai-circuit-breaker`、`xai-computer-hub-core` / `xai-computer-hub-mcp-adapter` / `xai-computer-hub-sdk`、`xai-grok-compaction`、`xai-interjection-core`、`xai-test-utils`、`xai-tool-protocol` / `xai-tool-runtime` / `xai-tool-types`、`xai-tracing`。

## `crates/build` 与 `prod/mc`

- `crates/build/xai-proto-build` —— 构建期 proto 代码生成。
- `prod/mc/cli-chat-proxy-types` —— product 侧 chat proxy 的共享类型。

## `third_party/`(vendored)

Mermaid 图渲染栈的上游源码移植:`dagre_rust`、`graphlib_rust`、`mermaid-to-svg`、`ordered_hashmap`(附 `NOTICE` / `README.md`)。保持各自原始 license。

## 术语(Glossary)

- **ACP**(Agent Client Protocol):client 与 agent 之间通信的协议。TUI、IDE 插件、headless 等前端都作为 client,通过 ACP 与 leader 进程里的 agent 对话(发起会话、提交 prompt、接收流式更新等)。本仓库中由 `xai-acp-lib` 实现,是「表现层 ↔ 运行时枢纽」之间的统一接口。

## 备注

- 根 `Cargo.toml` 由工具**生成**,应视为只读;需要改依赖/lint 时改对应 crate 的 `Cargo.toml`。
- 用户指南另随 pager crate 提供:`crates/codegen/xai-grok-pager/docs/user-guide/`。
- 本页为第一版概述,后续可对各分组补充数据流、crate 依赖关系图(D2)等细节。
