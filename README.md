# Figma Designer Workspace for Codex

Этот репозиторий — рабочая база знаний для `Codex` в роли `web designer` внутри `Figma`.

Главная идея:

- проект не про верстку;
- проект не про `design -> code` по умолчанию;
- проект нужен для того, чтобы агент проектировал, улучшал и систематизировал веб-дизайн прямо в Figma.

## Что здесь хранится

- правила поведения агента как дизайнера;
- setup для доступа к Figma из Codex;
- workflow'ы для аудита, редизайна и создания экранов;
- шаблон Figma design system;
- шаблон дизайн-брифа;
- база ссылок на референсы и дизайн-источники;
- чеклисты, prompt recipes и decision log.

## Структура

- `AGENTS.md` — главный operational contract для Codex как Figma-дизайнера.
- `PLANS.md` — короткий рабочий статус и текущий фокус шаблона.
- `.agents/skills/apple-design/SKILL.md` — repo-scoped skill для UI craft, motion, gesture-driven интерфейсов, материалов, глубины, типографики и accessibility.
- `docs/source-index.md` — список официальных источников, которые стоит перепроверять перед чувствительными задачами.
- `docs/figma/setup.md` — как подключить и проверить Figma-доступ.
- `docs/figma/workflows.md` — сценарии работы: аудит, редизайн, новый экран, responsive, design system.
- `docs/figma/design-system-rules.md` — правила для переменных, компонентов, страниц и responsive-структуры в Figma.
- `docs/figma/style-profile.md` — профиль твоего дизайнерского почерка и карта сильных приемов.
- `docs/figma/references.md` — как хранить и использовать референсы; список рекомендуемых источников.
- `docs/figma/brief-template.md` — шаблон брифа перед стартом нового дизайна.
- `docs/figma/prompts.md` — короткие prompt recipes.
- `docs/figma/checklists.md` — операционные чеклисты.
- `docs/figma/decisions.md` — журнал решений.
- `docs/figma/code-connect.md` — опционально; для будущих интеграций, но не нужен для обычной дизайнерской работы.

## Быстрый старт

1. Прочитай `AGENTS.md`.
2. Убедись по `docs/figma/setup.md`, что доступ к Figma работает.
3. Выбери workflow в `docs/figma/workflows.md`.
4. Если задача должна попасть в твой текущий визуальный язык, сначала сверяйся с `docs/figma/style-profile.md`.
5. Если проект новый, сначала заполни `docs/figma/brief-template.md`.
6. Если нужен визуальный ресерч, собери ссылки в `docs/figma/references.md`.
7. После первой сессии зафиксируй договоренности в `docs/figma/decisions.md`.

## Repo Skills

- `apple-design` — включать для задач, где важны ощущение интерфейса, motion, gesture logic, sheets/drawers, depth/materials, typography polish, accessibility и reduced motion. Использовать как принципы качества, а не как обязательную Apple-стилизацию.

## Suggested GitHub Usage

Этот репозиторий удобно использовать как GitHub template.

Рекомендуемое имя:

```text
figma-codex-agent-template
```

Рекомендуемый первый коммит:

```powershell
git add AGENTS.md PLANS.md README.md docs .codex .gitignore
git commit -m "Initialize Figma design agent setup"
```

После публикации можно включить **Template repository** в настройках GitHub, если шаблон должен переиспользоваться для будущих Figma-проектов.

## Что считается хорошей практикой

Для веб-дизайна в Figma полезно иметь не только правила агента, но и отдельные документы для:

- референсов;
- брифа;
- решений по дизайн-системе;
- чеклистов перед сдачей.

Это уменьшает хаос, помогает не прыгать между стилями и делает работу агента заметно стабильнее.

## Текущее назначение этого workspace

Этот workspace настроен под такой режим:

- агент работает как профессиональный Figma/web designer;
- правки и создание дизайна происходят внутри Figma;
- по умолчанию агент работает только в том файле, page или frame, который указал пользователь;
- код и верстка не входят в стандартный scope, если пользователь не попросил отдельно.
