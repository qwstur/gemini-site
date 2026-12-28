# gemini-site

> **Дизайн-ДНК и 3D-спецификация для editorial luxury лендингов на Three.js.**
> Шрифты, студийные переливания, стекло, пружинная физика, процедурные софтбоксы, PBR-материалы и скролл-хореография — всё в одном готовом файле [`gemini-site.md`](./gemini-site.md).

[![Live Demo](https://img.shields.io/badge/Live%20Demo-%D0%91%D0%B5%D0%BB%D0%BE%D0%B5%20%D0%97%D0%BE%D0%BB%D0%BE%D1%82%D0%BE-0f4596?style=for-the-badge)](https://qwstur.github.io/sgushchenka-3d/)
[![Reference Repo](https://img.shields.io/badge/Reference-sgushchenka--3d-08295c?style=for-the-badge&logo=github)](https://github.com/qwstur/sgushchenka-3d)
[![License: MIT](https://img.shields.io/badge/License-MIT-b88132?style=for-the-badge)](./LICENSE)

---

## О чём это

**`gemini-site`** — не навык и не плагин, а **открытый дизайн-референс**: живой разбор визуальных решений, благодаря которым [интерактивный 3D-сайт «Белое Золото»](https://qwstur.github.io/sgushchenka-3d/) выглядит как журнальная / Awwwards-реклама продукта.

Открываешь [`gemini-site.md`](./gemini-site.md), кидаешь его в контекст или берёшь готовый мини-промпт в конце файла — и собираешь новый 3D-лендинг (парфюм, часы, наушники, напиток, гаджет) в том же уровне визуальной чистоты.

---

## Что внутри

| Раздел в [`gemini-site.md`](./gemini-site.md) | Содержание |
|---|---|
| **1. Философия стиля** | Editorial luxury × предметная студийная фотосъёмка, воздух и контраст без кислотного неона |
| **2. Типографика** | Кириллическая тройка **`Cormorant Garamond`** + **`Manrope`** + **`IBM Plex Mono`**, `clamp()` и обновление Canvas-текстур через `document.fonts.ready` |
| **3. Палитры и переливания** | Полные CSS-токены для двух тем (`classic` / `boiled`), 3-слойный фон (радиальное пятно, виньетка, SVG-зерно `0.038`), `backdrop-filter: blur(18px)` |
| **4. Движение и скролл** | Пружинный `linear(...)`, нативный `animation-timeline: scroll()` и `view()` с `IntersectionObserver`-фолбэком, `prefers-reduced-motion` и кнопка паузы |
| **5. 3D-свет и PBR** | `ACESFilmicToneMapping`, процедурные софтбоксы и негативные флаги через `PMREMGenerator`, 5-точечный свет, параметры жести, лака и крема |
| **6. Геометрия и детали** | `LatheGeometry`, Canvas2D-этикетка `2048×1024` с `roughnessMap`/`bumpMap`, двухфазный шарнир крышки, лента `CatmullRomCurve3`, 14 макро-капель |
| **7. UX и композиция** | Hero Split, `pointer-events`-слойность, 6 глав с чередованием сторон, `touch-action: pan-y`, плавающий док, нативный `<dialog closedby="any">` |
| **8. Мини-промпт** | Копируемый шаблон для быстрого старта нового 3D-сайта в этом же стиле |

---

## Палитры референса

### Classic — Фарфор и кобальт
![#edf2f8](https://img.shields.io/badge/bg-%23edf2f8-edf2f8?style=flat-square)
![#fbfdff](https://img.shields.io/badge/spot-%23fbfdff-fbfdff?style=flat-square)
![#0d1d36](https://img.shields.io/badge/ink-%230d1d36-0d1d36?style=flat-square)
![#0f4596](https://img.shields.io/badge/accent-%230f4596-0f4596?style=flat-square)
![#08295c](https://img.shields.io/badge/deep-%2308295c-08295c?style=flat-square)
![#b88132](https://img.shields.io/badge/gold-%23b88132-b88132?style=flat-square)

### Boiled — Топлёный крем и карамель
![#f3e8da](https://img.shields.io/badge/bg-%23f3e8da-f3e8da?style=flat-square)
![#fff9f0](https://img.shields.io/badge/spot-%23fff9f0-fff9f0?style=flat-square)
![#2c170b](https://img.shields.io/badge/ink-%232c170b-2c170b?style=flat-square)
![#8c4516](https://img.shields.io/badge/accent-%238c4516-8c4516?style=flat-square)
![#5a2809](https://img.shields.io/badge/deep-%235a2809-5a2809?style=flat-square)
![#c6832d](https://img.shields.io/badge/gold-%23c6832d-c6832d?style=flat-square)

---

## Быстрый старт

1. Открой [`gemini-site.md`](./gemini-site.md).
2. Скопируй весь файл (или блок из **раздела 8 «Мини-шаблон промпта»**) в свой чат с ИИ-ассистентом.
3. Подставь свой продукт, название бренда и палитру — архитектура света, шрифтов, стекла и скролл-хореографии сохранится.

---

## Состав репозитория

```text
gemini-site/
├── README.md          # Обзор и визуальная витрина
├── gemini-site.md     # Полная дизайн-ДНК и 3D-спецификация
└── LICENSE            # Лицензия MIT
```

## Ссылки

- **Живой сайт-референс:** https://qwstur.github.io/sgushchenka-3d/
- **Исходники сайта-референса:** https://github.com/qwstur/sgushchenka-3d

---

Распространяется под лицензией [MIT](./LICENSE) © 2026 [qwstur](https://github.com/qwstur).
