---
type: Source
sources:
  - resource: "https://github.com/mesilov-llm-wiki/llm-wiki-skill/tree/ffe8d9d2d829c483c6f6241c4c097b452e0ab421"
  - resource: "https://github.com/mesilov-llm-wiki/llm-wiki-skill/pull/93"
  - resource: "https://github.com/mesilov-llm-wiki/llm-wiki-skill/pull/96"
  - resource: "https://github.com/mesilov-llm-wiki/llm-wiki-skill/issues/92"
x-llmwiki-retrieved: "2026-12-26"
---
# Набор llm-wiki-skill 0.4.3: README, навыки и отчёт о проверках

Контекст: публичный репозиторий набора llm-wiki. Commit `ffe8d9d2d829c483c6f6241c4c097b452e0ab421`
ветки `main` совпадает с тегом `v0.4.3` от 2026-12-24.

## Материал

Дословные копии файлов этого commit:

- [README на русском](readme-ru.txt)
- [Навык wiki-ingest](skill-wiki-ingest.txt)
- [Навык wiki-update](skill-wiki-update.txt)
- [Навык wiki-research](skill-wiki-research.txt)
- [Навык wiki-query](skill-wiki-query.txt)
- [Политика чтения](reading-policy.txt)
- [Навык wiki-lint](skill-wiki-lint.txt)
- [Раскладка raw и CI](raw-layout.txt)
- [Отчёт о проверках набора](validation.txt)

Наблюдение агента по GitHub 2026-12-26, обе заявки открыты и не слиты:

- PR 93 «feat: навык wiki-maintainer для поставки правок wiki»;
- PR 96 «feat!: префикс x-mslvllmwiki- и владельцы знаний». В описании PR названа
  команда `bin/wiki/owners`.

Задача 92 «Готовая обвязка CI для wiki: GitHub Actions и GitLab CI» открыта.

## Ограничения

Относительные ссылки внутри копий ведут на файлы исходного репозитория. Код PR 93 и 96
агент не читал и не запускал.
