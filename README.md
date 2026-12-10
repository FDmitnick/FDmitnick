# Nick (Mingzhe Zhang) / 张名哲

[English](#english) · [中文](#中文)

---

<a id="english"></a>
## English

Full-stack & backend engineer based in China (UTC+8).

Most of my work sits at the intersection of **backend reliability** and **practical AI agent tooling**—specifically the unglamorous parts that make agents actually usable in daily work: keeping interactive chat responsive while long tasks run, preventing multi-agent spam in team chats, keeping token costs predictable, and shipping full web products without a large team.

My workflow is deliberately human-led, AI-accelerated: I design the boundaries, data models, and failure modes myself, and use Codex / Claude Code heavily to speed up implementation, refactoring, and test coverage.

### What I've Built & Run

- **PingCrew / SuperAgent** ([getpingcrew.com](https://getpingcrew.com)) — Personal & team agent control plane in TypeScript/Node.js. Split into `5+5` fast/slow concurrency lanes, 5-stage task states, role-based tool gating, and approval gates for risky writes. *(Core repo is private; extracted runtime primitives are public below.)*
- **High-throughput data & crypto pipelines** — Previously worked on multi-tenant cybersecurity backends (Go, ClickHouse, PostgreSQL, Kafka, Redis). Also built and maintained a Solana real-time stream pipeline handling ~3,000 msg/s continuously for a year.
- **SantaPet** ([xmaspet.com](https://xmaspet.com)) — Solo overseas AI web app built on Cloudflare Workers, D1, R2, and Stripe/Creem billing, from generation flow to SEO/checkout.
- **Tiered personal memory workbench** — Local L1/L2/L3 index over 6,000+ notes and logs to keep agent context small and deterministic.

### Public Repositories

- **[agent-runtime-core-public](https://github.com/FDmitnick/agent-runtime-core-public)** *(TypeScript)* — Extracted runtime primitives from the coordinator: dual-lane turn queue, workflow state machine, RBAC/tenant checks, stream hub, and token accounting.
- **[backend-common-public](https://github.com/FDmitnick/backend-common-public)** *(Go)* — Kafka batch consumer, ClickHouse time-range queries, and Redis batch cache with backfill.
- **[receiptsift-public](https://github.com/FDmitnick/receiptsift-public)** *(Python)* — PDF receipt/invoice extraction with local OCR fallback, source-linked review, and resumable batch runs.

Site: [nick.cloudvistaai.com](https://nick.cloudvistaai.com) · Email: [take18over@gmail.com](mailto:take18over@gmail.com)

---

<a id="中文"></a>
## 中文

全栈 & 后端工程师，Base 中国（UTC+8），目前在看纯远程机会。

这几年做的事情基本围绕两条线：**高并发数据后端**，以及**把 AI Agent 真正用到日常生产里**。比起做炫酷的套壳 Demo，我花更多精力在那些容易踩坑的脏活上——比如怎么防止一个 3 分钟的重推理把前台对话堵死、怎么控制多 Agent 在群里不互相刷屏、怎么用分层索引压住 Token 成本，以及一个人把海外站从代码到支付收款完整跑通。

我的研发习惯是「人定边界、AI 提效」：架构拆分、状态流转和异常兜底自己把关，具体编码、单测和重构重度结合 Codex / Claude Code 并行推进，最终一律以自动化测试和线上稳定运行为准。

### 做过且在跑的东西

- **PingCrew / SuperAgent**（[getpingcrew.com](https://getpingcrew.com)）：面向个人和团队的 Agent 控制面（TypeScript / Node.js），拆了 `5+5` 快慢双通道并发队列、五阶段任务验收、按角色隔离工具权限、高风险写操作人工审批。（商业主仓私有，核心运行时代码已脱敏抽离到下方公开仓。）
- **高并发后端与链上实时流**：此前在网安公司做 Go / ClickHouse / PostgreSQL / Kafka / Redis 多租户数据后台；另外独立开发并维护过每秒约 3,000 条的 Solana 实时数据流，连续稳跑了一年。
- **SantaPet**（[xmaspet.com](https://xmaspet.com)）：一个人跑通的海外 AI 应用，基于 Cloudflare Workers / D1 / R2 + Stripe/Creem 收款，覆盖生成链路到转化漏斗。
- **分层记忆工作台**：给自己的 6,000+ 条笔记与会话做了 L1/L2/L3 分层索引，让 Agent 只按需拿上下文，不乱塞 Prompt。

### 公开代码

- **[agent-runtime-core-public](https://github.com/FDmitnick/agent-runtime-core-public)**（TypeScript）：从控制面抽离的运行时核心——双通道队列、工作流状态机、RBAC 与多租户校验、流式事件分发、Token 统计。
- **[backend-common-public](https://github.com/FDmitnick/backend-common-public)**（Go）：Kafka 批消费、ClickHouse 分页查询、Redis 批量缓存回填组件。
- **[receiptsift-public](https://github.com/FDmitnick/receiptsift-public)**（Python）：PDF 票据解析与批处理，带本地 OCR 兜底和原文高亮核对。

个人站：[nick.cloudvistaai.com](https://nick.cloudvistaai.com) · 邮箱：[take18over@gmail.com](mailto:take18over@gmail.com)
