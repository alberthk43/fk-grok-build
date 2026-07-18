# Fault 系统文档

本仓库是 **Grok Build**(`grok`)—— SpaceXAI 的终端 AI coding agent,以 Rust workspace 形式组织(约 70+ crate)。它以全屏 TUI 运行,能理解代码库、编辑文件、执行 shell 命令、检索 web,并管理 long-running task;同时支持 interactive、headless(脚本/CI)以及经由 Agent Client Protocol (ACP) 嵌入 editor 三种运行方式。

> 说明:本文档中「Fault 系统」即指本仓库(`fk-grok-build`)承载的 Grok Build 软件整体。

## Contents

- [软件目录结构(第一版·概述)](architecture/directory-structure.md) —— 仓库整体布局与各 crate 分组的大概描述。
- [整体架构与 crate 引用关系](architecture/architecture.md) —— 分层架构格式 + 核心 crate 真实依赖关系图(D2)。
