---
type: Source
sources:
  - resource: "https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/features/memory-providers.md"
x-llmwiki-retrieved: "2026-12-24"
---
# Hermes Agent: документация «Memory Providers»

Контекст: Файл документации из репозитория `NousResearch/hermes-agent`, путь `apps/docs/content/en/user-guide/features/memory-providers.md`. Получен через GitHub API 2026-12-24; ветка по умолчанию, commit `062877be89ea5c029e2e4eda592b28aa876ded00`.

## Материал

Выдержки, дословно:

> External memory provider plugins give the agent persistent, cross-session knowledge beyond the built-in MEMORY.md and USER.md.

> Only **one** external provider can be active at a time — the built-in memory is always active alongside it.

> | **OpenViking** (plugin catalog) | Self-hosted | Free | 6 | `hermes plugins install openviking` + server | Filesystem hierarchy + tiered loading |

> ByteRover and RetainDB used to ship inside Hermes. They now install from the plugin catalog as

> **not supported**, and likely not maintained going forward.

Провайдеры, перечисленные в таблице «Provider Comparison»: Honcho, OpenViking, Mem0, Hindsight, Holographic, Supermemory, ByteRover, RetainDB, Memori.

## Ограничения

Это выдержка, а не полный снимок файла; фрагменты выбрал агент.
