# Deep Research

这是一个基于 LangGraph 和 Deep Agents 的深度研究智能体学习实验。项目探索如何把一个问题拆成多个子任务，委派给研究子智能体，再根据搜索结果整理报告。

主智能体和研究子智能体都可以调用智谱网络搜索和反思工具。文件工具以 `agent_workspace/` 为工作目录。仓库里的 [RAG 与微调对比报告](agent_workspace/RAG_vs_Fine-tuning_Report.md) 是智能体生成的示例，用来展示报告结构和引用形式。阅读时请回查原始资料，文中结论未经独立验证。

## 本地启动

需要 Python 3.12 或更高版本和 `uv`。克隆仓库后，在项目根目录同步依赖。默认的开发依赖包含 LangGraph CLI。

```bash
git clone https://github.com/Hzwuu/deep-research.git
cd deep-research
uv sync --locked
```

参照 [`.env.example`](.env.example)，在仓库根目录新建 UTF-8 无 BOM 的 `.env` 文件。已有配置时只补齐缺失项。

| 变量 | 用途 |
| --- | --- |
| `ALIBABA_API_KEY` | 模型服务的访问密钥 |
| `ALIBABA_BASE_URL` | 对应的 OpenAI 兼容接口地址 |
| `ZHIPU_API_KEY` | 智谱网络搜索的访问密钥 |

当前 [模型配置](src/agent/my_llm.py) 指定了 `glm-5.2`。请先确认模型服务支持这个名称、账号具有调用权限。模型推理和网络搜索都依赖外部服务，可能产生费用。请勿提交 `.env`，也不要在研究问题中输入敏感信息。

```bash
uv run langgraph dev --no-reload
```

启动后，按终端提示打开 Studio，选择 `agent`。可以输入“比较关键词检索和向量检索的适用场景，并附上来源”，观察任务分配、搜索和汇总过程。如需保存报告，请在请求中指定新的文件名，避免覆盖已有示例。

## 源码入口

- [`langgraph.json`](langgraph.json) 将图 `agent` 指向 [`my_agent.py`](src/agent/my_agent.py) 中的智能体实例。
- [`my_tools.py`](src/agent/my_tools.py) 定义网络搜索和反思工具。
- [`prompt.py`](src/agent/prompt.py) 定义研究步骤、子任务分配和报告撰写要求。
