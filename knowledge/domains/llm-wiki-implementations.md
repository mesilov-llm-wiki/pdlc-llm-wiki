---
type: Page
title: Реализации подхода LLM Wiki
description: Сторонние реализации подхода LLM Wiki на 2026-12-24 по README проектов — форма, лицензия, звёзды и поддержка команд; в работе не проверялись.
sources:
  - id: karpathy-gist
    resource: /raw/sources/2026-12-24-karpathy-llm-wiki-gist/README.md
  - id: nashsu
    resource: /raw/sources/2026-12-24-nashsu-llm-wiki/README.md
  - id: claude-obsidian
    resource: /raw/sources/2026-12-24-claude-obsidian/README.md
  - id: openknowledge
    resource: /raw/sources/2026-12-24-openknowledge/README.md
  - id: obsidian-wiki
    resource: /raw/sources/2026-12-24-obsidian-wiki/README.md
  - id: samuraigpt
    resource: /raw/sources/2026-12-24-samuraigpt-llm-wiki-agent/README.md
  - id: astro-han
    resource: /raw/sources/2026-12-24-astro-han-karpathy-llm-wiki/README.md
  - id: sdyckjq
    resource: /raw/sources/2026-12-24-sdyckjq-llm-wiki-skill/README.md
  - id: llm-wiki-compiler
    resource: /raw/sources/2026-12-24-llm-wiki-compiler/README.md
  - id: lucasastorian
    resource: /raw/sources/2026-12-24-lucasastorian-llmwiki/README.md
  - id: nvk
    resource: /raw/sources/2026-12-24-nvk-llm-wiki/README.md
  - id: synthadoc
    resource: /raw/sources/2026-12-24-synthadoc/README.md
  - id: weknora
    resource: /raw/sources/2026-12-24-weknora/README.md
  - id: hermes-llm-wiki-skill
    resource: /raw/sources/2026-12-24-hermes-llm-wiki-skill/README.md
  - id: tencentdb-agent-memory
    resource: /raw/sources/2026-12-24-tencentdb-agent-memory/README.md
  - id: openviking
    resource: /raw/sources/2026-12-24-openviking/README.md
  - id: habr-raft
    resource: /raw/sources/2026-12-24-habr-raft-llm-wiki-obsidian-codex/README.md
  - id: habr-month
    resource: /raw/sources/2026-12-24-habr-llm-wiki-month/README.md
  - id: habr-readme
    resource: /raw/sources/2026-12-24-habr-llm-wiki-or-readme/README.md
  - id: habr-cursor
    resource: /raw/sources/2026-12-24-habr-cursor-llm-wiki-qmd/README.md
  - id: habr-wiki-mcp
    resource: /raw/sources/2026-12-24-habr-wiki-mcp-server/README.md
generated:
  by: agent:wiki-research
  at: 2026-12-24T05:49:32Z
---
# Реализации подхода LLM Wiki

Страница перечисляет сторонние реализации подхода [LLM Wiki](../GLOSSARY.md#llm-wiki).
Сведения взяты из README проектов и GitHub API 2026-12-24. Это заявления
авторов: в работе проекты не проверялись. Число звёзд не измеряет использование.

## Исходная идея

Подход описал Андрей Карпати в гисте «LLM Wiki».[^karpathy-gist] Гист называет
подход способом строить личные базы знаний. Агент ведёт связанные страницы
Markdown между человеком и источниками. Источники агент читает, но не меняет.
Правила ведения задаёт файл схемы, например `AGENTS.md`.[^karpathy-gist]
Дата создания гиста не получена.

## Реализации

| Проект | Форма | Лицензия | Звёзды | Для кого по README |
| --- | --- | --- | --- | --- |
| `nashsu/llm_wiki`[^nashsu] | Настольное приложение | GPL-3.0 по README | 22433 | Один человек: «personal knowledge base» |
| `AgriciDaniel/claude-obsidian`[^claude-obsidian] | Плагин Claude Code и хранилище Obsidian | MIT | 17301 | Один человек: «second brain», файлы на своём компьютере |
| `inkeep/openknowledge`[^openknowledge] | Редактор Markdown с MCP и навыками | GPL-3.0 | 5051 | Один человек локально; совместная работа в облаке |
| `Ar9av/obsidian-wiki`[^obsidian-wiki] | Навыки в файлах Markdown для любого агента | MIT | 4086 | Один человек: «your second brain» |
| `SamurAIGPT/llm-wiki-agent`[^samuraigpt] | Навык для агентов кода | MIT | 3805 | Один человек: «personal knowledge base» |
| `Astro-Han/karpathy-llm-wiki`[^astro-han] | Один навык формата Agent Skills | MIT | 2971 | Не названо в выдержке |
| `sdyckjq-lab/llm-wiki-skill`[^sdyckjq] | Навык; ставится в том числе в Hermes | Не определена | 2632 | Один человек: личная база знаний |
| `atomicstrata/llm-wiki-compiler`[^llm-wiki-compiler] | Консольная программа из пакета npm | MIT | 2344 | Человек и его агенты |
| `axoviq-ai/synthadoc`[^synthadoc] | Движок сборки wiki | AGPL-3.0 | 2060 | От одного человека до организаций |
| `lucasastorian/llmwiki`[^lucasastorian] | Веб-приложение с подключением по MCP | Apache-2.0 | 1847 | Человек, его ИИ и организация |
| `nvk/llm-wiki`[^nvk] | Набор для нескольких агентов | MIT | 1639 | Не названо в выдержке |

Проекты отобраны поиском по GitHub: запросы «llm-wiki» и «llm wiki karpathy»,
порядок по звёздам. Перечень неполон.

## LLM Wiki как часть более широких продуктов

- **Tencent/WeKnora.** Платформа знаний для организаций: RAG, агент и wiki над
  одними базами знаний. README называет RBAC с четырьмя ролями и журнал аудита.
  Лицензия по README — MIT. Звёзд — 39932.[^weknora]
- **TencentDB Agent Memory.** Wiki — один из четырёх видов памяти в хабе для
  команд агентов. Подробнее — в [системах памяти](agent-memory-systems.md).[^tencentdb-agent-memory]
- **OpenViking.** Команда `ov compile` собирает из материалов wiki, граф знаний
  или отчёт.[^openviking]
- **Hermes Agent.** В репозитории агента есть необязательный навык `llm-wiki`
  версии 2.2.0. Подробнее — на странице [Hermes Agent](hermes-agent.md).[^hermes-llm-wiki-skill]

## Поддержка команд

Из одиннадцати реализаций в таблице работу нескольких людей называют три:

- Synthadoc с версии 1.6.0 даёт вход по учётной записи и четыре роли.[^synthadoc]
- OpenKnowledge предлагает совместную работу в облаке.[^openknowledge]
- `lucasastorian/llmwiki` называет организации одной из трёх целей.[^lucasastorian]
  Средства разграничения доступа в выдержке не описаны.

Проект `sdyckjq-lab/llm-wiki-skill` сообщает о редком сопровождении: крупные
функции не планируются.[^sdyckjq] Последняя отправка кода в
`Astro-Han/karpathy-llm-wiki` — 2026-07-23.[^astro-han]

## Русскоязычное сообщество

Пять статей на Хабре с июня по октябрь 2026 года описывают опыт авторов
с LLM Wiki:

- личная wiki в Obsidian с агентом Codex;[^habr-raft]
- месяц работы с подходом;[^habr-month]
- wiki поверх платёжного ядра платформы в сравнении с README;[^habr-readme]
- память проекта в Cursor с локальным поиском QMD. Репозиторий
  `Ivan-Eremenko/cursor-llm-wiki-qmd` — под MIT, звёзд — 0;[^habr-cursor]
- wiki-сервер по MCP для нескольких агентов и человека: база данных с графом,
  роли `admin` и `reader`. Сервер не опубликован.[^habr-wiki-mcp]

Российского продукта, который называет себя реализацией LLM Wiki, поиск
2026-12-24 не нашёл. Поиск был узким: четыре веб-запроса и статьи Хабра.
Отсутствие находок не доказывает, что таких продуктов нет.

[^karpathy-gist]: Гист Андрея Карпати «LLM Wiki», получен 2026-12-24.
[^habr-raft]: Статья в блоге компании raft на Хабре от 2026-06-30.
[^habr-month]: Статья «Месяц с LLM Wiki Андрея Карпатого» на Хабре от 2026-06-15.
[^habr-readme]: Статья «Вашему ИИ‑агенту нужна карта: LLM Wiki или README достаточно» на Хабре от 2026-07-28.
[^habr-cursor]: Статья о памяти проекта в Cursor на Хабре от 2026-10-18 и сведения репозитория на 2026-12-24.
[^habr-wiki-mcp]: Статья «Wiki-MCP-Server с распределённым графом знаний и авторизацией» на Хабре от 2026-06-05.
[^nashsu]: README и сведения репозитория `nashsu/llm_wiki` на 2026-12-24.
[^claude-obsidian]: README и сведения репозитория `AgriciDaniel/claude-obsidian` на 2026-12-24.
[^openknowledge]: README и сведения репозитория `inkeep/openknowledge` на 2026-12-24.
[^obsidian-wiki]: README и сведения репозитория `Ar9av/obsidian-wiki` на 2026-12-24.
[^samuraigpt]: README и сведения репозитория `SamurAIGPT/llm-wiki-agent` на 2026-12-24.
[^astro-han]: README и сведения репозитория `Astro-Han/karpathy-llm-wiki` на 2026-12-24.
[^sdyckjq]: README и сведения репозитория `sdyckjq-lab/llm-wiki-skill` на 2026-12-24.
[^llm-wiki-compiler]: README и сведения репозитория `atomicstrata/llm-wiki-compiler` на 2026-12-24.
[^lucasastorian]: README и сведения репозитория `lucasastorian/llmwiki` на 2026-12-24.
[^nvk]: README и сведения репозитория `nvk/llm-wiki` на 2026-12-24.
[^synthadoc]: README и сведения репозитория `axoviq-ai/synthadoc` на 2026-12-24.
[^weknora]: README и сведения репозитория `Tencent/WeKnora` на 2026-12-24.
[^hermes-llm-wiki-skill]: Файл навыка `llm-wiki` из репозитория `NousResearch/hermes-agent`, получен 2026-12-24.
[^tencentdb-agent-memory]: README и сведения репозитория `TencentCloud/TencentDB-Agent-Memory` на 2026-12-24.
[^openviking]: README и сведения репозитория `volcengine/OpenViking` на 2026-12-24.
