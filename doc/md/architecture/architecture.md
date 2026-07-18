# 整体架构与 crate 引用关系

本页说明 Fault 系统(Grok Build)的**主要架构格式**,并给出核心 crate 之间**真实的引用关系图**(边由各 `Cargo.toml` 的内部依赖抽取而来,共 75 个内部 crate、257 条内部依赖边)。

## 一、主要架构格式:分层 + composition-root

整体是经典的 **composition-root + 严格分层(layered)**:依赖方向**始终自上而下**,上层依赖下层,下层不反向依赖上层;顶端由一个组合根 crate 把所有依赖“装配”成最终二进制。`xai-grok-shell` 是把各功能子系统串联起来的**运行时枢纽**(扇出最高,45),而 `config` / `version` / `tty-utils` / `tool-*` 等是被最多 crate 复用的**地基**。

```d2
direction: down

L0: "L0 组合根 · Composition root" {
  style.fill: "#eef2ff"
  bin: "xai-grok-pager-bin\n装配依赖 → grok 二进制"
}

L1: "L1 表现层 · TUI" {
  style.fill: "#eaf7ee"
  pager: "xai-grok-pager\nscrollback / prompt / modal"
  render: "pager-render / markdown / mermaid"
}

L2: "L2 运行时枢纽 · Agent runtime" {
  style.fill: "#fff4e5"
  shell: "xai-grok-shell\nleader / stdio / headless 入口\n串联所有子系统(hub)"
}

L3: "L3 功能子系统 · Subsystems" {
  style.fill: "#fdeef0"
  agent: "agent\n定义 / 组装 / prompt"
  tools: "tools\nterminal / edit / search"
  workspace: "workspace\nFS / VCS / 执行 / checkpoint"
  mcp: "mcp\nMCP / plugin / hook"
  memory: "memory"
  model: "models / sampler / http\n模型调用"
}

L4: "L4 地基 · Foundation" {
  style.fill: "#f2f2f2"
  config: "config / config-types"
  toolproto: "tool-types / protocol / runtime"
  infra: "version / telemetry / sandbox\nauth / tty-utils / paths"
}

L0 -> L1: "装配"
L1 -> L2: "驱动"
L2 -> L3: "调度"
L3 -> L4: "复用"
```

**一句话说明**:`pager-bin` 装配一切 → TUI (`pager`) 负责人机交互 → 交互驱动运行时 `shell` → `shell` 调度 agent / tools / workspace 等子系统 → 所有子系统共同复用底层地基。

## 二、核心 crate 引用关系图(真实边)

下图为**核心 crate 的真实依赖**(箭头 `A → B` 表示 A 依赖 B)。为保持可读,`version` / `config` / `telemetry` / `tty-utils` 这类被几乎所有 crate 引用的地基,统一归入右下角 **Foundation** 簇,不再逐条画细线。

```d2
direction: right

bin: "pager-bin\n(组合根)" { style.fill: "#eef2ff" }
pager: "pager (TUI)" { style.fill: "#eaf7ee" }
render: "pager-render" { style.fill: "#eaf7ee" }
shell: "shell\n(运行时 hub)" { style.fill: "#fff4e5" }

agent: "agent" { style.fill: "#fdeef0" }
tools: "tools" { style.fill: "#fdeef0" }
toolsapi: "tools-api" { style.fill: "#fdeef0" }
workspace: "workspace" { style.fill: "#fdeef0" }
wsclient: "workspace-client" { style.fill: "#fdeef0" }
mcp: "mcp" { style.fill: "#fdeef0" }
memory: "memory" { style.fill: "#fdeef0" }
http: "http" { style.fill: "#fdeef0" }
models: "models" { style.fill: "#fdeef0" }
sampler: "sampler" { style.fill: "#fdeef0" }

foundation: "Foundation\nconfig · version · telemetry\ntty-utils · sandbox · auth\ntool-types / protocol / runtime" {
  style.fill: "#f2f2f2"
}

# 组合根 / 表现层
bin -> pager
bin -> shell
bin -> workspace
pager -> shell
pager -> render
pager -> agent
pager -> tools
pager -> workspace

# 运行时 hub → 各子系统
shell -> agent
shell -> tools
shell -> workspace
shell -> mcp
shell -> memory
shell -> models
shell -> sampler
shell -> http

# 子系统之间
workspace -> agent
workspace -> mcp
workspace -> tools
workspace -> wsclient
mcp -> tools
memory -> tools
memory -> http
http -> sampler
tools -> toolsapi

# 汇入地基
shell -> foundation
pager -> foundation
tools -> foundation
workspace -> foundation
mcp -> foundation
memory -> foundation
http -> foundation
agent -> foundation
```

**读图要点(简明)**:

- **`shell` 是中枢**:几乎所有功能子系统都由它拉起并编排(agent、tools、workspace、mcp、memory、模型层)。
- **`workspace` 承担第二枢纽**:除底层文件/VCS 外,它还反向用到 agent / mcp / tools,是“把工具作用到工程上”的落点。
- **tool 三件套是最底层契约**:`tool-types → tool-protocol → tool-runtime`,被 tools / mcp / workspace 共同依赖,统一了工具的类型与调用协议。
- **无环、单向向下**:上层(bin/pager)→ 枢纽(shell)→ 子系统 → 地基,没有反向依赖,便于独立编译与替换。

## 三、与目录结构的对应

本页的分层是对 [软件目录结构](directory-structure.md) 中各功能分组的**依赖视角**呈现:目录结构回答“有哪些 crate、各是干什么的”,本页回答“它们**谁依赖谁**、整体如何装配运行”。
