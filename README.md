# 🤖 SuperBizAgent

<p align="center">
  <strong>基于大模型的企业级智能体系统 — 融合 RAG、ReAct、Plan-Execute-Replan 架构</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat&logo=go" alt="Go Version" />
  <img src="https://img.shields.io/badge/Eino-Framework-blueviolet?style=flat" alt="Eino" />
  <img src="https://img.shields.io/badge/Milvus-2.5-00A1EA?style=flat&logo=milvus" alt="Milvus" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat" alt="License" />
</p>

---

## 📖 项目简介

SuperBizAgent 是一个面向企业运维场景的 AI Agent 系统，基于 [CloudWeGo Eino](https://github.com/cloudwego/eino) 框架构建，将大语言模型与企业数据、工具、知识库深度整合，提供智能对话、自动化任务执行和知识检索能力。

### 解决的核心痛点

| 痛点 | 解决方案 |
|------|----------|
| 🔴 信息孤岛 — 数据分散在 MySQL、Prometheus、CLS、文档中 | 统一工具层，Agent 自动选择合适的数据源 |
| 🔴 被动告警 — 缺乏主动分析与推理能力 | ReAct Agent 自主推理 + 工具调用链 |
| 🔴 多步骤任务执行困难 | Plan-Execute-Replan 架构自动拆解与执行 |
| 🔴 知识传承成本高 | RAG 管道将文档向量化，按需检索 |
| 🔴 实时响应不足 | SSE 流式输出 + 并行 RAG 检索 |

---

## 🏗️ 系统架构

```
┌─────────────────────────────────────────────────────────┐
│                    SuperBizAgentFrontend                 │
│                  (SSE Streaming Chat UI)                 │
└──────────────────────────┬──────────────────────────────┘
                           │ HTTP / SSE
┌──────────────────────────▼──────────────────────────────┐
│                   GoFrame HTTP Server                    │
│              (Controller / Logic / SSE)                  │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────┐
│                  Eino Agent Pipelines                    │
│  ┌─────────────────┐  ┌──────────────────────────────┐  │
│  │  Chat Pipeline   │  │  Knowledge Index Pipeline    │  │
│  │  ┌───────────┐  │  │  ┌────────┐ ┌─────────────┐  │  │
│  │  │ RAG Retri │  │  │  │ Loader │→│ Transformer │  │  │
│  │  │    ↓      │  │  │  └────────┘ └──────┬──────┘  │  │
│  │  │ Template  │  │  │              ┌──────▼──────┐  │  │
│  │  │    ↓      │  │  │              │  Indexer    │  │  │
│  │  │ ReAct Agt │  │  │              │  (Milvus)   │  │  │
│  │  └───────────┘  │  │              └─────────────┘  │  │
│  └─────────────────┘  └──────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────┐  │
│  │           Plan-Execute-Replan Agent                 │  │
│  │   Planner → Executor → Replanner (iterative)       │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────┐
│                      Tool Layer                          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────┐  │
│  │ MySQL    │ │Prometheus│ │  CLS Log │ │ Internal  │  │
│  │ CRUD     │ │ Alerts   │ │  (MCP)   │ │ Docs(RAG) │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## ✨ 核心特性

### 🧠 多种 Agent 架构

- **Chat Pipeline（RAG + ReAct）**：并行执行 RAG 检索与用户输入组装，经 ChatTemplate 注入上下文后由 ReAct Agent 自主调用工具完成推理
- **Plan-Execute-Replan**：将复杂任务拆解为多步计划，逐步执行并根据结果动态调整，支持最多 20 轮迭代
- **Knowledge Index Pipeline**：文档加载 → Markdown 分块 → 向量化 → Milvus 索引，全流程 DAG 编排

### 🔧 内置工具集

| 工具 | 说明 | 接入方式 |
|------|------|----------|
| `mysql_crud` | MySQL 数据库查询/增删改 | GORM 直连 |
| `query_metrics_alerts` | Prometheus 告警查询 | HTTP API |
| `GetLogMcpTool` | 腾讯云 CLS 日志检索 | MCP SSE 协议 |
| `query_internal_docs` | 内部知识库 RAG 检索 | Milvus Vector Search |
| `get_current_time` | 获取当前时间 | 本地计算 |

### 📡 SSE 流式输出

基于 Server-Sent Events 实现流式对话，用户可实时看到 Agent 的推理过程和工具调用结果。

### 💾 对话记忆

内置简易对话记忆管理（`utility/mem`），支持按会话 ID 维护历史消息，注入 ChatTemplate 实现多轮上下文。

---

## 🗂️ 项目结构

```
SuperBizAgent/
├── api/                          # API 定义（GoFrame 规范）
│   └── chat/v1/                  # 对话接口定义
├── internal/
│   ├── ai/
│   │   ├── agent/
│   │   │   ├── chat_pipeline/    # 🔑 RAG + ReAct 对话管道
│   │   │   │   ├── orchestration.go   # DAG 编排（核心）
│   │   │   │   ├── prompt.go          # 系统提示词模板
│   │   │   │   ├── retriever.go       # Milvus 检索器
│   │   │   │   ├── embedding.go       # 向量化组件
│   │   │   │   ├── model.go           # LLM 模型配置
│   │   │   │   ├── tools_node.go      # 工具节点
│   │   │   │   ├── lambda_func.go     # Lambda 转换函数
│   │   │   │   ├── flow.go            # 流程辅助
│   │   │   │   └── types.go           # 类型定义
│   │   │   ├── knowledge_index_pipeline/  # 🔑 知识索引管道
│   │   │   │   ├── orchestration.go       # DAG 编排
│   │   │   │   ├── loader.go              # 文件加载器
│   │   │   │   ├── transformer.go         # Markdown 分块
│   │   │   │   ├── embedding.go           # 向量化
│   │   │   │   └── indexer.go             # Milvus 索引
│   │   │   └── plan_execute_replan/   # 🔑 Plan-Execute-Replan Agent
│   │   │       ├── plan_execute_replan.go  # 编排入口
│   │   │       ├── planner.go              # 计划器
│   │   │       ├── executor.go             # 执行器
│   │   │       └── replan.go               # 重规划器
│   │   ├── cmd/                  # 各子命令入口
│   │   │   ├── chat_cmd/         # 对话服务启动
│   │   │   ├── knowledge_cmd/    # 知识库索引构建
│   │   │   ├── ai_ops_cmd/       # AIOps 模式
│   │   │   ├── llm_tool_cmd/     # LLM 工具调试
│   │   │   └── recall_cmd/       # 召回测试
│   │   ├── tools/                # 🔑 工具实现
│   │   ├── embedder/             # Embedding 组件封装
│   │   ├── indexer/              # Indexer 组件封装
│   │   ├── loader/               # Loader 组件封装
│   │   ├── retriever/            # Retriever 组件封装
│   │   └── models/               # LLM 模型封装（OpenAI 兼容）
│   ├── controller/chat/          # HTTP 控制器
│   ├── logic/                    # 业务逻辑层
│   │   ├── chat/                 # 对话逻辑
│   │   └── sse/                  # SSE 推送逻辑
│   └── consts/                   # 常量定义
├── utility/                      # 工具包
│   ├── client/                   # SSE 客户端管理
│   ├── mem/                      # 对话记忆管理
│   ├── log_call_back/            # Eino 回调日志
│   ├── middleware/                # HTTP 中间件
│   └── common/                   # 通用工具
├── SuperBizAgentFrontend/        # 前端对话界面
│   ├── index.html
│   ├── app.js                    # SSE 流式对话逻辑
│   └── styles.css
├── manifest/
│   ├── config/config.yaml        # 应用配置
│   └── docker/                   # Docker 部署文件
│       ├── Dockerfile
│       ├── docker-compose.yml    # Milvus + etcd + MinIO + Attu
│       └── docker.sh
├── hack/                         # 开发辅助脚本
└── docs/                         # 文档
```

---

## 🚀 快速开始

### 前置依赖

- Go 1.21+
- Docker & Docker Compose
- Milvus 2.5+（向量数据库）
- LLM API Key（支持 OpenAI 兼容协议，默认使用火山引擎 DeepSeek）

### 1. 启动 Milvus 向量数据库

```bash
cd manifest/docker
docker compose up -d
```

这将启动以下服务：

| 服务 | 端口 | 说明 |
|------|------|------|
| Milvus Standalone | 19530 | 向量数据库 |
| etcd | 2379 | Milvus 元数据存储 |
| MinIO | 9000/9001 | Milvus 对象存储 |
| Attu | 8000 | Milvus 可视化管理 |

### 2. 配置应用

编辑 `manifest/config/config.yaml`：

```yaml
# LLM 配置（支持 OpenAI 兼容协议）
ds_think_chat_model:
  api_key: "your-api-key"
  base_url: "https://ark.cn-beijing.volces.com/api/v3"
  model: "deepseek-v3-1-terminus"

ds_quick_chat_model:
  api_key: "your-api-key"
  base_url: "https://ark.cn-beijing.volces.com/api/v3"
  model: "deepseek-v3-1-terminus"

# Embedding 模型配置
doubao_embedding_model:
  api_key: "your-api-key"
  base_url: "https://dashscope.aliyuncs.com/compatible-mode/v1"
  model: "text-embedding-v4"

# 知识库文档目录
file_dir: "/path/to/your/docs"
```

### 3. 构建知识库索引

```bash
go run internal/ai/cmd/knowledge_cmd/main.go
```

将 `internal/ai/cmd/knowledge_cmd/docs/` 目录下的文档加载、分块、向量化并写入 Milvus。

### 4. 启动对话服务

```bash
go run internal/ai/cmd/chat_cmd/main.go
```

服务默认监听 `:8000`，访问 `http://localhost:8000/swagger` 查看 API 文档。

### 5. 启动前端

```bash
cd SuperBizAgentFrontend
python3 -m http.server 8080
```

访问 `http://localhost:8080` 即可使用对话界面。

---

## 🔑 核心设计

### Chat Pipeline — DAG 编排

基于 Eino `compose.Graph` 构建 DAG，节点间通过数据流自动触发：

```
START ──→ InputToRag ──→ MilvusRetriever ──→ ChatTemplate ──→ ReActAgent ──→ END
  │                                         ↑
  └──────────→ InputToChat ─────────────────┘
```

- `AllPredecessor` 触发模式：ChatTemplate 需等待 RAG 检索结果和用户输入两条边都到达后才执行
- RAG 检索结果通过 `outputKey("documents")` 注入模板变量

### Plan-Execute-Replan — 迭代式任务执行

基于 Eino ADK 的 `planexecute` 预构建组件：

```
User Query → Planner（生成步骤列表）
              ↓
           Executor（逐步执行）
              ↓
           Replanner（根据执行结果调整计划）
              ↓
           迭代直到完成（最多 20 轮）
```

### Knowledge Index Pipeline — 文档向量化

```
FileLoader → MarkdownSplitter → MilvusIndexer
```

支持 PDF、TXT、MD、CSV、DOC/DOCX 等格式的文档加载与索引。

---

## 🛠️ 技术栈

| 类别 | 技术 |
|------|------|
| 语言 | Go |
| Web 框架 | [GoFrame](https://goframe.org/) |
| Agent 框架 | [CloudWeGo Eino](https://github.com/cloudwego/eino) / [Eino ADK](https://github.com/cloudwego/eino-adk) |
| 向量数据库 | [Milvus](https://milvus.io/) 2.5 |
| LLM | DeepSeek（火山引擎） / OpenAI 兼容协议 |
| Embedding | 阿里百炼 text-embedding-v4 |
| 日志检索 | 腾讯云 CLS（MCP 协议） |
| 监控 | Prometheus HTTP API |
| 数据库 | MySQL（GORM） |
| 对象存储 | MinIO |
| 容器化 | Docker / Docker Compose |
| 前端 | 原生 HTML + JS + CSS（SSE） |

---

## 📌 扩展指南

### 添加新工具

1. 在 `internal/ai/tools/` 下创建新文件，实现 `tool.InvokableTool` 接口
2. 使用 `utils.InferOptionableTool` 从函数签名自动推断 JSON Schema
3. 在 `chat_pipeline/tools_node.go` 中注册到 ReAct Agent

### 添加新 Pipeline

1. 在 `internal/ai/agent/` 下创建新目录
2. 使用 `compose.NewGraph` 构建 DAG
3. 在 `internal/ai/cmd/` 下添加对应的启动命令

### 更换 LLM / Embedding 模型

修改 `manifest/config/config.yaml` 中的 `base_url` 和 `model` 字段，只要兼容 OpenAI API 协议即可无缝切换。

---

## 📄 License

[MIT License](LICENSE)
