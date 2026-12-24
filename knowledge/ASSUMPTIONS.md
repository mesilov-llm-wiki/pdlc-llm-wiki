---
type: Page
title: Предположения
description: Неподтверждённые выводы проекта с основанием, уверенностью и условием проверки.
sources:
  - id: product-goals
    resource: /raw/sources/2026-12-24-product-goals/README.md
  - id: tencentdb-agent-memory
    resource: /raw/sources/2026-12-24-tencentdb-agent-memory/README.md
  - id: openviking
    resource: /raw/sources/2026-12-24-openviking/README.md
  - id: hermes-memory-providers
    resource: /raw/sources/2026-12-24-hermes-memory-providers/README.md
generated:
  by: agent:wiki-research
  at: 2026-12-24T05:38:04Z
---
# Предположения

Каждая запись называет основание, уверенность, условие проверки и затронутые
страницы. Запись на этой странице не подтверждает вывод.

## «Гермес» в целях продукта — Hermes Agent

Цель о типовых сценариях называет работу «через Гермес» без пояснения.[^product-goals]
Предположение агента: «Гермес» — агент Hermes Agent.

- Основание: в организации `mesilov-llm-wiki` на GitHub есть репозиторий
  [mesilov-llm-wiki-hermes-agent-plugin](https://github.com/mesilov-llm-wiki/mesilov-llm-wiki-hermes-agent-plugin).
  Его описание на 2026-12-24: «llm-wiki for Hermes agent plugin».
- Уверенность: средняя. Сообщение с целями этот репозиторий не называет.
- Условие проверки: пользователь `mesilov` подтверждает или уточняет значение.
- Затронутые страницы: [продуктовые цели](domains/product-goals.md).

## Ближайшие конкуренты по цели о памяти группы — TencentDB Agent Memory и OpenViking

Предположение агента по исследованию конкурентов от 2026-12-24.

- Основание: оба продукта называют память для команд и разграничение
  доступа.[^tencentdb-agent-memory][^openviking] TencentDB Agent Memory называет
  Hermes среди поддерживаемых агентов.[^tencentdb-agent-memory] OpenViking есть
  в списке провайдеров памяти Hermes Agent.[^hermes-memory-providers]
- Уверенность: низкая. Сравнение сделано по README, продукты в работе
  не проверялись. Сам llm-wiki по тем же признакам не описан.
- Условие проверки: сравнение на одном сценарии группы с проверкой в работе.
- Затронутые страницы: [конкурентное окружение](views/discovery/competitors.md),
  [системы памяти](domains/agent-memory-systems.md).

[^product-goals]: Письменное сообщение пользователя mesilov агенту от 2026-12-24.
[^tencentdb-agent-memory]: README и сведения репозитория `TencentCloud/TencentDB-Agent-Memory` на 2026-12-24.
[^openviking]: README и сведения репозитория `volcengine/OpenViking` на 2026-12-24.
[^hermes-memory-providers]: Документация Hermes Agent «Memory Providers», получена 2026-12-24.
