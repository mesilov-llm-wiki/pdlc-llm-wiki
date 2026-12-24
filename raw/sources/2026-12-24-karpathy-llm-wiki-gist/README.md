---
type: Source
sources:
  - resource: "https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f"
x-llmwiki-retrieved: "2026-12-24"
---
# Гист Андрея Карпати «LLM Wiki»

Контекст: Текст гиста получен 2026-12-24 с адреса `https://gist.githubusercontent.com/karpathy/442a6bf555914893e9891c11519de94f/raw`. Объём текста — 11985 байт.

## Материал

Выдержки, дословно:

> A pattern for building personal knowledge bases using LLMs.

> This is an idea file, it is designed to be copy pasted to your own LLM Agent (e.g. OpenAI Codex, Claude Code, OpenCode / Pi, or etc.).

> Instead of just retrieving from raw documents at query time, the LLM **incrementally builds and maintains a persistent wiki** — a structured, interlinked collection of markdown files that sits between you and the raw sources.

> **Raw sources** — your curated collection of source documents. Articles, papers, images, data files. These are immutable — the LLM reads from them but never modifies them.

> **The schema** — a document (e.g. CLAUDE.md for Claude Code or AGENTS.md for Codex) that tells the LLM how the wiki is structured, what the conventions are, and what workflows to follow when ingesting sources, answering questions, or maintaining the wiki.

## Ограничения

Это выдержка, а не полный снимок. Дата создания гиста и история правок не получены: запрос к GitHub API вернул ошибку 502.
