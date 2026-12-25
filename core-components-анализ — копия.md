# Анализ `@alfalab/core-components` (core-ds/core-components)

Источник: https://github.com/core-ds/core-components  
Storybook: https://core-ds.github.io/core-components/

---

## 1. Что это

Корпоративная React-библиотека UI дизайн-системы Альфа-Банка (орг `core-ds`, пакеты `@alfalab/*`).

| | |
|---|---|
| Лицензия | MIT |
| Документация | https://core-ds.github.io/core-components/ |
| Актуальный umbrella | `@alfalab/core-components@50.48.0` (16.12.2026) |
| Стек | TypeScript, CSS Modules / CSS vars, Storybook 7, Yarn 4 workspaces, Changesets, Rollup |
| React | peer 16.9–19 |
| Stars / forks | ~141 / ~80 |
| Open issues | ~79 |

Модель поставки: umbrella **или** точечные пакеты (`@alfalab/core-components-button` и т.д.).

```bash
yarn add @alfalab/core-components          # всё
yarn add @alfalab/core-components-button   # точечно
```

```jsx
import { Button } from '@alfalab/core-components-button';
// или
import { Button } from '@alfalab/core-components/button';
```

### Каталог компонентов (по Storybook)

| Группа | Примеры |
|---|---|
| Кнопки | Button, IconButton, PickerButton, Link |
| Ввод | Input, AmountInput, Select, Phone, Checkbox, Switch, Tag… |
| Дата/время | Calendar, UniversalDateInput, CalendarRange |
| Файлы | Dropzone, FileUploadItem, Attach |
| Модалки | Modal, SidePanel, BottomSheet, Tooltip, Popover |
| Прогресс | ProgressBar, Spinner, Skeleton |
| Уведомления | Toast, Plate, Notification, SystemMessage |
| Auth UX | PassCode, PatternLock, Confirmation |
| Навигация | Tabs, Pagination, TabBar, Steps |
| Данные | Table, Amount, Gallery, Chart, Accordion |
| Лейаут | Gap, Space, Grid |
| Текст | Typography, Markdown, List |

Банковская специфика: `Amount` / `AmountInput`, `BankCard`, `InternationalPhoneInput`, `PassCode`.

### Качество и процесс

- Jest + Testing Library, SSR-тесты, screenshot tests (Playwright + jest-image-snapshot)
- Storybook 7 + a11y addon
- CI: lint, unit, screenshots, package sizes, release, demo-deploy на PR
- Coveralls, BrowserStack
- Codemod для миграций, MCP-пакет для агентов
- Браузеры: последние 2 стабильные + Android 6+, iOS 14+

### Экосистема core-ds

Рядом: `ui-primitives`, иконки (`@alfalab/icons-glyph`), `arui-scripts`, `arui-presets-lint`, `bridge-to-native`, `stylelint-core-vars`. Частый сосед — `arui-private`; версии `@alfalab/core-components` лучше выравнивать через `resolutions`.

---

## 2. Слабые стороны / риски для чужого продукта

### 2.1. Визуальный язык и копирайт заточены под Альфу

Не нейтральный UI kit (не shadcn/Radix). Это реализация фирменного DS Альфы: формы, отступы, типографика (Styrene / Alfa Interface), палитры, плотность интерфейса — из их Figma и продуктовых линий.

Доказательства:

- темы продуктов: `corp`, `click`, `site`, `mobile`, `intranet` — названия внутренних продуктов Альфы;
- палитры: `bluetint`, `indigo`, плюс `pfm`, `students` — сегменты банка;
- компоненты: `BankCard`, `Amount`, `PassCode`, `PatternLock` — банковский UX;
- документация цветов: имя токена берёшь из Figma Альфы, иначе «спроси у дизайнера».

| Слой | Что происходит |
|---|---|
| Визуал | Экраны начинают выглядеть «как интернет-банк Альфы» |
| Дизайн | Нужны их Figma или постоянный override CSS |
| UX-паттерны | Подписи, размеры контролов, плотность — под их кабинеты |
| Ребрендинг | «Перекрасить кнопки» недостаточно: радиусы, шрифты, motion — часть ДНК |

Практика: взять Button/Input «как есть» = визуальный долг. Варианты: (а) fork + полный retheme, (б) смотреть только API/идеи, (в) не брать DS целиком.

### 2.2. Сложная система тем/токенов — высокий порог входа

Не один `ThemeProvider`, а связка:

1. **Пакет vars** — сотни CSS-переменных (цвета, тени, gaps, typography).
2. **Пакет themes** — миксины продуктовых тем поверх vars + оверрайды компонентов.
3. **Палитры** — bluetint / indigo / decorative / …; default = bluetint.
4. **Dark** — отдельный слой; только на всю страницу.
5. **Inverted** — не dark, а отдельный режим компонента.
6. **Сборка** — PostCSS (`color-mod`, mixins); wizard учитывает `arui-scripts`, keep/drop CSS vars.

Официальные ограничения:

- на странице — **одна** тема;
- на странице — **одна** палитра (иначе переменные перетирают друг друга);
- dark ≠ «тёмная карточка» — для этого inverted.

Плюс исторический разрыв: с v49 пути импорта тем сломались (`@alfalab/core-components/themes/...` → `@alfalab/core-components-themes/...`).

→ **Разбор «чем обусловлено» — раздел 3.**

### 2.3. Тяжёлый монорепо и внутренние конвенции

GitHub API `size` ≈ 767 036 KB (~750 MB) — размер **git-репозитория** (история, image snapshots скриншот-тестов, Storybook assets), **не** размер `node_modules` после `yarn add`.

| Что реально бьёт | Как |
|---|---|
| Clone для контрибьюта / fork | Долго, много `__image_snapshots__` |
| Понимание кода | Сотни пакетов, свои `bin/*`, codegen, changesets, variants |
| Зависимость от экосистемы | `@alfalab/hooks`, icons-glyph, lint-preset, часто `arui-scripts` |
| CI-конвенции | screenshot-тесты, package-sizes, demo-deploy — чужие процессы |

Риск не в том, что npm раздувает бандл на 700 MB, а в том, что **владение/кастомизация исходников** и вход в процесс разработки очень тяжёлые.

### 2.4. Дубли версий в бандле при невыровненных транзитивах

фАрхитектура: umbrella + много `@alfalab/core-components-*` со своими semver. Соседние либы (явно в docs: `arui-private`) тоже зависят от core-components.

Если версии не совпадают — в бандле несколько копий: размер **и** «неожиданные последствия». Лечат через Yarn/npm `resolutions` / `overrides`.

Почему последствия реальны:

- React context / portals / modal stack из разных копий не шарят состояние;
- CSS с одинаковыми именами из двух версий — гонка порядка в бандле;
- тема из v49 + компонент из v50 — кейс из troubleshooting;
- локально «зелёно», прод-бандл — другой порядок чанков.

Риск усиливается при внутренних пакетах на старом core-components, точечной установке без выравнивания themes/vars, отсутствии дисциплины lockfile.

### Сводка критичности

| Риск | Для npm-only «кнопка в форме» | Для «наш UI = этот DS» |
|---|---|---|
| Язык Альфы | Средний (визуальный диссонанс) | Критичный |
| Темы/токены | Высокий, если нужен свой бренд | Критичный |
| Тяжёлый монорепо | Низкий (не клонируете) | Высокий при fork |
| Дубли версий | Средний/высокий с транзитивами | Высокий без resolutions |

Слабые стороны — не про «плохой код», а про **product-fit**. Библиотека оптимизирована под продукты Альфы и их toolchain.

---

## 3. Плотнее по п.2: чем обусловлена сложность темизации

Сложность не случайная, а следствие **орг. и продуктовых ограничений Альфы**.

### 3.1. Много продуктов — одна кодовая база компонентов

В банке несколько визуальных линий (corp, click, site, mobile, intranet). Компоненты общие, «шкура» разная.

В `packages/themes/src/mixins/`:

- корневые темы: `corp.css`, `click.css`, `site.css`, `mobile.css`, `intranet.css`, `dark.css`;
- **покомпонентные** оверрайды: `mixins/button/`, `input/`, `select/`, `calendar/`, …

У пакета Button в `package.json` есть `buildThemes: ["site"]` — часть тем собирается в артефакт компонента. Wizard темизации — дерево решений «какой продукт / vars в проде / dark / arui-scripts».

**Итог причины:** multi-product DS без отдельных библиотек → матрица «тема × компонент», а не один файл токенов.

### 3.2. Два уровня токенов: vars vs themes

| Слой | Роль | Пример |
|---|---|---|
| `vars` | сырые дизайн-токены (цвета, тени, gaps, typography) | `colors-bluetint.css` ~82 KB, `colors-indigo.css` ~93 KB |
| `themes` | продуктовая сборка: миксины → `:root` + оверрайды компонентов | `theme-corp`, per-component mixins |

Палитр много: bluetint, indigo, decorative, qualitative, sequential, pfm, students, promo, superapp, x5, monochrome + dark-варианты. Default — bluetint.

Ограничение «одна палитра на страницу»: имена переменных **пересекаются**; в одном CSS-бандле побеждает последний импорт.

**Итог причины:** shared token names + несколько палитр = нельзя «просто смешать» без изоляции бандлов.

### 3.3. Dark ≠ inverted; dark только глобально

Документация: dark перекрашивает **всю страницу**; локально тёмный блок — это **inverted** компонента, не dark mode.

Причина: токены dark завязаны на page-level `:root` / html-класс, а не на scoped theme context в React. Архитектура CSS-first, не React ThemeProvider с вложенными темами.

### 3.4. Исторический CSS-пайплайн (arui-scripts / PostCSS)

Сборка тем (`bin/build-themes.mjs`) — не «скопировать CSS»:

1. PostCSS import
2. **mixins** → разворот в `:root`
3. `color-mod()` (shade/tint/alpha) с `unresolved: 'throw'`
4. Дублирование импортов vars в каждый theme-файл, потому что `postcss-custom-properties` **в arui-scripts подставляет значения** и без дублей теряет переменные

Wizard спрашивает «есть ли arui-scripts» и «оставлять ли CSS vars в проде» — у продуктов разные стратегии: runtime vars vs compile-time flatten.

**Итог причины:** темизация заточена под их сборщик; без него чужой Vite/Webpack/CRA должен воспроизвести тот же PostCSS-стек или получить «немые» переменные / битые hover-цвета.

### 3.5. Figma как источник истины, код — проекция

Цвета и типографика: имя токена / стиля берётся из сайдбара Figma; нет имени — «спроси дизайнера». Есть token-converter. Типографика — тройной контракт: React `Typography.*` + CSS mixins + отдельно Alfa Interface Sans / Styrene / system (+ `systemCompat`, отдельные `alfasans-*.css` бандлы).

**Итог причины:** DS обслуживает синхрон дизайн↔код внутри Альфы; для внешнего продукта без их Figma-пайплайна вход в токены непрозрачен.

### 3.6. Эволюция пакетов (breaking по путям, не только по API)

С v49 темы живут в `@alfalab/core-components-themes`, не в umbrella. CSS в umbrella «исторически не всегда валидный»; к v50 — переход на валидный CSS. Сложность растёт ещё и **миграционным долгом**: документация и чужие интеграции держат несколько эпох импортов.

### 3.7. Сводка: почему порог входа высокий

```
Много продуктов Альфы
    → матрица тем × компонентов
Дизайн-токены (vars) + продуктовые оболочки (themes)
    → два слоя + пересекающиеся имена палитр
CSS-first + :root
    → dark только глобально; нет дешёвого scoped retheme
Привязка к arui-scripts / PostCSS mixins / color-mod
    → чужой toolchain = ручная воспроизводимость
Figma-имена как контракт
    → без их дизайна непонятно, что переопределять
История v49/v50 путей
    → ломающиеся импорты при апгрейде
```

Для чужого продукта: стоимость «подключить и перекрасить» часто сопоставима с «собрать свой UI на простых токенах», потому что сложность обусловлена **орг. multi-product моделью банка**, а не универсальной архитектурой темизации.

---

## 4. Когда имеет смысл / когда нет

| Сценарий | Вердикт |
|---|---|
| Продукт в экосистеме Альфы | Да |
| Нужны банковские паттерны как reference | Смотреть точечно (Amount, upload, modal) |
| Свой бренд / кабинеты (напр. VDP) целиком на этом DS | Обычно нет — дорого по визуалу и токенам |

### Сильные стороны (для баланса)

- Зрелый DS с банковскими паттернами и dense UI
- Tree-shakeable пакеты, отдельные версии
- Сильный контур визуальных регрессий и темизации
- Открытый MIT, активные релизы
