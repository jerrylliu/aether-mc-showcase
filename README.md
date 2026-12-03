# 以太忆核（Aether MC）—— 企业级智能知识库问答平台

> 一个可在线体验的 RAG + Agent 生产级项目展示页。**本仓库仅用于作品展示，不含可运行源码。**

- 在线体验：https://xn--5-fs8a810ixgul5n.online （HTTPS · ICP 备案）
- 客户端下载：Windows 桌面端 / Android APK（支持应用内自动更新）
- 演示视频：`<在此粘贴 2-3 分钟演示视频链接>`
- 作者：jerrylliu ｜ 角色：独立开发者（全栈）｜ 周期：2026.9 - 至今

---

## 一、项目是什么

面向企业知识管理的智能问答与文档生产平台：把企业内部的 PDF / Word / Excel / 网页知识源统一入库，通过 RAG 混合检索与 Agent 工具编排，提供**带引用溯源的问答、文档生成、AI 写作与表格编辑、磁盘分析**等能力。桌面端与 Android 端同源构建，服务端以 Docker 五容器私有化部署。

**规模数据**：服务端 19 个控制器 / 25 个服务 / 25 张数据表 / 40 个 Agent 工具；客户端覆盖 Windows + Android；官网支持 8 种语言。

## 二、在线演示（截图 / GIF 位）

| 场景 | 预览 |
|------|------|
| 流式问答 + 引用溯源 | `<截图 1>` |
| Agent 工具调用与人工确认 | `<截图 2>` |
| AI 写作编辑器（幽灵补全） | `<截图 3>` |
| Excel 表格 AI 编辑 | `<截图 4>` |
| 知识图谱可视化 | `<截图 5>` |
| 磁盘空间分析 | `<截图 6>` |

## 三、核心功能总览

| 能力域 | 说明 |
|--------|------|
| **智能对话** | SSE 流式问答、多轮对话、Function Calling Agent、5 角色 Agent 路由（通用/搜索/分析/创作/文档）、Plan-Execute 计划执行、Human-in-the-Loop 工具确认、用户记忆与会话摘要、AI 输出自检（草稿态审核后转正，发现硬伤自动重写并热替换） |
| **AI 操作界面（Agent 代管）** | AI 可直接操作界面数据：文档增删改查/标签、知识源增删同步与索引重建、切换对话模型、开关记忆/摘要、查询评估统计与收藏；写操作全量 HITL 确认、全局广播事件驱动界面自动刷新 |
| **RAG 知识库** | 多格式文档解析（MinerU / pdfjs / Word / Excel）、多模态图片入库（VLM 视觉翻译 + 降级链 + 定时重试）、混合检索（向量 + BM25 RRF 融合）、Query Rewriting、Multi-hop 多跳检索、Reranker 重排、语义缓存、引用溯源（角标直达原文并高亮定位） |
| **知识图谱** | 三元组抽取管道（实体 + 关系入库）、图谱可视化面板、人工触发抽取、抽取操作留痕 |
| **文档版本管理** | 版本时间线、回滚、Diff 对比、审计日志、注入扫描发布门禁（静态签名 + LLM 语义判定 + 人工复核）、向量化失败补偿、定时维护任务 |
| **AI 写作编辑器** | Tiptap 3 富文本编辑器、AI 幽灵补全（Tab 接受）、选区改写（润色/翻译/续写）、全文 AI 指令、知识库检索引用面板、多窗口编辑、一键发布到知识库 |
| **Agent 工具集** | 40 个工具：知识库搜索/清单、知识源管理、联网搜索、网页抓取、天气、计算、NL2SQL、会话管理、Plan-Execute、文档增删改查/摘要/对比/版本、标签元数据、图表生成、文生图、思维导图、PDF/Word/HTML/MD 生成、飞书/邮件/Webhook 通知、系统状态/模型切换/功能开关、评估统计、收藏管理、工作流、MCP Proxy；工具数超阈值时按 query 动态选择 + Schema 压缩 |
| **磁盘空间分析（桌面端）** | Rust 原生批量扫描 + drill-down Treemap + 目录内容指纹分类 + AI 单节点解释（这是什么/能不能删）+ 整体分析报告 + 目录追问 + 深度扫描提权；聊天一句话即可生成报告并投递飞书/邮件 |
| **工作流引擎** | 声明式顺序流水线、步骤间数据绑定、4 个预置模板、执行完成后声明式通知 |
| **知识源同步** | Web 网页 / 飞书文档知识源接入，定时 + 手动同步、同步日志、更新确认、入库前注入扫描 |
| **飞书集成** | 飞书机器人对话（WebSocket 长连接 / HTTP 回调）、桌面端与飞书会话实时双向同步、生成文档投递为飞书原生文件、HITL 审批卡片推送 |
| **语音交互** | 流式 ASR（WebSocket + AudioWorklet PCM 采集 + VAD）、长音频异步转写、浏览器原生 SpeechRecognition 兜底 |
| **安全防护** | Prompt 注入三级检测、不可信上下文隔离指令、NL2SQL 仅 SELECT + 表白名单、JWT + tokenVersion 批量失效、bcrypt 密码加密、用户限流 |
| **多模型支持** | Ollama 本地模型、DeepSeek / 智谱 / DashScope API，运行时切换、模型能力探测与协商、API Key 加密存储 |
| **可观测与评估** | Prometheus 指标、Winston + Loki 结构化日志、LLM 用量统计、点赞点踩 + LLM Judge 三维在线判分、工具调用指标、搜索反馈分析 |
| **基础设施** | Redis 多级缓存（L1 内存 + L2 Redis，可降级；single-flight 回源、总字节预算、故障隔离）、语义缓存、分布式锁、滑动窗口限流、SSE 标准化协议、事件总线、优雅关闭 |
| **用户体系** | 注册/登录（邮箱或手机号）、密码重置、头像上传、资料管理 |

## 四、技术栈

| 模块 | 技术栈 |
|------|--------|
| 客户端（Windows / Android） | Tauri 2（桌面 + Android）+ React 19 + TypeScript 5.9 + TailwindCSS 4 + shadcn/ui + Zustand 5 + Tiptap 3 |
| LLM 后端服务 | NestJS 11（ESM）+ TypeORM + MySQL 8 + LangChain 1.x + ChromaDB + Redis + zod 4 |
| 官网（下载落地页） | 静态 HTML，8 种语言切换 + 手机端适配 |

## 五、技术架构

```mermaid
flowchart TB
    subgraph Client["客户端层"]
        W["Windows 桌面端<br/>Tauri 2 + React 19"]
        A["Android 端<br/>同源构建 + 应用内更新"]
        Site["官网 / 下载页<br/>8 语言"]
    end

    subgraph Gateway["接入层"]
        NG["nginx<br/>HTTPS / 反向代理 / 静态资源"]
    end

    subgraph Server["服务层 · NestJS 11"]
        API["REST API"]
        SSEC["SSE 流式通道"]
        WSC["WebSocket 网关"]
        AUTH["认证 / 限流 / 权限"]
        MOD["模型管理<br/>多厂商路由与能力探测"]
    end

    subgraph AI["AI 编排层"]
        RT["Agent 运行时<br/>Function Calling · Plan-Execute · 多 Agent 路由"]
        TOOL["工具层<br/>40 个工具 · MCP Proxy"]
        RAGC["RAG 检索链路<br/>向量 + BM25 · RRF · 多跳 · 重排"]
        GUARD["可控性护栏<br/>注入检测 · 熔断 · HITL"]
        MEM["记忆与会话摘要"]
        EVAL["评测流水线<br/>基准构建 · harness · 消融"]
    end

    subgraph Data["数据层"]
        MySQL[("MySQL 8<br/>25 张业务表")]
        Redis[("Redis<br/>多级缓存 / 分布式锁 / 限流")]
        Chroma[("ChromaDB<br/>向量索引")]
    end

    subgraph Ext["外部服务"]
        LLM["LLM Providers<br/>DeepSeek / 智谱 / Ollama"]
        FS["飞书开放平台"]
        ASR["语音 ASR"]
    end

    subgraph Obs["可观测"]
        Prom["Prometheus"]
        Loki["Loki + Grafana"]
        LF["Langfuse"]
    end

    W --> NG
    A --> NG
    Site --> NG
    NG --> API
    NG --> SSEC
    NG --> WSC
    API --> AUTH
    API --> RT
    SSEC --> RT
    WSC --> ASR
    RT --> TOOL
    RT --> RAGC
    RT --> GUARD
    RT --> MEM
    TOOL --> FS
    RAGC --> Chroma
    RAGC --> LLM
    RT --> LLM
    MOD --> LLM
    API --> MySQL
    API --> Redis
    MEM --> Redis
    EVAL --> RAGC
    Server --> Prom
    Server --> Loki
    RT --> LF
```

**分层职责**

| 层 | 职责 |
|----|------|
| 客户端层 | 双端同源构建，承载流式对话、编辑器、磁盘分析等重交互；应用内自动更新 |
| 接入层 | 统一 HTTPS、反向代理、静态资源与下载分发 |
| 服务层 | 认证鉴权、限流、业务 API、SSE/WebSocket 长连接、多模型管理 |
| AI 编排层 | Agent 运行时、工具调度、RAG 检索、安全护栏、记忆、评测闭环 |
| 数据层 | 业务数据、缓存/锁/限流、向量索引三类存储各司其职 |
| 可观测 | 指标、日志、调用链三层观测，支撑线上问题定位 |

> 交互图与设计文档仅作面试讲解使用，不在本仓库公开。

## 六、量化结果（可复现口径）

- 企业级评测基准：10,700 篇评测语料（722 篇 gold 全闭包 + 9,978 篇干扰文档）
- 官方 harness 全量 500 题：Correctness **83.6%**，拒答题型 **20/20**
- 检索：R@3 **0.7474**，MRR **0.78**
- 多跳短板优化：生成侧提纯，40 题同口径 **72.5% → 80.0%**
- 判分器可信度：50 题人工盲校一致率 **100%**
- 消融实验：证伪 5 条优化路线，每个分数变动可归因

## 七、我做了什么

从 0 到 1 独立完成：技术选型、架构设计、服务端、双端客户端、私有化部署、评测体系建设与线上运维。详细的实现思路与取舍会在面试中结合架构图与代码片段讲解。

## 八、许可与声明

本项目为个人作品，**源码不公开**，本仓库仅展示产品能力与工程结果。
Copyright (c) 2026 jerrylliu. All Rights Reserved.
禁止将本项目的文档、截图、演示与指标用于任何商业用途或冒充作者身份。完整条款见 [LICENSE](./LICENSE)。

## 九、联系

GitHub：[@jerrylliu](https://github.com/jerrylliu) ｜ 邮箱：`<你的邮箱>`
