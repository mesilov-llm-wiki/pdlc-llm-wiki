---
type: Source
sources:
  - resource: "https://docs.openviking.ai/agents/en/mcp.md"
x-llmwiki-retrieved: "2026-12-25"
---
# OpenViking: инструкция по подключению MCP

Контекст: страница документации OpenViking в формате Markdown. Текст обращён
к агенту, который настраивает подключение. Агент этой wiki скачал страницу
напрямую 2026-12-25 и ничего по ней не устанавливал.

## Материал

Выдержки, дословно:

> Install or update OpenViking MCP for the current Agent, and install the latest official skills.

> ```json
> {
>   "mcpServers": {
>     "ov-mcp-server": {
>       "url": "{{OPENVIKING_BASE_URL}}/mcp",
>       "headers": {
>         "Authorization": "Bearer {{OPENVIKING_API_KEY}}"
>       }
>     }
>   }
> }
> ```

> Get all the latest skill packages from https://github.com/volcengine/OpenViking/tree/main/agent-plugins/skills and install or update them in the location supported by the client.

> After reloading, confirm that MCP tools are listed, then call OpenViking's read-only `list` tool to verify access to your account's directories.

## Ограничения

Это выдержка, а не полный снимок страницы. Дата изменения страницы не получена.
Описание — заявление авторов; подключение агент не проверял.
