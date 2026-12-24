# PDLC-wiki проекта llm-wiki

Здесь ведётся продуктовый проект llm-wiki: исследования, требования, решения,
запуск и измерения. Корпус: `raw/` — первичные материалы, `knowledge/` —
страницы знаний, навигация — `knowledge/index.md`. Работай через навыки
`wiki-*` из `.agents/skills/`.

- Перед процедурами wiki-* читай навык wiki-pdlc: он дополняет правила llm-wiki
  слоями, линзами, решениями и трассировкой.
- Устройство корпуса задаёт `knowledge/SCHEMA.md`, профиль надстройки —
  `wiki.config.json`.
- Решения записывай навыком `wiki-decide`, основания и свежесть утверждений
  проверяй навыком `wiki-audit`.
- Проверки: `bin/wiki/lint --dry-run`, `bin/wiki/okf-lint`, `bin/wiki/meta-lint`,
  `bin/wiki/raw-lint --json`, `bin/wiki-pdlc/lint`, `bin/wiki-pdlc/doctor`.
- Файлы наборов в `.agents/skills/`, `bin/wiki/` и `bin/wiki-pdlc/` вручную не
  правь: их обновляют `bin/wiki/update` и `bin/wiki-pdlc/update`.
- Коммит и push — только по запросу.
