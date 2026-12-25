---
type: Source
sources:
  - resource: "https://docs.openviking.ai/en/agents/dsh"
x-llmwiki-retrieved: "2026-12-25"
---
# OpenViking: инструкция для DeepSeek Harness

Контекст: страница документации OpenViking «DeepSeek Harness». Агент скачал страницу
напрямую 2026-12-25; сервер вернул заголовок `last-modified: Thu, 24 Dec 2026 16:17:29 GMT`.
Агент ничего по ней не устанавливал.

## Материал

Выдержки, дословно; разметка кода и ссылок убрана:

> The bundle runs inside DSH as a Cordis plugin: it recalls relevant context (memories, resources and skills) for each prompt, captures each turn into an OpenViking session, and gives the model the OpenViking MCP tools and the bundled skills.

> Requirements: DSH 0.1.7-rc.2 or later, and pnpm on PATH for the dsh CLI: dsh plugin add installs plugins with it.

> The installer puts the plugin into the web profile. To use another profile, add --dsh-profile <name> to the install command

> For a local server at http://127.0.0.1:1933 without authentication, skip this.

> Add the bundle to a profile: dsh plugin --profile web add @openviking/dsh-memory-plugin.

> Events: recall at agent/pre-step, capture at session/event, commit at compaction/start and at session/dispose, which has a 3-second budget.

> Tool results are captured by default (captureToolResults: true)

> mcpEnabled: false (in ovcli.conf plugin or plugin.dsh, or in the Cordis patch) mounts neither the MCP tools nor the bundled skills.

> Tools are published as mcp__openviking__* through the shared MCP proxy, which runs once per profile.

## Ограничения

Это выдержка, а не полный снимок страницы. Страница ссылается на справочник
«Capability Reference» с общими настройками подстановки и записи; агент его
не читал. Настройку, которая отключает запись ходов целиком, агент на странице
не нашёл. Описание — заявление авторов; плагин агент не проверял.
