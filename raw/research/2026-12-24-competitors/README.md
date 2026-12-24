---
type: Research
sources:
  - resource: /raw/sources/2026-12-24-astro-han-karpathy-llm-wiki/README.md
  - resource: /raw/sources/2026-12-24-basic-memory/README.md
  - resource: /raw/sources/2026-12-24-byterover-cli/README.md
  - resource: /raw/sources/2026-12-24-claude-obsidian/README.md
  - resource: /raw/sources/2026-12-24-cognee/README.md
  - resource: /raw/sources/2026-12-24-glean-homepage/README.md
  - resource: /raw/sources/2026-12-24-graphiti/README.md
  - resource: /raw/sources/2026-12-24-hermes-agent/README.md
  - resource: /raw/sources/2026-12-24-hermes-llm-wiki-skill/README.md
  - resource: /raw/sources/2026-12-24-hermes-memory-providers/README.md
  - resource: /raw/sources/2026-12-24-hindsight/README.md
  - resource: /raw/sources/2026-12-24-honcho/README.md
  - resource: /raw/sources/2026-12-24-karpathy-llm-wiki-gist/README.md
  - resource: /raw/sources/2026-12-24-letta/README.md
  - resource: /raw/sources/2026-12-24-llm-wiki-compiler/README.md
  - resource: /raw/sources/2026-12-24-lucasastorian-llmwiki/README.md
  - resource: /raw/sources/2026-12-24-mem0/README.md
  - resource: /raw/sources/2026-12-24-mempalace/README.md
  - resource: /raw/sources/2026-12-24-memsearch/README.md
  - resource: /raw/sources/2026-12-24-nashsu-llm-wiki/README.md
  - resource: /raw/sources/2026-12-24-nvk-llm-wiki/README.md
  - resource: /raw/sources/2026-12-24-obsidian-wiki/README.md
  - resource: /raw/sources/2026-12-24-onyx/README.md
  - resource: /raw/sources/2026-12-24-openknowledge/README.md
  - resource: /raw/sources/2026-12-24-openviking/README.md
  - resource: /raw/sources/2026-12-24-samuraigpt-llm-wiki-agent/README.md
  - resource: /raw/sources/2026-12-24-sdyckjq-llm-wiki-skill/README.md
  - resource: /raw/sources/2026-12-24-slite-company-brain/README.md
  - resource: /raw/sources/2026-12-24-supermemory/README.md
  - resource: /raw/sources/2026-12-24-synthadoc/README.md
  - resource: /raw/sources/2026-12-24-tencentdb-agent-memory/README.md
  - resource: /raw/sources/2026-12-24-weknora/README.md
  - resource: /raw/sources/2026-12-24-yc-requests-for-startups/README.md
  - resource: /raw/sources/2026-12-24-zep/README.md
---
# Конкуренты llm-wiki: реализации LLM Wiki и долговременная память для организаций

Дата исследования: 2026-12-24. Вопрос задал пользователь `mesilov`: какие есть
конкуренты среди LLM Wiki и среди долговременной корпоративной памяти, например
«Викинг».

Исследование влияет на позиционирование продукта относительно
[продуктовых целей](../../../knowledge/domains/product-goals.md). Решений оно
не принимает.

## Методика

Требование к свежести: состояние на день исследования. Критерий достаточного
ответа: для каждой группы названы продукты, и каждый описан по первичному
источнику — что это, лицензия, признаки активности, работа с командами.

1. Четыре запроса веб-поиска дали имена кандидатов. Выводы из выдач поиска
   в ответ не вошли.
2. Поиск по GitHub: запросы «llm-wiki», «llm wiki karpathy» и «agent memory
   markdown», порядок по звёздам.
3. По 28 репозиториям через GitHub API получены сведения, последний commit
   и README. Из репозитория Hermes Agent получены также документация
   «Memory Providers» и файл навыка `llm-wiki`.
4. Гист Карпати получен по прямому адресу текста.
5. Три страницы вне GitHub получены инструментом загрузки: Glean, Slite
   и Y Combinator.
6. Каждая цитата из GitHub сверена программно с полученным текстом.

«Викинг» из вопроса сопоставлен с OpenViking по названию. Пользователь это
сопоставление не подтверждал.

## Сравнение

Таблицы и выводы записаны в знаниях:

- [реализации подхода LLM Wiki](../../../knowledge/domains/llm-wiki-implementations.md);
- [системы долговременной памяти агентов](../../../knowledge/domains/agent-memory-systems.md);
- [корпоративные платформы знаний](../../../knowledge/domains/company-knowledge-platforms.md);
- [Hermes Agent](../../../knowledge/domains/hermes-agent.md);
- [конкурентное окружение](../../../knowledge/views/discovery/competitors.md).

Расхождения в источниках:

- Лицензия OpenViking. Выдача веб-поиска называла Apache-2.0 и AGPL-3.0.
  GitHub API и документация Hermes Agent называют AGPL-3.0; принято это значение.
- Запись «Company Brain» у Y Combinator. Статья Slite относит её к лету 2026.
  Страница Y Combinator в день исследования показывает раздел «Winter 2027» без
  такой записи. Раздел за лето 2026 не получен; сообщение не подтверждено.
- Лицензии, которые GitHub не распознал. Для `nashsu/llm_wiki`, WeKnora, Onyx,
  Hermes Agent и ByteRover CLI значение взято из README, для TencentDB Agent
  Memory — из файла `LICENSE`.

Кандидаты, которые найдены, но не описаны: `langchain-ai/langmem`, `yuezhiai/jonex`
и репозитории меньше 1000 звёзд из выдачи поиска.

## Ограничения

- Ни один продукт не установлен и не проверен в работе.
- Все описания — заявления авторов и поставщиков.
- Результаты тестов из README не сравнивались: условия у авторов разные.
- Цены, кроме Basic Memory, не собраны.
- Закрытые корпоративные продукты представлены только Glean и Slite.
- Продукты для российского рынка не искались.
- Сам llm-wiki по тем же признакам не описан.
