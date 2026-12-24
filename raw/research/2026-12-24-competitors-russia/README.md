---
type: Research
sources:
  - resource: /raw/sources/2026-12-24-anti-malware-russian-ai-agents/README.md
  - resource: /raw/sources/2026-12-24-vk-ai-space-agent-memory/README.md
  - resource: /raw/sources/2026-12-24-mws-ai-agents-platform-memory/README.md
  - resource: /raw/sources/2026-12-24-cnews-mmw-agent-memory/README.md
  - resource: /raw/sources/2026-12-24-habr-cloudru-agent-memory/README.md
  - resource: /raw/sources/2026-12-24-teamly-homepage/README.md
  - resource: /raw/sources/2026-12-24-teamly-ai-enterprise/README.md
  - resource: /raw/sources/2026-12-24-minerva-knowledge/README.md
  - resource: /raw/sources/2026-12-24-yandex-neuroexpert-launch/README.md
  - resource: /raw/sources/2026-12-24-sber-gigachat-enterprise/README.md
  - resource: /raw/sources/2026-12-24-gramax/README.md
  - resource: /raw/sources/2026-12-24-habr-raft-llm-wiki-obsidian-codex/README.md
  - resource: /raw/sources/2026-12-24-habr-llm-wiki-month/README.md
  - resource: /raw/sources/2026-12-24-habr-llm-wiki-or-readme/README.md
  - resource: /raw/sources/2026-12-24-habr-cursor-llm-wiki-qmd/README.md
  - resource: /raw/sources/2026-12-24-habr-wiki-mcp-server/README.md
---
# Конкуренты llm-wiki на российском рынке

Дата исследования: 2026-12-24. Вопрос задал пользователь `mesilov` после
[общего исследования конкурентов](../2026-12-24-competitors/README.md): что есть
на российском рынке.

Исследование влияет на позиционирование продукта и на сценарии развёртывания
в организации. Решений оно не принимает.

## Методика

Требование к свежести: состояние на день исследования. Критерий достаточного
ответа: названы российские продукты в тех же трёх группах, и каждый описан
по полученной странице.

1. Семь запросов веб-поиска на русском языке дали имена кандидатов и адреса
   страниц. Выводы из выдач поиска в ответ не вошли.
2. Десять страниц загружены напрямую. Цитаты из них сверены программно
   с полученным текстом.
3. Шесть страниц получены инструментом загрузки. Инструмент ограничил длину
   цитат; две страницы Minervasoft он вернул не полностью.
4. Сведения репозиториев Gramax и `cursor-llm-wiki-qmd` получены через GitHub API.

## Сравнение

Сведения записаны в знаниях:

- [корпоративные платформы знаний](../../../knowledge/domains/company-knowledge-platforms.md);
- [системы долговременной памяти агентов](../../../knowledge/domains/agent-memory-systems.md);
- [реализации подхода LLM Wiki](../../../knowledge/domains/llm-wiki-implementations.md);
- [конкурентное окружение](../../../knowledge/views/discovery/competitors.md).

Расхождения и слабые места источников:

- Статья CNews называет MMW «фактически первым» российским решением памяти для
  агентов. Память агентов до этого объявили VK AI Space и MWS AI Agents Platform.
  Дата статьи CNews не получена, поэтому порядок событий не установлен. MMW —
  отдельный слой памяти, а два других продукта — платформы агентов.
- Новость о Нейроэксперте — от 3 апреля 2025 года. Выдача поиска упоминала
  более поздние командные функции; первичный источник о них не получен.
- Страница TEAMLY называет «сервер управления мультимедийными процессами».
  Агент предполагает, что речь о MCP-сервере.

Не получено:

- Статья на сайте РБК об аналогах Confluence: сервер ответил ошибкой 401.
- Официальная страница Нейроэксперта и документация Yandex AI Studio.

Кандидаты, которые найдены, но не описаны: Jay Knowledge Hub от Just AI,
CoPilot в «Битрикс24», Naumen, ELMA Cortex, KORUS AI, а также платформы агентов
из обзора Anti-Malware.ru, кроме VK AI Space и MWS AI Agents Platform.

## Ограничения

- Ни один продукт не установлен и не проверен в работе.
- Источники — новости, статьи и материалы поставщиков.
- Цены не получены: TEAMLY называет цену по запросу.
- Поиск шёл через инструмент с выдачей для США; российские источники он мог
  показать неполно.
- Сам llm-wiki по тем же признакам не описан.
