# Code Agent

基于 LangGraph + 通义千问（Qwen）的智能编码助手示例项目。

## 功能

- **单 Agent 模式** — `code_agent.py`：ReAct 架构，集成多工具调用
- **多 Agent 协作** — `langgraph_code_agent.py`：Supervisor 协调多个子 Agent
- **工作流模式** — `langgraph_workflow.py`：预定义工作流执行
- **对话模式** — `agent_chat.py`、`model_chat.py`：直接对话交互

## 内置工具

| 工具 | 说明 |
|------|------|
| Shell 执行 | 本地命令执行 |
| 文件操作 | 读写、编辑、保存 |
| 浏览器 | 网页自动化操作 |
| MySQL | 数据库查询与管理 |
| 终端 | 交互式终端模拟 |
| VM | 虚拟机环境控制 |
| RAG | 基于百炼的检索增强生成 |

## 快速开始

```bash
# 安装依赖
pip install langchain langgraph langchain-openai

# 设置 API Key（通义千问 / 百炼）
export BAILIAN_API_KEY=your_api_key_here

# 运行单 Agent 模式
python agent/code_agent.py

# 运行多 Agent 模式
python agent/langgraph_code_agent.py

# 运行对话模式
python agent/agent_chat.py
```

## 项目结构

```
code_agent/
├── agent/              # 各 Agent 实现入口
│   ├── code_agent.py           # 单 Agent ReAct
│   ├── langgraph_code_agent.py # 多 Agent Supervisor
│   ├── langgraph_workflow.py   # 工作流
│   ├── agent_chat.py           # Agent 对话
│   └── model_chat.py           # 模型直对话
├── tools/              # 工具实现
├── mcp/                # MCP 协议工具
├── model/              # LLM 配置（Qwen）
├── prompts/            # 提示词模板
├── rag/                # RAG 检索
└── utils/              # 工具函数
```

## 环境变量

| 变量 | 说明 |
|------|------|
| `BAILIAN_API_KEY` | 阿里云百炼/通义千问 API Key |

## 技术栈

- **框架**: LangChain + LangGraph
- **模型**: 通义千问 Qwen (qwen3-coder-plus)
- **RAG**: 阿里云百炼 Bailian
- **工具协议**: MCP (Model Context Protocol)
