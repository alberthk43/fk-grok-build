<!-- BEGIN albert-doc-rule -->
## 文档规则(doc/)

文档统一放在仓库根的 `doc/` 树下;细则见 [`doc/md/index.md`](doc/md/index.md)。

```
doc/
├── md/                 # Markdown —— 唯一源文档,只在这里手写
└── html/               # 由 doc/md 生成,禁止手改;结构镜像 doc/md
    └── assets/         # 所有 SVG/图片/图表,供离线阅读
```

**编写(doc/md):** ① 一切知识先写入 `doc/md`(唯一源);② **简单图**(流程图/时序图/状态图/小型关系图)用 ```` ```mermaid ````,**大型结构图/类图/C4 图/部署图**用 ```` ```d2 ````,均不用 ASCII art;③ 唯一例外——目录/文件树/模块结构用 ASCII 树(`├──`/`└──`);④ md 中只存图源码(mermaid / d2),不嵌预渲染图片;⑤ 语言:文档未特别说明时,**正文/描述用 CN**,但以下一律 **EN**、不译成中文——**技术术语与专有名词**(代码标识符、type/interface/API 名、协议/格式名、库与工具名、领域术语如 `Plugin`/`Codec`/`IPC`/`protobuf`/`session`/`framework`/`transport` 等)、**glossary(术语表)词条**、**所有 logging(日志信息 / 日志行 / 日志输出,含代码示例与引用输出)**。

**生成(doc/md → doc/html):** ① 一个 md 对应一个 html,镜像相对路径;② 每个 mermaid / d2 块都渲染为 SVG(内联或存 `assets/`),html 中不跑运行时渲染器;③ 所有资源在 `doc/html/assets/` 下或内联,无网络也能打开,禁止 CDN/远程引用;④ ASCII 树在 html 中以 `<pre>` 原样呈现。

> **md 与 html 必须同步:** 每次新增/修改任意 `md`(`doc/md` 或 `learn/md`)后,**立即重新生成**对应的 `html`(及受影响的 `index`),不要只改 md 不更新 html。`html` 是可重建产物;与 `md` 冲突时以 `md` 为准。

**学习笔记(learn/):** 仓库根另有独立的 `learn/` 树(结构/规则与 `doc/` 完全一致:`learn/md` 源、`learn/html` 生成、`learn/html/assets` 离线资源)。① `doc/` 面向本仓库(设计/规则/流程),`learn/` 是新知识的总结;② 仅在我**明确要求**记录某条知识时才写入 `learn/`;③ `doc/` 与 `learn/` **互不引用**,内容可部分重复。
<!-- END albert-doc-rule -->

## HTML 改动后在浏览器打开

每当有 `doc/html`(或 `learn/html`)页面发生改动(通常是 md→html 重建之后),**在本地默认浏览器打开发生改动的 HTML 页面**,方便立即查看效果。

- **只打开改动的页面**,不要把整站都打开。
- 若本次改动涉及很多页面,**只打开其中最主要的 1~2 个,最多不超过 2 个**。
- Windows 下用 `start "" "<绝对路径.html>"` 打开。
