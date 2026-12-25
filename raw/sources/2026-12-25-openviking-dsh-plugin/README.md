---
type: Source
sources:
  - resource: "https://github.com/volcengine/OpenViking/tree/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin"
  - resource: "https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/docs/en/agents/dsh.md"
  - resource: "https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/memory-plugin-shared/installer/hosts/dsh.mjs"
  - resource: "https://www.npmjs.com/package/@openviking/dsh-memory-plugin"
x-llmwiki-retrieved: "2026-12-25"
---
# Плагин OpenViking для DeepSeek Harness: код и документация

Контекст: репозиторий `volcengine/OpenViking`, commit
`bd001fc84791bf01958df7ca9d84850c6050e373` от 2026-12-25. Каталог
`examples/dsh-memory-plugin`, tree `8751220785bbec2bcdfd7ebcf3be182d3822e8b1`;
последний commit каталога — `f0b6cdcd98` от 2026-12-24. Руководство
`docs/en/agents/dsh.md`, blob `bc242b94c1b24528c13bf469c9dad4a4c82fb1ce`. Версия
пакета в `package.json` и в npm (`latest`) — 1.0.13.

## Материал

Выжимка агента по прочитанному коду, README и руководству, не дословный снимок.

### Пакет

- [`package.json`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/package.json): лицензия Apache-2.0,
  раздел `dsh.bundle.patch` указывает на `cordis.patch.yml`, npm-зависимостей времени
  работы нет. Peer-зависимости `@deepseek-ai/dsh-llm`, `dsh-mcp-client`
  и `dsh-skill-filesystem` в диапазоне `>=0.1.7-rc.2 <1.0.0-0`.
- [`cordis.patch.yml`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/cordis.patch.yml) добавляет одну
  запись `openviking-memory-runtime`.
- `shared/` и `skills/` в git не хранятся: их создаёт `sync.mjs` при сборке.

### Модули

| Модуль | Что делает |
| --- | --- |
| [`index.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/index.mjs) | Подписки на события DSH, политика сессий, запуск стадий, служба `openvikingMemory` |
| [`host.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/host.mjs) | Соответствие событий DSH стадиям, чтение события, сборка сообщения |
| [`decode.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/decode.mjs) | Разбор событий сессии в сообщения, отсев служебных сообщений |
| [`config.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/config.mjs) | Сборка настроек; имя MCP-сервера `openviking` |
| [`policy.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/policy.mjs) | Режимы `normal`, `read-only`, `off` и список запрещённых инструментов |
| [`mcp.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/mcp.mjs), [`mcp-env.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/mcp-env.mjs) | Подключение MCP-клиента DSH к прокси, передача соединения через окружение |
| [`servers/mcp-proxy.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/servers/mcp-proxy.mjs) | Отдельный процесс: stdio со стороны DSH, HTTP со стороны сервера |
| [`skills.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/skills.mjs) | Свой поставщик навыков на уровне хоста |
| [`uri-guard.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/uri-guard.mjs) | Проверка адресов `viking://` в вызовах инструментов |
| [`compressor.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/compressor.mjs) | Сжатие найденного моделью DSH, по умолчанию выключено |
| [`session-id.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/session-id.mjs) | Имя сессии `dsh-<id>` и цепочка родительских сессий |

### Обоснования из README плагина

- Контекст идёт сообщением, а не системным промптом. Пресет DSH с полной персоной
  (`complete: true`, например `minimal`) отбрасывает другие части промпта.
- Прокси нужен, потому что прямое подключение клиента DSH к `/mcp` зависало:
  после открытия потока SSE ответы на POST не приходили.
- DSH удаляет из окружения дочерних процессов имена, похожие на учётные данные.
  Поэтому плагин передаёт прокси готовое соединение явно.
- Прокси один на профиль. Личность вызовов MCP общая для процесса, инструмент
  `remember` пишет не в текущую сессию `dsh-<id>`.
- Проверенные авторами версии DSH: от `0.1.7-rc.2` до `0.2.1-rc.3`. Сборки DSH
  Desktop авторы проверяют вручную.

### Руководство пользователя

- Установка: общий установщик или `dsh plugin --profile web add @openviking/dsh-memory-plugin`.
- Для DSH Desktop есть отдельный профиль `desktop`.
- Если агент занят при старте, начальный контекст, по словам руководства, уходит
  со следующим шагом.

## Ограничения

Плагин не запускали, тесты репозитория не выполняли. Поведение самого DSH описано
со стороны плагина: код DSH не читали. README ссылается на руководство по старому
пути `docs/en/agent-integrations/17-dsh.md`, в этом commit его нет.
