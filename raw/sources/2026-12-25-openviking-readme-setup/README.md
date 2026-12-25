---
type: Source
sources:
  - resource: "https://github.com/volcengine/OpenViking"
x-llmwiki-retrieved: "2026-12-24"
---
# volcengine/OpenViking: README о развёртывании сервера и подключении агентов

Контекст: файл `README.md` репозитория GitHub `volcengine/OpenViking`. Получен через
GitHub API 2026-12-24; ветка `main`, commit `4b055ff677584f8b22b7b7aa5f7912cd075f7824`.
Это вторая выдержка из того же файла. Первая сохранена в единице
`2026-12-24-openviking`; агент выбрал новые фрагменты 2026-12-25.

## Материал

Выдержки, дословно; разметка ссылок убрана:

> Deploying your own needs uv, Python 3.10+ and a model provider with an embedding model and a VLM.

> `init` writes `~/.openviking/ov.conf` and supports Volcengine, OpenAI, Codex OAuth, Kimi, GLM and local Ollama; see the configuration guide.

> Every run below uses the same agent (Hermes Agent 0.21.0), the same model (GPT 5.6 Luna) and the official grader; only the memory layer changes.

В таблице интеграций README для DeepSeek Harness указан способ «Plugin + MCP»
и ссылка `https://docs.openviking.ai/en/agents/dsh`.

## Ограничения

Это выдержка, а не полный снимок файла. Результаты DolphinBench в README —
заявление авторов OpenViking; агент их не проверял.
