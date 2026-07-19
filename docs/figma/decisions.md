# Decisions Log

Короткий ADR-lite журнал для договоренностей по `Codex + Figma`.

## Как использовать

- Добавляйте запись, когда решение влияет на повторяемость дизайнерского процесса.
- Не стирайте старые решения; добавляйте новую запись со статусом `superseded`.
- Ссылайтесь на документы, которые изменились из-за решения.

## Template

```md
## DEC-00X — Title

- Date: YYYY-MM-DD
- Status: proposed | accepted | superseded
- Context:
- Decision:
- Consequences:
- Related docs:
```

## Initial Decisions

## DEC-001 — Codex works here as a Figma-only web designer

- Date: 2026-05-12
- Status: accepted
- Context: Пользователь подтвердил, что этот workspace нужен не для верстки, а для чистой дизайнерской работы в Figma.
- Decision: По умолчанию агент проектирует и редактирует дизайн в Figma и не уходит в код без отдельной команды.
- Consequences: `AGENTS.md`, workflow'и и prompt recipes ориентированы на дизайн, а не на handoff в код.
- Related docs: `AGENTS.md`, `docs/figma/workflows.md`, `docs/figma/prompts.md`

## DEC-002 — Scope is explicit by default

- Date: 2026-05-12
- Status: accepted
- Context: Для Figma-файлов с несколькими страницами и большими canvas важно не менять лишнее.
- Decision: Агент по умолчанию работает только в том frame/page, который указан пользователем.
- Consequences: Перед правками нужно подтверждать scope, а не трактовать ссылку на весь файл как разрешение менять все подряд.
- Related docs: `AGENTS.md`, `docs/figma/checklists.md`

## DEC-003 — References are a first-class artifact

- Date: 2026-05-12
- Status: accepted
- Context: Для качественного веб-дизайна важен не только prompt, но и curated reference layer.
- Decision: В workspace ведется отдельный файл `docs/figma/references.md` для ссылок, заметок и правил использования референсов.
- Consequences: Перед новым экраном или сильным редизайном стоит сначала собрать и зафиксировать 2-3 primary references.
- Related docs: `README.md`, `docs/figma/references.md`, `docs/figma/brief-template.md`

## DEC-004 — Brief before big design work

- Date: 2026-05-12
- Status: accepted
- Context: Сильный дизайн с нуля требует ясного понимания цели, аудитории и CTA.
- Decision: Для новых страниц и landing page используется `docs/figma/brief-template.md`.
- Consequences: Большие задачи начинают не с случайного рисования, а с зафиксированного дизайн-брифа.
- Related docs: `docs/figma/brief-template.md`, `docs/figma/workflows.md`

## DEC-005 — User projects are the primary reference base

- Date: 2026-05-17
- Status: accepted
- Context: Пользователь хочет, чтобы будущая дизайнерская работа в новых чатах опиралась прежде всего на его собственные проекты в Figma.
- Decision: Внутренние проекты пользователя становятся primary reference layer; внешние референсы используются как вспомогательные.
- Consequences: Агент должен сначала сверяться с `docs/figma/style-profile.md` и `docs/figma/references.md`, а затем только при необходимости расширять direction внешними источниками.
- Related docs: `AGENTS.md`, `docs/figma/style-profile.md`, `docs/figma/references.md`
