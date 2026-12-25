---
type: Page
title: Системы долговременной памяти агентов
description: Системы долговременной памяти ИИ-агентов на 2026-12-24, включая российские, по README, новостям и статьям — способ хранения, лицензия и работа с командами; в работе не проверялись.
sources:
  - id: tencentdb-agent-memory
    resource: /raw/sources/2026-12-24-tencentdb-agent-memory/README.md
  - id: openviking
    resource: /raw/sources/2026-12-24-openviking/README.md
  - id: mem0
    resource: /raw/sources/2026-12-24-mem0/README.md
  - id: zep
    resource: /raw/sources/2026-12-24-zep/README.md
  - id: graphiti
    resource: /raw/sources/2026-12-24-graphiti/README.md
  - id: letta
    resource: /raw/sources/2026-12-24-letta/README.md
  - id: cognee
    resource: /raw/sources/2026-12-24-cognee/README.md
  - id: supermemory
    resource: /raw/sources/2026-12-24-supermemory/README.md
  - id: hindsight
    resource: /raw/sources/2026-12-24-hindsight/README.md
  - id: mempalace
    resource: /raw/sources/2026-12-24-mempalace/README.md
  - id: honcho
    resource: /raw/sources/2026-12-24-honcho/README.md
  - id: basic-memory
    resource: /raw/sources/2026-12-24-basic-memory/README.md
  - id: memsearch
    resource: /raw/sources/2026-12-24-memsearch/README.md
  - id: byterover
    resource: /raw/sources/2026-12-24-byterover-cli/README.md
  - id: vk-ai-space
    resource: /raw/sources/2026-12-24-vk-ai-space-agent-memory/README.md
  - id: mws
    resource: /raw/sources/2026-12-24-mws-ai-agents-platform-memory/README.md
  - id: mmw
    resource: /raw/sources/2026-12-24-cnews-mmw-agent-memory/README.md
  - id: cloudru
    resource: /raw/sources/2026-12-24-habr-cloudru-agent-memory/README.md
  - id: anti-malware
    resource: /raw/sources/2026-12-24-anti-malware-russian-ai-agents/README.md
generated:
  by: agent:wiki-research
  at: 2026-12-24T05:49:32Z
---
# Системы долговременной памяти агентов

Страница перечисляет системы, которые сохраняют память ИИ-агентов между сессиями.
Сведения взяты из README проектов и GitHub API 2026-12-24. Это заявления
авторов: в работе системы не проверялись. Число звёзд не измеряет использование.
Результаты тестов из README на страницу не перенесены: их публикуют сами авторы.

## Системы для команды или компании

Эти системы прямо называют работу для команды или компании.

### TencentDB Agent Memory

Хаб памяти для команд агентов от Tencent Cloud.[^tencentdb-agent-memory]

- Четыре вида памяти: Chat Memory, Skill, Wiki и CodeGraph. Wiki собирается из
  документов; README ссылается на идею Карпати.[^tencentdb-agent-memory]
- Доступ: `private` — только владелец, `team` — участники команды, `restricted` —
  списки доступа по пользователю, роли или агенту.[^tencentdb-agent-memory]
- Агент подключается через прокси: меняют базовый адрес модели и задают ключ.
  Среди поддерживаемых агентов README называет Hermes.[^tencentdb-agent-memory]
- Лицензия по файлу `LICENSE` — MIT. Звёзд — 31641. Репозиторий создан
  2026-04-07.[^tencentdb-agent-memory]

### OpenViking

База контекста для агентов от команды Volcano Engine.[^openviking] Устройство продукта
и плагина для DSH описано на странице [OpenViking](openviking.md).

- Знания, память и навыки лежат в виртуальной файловой системе `viking://`.
  Память извлекается из сессий в файлы Markdown.[^openviking]
- Сервер поддерживает учётные записи, изоляцию пользователей и списки доступа
  к ресурсам. Списки доступа включают отдельно.[^openviking]
- Volcano Engine предоставляет размещённый сервис с тарифами Personal
  и Enterprise.[^openviking]
- Лицензия — AGPL-3.0. Звёзд — 44036. Репозиторий создан 2026-01-05.[^openviking]
- README сравнивает OpenViking со встроенной памятью Hermes Agent.[^openviking]

### Другие

- **Cognee.** Память в виде графа знаний. README называет сценарий «Company
  Brain»: общая память команды и агентов. Есть размещённый Cognee Cloud.
  Лицензия — Apache-2.0. Звёзд — 34158.[^cognee]
- **Basic Memory.** Знания хранятся в файлах Markdown, агенты подключаются по
  MCP. Тариф Teams даёт общее облачное рабочее пространство. Цены — от $19
  в месяц. Лицензия — AGPL-3.0. Звёзд — 5073.[^basic-memory]
- **Zep.** Размещённый продукт: «enterprise context layer». Репозиторий
  `getzep/zep` содержит только примеры.[^zep] Открытая основа — Graphiti,
  граф знаний с учётом времени: Apache-2.0, звёзд — 33869.[^graphiti]
- **Hindsight.** Открытая система под MIT, звёзд — 76114. Совместную работу
  команды README называет в размещённом Hindsight Cloud.[^hindsight]
- **ByteRover CLI.** Дерево контекста для агентов кода с синхронизацией в облако
  и обменом между участниками. Лицензия — Elastic License 2.0. Звёзд — 4943.
  Последняя отправка кода — 2026-06-25.[^byterover]

## Системы памяти одного агента или пользователя

| Система | Способ хранения по README | Лицензия | Звёзды |
| --- | --- | --- | --- |
| Mem0[^mem0] | Слой памяти: библиотека, свой сервер или облако | Apache-2.0 | 70903 |
| MemPalace[^mempalace] | Дословный текст разговоров и смысловой поиск, локально | MIT | 61124 |
| Supermemory[^supermemory] | Факты и профили пользователей из разговоров | MIT | 32306 |
| Letta[^letta] | Агенты с состоянием; код перенесён в `letta-ai/letta-code` | Apache-2.0 | 25812 |
| Honcho[^honcho] | Модели людей, агентов и групп; облако или свой сервер | AGPL-3.0 | 8596 |
| memsearch[^memsearch] | Файлы Markdown и производный индекс Milvus | MIT | 3104 |

README Mem0 советует свой сервер командам.[^mem0] Средства разграничения доступа
для этих шести систем в выдержках не описаны.

## Российские платформы и системы

Сведения взяты из новостей и статей 2026 года. Это сообщения поставщиков
и изданий; в работе продукты не проверялись.

- **VK AI Space (VK Tech).** Память агентов из четырёх слоёв: сессия,
  пользователь, проект и собственный опыт агента. Данные хранятся в контуре
  компании. Агент видит только то, что вправе видеть сотрудник. Сообщение
  от 23 июля 2026 года.[^vk-ai-space]
- **MWS AI Agents Platform (MWS AI, МТС Web Services).** Долгосрочная память
  о пользователе: агент сохраняет факты и учитывает их в следующих диалогах.
  Заказчик определяет, что разрешено запоминать. Общую память команды новость
  не называет. Сообщение от 17 сентября 2026 года.[^mws]
- **MMW (Managed Memory Workspace).** Отдельный слой памяти для агентов: SQLite,
  графы связей, подключение по MCP. Ставится локально или в российском облаке.
  Разработал один человек — Михаил Сингатуллин. Продукт заявлен в реестр
  Минцифры. Коммерческих контрактов, по словам разработчика, нет. Дата статьи
  не получена.[^mmw]
- **Cloud.ru Evolution AI Agents.** Технический лидер продукта описал подход
  к постоянной памяти агентов. По его словам, в большинстве случаев достаточно
  pgvector. Средства памяти самого продукта статья в выдержке не показывает.[^cloudru]

Обзор Anti-Malware.ru от 23 октября 2026 года называет восемь российских
платформ ИИ-агентов: Яндекс AI Studio, AgentNavigator, GigaCowork, Just AI Agent
Platform, MWS AI Agents Platform, Nodul, Primo Epic и VK AI Space. Память
в описаниях обзора названа только у VK AI Space.[^anti-malware]

## Хранение в Markdown

Basic Memory и memsearch называют файлы Markdown основным хранилищем.[^basic-memory][^memsearch]
OpenViking извлекает память из сессий в файлы Markdown. Эти файлы можно читать
и править.[^openviking]

[^tencentdb-agent-memory]: README и сведения репозитория `TencentCloud/TencentDB-Agent-Memory` на 2026-12-24.
[^openviking]: README и сведения репозитория `volcengine/OpenViking` на 2026-12-24.
[^mem0]: README и сведения репозитория `mem0ai/mem0` на 2026-12-24.
[^zep]: README и сведения репозитория `getzep/zep` на 2026-12-24.
[^graphiti]: README и сведения репозитория `getzep/graphiti` на 2026-12-24.
[^letta]: README и сведения репозитория `letta-ai/letta` на 2026-12-24.
[^cognee]: README и сведения репозитория `topoteretes/cognee` на 2026-12-24.
[^supermemory]: README и сведения репозитория `supermemoryai/supermemory` на 2026-12-24.
[^hindsight]: README и сведения репозитория `hindsightai/hindsight` на 2026-12-24.
[^mempalace]: README и сведения репозитория `MemPalace/mempalace` на 2026-12-24.
[^honcho]: README и сведения репозитория `plastic-labs/honcho` на 2026-12-24.
[^basic-memory]: README и сведения репозитория `basicmachines-co/basic-memory` на 2026-12-24.
[^memsearch]: README и сведения репозитория `zilliztech/memsearch` на 2026-12-24.
[^byterover]: README и сведения репозитория `campfirein/byterover-cli` на 2026-12-24.
[^vk-ai-space]: Новость Anti-Malware.ru о памяти агентов в VK AI Space от 23 июля 2026 года, выдержка инструмента загрузки.
[^mws]: Новость «Код.ру» об обновлении MWS AI Agents Platform от 17 сентября 2026 года, выдержка инструмента загрузки.
[^mmw]: Статья CNews о программном комплексе MMW, получена 2026-12-24.
[^cloudru]: Статья Cloud.ru на Хабре о постоянной памяти агентов от 2026-07-31.
[^anti-malware]: Обзор Anti-Malware.ru «Российские ИИ-агенты 2026» от 23 октября 2026 года, выдержка инструмента загрузки.
