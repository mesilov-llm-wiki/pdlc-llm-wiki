---
type: Page
title: Hermes Agent
description: Память, внешние провайдеры памяти и навык llm-wiki в агенте Hermes Agent от Nous Research по его репозиторию на 2026-12-24.
sources:
  - id: hermes-agent
    resource: /raw/sources/2026-12-24-hermes-agent/README.md
  - id: hermes-memory-providers
    resource: /raw/sources/2026-12-24-hermes-memory-providers/README.md
  - id: hermes-llm-wiki-skill
    resource: /raw/sources/2026-12-24-hermes-llm-wiki-skill/README.md
  - id: sdyckjq
    resource: /raw/sources/2026-12-24-sdyckjq-llm-wiki-skill/README.md
  - id: tencentdb-agent-memory
    resource: /raw/sources/2026-12-24-tencentdb-agent-memory/README.md
generated:
  by: agent:wiki-research
  at: 2026-12-24T05:38:04Z
---
# Hermes Agent

Hermes Agent — открытый ИИ-агент от Nous Research.[^hermes-agent] Страница
описывает то, что относится к памяти и wiki. Сведения взяты из репозитория
агента 2026-12-24 и в работе не проверялись.

Связь слова «Гермес» из [продуктовых целей](product-goals.md) с этим агентом —
[предположение](../ASSUMPTIONS.md), а не факт.

## Агент

- Лицензия по README — MIT. Звёзд на 2026-12-24 — 275808.[^hermes-agent]
- Агент работает в терминале и через один шлюз в Telegram, Discord, Slack,
  WhatsApp и Signal.[^hermes-agent]
- README называет память о предпочтениях, поиск по прошлым разговорам
  и превращение задач в навыки.[^hermes-agent]

## Память

Встроенная память — файлы `MEMORY.md` и `USER.md`. Она активна всегда.[^hermes-memory-providers]

Внешний провайдер памяти ставится плагином. Активным может быть только один
внешний провайдер.[^hermes-memory-providers]

Документация перечисляет девять провайдеров: Honcho, OpenViking, Mem0,
Hindsight, Holographic, Supermemory, ByteRover, RetainDB и Memori.[^hermes-memory-providers]
Плагины ByteRover и RetainDB документация называет неподдерживаемыми.[^hermes-memory-providers]
Шесть из девяти описаны в [системах памяти](agent-memory-systems.md).

## Навык llm-wiki

В репозитории агента есть необязательный навык `llm-wiki` версии 2.2.0 под
MIT.[^hermes-llm-wiki-skill] Навык ведёт базу знаний в связанных файлах Markdown
по подходу Карпати. По умолчанию wiki лежит в каталоге `~/wiki`.[^hermes-llm-wiki-skill]

## Сторонние продукты, которые называют Hermes

- `sdyckjq-lab/llm-wiki-skill` ставится в Hermes по ссылке на репозиторий.[^sdyckjq]
- TencentDB Agent Memory называет Hermes среди поддерживаемых агентов.[^tencentdb-agent-memory]

[^hermes-agent]: README и сведения репозитория `NousResearch/hermes-agent` на 2026-12-24.
[^hermes-memory-providers]: Документация Hermes Agent «Memory Providers», получена 2026-12-24.
[^hermes-llm-wiki-skill]: Файл навыка `llm-wiki` из репозитория `NousResearch/hermes-agent`, получен 2026-12-24.
[^sdyckjq]: README и сведения репозитория `sdyckjq-lab/llm-wiki-skill` на 2026-12-24.
[^tencentdb-agent-memory]: README и сведения репозитория `TencentCloud/TencentDB-Agent-Memory` на 2026-12-24.
