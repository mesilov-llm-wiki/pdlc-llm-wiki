---
type: Research
sources:
  - resource: /raw/sources/2026-12-26-guru-verification/README.md
  - resource: /raw/sources/2026-12-26-slite-doc-verification/README.md
  - resource: /raw/sources/2026-12-26-notion-verified-pages/README.md
  - resource: /raw/sources/2026-12-26-glean-verification/README.md
  - resource: /raw/sources/2026-12-26-confluence-content-owner/README.md
  - resource: /raw/sources/2026-12-26-servicenow-ownership-groups/README.md
  - resource: /raw/sources/2026-12-26-github-codeowners/README.md
  - resource: /raw/sources/2026-12-26-backstage-owner/README.md
  - resource: /raw/sources/2026-12-26-teamly-knowledge-freshness/README.md
  - resource: /raw/sources/2026-12-26-knowledge-owners-issues/README.md
---
# Владельцы знаний: как задачу решают другие системы

Дата исследования: 2026-12-26. Пользователь `mesilov` попросил сравнить функцию
владельцев знаний llm-wiki с системами управления корпоративными знаниями.
Он хочет убедиться в паритете до того, как на функции построят сценарии JTBD.

Вопрос: каких возможностей не хватает формату из задачи 94 набора llm-wiki.
Ответ влияет на объём задачи 94 и на сценарии W11 и W12 задачи 73 MCP-сервера.

## Методика

Требование к свежести: документация на день исследования. Критерий достаточного
ответа: по каждой возможности известно, есть ли она у систем и в наших задачах.

1. Выбраны системы, где есть владелец статьи или её проверка: Guru, Slite, Notion,
   Glean, Confluence, ServiceNow.
2. Добавлены GitHub CODEOWNERS и Backstage. Это не базы знаний, но владелец
   там записан в файле, как в llm-wiki.
3. Для российского рынка искали TEAMLY, Minerva Knowledge и «Битрикс24».
4. Сведения взяты только из полученных страниц, а не из пересказов поиска.

## Сравнение

- Факты о системах: [как системы назначают владельцев знаний](../../../knowledge/domains/knowledge-ownership.md).
- Паритет и пробелы: [владельцы знаний в llm-wiki](../../../knowledge/domains/features/knowledge-owners.md).

## Ограничения

- Ни одна система в работе не проверялась.
- Объявление Atlassian о Verified Pages не получено: открылся только заголовок.
- О функциях TEAMLY есть только статья блога. По Minerva Knowledge найдена
  одна строка о настройке сроков актуальности, источник не сохранён.
- По «Битрикс24» поиск дал только статьи сторонних авторов; они не использованы.
- Если возможность не названа в прочитанных статьях, это не значит, что её нет.
- SharePoint, Document360, Bloomfire и другие системы не рассматривались.
