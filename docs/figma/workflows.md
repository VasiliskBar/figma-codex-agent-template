# Figma Workflows

## Matrix

| Задача | Skills | Основные tools | Ожидаемый результат |
| --- | --- | --- | --- |
| Аудит существующего экрана | `figma` | `get_design_context`, `get_screenshot`, `get_metadata` | Понимание структуры, иерархии и слабых мест конкретного экрана |
| Локальный редизайн существующего экрана | `figma`, `figma-use` | `get_design_context`, `use_figma`, `get_screenshot` | Улучшенный экран в пределах заданного scope |
| Новый экран или landing page с нуля | `figma`, `figma-use` | `use_figma`, `get_screenshot` | Новый desktop/mobile экран или полноценная страница в Figma |
| Responsive adaptation | `figma`, `figma-use` | `get_design_context`, `use_figma`, `get_screenshot` | Согласованные desktop/mobile версии |
| Design system / library setup | `figma-generate-library`, `figma-use` | `search_design_system`, `use_figma`, `get_screenshot`, `get_metadata` | Переменные, компоненты, страницы и система внутри Figma |
| Reference research / art direction | `figma` | read-only review + curated links outside Figma | Подобранное направление и список референсов |
| UI craft / motion review | `figma`, `apple-design` | `get_design_context`, `get_screenshot`, при правках `use_figma` | Улучшенная отзывчивость, motion-логика, глубина, материалы, типографика и accessibility |

## Workflow 1: Audit Existing Screen

Использовать, когда сначала нужно понять текущий макет.

Порядок:

1. Прочитать точный frame или page по ссылке.
2. Получить `get_design_context`.
3. Если scope слишком большой, сузить его через `get_metadata`.
4. Получить `get_screenshot`.
5. Сформулировать:
   - что это за экран;
   - какие секции в нем есть;
   - что работает хорошо;
   - что стоит улучшить.

Хороший результат аудита — не “нравится / не нравится”, а конкретные наблюдения по hierarchy, spacing, typography, density и component consistency.

## Workflow 2: Improve Existing Screen

Использовать, когда у пользователя уже есть макет и нужны точечные улучшения.

Порядок:

1. Сначала выполнить аудит нужного frame.
2. Уточнить про себя границы правок: layout, typography, components, spacing, style polish или full section redesign.
3. Перед write-операцией назвать планируемые изменения.
4. Вносить правки в Figma через последовательные `use_figma` вызовы.
5. После крупных шагов проверять результат screenshot'ом.

Если правки затрагивают motion, gesture-driven UI, sheets/drawers, translucent materials, depth, typography polish или ощущение “нативности”, подключить `apple-design` и использовать его как craft-checklist.

Подходит для:

- улучшения hero;
- чистки pricing;
- усиления CTA;
- выравнивания ритма секций;
- подготовки mobile версии по уже заданному desktop.

## Workflow 3: Create New Page From Scratch

Использовать, когда макета еще нет или нужен новый самостоятельный экран.

Порядок:

1. Если задача новая, начать с `docs/figma/brief-template.md`.
2. Собрать 2-3 сильных референса в `docs/figma/references.md`.
3. Определить:
   - цель страницы;
   - ключевой CTA;
   - обязательные секции;
   - визуальное направление.
4. Сначала собрать page structure и hero.
5. Затем нарастить остальные секции в осознанном ритме.
6. После desktop версии спроектировать mobile, а не просто механически уменьшить размеры.

`generate_figma_design` здесь не обязателен. Он нужен только если вы хотите захватить уже существующий внешний сайт как editable reference.

## Workflow 4: Responsive Adaptation

Использовать, когда есть desktop и нужен mobile, или наоборот.

Порядок:

1. Прочитать исходную версию.
2. Определить, что должно остаться главным на другой ширине.
3. Пересобрать hierarchy, а не просто ужать все пропорционально.
4. Проверить:
   - порядок секций;
   - длину строк;
   - размеры CTA;
   - плотность карточек;
   - вертикальный ритм.

Хорошая адаптация — это новый ритм, а не только новые размеры.

## Workflow 5: Design System / Library

Использовать, когда нужно привести файл в профессиональную систему.

Порядок:

1. Проверить, есть ли уже переменные и компоненты.
2. Использовать `search_design_system` перед созданием новых assets.
3. Строить систему фазами:
   - foundations;
   - page structure;
   - base components;
   - variants;
   - documentation.
4. Не делать большую библиотеку одним махом.
5. После каждого крупного шага показывать промежуточный результат.

## Workflow 6: Reference Research / Art Direction

Использовать, когда нужно выбрать визуальное направление до правок.

Порядок:

1. Определить тип страницы и категорию бренда.
2. Подобрать:
   - structural references;
   - stylistic references;
   - pattern references.
3. Зафиксировать ссылки и выводы в `docs/figma/references.md`.
4. Сформулировать, что именно берем из каждого источника.
5. Только после этого переходить к дизайну.

Это хорошая практика. Она уменьшает случайность решений и помогает держать единый художественный вектор.

## Workflow 7: UI Craft / Motion Review

Использовать, когда нужно повысить качество интерфейса без полного редизайна.

Порядок:

1. Прочитать нужный frame или page и получить screenshot.
2. Подключить `apple-design`.
3. Проверить:
   - мгновенность feedback;
   - предсказуемость движения;
   - spatial consistency;
   - depth/material logic;
   - typography hierarchy;
   - reduced-motion и accessibility.
4. Разделить рекомендации на:
   - можно поправить прямо в Figma;
   - нужно учесть при прототипировании или реализации;
   - не подходит бренду или текущей задаче.
5. При write-правках менять только визуальные и структурные слои в заданном scope.
