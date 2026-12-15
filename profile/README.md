<div align="center">

<img src="assets/snao-banner.png" alt="SNAO — Space-Native Agent Organization：可替换、可审计的企业 Agent 基础设施" width="480" />

<br /><br />

**把「企业怎么治理 Agent、Agent 怎么把工作变成组织能力」做成一套可替换、可审计的基础设施。**

Governance & precipitation infrastructure for enterprise AI agents — swappable, auditable, open-sourced.

<br />

[![SNAO](https://img.shields.io/badge/SNAO-space--native%20agent%20org-18181b?style=flat-square&labelColor=27272a&color=b45309)](https://goldentellus.github.io/goldentellus-home/snao-overview/)
[![Capabilities](https://img.shields.io/badge/capabilities-first%20batch%20in%20progress-18181b?style=flat-square&labelColor=27272a&color=b45309)](https://github.com/GoldenTellus/goldentellus-capabilities)
[![SNAO School](https://img.shields.io/badge/snao--school-12%20lectures%20%C2%B7%20%2Fsnao--guide-18181b?style=flat-square&labelColor=27272a&color=b45309)](https://github.com/GoldenTellus/goldentellus-snao-school)
[![Status](https://img.shields.io/badge/status-building%20in%20public-18181b?style=flat-square&labelColor=27272a&color=78716c)](https://github.com/GoldenTellus)

<br />

[🏠 官网](https://goldentellus.github.io/goldentellus-home/) · [🧩 能力库](https://github.com/GoldenTellus/goldentellus-capabilities) · [🎓 SNAO 课程](https://github.com/GoldenTellus/goldentellus-snao-school) · [📜 贡献指南](https://github.com/GoldenTellus/.github/blob/main/CONTRIBUTING.md)

</div>

---

## SNAO 是什么

**SNAO**（Space-Native Agent Organization，空间原生 Agent 组织）是一个以 **Space**（Context / Workspace / Scope）为组织原语的企业 Agent 平台：员工用自然语言与 Bot 协作，系统在治理约束下把工作过程沉淀为知识与 Capability，并让这些沉淀可审计、可替换、可复用。

- **不是**「一个更聪明的聊天机器人」：没有治理与沉淀，就只是模型外壳
- **不是**「把全公司数据交给模型」：检索前过滤、身份来自渠道、canonical 数据自持是硬约束
- **不是**绑定某一个模型或框架：LLM、Embedding、检索、执行器、渠道都是经版本化契约接入的**可替换单元**

## 四个设计支点

| 支点 | 含义 |
|---|---|
| 🛡️ **治理 Governance** | 谁能看什么、谁来决定、每一步可追溯；范围过滤发生在检索返回之前 |
| 📚 **沉淀 Precipitation** | 工作过程产生知识候选与 Capability，经质量、权限、审批与生命周期管理后复用 |
| 🔌 **可插拔单元 Pluggable Units** | 稳定内核只做确定性治理、不调用模型；外部技术越好，替换单元后平台越强 |
| 🔄 **飞轮 Flywheel** | 使用 → 评分 → 推荐 → 提升；人不是终点，而是并行执行者（统一 Task 入口） |

## Space：三层分离

| 层 | 作用 |
|---|---|
| **Context** | 数据所有权：客户库、产品知识、财务记录、项目归档 |
| **Workspace** | 协作容器：跨部门项目、临时工作区，引用 Context 而不拥有数据 |
| **Scope** | 权限边界：按人、团队、Workspace 动态授予/撤销，决定 Bot 每次能检索到什么 |

> 公司大脑（Work Bot）不预存知识，每次按提问方的有效范围现场检索、现场过滤；范围外的信息向所有方发起授权。

## 入口

| 仓库 | 说明 |
|---|---|
| 🧩 [goldentellus-capabilities](https://github.com/GoldenTellus/goldentellus-capabilities) | 生产验证过的工具、技能、知识包、外部角色（MCP / Skill / OpenAPI / 独立脚本） |
| 🎓 [goldentellus-snao-school](https://github.com/GoldenTellus/goldentellus-snao-school) | SNAO 交互式课程——在 Claude Code 里运行 `/snao-guide`（12 讲，双视角） |
| 🏠 [goldentellus-home](https://goldentellus.github.io/goldentellus-home/) | 官网：SNAO 概览 + 开发者/企业文档 |
| 🌱 [goldentellus-community](https://github.com/GoldenTellus/goldentellus-community) | 社区治理与协作 |
| 📜 [Contributing](https://github.com/GoldenTellus/.github/blob/main/CONTRIBUTING.md) | 如何贡献 Capability |

## 当前状态

- **Capabilities**：0 published — first batch in progress
- **形态**：单租户、单 Mac 一体机（appliance）；多租户隔离与共享集群在设计/实现中
- **原则**：building in public — 路线图、架构与标准先于第一个部署公开

只开源**真实部署中验证过**的能力：不收实验、不收 demo、不收「coming soon」。