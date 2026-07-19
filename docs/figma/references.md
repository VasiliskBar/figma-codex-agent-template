# References Library

Да, отдельный файл с референсами — это хорошая практика.

Он нужен, чтобы:

- не искать вдохновение с нуля каждый раз;
- не смешивать случайные стили;
- помнить, почему был выбран тот или иной визуальный вектор;
- быстро возвращаться к удачным паттернам по hero, pricing, CTA, nav, FAQ и другим блокам.

## How To Use This File

Для каждой задачи полезно собрать 2-3 `primary references` и при необходимости 3-5 `secondary references`.

## Internal Priority Rule

Для этого workspace действует отдельное правило:

- сначала использовать внутренние референсы пользователя;
- затем при необходимости добирать внешние примеры;
- не заменять авторский почерк пользователя случайными внешними трендами.

Основной набор внутренних референсов и разбор почерка хранится в `docs/figma/style-profile.md`.

У каждой ссылки нужно зафиксировать:

- откуда источник;
- что именно берем;
- что не берем;
- к какому типу страницы это относится.

## What To Borrow

Из референсов стоит заимствовать не “дизайн целиком”, а конкретные вещи:

- композицию;
- ритм секций;
- подход к typography;
- отношение текста и визуала;
- паттерн pricing;
- способ подачи CTA;
- настроение и материальность интерфейса.

## What Not To Do

- Не копировать страницу один в один.
- Не смешивать слишком много референсов без единой логики.
- Не брать Dribbble-shot как UX-истину.
- Не путать mood references и production-ready pattern references.

## Suggested Sources

### Production-oriented references

- Figma Community templates and resources: [Figma Templates](https://www.figma.com/templates/)
- Figma Community guide: [Figma Community Help](https://help.figma.com/hc/en-us/articles/360038510693-Guide-to-the-Figma-Community)
- Mobbin: [mobbin.com](https://mobbin.com/)
- Lapa Ninja: [lapa.ninja](https://www.lapa.ninja/)
- Land-book: [land-book.com](https://land-book.com/)
- One Page Love: [onepagelove.com](https://onepagelove.com/)
- Godly: [godly.website](https://godly.website/)

### Mood / concept sources

- Behance: [behance.net](https://www.behance.net/)
- Dribbble: [dribbble.com](https://dribbble.com/)

Правило:

- `Mobbin` и реальные live-site galleries полезнее для паттернов и UX;
- `Behance` и `Dribbble` лучше использовать для art direction, tone и visual language, но не как доказательство хорошей продуктовой структуры.

## Reference Log Template

```md
## Project / Page Name

### Primary references

| Link | Source | What to borrow | What not to borrow | Notes |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

### Secondary references

| Link | Source | What to borrow | What not to borrow | Notes |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
```

## Current Working Notes

### Primary internal references

| Project | Best use | What to borrow | Link |
| --- | --- | --- | --- |
| `Лен` | корпоративные лендинги, недвижимость, строительство | hero, плотная коммерческая подача, блок услуг, деловой ритм | [Open](https://www.figma.com/design/cCcBlBgbxwr99gD6Y0xLfL/%D0%9B%D0%B5%D0%BD?node-id=4004-895) |
| `Агрооператор` | B2B, логистика, агро, системные лендинги | чистая сетка, white-space, спокойный form-driven UX | [Open](https://www.figma.com/design/U6XxJNl8xJfhFZoe30JwME/%D0%90%D0%B3%D1%80%D0%BE%D0%BE%D0%BF%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80?node-id=2237-2918) |
| `Магадан` | horeca, эмоциональные бренды, событийная подача | настроение, гастрономическая визуальность, событийные блоки | [Open](https://www.figma.com/design/jXil58ygOd49Cw0AQGTcwC/%D0%9C%D0%B0%D0%B3%D0%B0%D0%B4%D0%B0%D0%BD?node-id=427-201) |
| `Франшизы — прототип` | новые длинные лендинги, структура до визуала | сценарное мышление, wireframe logic, CTA sequencing | [Open](https://www.figma.com/design/o1otG280jqMTiGKsA4Y99i/%D0%A4%D1%80%D0%B0%D0%BD%D1%88%D0%B8%D0%B7%D1%8B?node-id=1034-9) |
| `Франшизы — главная` | sales pages, franchise, коммерческая подача | hero, блок основателя, карточная структура, красный акцент | [Open](https://www.figma.com/design/o1otG280jqMTiGKsA4Y99i/%D0%A4%D1%80%D0%B0%D0%BD%D1%88%D0%B8%D0%B7%D1%8B?node-id=1029-219) |
| `Франшизы — доп. страница` | внутренние страницы, модульная структура | спокойный layout, модульные блоки, вторичный контент | [Open](https://www.figma.com/design/o1otG280jqMTiGKsA4Y99i/%D0%A4%D1%80%D0%B0%D0%BD%D1%88%D0%B8%D0%B7%D1%8B?node-id=1567-453) |
| `СК Интерком` | industrial/B2B, dark-tech, supply chain | темная атмосфера, зеленый акцент, отраслевые карточки | [Open](https://www.figma.com/design/mGb84XWwdb0kBuDUhAJMpB/%D0%A1%D0%9A-%D0%98%D0%BD%D1%82%D0%B5%D1%80%D0%BA%D0%BE%D0%BC?node-id=216-67) |

Пока список можно заполнять по мере реальных задач и расширять новыми файлами пользователя.

Рекомендуемый подход на каждую новую страницу:

1. один structural reference;
2. один stylistic reference;
3. один pattern reference.
