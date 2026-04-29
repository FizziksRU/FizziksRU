## Junior AI Engineer

Мне 20, учусь в Самарском государственном техническом университете. Последние три месяца строю AI-системы — RAG, агентов, MCP-инструменты — самостоятельно, в режиме pet-проектов.

Что собрал за это время? RAG-бот по технической документации нефтегазовой отрасли, мульти-агентную систему для генерации и ревью кода, автоматический канал аналитики по рынку Brent. Каждый день работаю с Claude (Anthropic), Gemini (Google), GPT (OpenAI), n8n, Qdrant, MCP, Python.

Ищу первую коммерческую работу. Junior AI Engineer или Automation Specialist.

---

### 🛠️ Стек

**AI / LLM:** Claude, Gemini, GPT-5, Qwen3, MiniMax, MCP (Model Context Protocol), RAG, Anthropic SDK
**Python:** 3.13, FastMCP, httpx, pandas, matplotlib, Flask, Pydantic
**Vector DB:** Qdrant Cloud (cosine, эмбеддинги размерности 4096)
**Автоматизация:** n8n, Telegram Bot API, Google Sheets API
**Паттерны:** Evaluator-optimizer, iterative refinement, model cascade, multi-agent orchestration, LLM-as-judge
**Инструменты:** Claude Code, Claude Desktop, NotebookLM, polza.ai, PythonAnywhere

---

### 🚀 Проекты

#### [oilgas-rag-mcp](https://github.com/FizziksRU/oilgas-rag-mcp) — кастомный MCP-сервер
MCP-сервер на Python (FastMCP), оборачивающий Qdrant-базу по нефтегазовой документации. Подключается к Claude Desktop через stdio. Внутри: production-уровень обработки ошибок, конфиг через переменные окружения, fail-fast валидация на старте.

`Python` `MCP` `FastMCP` `Qdrant` `RAG`

#### [n8n-ai-projects](https://github.com/FizziksRU/n8n-ai-projects) — три production-workflow на n8n

- **rag-bot.** Telegram-бот для семантического поиска по PDF-документации. Двухуровневая LLM-архитектура: GPT-5-mini как оркестратор, Gemini синтезирует ответ. Top-8 cosine retrieval. Отдельная история, как ловил OOM в проде на больших файлах.
- **multi-agent-coder.** Система генерации кода по паттерну evaluator-optimizer с iterative refinement из «Building Effective Agents» от Anthropic. Три связанных workflow, model diversity (MiniMax → MiniMax → Haiku), LLM-as-judge выносит финальный вердикт.
- **oil-market-digest.** Почасовой Telegram-канал с аналитикой по Brent. Свой Flask-бэкенд на pandas и matplotlib. Двухуровневый LLM-пайплайн со структурированным шестишаговым промптом аналитика. Observability через Google Sheets — логирование каждого запуска.

`n8n` `Multi-agent` `RAG` `Flask` `pandas` `matplotlib`

---

### 📈 Что изучаю прямо сейчас

- **Pydantic structured output** + function calling. Production-альтернатива парсингу через delimiters, к которой я хочу прийти.
- **LangGraph** — нормальные state machines вместо костылей в n8n.
- **Eval pipelines** для LLM-систем. Recall, faithfulness, LLM-as-judge метрики. Без них улучшать систему — это улучшать вслепую.
- Глубокое погружение в паттерны из «Building Effective Agents» Anthropic.

---

### 📫 Контакты

- Telegram: [@FizziksRU](https://t.me/FizziksRU)
- Email: maks7.3.miheev@gmail.com
- Локация: Самара. Готов работать удалённо.

> Открыт к предложениям на Junior AI Engineer / Automation Specialist.
