# 以太忆核（Aether MC）—— 一体化 AI 工作台

> 以 RAG 知识库为知识底座、多级 Agent 体系为执行核心的个人生产项目。已上线，桌面端与 Android 端可用。
>
> **本仓库仅用于作品展示，不含可运行源码。**

- 在线体验：https://xn--5-fs8a810ixgul5n.online （HTTPS · ICP 备案）
- 客户端：Windows 桌面端 / Android APK（应用内自动更新、签名校验）
- 作者：jerrylliu ｜ 角色：独立开发者（全栈 / AI 应用）｜ 周期：2026.9 – 至今

---

## 一、项目定位

以太忆核不是单点问答 Demo，而是围绕**同一条 AI 管道**生长出来的一体化工作台：知识入库与检索、Agent 编排与工具执行、流式对话与人工审批、文档与表格生产、长任务运维与多端协作，共用一套模型接入、检索、工具、事件协议与可观测体系。

五个能力面：

| 能力面 | 解决的问题 |
|--------|------------|
| **AI 对话** | 流式多模态问答、Function Calling、多智能体编排、Plan-Execute、Human-in-the-Loop 审批 |
| **知识中枢** | 多格式入库、混合检索、知识图谱、引用溯源、知识源同步、可验证生成 |
| **AI 生产力** | AI 写作、Excel 智能表格、文档 / 图表 / 思维导图生成 |
| **Agent 化运维与协作** | 深度研究 / 评测运维 / 知识库巡检长任务、飞书双向通道、磁盘空间分析 |
| **个人化与基础设施** | 用户记忆、多级缓存、可观测、双端自动更新、多用户数据边界 |

**平台底座**：NestJS 11 + LangChain / LangGraph 后端，Tauri 2 + React 19 桌面端与 Android 移动端，MySQL + Redis + ChromaDB（可选 Postgres）数据层，Docker 六容器（含 Nginx）生产部署，HTTPS + ICP 备案域名上线。

**关键规模**：5 个可编排 Agent / 40+ Agent 工具 / 16 种 Excel 确定性操作 / 15+ SSE 事件类型 / 10,700 篇评测语料 / 500 题全量评测 / 双端交付。

---

## 二、在线体验与演示

| 入口 | 说明 |
|------|------|
| 在线体验 | https://xn--5-fs8a810ixgul5n.online |
| Windows 桌面端 | 应用内自动更新，签名校验 |
| Android 端 | 同源构建，APK 分发与应用内更新 |
| 演示视频 / 截图 | 面试或合作沟通时提供，仓库内不放置占位素材 |

产品覆盖：流式问答与引用溯源、Agent 工具调用与人工确认、实时 DAG、AI 写作（幽灵补全 / 选区改写）、Excel 智能表格、知识图谱、磁盘空间分析、飞书双向会话。

---

## 三、五大能力面

### 3.1 AI 对话与多智能体编排

**两级执行体系**

- 单 Agent 自研 Function Calling 循环作为主链路。
- 复杂问题进入 LangGraph 编排图：planner 预规划 → executor 多轮执行 → reflection 反思补步 → synthesizer 汇总。
- 计划不是静态 DAG：reflection 判定产出未覆盖时，可动态追加计划进入下一轮。
- 计划少于 2 步自动回落 FC；规划失败静默回落、图执行失败重置回落，编排故障不阻断回答。
- 跨专家拆步：research 取数 → analysis 归因 → document 成稿；各步独立 persona、超时、产物类型；产物按 finding / artifact 分型写入共享工作区。

**会话回合控制**

- TurnAction 状态机统一 retry / regenerate / continue / cancel / confirm / deny / modify / clarify 八类动作。
- TurnJob 状态与副作用防护，支持流式执行中的取消、插话与断点恢复。
- 审批支持 Web 弹窗与飞书卡片双通道，任一端确认先到先得。

**能力表驱动与 Supervisor 动态路由**

- 5 个可编排 Agent 的 {超时 / 人格 / 产物类型} 收敛为一张能力表，新增 Agent 主要增加注册项。
- Supervisor 的 withStructuredOutput 决策 schema 从注册表动态生成，路由代码不因新增 Agent 而改写。
- 三层安全网：决策失败、选中未注册 Agent、direct 路径均回落。

**可观测与可恢复**

- SSE 统一事件协议，15+ 事件类型，服务端与前端共用同名契约。
- `orchestration_plan` + `agent_node` 事件驱动 React Flow，按 `(stepId, round)` 实时渲染多轮轨迹。
- 运行快照（计划 + 全部节点事件 + 结果）写入 Redis，7 天 TTL，刷新后恢复真实 DAG 状态。

**可控性护栏**

- 模型绕过工具治理：`tool_choice` 自适应 → 正则宣言检测 → LLM-as-Judge 复核。
- 双熔断 + 无进展检测，防止 Agent 死循环。
- Prompt Injection 三级检测；不可信上下文隔离指令。
- 模型方言适配：DeepSeek 以文本协议（DSML）输出工具调用时，流式整块抑制 + 解析执行四层防御。
- 工具参数容错：JSON 二次序列化、字段别名归一；沉淀 16 例参数容错回归。
- 模型能力三层探测：静态默认 → 离线覆盖 → 运行时兜底；思考型模型与强制结构化输出互斥的 400 按模型 ID 记忆降级。

**多模态与语音**

- 流式 ASR：WebSocket + AudioWorklet PCM 采集 + VAD；长音频异步转写；浏览器原生 SpeechRecognition 兜底。
- AI 输出自检：草稿态审核后转正，发现硬伤自动重写并热替换。

**5 个可编排 Agent**

- 覆盖研究、分析、文档、评测运维、知识库巡检等场景；各 Agent 的超时、人格与产物类型由能力表统一配置。

### 3.2 知识中枢与 RAG 评测

**混合检索链路**

- 向量 + BM25 双引擎，RRF 融合。
- HyDE 三路并行、Query Rewriting / 子查询、Parent-Child 分块展开。
- 候选池 50，三级重排降级；宽召回 → 精排收口；Multi-hop 多跳。
- 语义缓存与检索结果缓存协同，降低重复查询成本。

**多模态数据管线**

- PDF / Word / Excel / 网页爬取 / 飞书导入。
- 扫描件走 MinerU，Token 失效自动降级 pdfjs 纯文本。
- 图片经 VLM 生成描述后独立 chunk 存储（`chunk_role:image`），异步重试，失败不阻塞文本入库。

**知识源同步**

- Web 网页 / 飞书文档知识源接入；定时 + 手动同步、同步日志、更新确认、入库前注入扫描。

**文档版本管理**

- 版本时间线、回滚、Diff 对比、审计日志。
- 注入扫描发布门禁（静态签名 + LLM 语义判定 + 人工复核）。
- 向量化失败补偿与定时维护任务。

**可验证生成与引用溯源**

- 答案内【文档 N】编号与检索 sources 同源校验，幻觉编号丢弃。
- citations 随 SSE 下发并持久化；前端角标悬停来源卡，「查看原文」按锚点跳转编辑器高亮。

**知识图谱增强**

- 离线三元组抽取管道：版本差集入队 + 事务内删旧插新幂等重抽。
- 进程内图索引：倒排 / 别名 / 邻接 7 张 Map，快照成对原子替换。
- 在线实体链接：免 LLM 精确通道优先，输出 confidence + matchType 分级；命中间接补图邻接 chunk。

**量化评测体系**

- EnterpriseRAG-Bench 10,700 篇语料：722 篇 gold 全闭包 + 9,978 篇真实比例干扰。
- 官方 harness + 自建三维 LLM-Judge 双轨评测；自建 judge 30 题试点 + 50 题人工盲校。
- 500 题全量 Correctness 83.6%，拒答 20/20（官方口径）。
- 检索 R@3 0.52 → 0.75（精确值 0.7474），MRR 0.78。
- 多跳短板经生成侧提纯，40 题同口径 72.5% → 80.0%。
- 自建熔断感知 + 断点续传 runner 支撑消融实验；3 条路线经量化闸门正式否决，多轮探索未达标及时止损。
- 在线 LLM-Judge 火后评估（faithfulness / relevance 双维），判分失败静默降级保规则分。

**Python 评测与解析 side-car**

- RAGAS 评测微服务（FastAPI + uv）：faithfulness / answer_relevancy / context_precision / context_recall 四维指标，对同一批评测集交叉验证自研 Judge。
- HTTP（高频批量）+ MCP stdio（低频 LLM 决策驱动）双出口，经 TS 侧 mcp-proxy 注册为 Agent 可调用工具。
- 解析微服务：markitdown（Office → Markdown）+ pymupdf（PDF 文本层）+ 零 LLM 确定性解析质量统计（乱码率 / 页眉残留），与 TS 侧质检 Agent 同口径交叉校验。

### 3.3 AI 生产力引擎

**Excel 智能表格**

- 16 种确定性操作，其中 11 种 AI 指令：聚合、条件更新、跨表关联填充、排序、重算等。
- LLM 仅解析意图产出结构化操作序列，逐行数据操作由代码执行。
- 单 op 门禁增量检查 + 执行前整体校验 + TOCTOU 三重校验 + Ctrl+Z 完整可撤销。
- clarify 反问补全指令完备性；语义填充三级路径：映射 / 分批确认 / 规则式。

**多模态输出生成**

- echarts / mermaid / 文生图 / 思维导图围栏资产管线。
- OutputReview 触发重写时，可视化围栏状态机抑制 + 资产补执行多层去重（精确 / 语义 / 内容签名），保证界面所见 = 落库内容。

**AI 写作与文档生成**

- Tiptap 幽灵补全（Tab 接受）、选区改写、知识库引用插入、多窗口编辑、一键发布知识库。
- PDF（Puppeteer）/ DOCX（docx）双出口，格式与正文分离，TTL 过期清理 + 收藏保护。

**AI 操作界面（Agent 代管）**

- AI 可直接操作界面数据：文档增删改查 / 标签、知识源增删同步与索引重建、切换对话模型、开关记忆 / 摘要、查询评估统计与收藏。
- 写操作全量 HITL 确认；全局广播事件驱动界面自动刷新。

**工作流引擎**

- 声明式顺序流水线、步骤间数据绑定、4 个预置模板、执行完成后声明式通知。

### 3.4 Agent 化运维与协作

- 长任务子图：深度研究、评测运维、知识库巡检。
- 飞书双向聊天通道：限流 / 重试 / 死信队列补偿；桌面端与飞书会话实时同步。
- 磁盘空间分析：Rust 原生扫描 + 内存扁平索引 + Treemap 可视化 + AI 报告异步生成交付。

### 3.5 个人化与基础设施

- **用户记忆系统**：五类记忆治理（中文同义词归并）+ 三级瀑布注入（核心层常驻 → 向量检索超时兜底 → 关键词层）+ 写穿分档更新 + 假空检测自动全量重建自愈。
- **多级缓存**：L1 LRU + L2 Redis，防雪崩 / 防穿透 / 故障透明降级。
- **限流与并发**：信号量 + 令牌桶双池限流；会话级分布式锁。
- **双端交付**：Tauri 2 桌面端与 Android 端应用内自动更新、签名校验、多语言官网下载页。
- **多模型支持**：Ollama 本地模型、DeepSeek / 智谱 / DashScope API，运行时切换、模型能力探测与协商、API Key 加密存储。
- **用户体系**：邮箱 / 手机号注册登录、密码重置、头像上传、资料管理；JWT + tokenVersion 批量失效、bcrypt 密码加密。
- **安全防护**：Prompt 注入三级检测、不可信上下文隔离指令、NL2SQL 仅 SELECT + 表白名单、用户限流。
- **可观测与评估**：Prometheus 指标、Winston + Loki 结构化日志、Grafana 面板、LLM 用量统计、点赞点踩 + LLM Judge 多维在线判分、工具调用指标、搜索反馈分析。
- **事件与基础设施**：SSE 标准化协议、全局事件总线、语义缓存、single-flight 回源、总字节预算、优雅关闭。
- **多用户数据边界**：服务端签发匿名 JWT + 无身份 401、会话归属校验拦截越权读写（IDOR 防护）、消息 MySQL 原生 upsert 幂等写入、资源访问 HMAC 签名令牌（key + userId 绑定）。

---

## 四、技术架构

```mermaid
flowchart TB
    subgraph Client["客户端层"]
        W["Windows 桌面端<br/>Tauri 2 + React 19"]
        A["Android 端<br/>同源构建 + 应用内更新"]
        Site["官网 / 下载页<br/>多语言"]
    end

    subgraph Gateway["接入层"]
        NG["Nginx<br/>HTTPS / 反向代理 / 静态资源"]
    end

    subgraph Server["服务层 · NestJS 11"]
        API["REST API"]
        SSEC["SSE 流式通道<br/>15+ 事件契约"]
        WSC["WebSocket 网关"]
        AUTH["认证 / 限流 / 权限"]
        MOD["模型管理<br/>多厂商路由与能力探测"]
    end

    subgraph AI["AI 编排层"]
        ORCH["LangGraph 编排<br/>Planner / Executor / Reflection / Synthesizer"]
        FC["单 Agent FC 运行时"]
        TOOL["工具层<br/>40+ 工具 / MCP Proxy"]
        RAGC["RAG 检索链路<br/>向量 + BM25 / RRF / HyDE / 多跳 / 重排"]
        GUARD["可控性护栏<br/>注入检测 / 熔断 / HITL"]
        MEM["记忆与会话摘要"]
        EVAL["评测与消融<br/>EnterpriseRAG-Bench / Judge"]
    end

    subgraph Py["Python Side-cars（可选）"]
        RAGAS["RAGAS 评测微服务<br/>FastAPI + MCP stdio"]
        PARSE["解析微服务<br/>markitdown + pymupdf"]
    end

    subgraph Data["数据层"]
        MySQL[("MySQL 8<br/>业务数据")]
        Redis[("Redis<br/>缓存 / 锁 / 限流 / 快照")]
        Chroma[("ChromaDB<br/>向量索引")]
        PG[("Postgres<br/>可选")]
    end

    subgraph Ext["外部服务"]
        LLM["LLM Providers<br/>DeepSeek / 智谱 / Ollama / DashScope"]
        FS["飞书开放平台"]
        ASR["语音 ASR"]
    end

    subgraph Obs["可观测"]
        Prom["Prometheus"]
        Loki["Loki + Grafana"]
    end

    W --> NG
    A --> NG
    Site --> NG
    NG --> API
    NG --> SSEC
    NG --> WSC
    API --> AUTH
    API --> ORCH
    API --> FC
    SSEC --> ORCH
    SSEC --> FC
    WSC --> ASR
    ORCH --> TOOL
    ORCH --> RAGC
    ORCH --> GUARD
    ORCH --> MEM
    FC --> TOOL
    FC --> RAGC
    TOOL --> FS
    RAGC --> Chroma
    RAGC --> LLM
    ORCH --> LLM
    MOD --> LLM
    API --> MySQL
    API --> Redis
    MEM --> Redis
    EVAL --> RAGC
    Server --> Prom
    Server --> Loki
    RAGAS -. MCP / HTTP .-> API
    PARSE -. MCP .-> TOOL
    EVAL -. 交叉验证 .-> RAGAS
```

**分层职责**

| 层 | 职责 |
|----|------|
| 客户端层 | 双端同源构建，承载流式对话、编辑器、DAG 可视化、磁盘分析等重交互；应用内自动更新 |
| 接入层 | 统一 HTTPS、反向代理、静态资源与下载分发 |
| 服务层 | 认证鉴权、限流、业务 API、SSE / WebSocket 长连接、多模型管理 |
| AI 编排层 | LangGraph 多 Agent 编排、FC 运行时、工具调度、RAG 检索、安全护栏、记忆、评测闭环 |
| Python side-car | RAGAS 交叉验证、可选解析与质量统计，经 HTTP / MCP 接入 |
| 数据层 | 业务数据、缓存 / 锁 / 限流 / 运行快照、向量索引各司其职 |
| 可观测 | 指标、结构化日志、可视化面板，支撑线上问题定位 |

> 交互图与设计文档仅作面试讲解使用，不在本仓库公开。

---

## 五、技术栈

| 模块 | 技术栈 |
|------|--------|
| 客户端（Windows / Android） | Tauri 2 + React 19 + TypeScript 5.9 + TailwindCSS 4 + shadcn/ui + Zustand 5 + Tiptap 3 + React Flow |
| LLM 后端 | NestJS 11（ESM）+ TypeORM + MySQL 8 + LangChain 1.x + LangGraph + ChromaDB + Redis + zod 4（可选 Postgres） |
| AI 微服务 | Python + FastAPI + uv + RAGAS + markitdown + pymupdf，HTTP / MCP 双出口 |
| 官网 | 静态 HTML，多语言切换 + 移动端适配 |
| 部署 | Docker 六容器（含 Nginx），中间件内网隔离，仅暴露 80 / 443 |

---

## 六、量化结果（同一口径）

- 评测语料：10,700 篇（722 篇 gold 全闭包 + 9,978 篇真实比例干扰）
- 官方 harness 500 题：Correctness **83.6%**，拒答题型 **20/20**
- 检索：R@3 **0.52 → 0.75**（精确值 0.7474），MRR **0.78**
- 多跳优化：40 题同口径 **72.5% → 80.0%**
- 判分器可信度：50 题人工盲校一致率 **100%**
- 实验纪律：**3 条路线**经量化闸门正式否决，多轮探索未达标及时止损
- 交叉验证：RAGAS 四维指标与自研 Judge 对同一批评测集跑分

> 指标均来自 EnterpriseRAG-Bench 同一评测口径；题集、topK、版本与 judge 细节在面试中结合实验记录说明。

---

## 七、工程与交付

- **独立完成全流程**：技术选型、架构设计、NestJS 服务端、Tauri 桌面端与 Android 端、Docker 六容器部署、HTTPS + ICP 备案、双端自动更新与版本分发。
- **多用户数据边界**：匿名 JWT、无身份 401、IDOR 归属校验、消息 upsert 幂等、HMAC 资源令牌。
- **稳定性体系**：L1 LRU + L2 Redis 两级缓存、信号量 + 令牌桶双池限流、会话级分布式锁、Prometheus + Loki + Grafana 可观测。
- **质量保障**：Jest 单测 + supertest E2E + Vitest 前端测试，覆盖核心 Service 与关键链路。
- **评测驱动迭代**：先建立量化基线，再做开关级消融；每个分数变动可归因，负结果留档，不以无数据依据的“优化”上线。

---

## 八、我做了什么

从 0 到 1 独立完成产品定义、架构设计、服务端、双端客户端、私有化部署、评测体系建设与线上运维。核心设计取舍包括：

- 为什么是两级 Agent 体系，而不是全部交给多 Agent 编排；
- 为什么 RAG 要先建评测集，再做混合检索与重排；
- 为什么 Excel 指令坚持“AI 出规则、代码执行”，而不是让模型直接改数据；
- 为什么用 SSE 统一事件协议承载问答、工具、DAG 与审批。

详细的实现思路、故障案例与实验数据会在面试中结合架构图和代码片段讲解。

---

## 九、许可与声明

本项目为个人作品，**源码不公开**；本仓库仅展示产品能力与工程结果，不含可运行源码。

Copyright (c) 2026 jerrylliu. All Rights Reserved.

禁止将本项目的文档、截图、演示与指标用于任何商业用途或冒充作者身份。完整条款见 [LICENSE](./LICENSE)。

---

## 十、联系

GitHub：[@jerrylliu](https://github.com/jerrylliu)
