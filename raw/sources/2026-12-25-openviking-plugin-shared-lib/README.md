---
type: Source
sources:
  - resource: "https://github.com/volcengine/OpenViking/tree/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib"
  - resource: "https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/memory-plugin-shared/sync.mjs"
x-llmwiki-retrieved: "2026-12-25"
---
# Общая библиотека плагинов OpenViking

Контекст: репозиторий `volcengine/OpenViking`, commit
`bd001fc84791bf01958df7ca9d84850c6050e373` от 2026-12-25. Каталог
`examples/agent-hook-plugin/lib`, tree `addf5619295835d1e384329469382d26674898c8`.
Плагин DSH получает нужные ему модули в каталог `shared/`.

## Материал

Выжимка агента по прочитанному коду, не дословный снимок.

- [`sync.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/memory-plugin-shared/sync.mjs) копирует в плагин те модули,
  которые он импортирует прямо или через другие модули. Цели: Magpie, `agent-plugins`,
  OpenCode, DSH, pi, OpenClaw и мост Hermes. В DSH также копируются пять навыков:
  `openviking-memory`, `openviking-skills`, `ov-experience-memory`,
  `openviking-rule-search`, `ov-memory-doctor`.
- [`flow/index.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/flow/index.mjs): `runStage` переводит событие хоста в стадию
  и вызывает её обработчик.
- [`flow/start.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/flow/start.mjs): отправка очереди, затем профиль. Для занятого
  агента (`read.defer`) функция возвращает пустой ответ.
- [`flow/pointer.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/flow/pointer.mjs): `deferContext` ставит `profileStale` только
  при сжатии истории.
- [`flow/prompt.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/flow/prompt.mjs): поиск по запросу. Профиль добавляется при
  `profileStale` или у хоста с `profileAt: "firstPrompt"`; модуль DSH его не задаёт.
- [`flow/capture.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/flow/capture.mjs): отправка новых сообщений и сдвиг курсора
  под блокировкой сессии.
- [`flow/commit.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/flow/commit.mjs): фиксация при сжатии истории и в конце сессии.
  В остальное время фиксирует сервер по политике `auto_commit_policy`.
- [`flow/tool.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/flow/tool.mjs), [`uri-guard.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/uri-guard.mjs): запрет или
  замечание для вызова с адресом `viking://`.
- [`recall-core.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/recall-core.mjs): запрос `POST /api/v1/search/search` с
  `mode: "context"`, `purpose: "coding"` и `session_id`.
- [`profile-inject.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/profile-inject.mjs): профиль, списки `preferences`
  и `entities`, каталог навыков.
- [`batch-send.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/batch-send.mjs): `POST /api/v1/sessions/{id}/messages/batch`,
  до 100 сообщений; при ответах 404 и 405 — по одному.
- [`pending-queue.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/pending-queue.mjs): очередь `~/.openviking/pending`. По умолчанию
  3 попытки, срок 7 дней, до 50 записей за один старт.
- [`config-schema.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/config-schema.mjs), значения для DSH: `timeoutMs` 10000,
  `captureToolResults` true, `commitTokenThreshold` 100000, `commitIdleSeconds` 1800,
  `scoreThreshold` 0.35, `recallPeerScope` `all`, `recallCompress` `off`,
  `profileTokenBudget` 10000, `skipSubagentSessions` false.
- [`plugin-config.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/plugin-config.mjs): порядок настроек — окружение,
  `plugin.dsh` в `ovcli.conf`, `plugin` там же, раздел `ov.conf`, значения по умолчанию.
- [`workspace-peer.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/workspace-peer.mjs): peer по умолчанию выводится из
  git — сначала из remote, затем из корня репозитория. Вне git peer не посылается.
- [`mcp-proxy-core.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/mcp-proxy-core.mjs): перевод stdio в HTTP, повторная
  инициализация сессии MCP, предел 16 одновременных запросов.

## Ограничения

Прочитаны стадии потока и части остальных модулей, а не вся библиотека. Код
не запускали. Сервер OpenViking не изучали: его ответы описаны со стороны клиента.
