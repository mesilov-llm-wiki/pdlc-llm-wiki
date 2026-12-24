# PDLC-wiki проекта llm-wiki

Wiki, в которой ведётся продуктовый проект
[llm-wiki](https://github.com/mesilov-llm-wiki): исследования, требования,
решения, запуск и измерения. Корпус ведут агенты навыками `wiki-*`.

## Версии

- Базовый набор [llm-wiki-skill](https://github.com/mesilov-llm-wiki/llm-wiki-skill):
  релиз `v0.4.2`. Корпус ведётся в формате OKF 0.3. Ревизия и хеши файлов —
  в [skill-version.json](skill-version.json).
- Надстройка [llm-wiki4pdlc-skill](https://github.com/mesilov-llm-wiki/llm-wiki4pdlc-skill):
  commit [`9bce6e5`](https://github.com/mesilov-llm-wiki/llm-wiki4pdlc-skill/tree/9bce6e59d06d316001e41eb9f14d7064b25682b8)
  ветки `claude/pdlc-migrate-0-1-0`, до выпуска 0.2.0. Ревизия и хеши файлов —
  в [wiki-pdlc-version.json](wiki-pdlc-version.json).

## Устройство

| Путь | Содержание |
| --- | --- |
| [raw/](raw/README.md) | Первичные материалы: источники и исследования с датой получения |
| [knowledge/](knowledge/index.md) | Страницы знаний, схема, глоссарий и журнал |
| [wiki.config.json](wiki.config.json) | Профиль надстройки PDLC |
| `.agents/skills/` | Навыки базового набора и надстройки |
| `bin/wiki/` | Проверки и обновление базового набора |
| `bin/wiki-pdlc/` | Проверки и обновление надстройки |

Слои `domains/`, `views/<линза>/`, `decisions/`, `inbox/`, `archive/` и
метастраницы появляются в `knowledge/` с первым содержимым. Их назначение и
семь линз PDLC описаны в [схеме](knowledge/SCHEMA.md).

## Навыки

| Навык | Задача |
| --- | --- |
| `wiki-query` | Ответ на вопрос по корпусу |
| `wiki-ingest` | Сохранение источника и обновление страниц |
| `wiki-research` | Исследование с сохранением материалов |
| `wiki-update` | Правка, объединение и разделение страниц |
| `wiki-lint` | Проверка содержания |
| `wiki-pdlc` | Правила PDLC для процедур базового набора |
| `wiki-decide` | Предложение или запись решения |
| `wiki-audit` | Проверка оснований и свежести утверждений |

## Проверки

```bash
bin/wiki/lint --dry-run
bin/wiki/okf-lint
bin/wiki/meta-lint
bin/wiki/raw-lint --json
bin/wiki-pdlc/lint
bin/wiki-pdlc/doctor
```

Командам `okf-lint`, `meta-lint` и `raw-lint` нужен PyYAML из
`bin/wiki/requirements.txt`.

## Обновление наборов

```bash
bin/wiki/update --check
bin/wiki-pdlc/update --check
```
