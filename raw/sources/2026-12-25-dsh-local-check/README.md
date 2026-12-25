---
type: Source
sources:
  - resource: "Наблюдение агента на компьютере пользователя mesilov 2026-12-25: вывод команд dsh; другой записи нет"
x-llmwiki-retrieved: "2026-12-25"
---
# DeepSeek Harness на компьютере пользователя: проверка агента

Контекст: агент запустил команды `dsh` на компьютере пользователя `mesilov`
2026-12-25, чтобы проверить условия для бенчмарка. Модель при этом не вызывалась.
Локальные пути, ключи и остальная часть настроек профиля в единицу не включены.

## Материал

Вывод `dsh --version`:

> 0.3.0-rc.4

Выдержки из `dsh --help` и `dsh --profile headless --help`, дословно:

> dsh: boot a DeepSeek Harness profile — an ordered stack of plugin-bundle patch
> layers under your own overrides.

> --patch <path>                 extra patch-list overlay applied after the
>                                profile layer (repeatable)

> --dump-config                  print the composed profile tree and exit

> --json                      write newline-delimited run events to stdout
>                             instead of the final message

Выдержки из `dsh headless --dump-config`:

> - id: agent-default-model
>   name: '@deepseek-ai/dsh-agent-default-model'
>   config:
>     provider: zai
>     model: glm-5.4

> - id: tool-web
>   name: '@deepseek-ai/dsh-tool-web'
>   config:
>     fetch: true
>     searchTimeoutMs: 60000

В том же выводе есть записи с идентификаторами `skill`, `skill-filesystem`,
`tool-skill`, `web-search-deepseek` и `mcp-resources`. Поставщика `zai` и модель
`glm-5.4` задаёт пользовательское наложение на профиль `headless`.

В каталоге установки `dsh` есть пакет `@deepseek-ai/dsh-mcp-client`. Выдержка
из README пакета `@deepseek-ai/dsh-mcp-resources`, дословно; разметка ссылки убрана:

> Shipped profiles that run model turns already mount this package once. Configure only the MCP client entries for the servers you need.

## Ограничения

Это наблюдение одной машины в один день. Подключение MCP-сервера и запуск
навыка в `dsh` агент не пробовал. Профиль `headless` на этой машине используется
и для других задач пользователя.
