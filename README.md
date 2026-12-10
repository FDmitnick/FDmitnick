# Nick (Mingzhe Zhang) · 张名哲

**[English](#english) · [中文简介](#中文简介)**

[![Portfolio](https://img.shields.io/badge/Portfolio-nick.cloudvistaai.com-0f172a?style=flat-square)](https://nick.cloudvistaai.com)
[![PingCrew](https://img.shields.io/badge/Product-getpingcrew.com-1d4ed8?style=flat-square)](https://getpingcrew.com)
[![SantaPet](https://img.shields.io/badge/Overseas_AI_SaaS-xmaspet.com-047857?style=flat-square)](https://xmaspet.com)
[![Email](https://img.shields.io/badge/Email-take18over%40gmail.com-374151?style=flat-square)](mailto:take18over@gmail.com)

---

<a id="english"></a>
## English

**AI Systems & Full-Stack Engineer** · Building production multi-agent orchestration runtimes, high-throughput data pipelines, and end-to-end overseas AI products.

### Engineering Highlights

| Production Pillar | Verified Scale & Architecture |
| --- | --- |
| **Multi-Agent Orchestration & MCP** | `5+5` fast/slow dual-lane concurrency queue, 5-stage task acceptance state machine, RBAC tool isolation, human approval gates, and abort/timeout recovery (`PingCrew` / `SuperAgent`) |
| **High-Throughput Streaming** | Built and operated a **3,000 msg/s** real-time Solana on-chain streaming pipeline with **1-year continuous uptime** |
| **Enterprise Data Backend** | Multi-tenant cybersecurity telemetry & analytics backend on **Go, PostgreSQL, ClickHouse, Kafka, and Redis** |
| **Tiered Agent Memory** | L1/L2/L3 hierarchical memory indexing **6,000+ multi-source records** with context compression and deterministic retrieval |
| **End-to-End Overseas AI SaaS** | Full-stack solo delivery on **Cloudflare Workers, D1, R2, Stripe/Creem**, multimodal generation, and SEO/GEO funnels (`xmaspet.com`) |

### Public Engineering Repositories

> Core commercial products (`PingCrew`, `SuperAgent`, `FlashDesk`, `SantaPet`) live in private repositories and are available for live architecture walkthroughs during interviews. Below are curated public editions of core engineering components:

- **[`agent-runtime-core-public`](https://github.com/FDmitnick/agent-runtime-core-public)** *(TypeScript · Node.js)* — Production-extracted multi-agent runtime primitives: `5+5` dual-lane turn queue with scoped cancellation & timeout, coordinator workflow state machine, immutable streaming step hub, RBAC policy & tool-gating engine, and token accounting.
- **[`backend-common-public`](https://github.com/FDmitnick/backend-common-public)** *(Go)* — Production backend infrastructure components for **Kafka, ClickHouse, and Redis**.
- **[`receiptsift-public`](https://github.com/FDmitnick/receiptsift-public)** *(Python)* — Structured PDF receipt parsing, source-linked review, and batch processing pipeline.

### Core Stack

- **AI & Agents**: Multi-Agent Orchestration, MCP, Tool Calling, Context Compression, Tiered Memory, OpenAI / Gemini / Claude APIs, Claude Code & Codex Workflows
- **Backend & Data**: TypeScript / Node.js, Go, Python, PostgreSQL, ClickHouse, Kafka, Redis, SQLite, Cloudflare Workers / D1 / R2
- **Frontend & Cross-Platform**: React, Next.js, Tailwind CSS, Flutter / Cross-Platform Low-Latency Clients (macOS / Windows / Android / iOS)

*Open to full-time remote AI Systems, AI Agent Infrastructure, and AI-Native Full-Stack / Backend roles (UTC+8, flexible overlap with US/EU/APAC teams).*

---

<a id="中文简介"></a>
## 中文简介

**AI 系统架构 & AI-Native 全栈/后端工程师** · 专注生产级多 Agent 编排运行时、高吞吐数据后端与海外 AI 产品端到端交付。

### 核心工程实绩

| 核心能力支柱 | 生产级规模与架构落地 |
| --- | --- |
| **多 Agent 编排与 MCP 控制面** | 自研 `5+5` 快慢双通道并发队列、五阶段任务验收状态机、硬 RBAC 工具权限隔离、高风险操作人工审批闸门与超时/取消恢复（`PingCrew` / `SuperAgent`） |
| **高吞吐实时链上数据流** | 独立研发并运维 **Solana 3,000 条/秒** 实时数据流系统，**连续稳定运行 1 年** |
| **企业级多租户数据后端** | 大型网安数据后台经验，核心技术栈 **Go / PostgreSQL / ClickHouse / Kafka / Redis** |
| **L1/L2/L3 分层记忆引擎** | 索引 **6,000+ 多源记录**，实现分层检索、上下文压缩与 Token 成本控制 |
| **独立出海 AI SaaS 全链路** | 单人端到端上线海外 AI 产品（`xmaspet.com`），打通 **Cloudflare Workers / D1 / R2 + Stripe/Creem 支付 + 多模态生成 + SEO/GEO 转化漏斗** |

### 公开工程仓库导航

> 核心商业产品（`PingCrew`、`SuperAgent`、`FlashDesk`、`SantaPet`）位于私有仓库，面试时可随时进行线上演示与源码讲解。以下为脱敏抽离的核心工程公开版：

- **[`agent-runtime-core-public`](https://github.com/FDmitnick/agent-runtime-core-public)** *（TypeScript · Node.js · 中英双语）* — 多 Agent 运行时核心原语：`5+5` 快慢双通道队列、Coordinator/串行/并行工作流状态机、不可变流式事件中心、RBAC 与多租户防泄漏闸门、Token 计量（零外部依赖，自带单元测试）。
- **[`backend-common-public`](https://github.com/FDmitnick/backend-common-public)** *（Go · 中英双语）* — 面向 **Kafka、ClickHouse、Redis** 的高并发后端基础设施组件。
- **[`receiptsift-public`](https://github.com/FDmitnick/receiptsift-public)** *（Python · 中英双语）* — PDF 票据结构化解析、原文定位复核与断点续传批处理系统。

### 寻求机会

寻求全职纯远程 **AI Agent 基础设施 / AI-Native 全栈 / 高并发后端** 岗位（Base 中国 UTC+8，可灵活配合北美/欧洲/亚太重叠时段沟通）。
