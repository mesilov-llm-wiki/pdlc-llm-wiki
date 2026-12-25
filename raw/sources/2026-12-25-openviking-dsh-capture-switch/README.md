---
type: Source
sources:
  - resource: "https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/README.md"
  - resource: "https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/index.mjs"
  - resource: "https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/policy.mjs"
  - resource: "https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/config-schema.mjs"
  - resource: "https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/capture-utils.mjs"
  - resource: "https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/flow/start.mjs"
x-llmwiki-retrieved: "2026-12-25"
---
# Плагин OpenViking для DSH: как отключить запись

Контекст: репозиторий `volcengine/OpenViking`, commit `bd001fc84791bf01958df7ca9d84850c6050e373`
от 2026-12-25, версия плагина 1.0.13. Агент искал ответ на вопрос, можно ли отключить
запись ходов в сессию OpenViking.

## Материал

Из README плагина, дословно:

> `syncTurns: false` stops every new write: no captured messages, no compaction or end commit. Profile injection and recall are unaffected; it defaults to `true`.

Выжимка агента по README и коду:

- [`config-schema.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/config-schema.mjs): параметр
  называется `autoCapture`, `syncTurns` — его второе имя для DSH и pi. Значение
  по умолчанию — `true`, переменная окружения — `OPENVIKING_AUTO_CAPTURE`.
- [`capture-utils.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/capture-utils.mjs): запись выключена,
  если значение `false` имеет хотя бы одно из имён параметра.
- [`flow/start.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/agent-hook-plugin/lib/flow/start.mjs): при выключенной записи
  плагин не отправляет на старте накопленную очередь.
- [`policy.mjs`](https://github.com/volcengine/OpenViking/blob/bd001fc84791bf01958df7ca9d84850c6050e373/examples/dsh-memory-plugin/policy.mjs): режим `read-only` запрещает записи
  сессии и инструменты OpenViking, которые меняют данные, в том числе `remember`.
- README: режим сессии задают другие плагины через службу `openvikingMemory`.
  Методы — `setSessionPolicy()` и `registerPolicyResolver(fn)`. Режим по умолчанию —
  `normal`. Параметра настройки для режима агент в схеме не нашёл.
- README: инструмент `remember` сохраняет данные в свою короткую сессию на сервере.
  Проверки параметра `syncTurns` для инструментов MCP агент в коде не нашёл.
- README: `mcpEnabled: false` убирает инструменты MCP и навыки. Поиск остаётся.

## Ограничения

Плагин не запускали. Код сервера OpenViking и DSH не читали. Поэтому не проверено,
меняет ли сервер свои данные при самом поиске.
