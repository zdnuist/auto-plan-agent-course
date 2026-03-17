# 04-主流 Agent 框架对比

> 了解业界主流 Agent 框架的特点、适用场景与选型建议。

---

## 📊 框架总览

| 框架 | 开发方 | 语言 | 定位 | 成熟度 |
|------|--------|------|------|--------|
| **OpenClaw** | OpenClaw 社区 | TypeScript | 自托管网关 | ⭐⭐⭐⭐ |
| **LangGraph** | LangChain | Python | 状态图编排 | ⭐⭐⭐⭐⭐ |
| **AutoGen** | Microsoft | Python | 多 Agent 协作 | ⭐⭐⭐⭐ |
| **Claude Agent SDK** | Anthropic | TypeScript/Python | 官方 Agent SDK | ⭐⭐⭐⭐ |
| **OpenAI Codex** | OpenAI | TypeScript/Python | 编码专用 Agent | ⭐⭐⭐⭐⭐ |

---

## 1️⃣ OpenClaw

**官网**：https://docs.openclaw.ai

**定位**：自托管 AI Agent 网关，连接消息渠道与 AI 能力

### 核心特性

| 特性 | 说明 |
|------|------|
| **多通道接入** | WhatsApp、Telegram、Discord、iMessage 等 |
| **自托管** | 数据本地存储，完全可控 |
| **Skill 系统** | 可扩展的工具/能力模块 |
| **会话管理** | 隔离会话、长期记忆 |
| **多 Agent 路由** | 按渠道/用户路由到不同 Agent |

### 架构概览

```
┌─────────────────────────────────────────────────────────┐
│                    OpenClaw Gateway                      │
├─────────────────────────────────────────────────────────┤
│  Channels        │  Gateway        │  Agent Runtime    │
│  - WhatsApp      │  - 会话管理     │  - Pi Agent       │
│  - Telegram      │  - 路由分发     │  - 工具调用       │
│  - Discord       │  - 安全控制     │  - 记忆管理       │
│  - iMessage      │  - 日志监控     │  - Skill 执行     │
└─────────────────────────────────────────────────────────┘
```

### 适用场景

✅ **推荐使用**：
- 需要多消息渠道统一接入
- 对数据隐私有严格要求（自托管）
- 个人/小团队 AI 助理
- 需要快速部署的生产环境

❌ **不推荐**：
- 复杂的多 Agent 协作场景
- 需要精细控制 Agent 状态流转

### 快速开始

```bash
# 安装
npm install -g openclaw@latest

# 引导式配置
openclaw onboard --install-daemon

# 启动网关
openclaw gateway --port 18789
```

---

## 2️⃣ LangGraph

**官网**：https://docs.langchain.com/oss/python/langgraph/overview

**定位**：低级别 Agent 编排框架，专注状态图与工作流

### 核心特性

| 特性 | 说明 |
|------|------|
| **状态图模型** | 基于图的状态机，清晰可控 |
| **持久化执行** | 支持长时间运行、断点恢复 |
| **人在回路** | 支持人工审批与干预 |
| **流式输出** | 实时反馈执行进度 |
| **LangSmith 集成** | 完整的可观测性与评估 |

### 架构概览

```python
from langgraph.graph import StateGraph, MessagesState, START, END

def node_a(state: MessagesState):
    return {"messages": [{"role": "ai", "content": "Hello"}]}

graph = StateGraph(MessagesState)
graph.add_node(node_a)
graph.add_edge(START, "node_a")
graph.add_edge("node_a", END)
compiled = graph.compile()
```

### 适用场景

✅ **推荐使用**：
- 需要精确控制状态流转
- 复杂的多步骤工作流
- 需要人工审批的场景
- 生产级可靠性的要求

❌ **不推荐**：
- 简单对话场景（过度设计）
- 快速原型验证（学习曲线较陡）

### 快速开始

```bash
pip install langgraph
```

```python
from langgraph.graph import StateGraph, MessagesState, START, END

def mock_llm(state: MessagesState):
    return {"messages": [{"role": "ai", "content": "hello world"}]}

graph = StateGraph(MessagesState)
graph.add_node(mock_llm)
graph.add_edge(START, "mock_llm")
graph.add_edge("mock_llm", END)
graph = graph.compile()

result = graph.invoke({"messages": [{"role": "user", "content": "hi!"}]})
```

---

## 3️⃣ AutoGen

**官网**：https://microsoft.github.io/autogen/

**定位**：多 Agent 协作框架，模拟团队工作

### 核心特性

| 特性 | 说明 |
|------|------|
| **多 Agent 对话** | Agent 之间可相互通信协作 |
| **角色定义** | 可定义不同角色的 Agent（ coder、reviewer 等） |
| **自动协作** | Agent 自主协商完成任务 |
| **人机协作** | 人类可作为 Agent 参与对话 |

### 架构概览

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Coder     │◄──►│  Reviewer   │◄──►│   Manager   │
│   Agent     │    │   Agent     │    │   Agent     │
└─────────────┘    └─────────────┘    └─────────────┘
        ▲                  ▲                  ▲
        └──────────────────┼──────────────────┘
                           │
                    ┌─────────────┐
                    │   Human     │
                    │   (可选)    │
                    └─────────────┘
```

### 适用场景

✅ **推荐使用**：
- 复杂项目需要多角色协作
- 模拟专家团队决策
- 代码生成 + 审查流程
- 研究与分析任务

❌ **不推荐**：
- 简单单任务场景
- 对延迟敏感的应用

---

## 4️⃣ Claude Agent SDK

**官网**：https://platform.claude.com/docs/en/agent-sdk/overview

**定位**：Anthropic 官方 Agent 开发框架

### 核心特性

| 特性 | 说明 |
|------|------|
| **原生集成** | 与 Claude 模型深度优化 |
| **子 Agent 支持** | 支持 explorer、worker 等默认子 Agent |
| **自定义 Agent** | 可定义专用 Agent 配置 |
| **工具生态** | 丰富的预构建工具库 |

### 适用场景

✅ **推荐使用**：
- 以 Claude 为主要模型
- 需要官方支持与最佳实践
- 编码与文档任务

---

## 5️⃣ OpenAI Codex

**官网**：https://developers.openai.com/codex/

**定位**：OpenAI 官方编码专用 Agent

### 核心特性

| 特性 | 说明 |
|------|------|
| **编码优化** | 针对代码任务深度优化 |
| **子 Agent 系统** | explorer、worker、default 等 |
| **自定义 Agent** | TOML 配置文件定义 |
| **并行执行** | 支持大规模并行任务 |

### 适用场景

✅ **推荐使用**：
- 代码分析与生成
- 代码库探索与重构
- 批量代码处理任务

---

## 📋 选型决策树

```
开始
 │
 ├─ 需要多消息渠道接入？
 │   └─ 是 → OpenClaw
 │
 ├─ 需要精确控制状态流转？
 │   └─ 是 → LangGraph
 │
 ├─ 需要多 Agent 协作？
 │   └─ 是 → AutoGen
 │
 ├─ 主要使用 Claude 模型？
 │   └─ 是 → Claude Agent SDK
 │
 ├─ 主要是编码任务？
 │   └─ 是 → OpenAI Codex
 │
 └─ 都不符合 → 评估具体需求或组合使用
```

---

## 🔄 框架组合使用

实际项目中经常组合多个框架：

```
┌─────────────────────────────────────────────────────────┐
│                    组合架构示例                          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  OpenClaw Gateway（渠道接入 + 路由）                     │
│       │                                                 │
│       ▼                                                 │
│  LangGraph（状态编排 + 人在回路）                        │
│       │                                                 │
│       ▼                                                 │
│  AutoGen（多 Agent 协作执行）                            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 📖 延伸阅读

### 官方文档

- OpenClaw: https://docs.openclaw.ai
- LangGraph: https://docs.langchain.com/oss/python/langgraph/overview
- AutoGen: https://microsoft.github.io/autogen/
- Claude Agent SDK: https://platform.claude.com/docs/en/agent-sdk/overview
- OpenAI Codex: https://developers.openai.com/codex/

### 技术博客

- Simon Willison - Use subagents and custom agents in Codex
- LangChain Blog - The Anatomy of an Agent Harness
- Chip Huyen - Agents

---

## ✅ 理解检查

- [ ] 能描述每个框架的核心定位
- [ ] 能根据场景选择合适的框架
- [ ] 理解框架组合使用的价值
- [ ] 完成至少一个框架的快速开始实践

---

**下一步**：[05-大模型基础.md](./05-大模型基础.md)
