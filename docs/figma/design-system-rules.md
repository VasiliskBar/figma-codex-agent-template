# Figma Design System Rules

Этот документ задает базовые правила для design system внутри Figma.

Он нужен даже тогда, когда проект пока маленький: система делает дизайн быстрее, чище и устойчивее.

## Goal

Собрать не просто красивые экраны, а управляемую систему:

- с переменными;
- с reusable components;
- с ясной page structure;
- с понятной логикой desktop/mobile.

## File Structure

Если в файле нет своей структуры, используйте такой стартовый набор страниц:

1. `Cover`
2. `Getting Started`
3. `Foundations`
4. `Components`
5. `Templates`
6. `Playground`

Правила:

- `Playground` нужен для безопасных экспериментов.
- Production-ready компоненты не должны жить вперемешку с черновиками.
- Большие страницы лучше делить по сценарию, а не сваливать в один длинный холст.

## Variables

Рекомендуемые коллекции:

- `Primitives`
- `Color`
- `Spacing`
- `Radius`
- `Typography`
- `Effects`

Базовые правила:

- сначала primitives, потом semantic variables;
- не дублировать один и тот же смысл под разными именами;
- использовать последовательный slash-based naming.

Пример имен:

- `color/bg/base`
- `color/bg/elevated`
- `color/text/primary`
- `color/text/muted`
- `spacing/xs`
- `spacing/sm`
- `spacing/md`
- `radius/md`
- `type/body/md`

## Components

Правила для компонентов:

- базовые элементы должны переиспользоваться;
- variants должны быть явно названы;
- не плодить похожие компоненты с минимальными отличиями;
- сначала строить base component, потом variants и states.

Именование:

- components: `PascalCase`
- variant sets: `Property=Value`

Примеры:

- `Button`
- `Card`
- `SectionHeader`
- `PricingCard`
- `Size=Large, Style=Primary, State=Default`

## Layout Rules

- Используйте осознанную сетку, а не “на глаз”.
- Внутри страницы держите единый вертикальный ритм.
- Секции должны отличаться не только цветом, но и плотностью, scale и rhythm.
- Не смешивайте слишком много радиусов, бордеров и shadow-паттернов в одном лендинге.

## Typography Rules

- Определите 1-2 display уровня и 2-3 текстовых уровня, вместо хаотического набора размеров.
- Проверяйте длину строк, особенно в hero и long-form секциях.
- Подзаголовки и supporting copy должны визуально поддерживать главный месседж, а не спорить с ним.
- Не используйте декоративную типографику без ясной роли в бренде.

## Responsive Rules

- Mobile — это отдельная композиционная версия, а не только сжатый desktop.
- Сохраняйте ключевой CTA в первом экране.
- Упрощайте плотные секции для mobile.
- Пересматривайте карточки, FAQ, pricing и footer отдельно для маленьких экранов.

## Content Rules

- Предпочитайте realistic copy вместо lorem ipsum.
- Тексты должны вмещаться без случайных переносов и “ломаной” иерархии.
- Если бренд premium, copy и структура должны поддерживать этот уровень, а не удешевлять его.

## Accessibility Defaults

- Держите контраст на уровне не ниже практичного web baseline.
- Не полагайтесь только на цвет для различения состояний.
- CTA и interactive elements должны оставаться читаемыми и заметными.
- Не делайте важные тексты слишком мелкими ради “аккуратности”.

## Documentation Rule

Если система начинает расти, документируйте:

- какие переменные использовать;
- какие компоненты считаются базовыми;
- какие страницы являются production-ready;
- какие visual directions приняты и запрещены.

Связанные документы:

- `docs/figma/references.md`
- `docs/figma/brief-template.md`
- `docs/figma/decisions.md`
