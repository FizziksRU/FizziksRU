## Junior AI Engineer

20 y.o. student at Samara State Technical University, building production-grade AI systems with a focus on RAG, agents, and MCP.

For the past 3 months I've been independently building AI workflows on the latest stack: RAG bots over technical documentation, multi-agent code review systems, automated market analytics. Working daily with Claude (Anthropic), Gemini (Google), GPT (OpenAI), n8n, Qdrant, MCP, and Python.

Looking for my first commercial role — Junior AI Engineer / Automation Specialist.

---

### 🛠️ Stack

**AI / LLM:** Claude · Gemini · GPT-5 · Qwen3 · MiniMax · MCP (Model Context Protocol) · RAG · Anthropic SDK
**Python:** 3.13 · FastMCP · httpx · pandas · matplotlib · Flask · Pydantic
**Vector DB:** Qdrant Cloud (cosine, 4096-dim embeddings)
**Automation:** n8n · Telegram Bot API · Google Sheets API
**AI Patterns:** Evaluator-optimizer · Iterative refinement · Model cascade · Multi-agent orchestration · LLM-as-judge
**Tools:** Claude Code · Claude Desktop · NotebookLM · polza.ai · PythonAnywhere

---

### 🚀 Featured Projects

#### [oilgas-rag-mcp](https://github.com/FizziksRU/oilgas-rag-mcp) — Custom MCP Server
Python MCP server (FastMCP) wrapping a Qdrant-based RAG knowledge base for oil & gas documentation. Connects to Claude Desktop via stdio. Production-grade error handling, env-based config, fail-fast validation.

`Python` `MCP` `FastMCP` `Qdrant` `RAG`

#### [n8n-ai-projects](https://github.com/FizziksRU/n8n-ai-projects) — Three production n8n workflows

- **rag-bot** — Telegram RAG bot over PDF documentation. Two-tier LLM architecture (GPT-5-mini orchestrator + Gemini synthesizer), top-8 cosine retrieval, OOM debugging in production.
- **multi-agent-coder** — Code generation system implementing the **evaluator-optimizer + iterative refinement** pattern from Anthropic's "Building Effective Agents". Three connected workflows, model diversity (MiniMax → MiniMax → Haiku), LLM-as-judge for verdict.
- **oil-market-digest** — Hourly automated Telegram channel with Brent price analytics. Custom Flask backend (pandas, matplotlib), two-tier LLM pipeline with structured 6-step analyst prompt, observability via Google Sheets.

`n8n` `Multi-agent` `RAG` `Flask` `pandas` `matplotlib`

---

### 📈 Currently Learning

- **Pydantic structured output** + function calling (production-grade alternative to delimiter-based parsing)
- **LangGraph** for proper state machines instead of n8n workarounds
- **Eval pipelines** for LLM systems (recall, faithfulness, LLM-as-judge metrics)
- **Anthropic's "Building Effective Agents"** patterns deep-dive

---

### 📫 Contact

- Telegram: [@FizziksRU](https://t.me/FizziksRU)
- Email: maks7.3.miheev@gmail.com
- Location: Samara, Russia · Open to remote work

> Open for Junior AI Engineer / Automation Specialist roles.
