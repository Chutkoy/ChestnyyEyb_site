# 🎩 Честный Эйб (Chestnyy Eyb)

[🌐 Открыть сайт](https://chestnyyeyb.ru) · [✉️ Написать](mailto:lincoln@chestnyyeyb.ru) · [💬 Telegram](https://t.me/ChestnyyEyb)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?logo=githubpages&logoColor=white)
![PageSpeed](https://img.shields.io/badge/PageSpeed-100/100-green)
[![AI Friendly](https://img.shields.io/badge/AI_Friendly-llms.txt-purple)](https://chestnyyeyb.ru/llms.txt)
![License](https://img.shields.io/badge/License-MIT-blue)

> [!IMPORTANT]
> **Без конвейера. С душой.**  
> Моя независимая студия: код, пиксель-арт, сюжеты и письма — всё создаётся лично мной, с вниманием к каждой детали.

Исходный код официального сайта инди-студии мобильных игр и приложений **«Честный Эйб»**.  
🔗 Живая версия: [chestnyyeyb.ru](https://chestnyyeyb.ru)

> 💡 *Название студии — дань уважения Аврааму Линкольну, чьи принципы честности и прямоты лежат в основе моего подхода к разработке.*

---

## 📑 Оглавление
1. [🎮 Проекты](#-проекты)
2. [🛠 Технологический стек](#-технологический-стек)
3. [📁 Структура проекта](#-структура-проекта)
4. [🚀 Локальный запуск](#-локальный-запуск)
5. [⚖️ Лицензия и права](#лицензия-и-права)
6. [📬 Контакты](#-контакты)

---

## 🎮 Проекты

| Проект | Платформа | Статус | Магазин |
| :--- | :---: | :---: | :--- |
| **Рассказы дядюшки Эйба** | Android | ✅ `Релиз` | [Google Play](https://play.google.com/store/apps/details?id=com.gameeyb.uncleabestories) · [RuStore](https://www.rustore.ru/catalog/app/com.gameeyb.uncleabestories) · [GetApps](https://global.app.mi.com/details?id=com.gameeyb.uncleabestories) |
| **КвадроТактика** | Android | ✅ `Релиз` | [Google Play](https://play.google.com/store/apps/details?id=com.gameeyb.quadrotactics) · [RuStore](https://www.rustore.ru/catalog/app/com.gameeyb.quadrotactics) · [GetApps](https://global.app.mi.com/details?id=com.gameeyb.quadrotactics) |
| **HeroSkAge** | Android | 🚧 `В разработке` | — |
| **НомерСлово** | Android | 🚧 `В разработке` | — |

---

## 🛠 Технологический стек

| Направление | Детали реализации |
| :--- | :--- |
| **Frontend** | `HTML5` · `CSS3` (Vanilla) · `JavaScript` (ES5, Vanilla) · `.woff2` |
| **Производительность** | `preload` шрифтов, `font-display: swap`, lazy loading, критический CSS. <br>🟢 **PageSpeed:** 100/100 (Desktop), 98/100 (Mobile) |
| **Доступность (a11y)** | Skip-link, `aria-label`, видимый фокус, `prefers-reduced-motion`, `prefers-contrast`, `forced-colors`. <br>📦 Модули: `a11y.css` + `a11y.js` |
| **SEO и AI-Ready** | Schema.org (`Organization`), `sitemap.xml`, `robots.txt`, `canonical`, Open Graph, Twitter Cards, `llms.txt`, `ai-catalog.json` |
| **Безопасность** | Строгий `CSP` и `Referrer-Policy` (через `<meta>`), форсированный HTTPS, cookie-баннер с отложенной загрузкой GA |
| **PWA-основа** | `manifest.json`, `theme-color`, `shortcuts` |

---

## 📁 Структура проекта

```text
.
├── index.html              # Главная страница
├── 404.html                # Страница ошибки 404
├── manifest.json           # Манифест PWA
├── robots.txt              # Правила для поисковых краулеров
├── sitemap.xml             # Карта сайта
├── llms.txt                # Описание для LLM-моделей
├── ai-catalog.json         # Структурированный каталог для AI-краулеров
├── app-ads.txt             # Верификация для рекламных сетей
├── LICENSE                 # Лицензия MIT (только для программного кода)
├── NOTICE.md               # Уточнение об авторских правах на контент
├── README.md               # Документация репозитория
├── 📂 about/               # О компании
├── 📂 contacts/            # Контакты
├── 📂 cooperation/         # Мастерская
├── 📂 copyright/           # Копирайт
├── 📂 development/         # Разработка
├── 📂 privacy/             # Политика конфиденциальности
├── 📂 requisites/          # Реквизиты
├── 📂 share/               # Поделиться
├── 📂 terms/               # Пользовательское соглашение
├── 📂 css/
│   ├── index.css           # Стили главной
│   ├── page.css            # Стили внутренних страниц
│   ├── cookie.css          # Стили cookie-баннера
│   └── a11y.css            # Стили доступности
├── 📂 js/
│   ├── index.js            # Скрипты главной
│   ├── page.js             # Скрипты внутренних страниц
│   ├── cookie.js           # Логика cookie и Google Analytics
│   └── a11y.js             # Улучшения доступности
├── 📂 fonts/
│   ├── Montserrat_0.woff2
│   └── BuyanRegular.woff2
└── 📂 images/
    ├── favicon/
    ├── Cookie/
    ├── Hero/
    └── og/
```

---

## 🚀 Локальный запуск

Так как это полностью статический сайт, для запуска достаточно любого локального HTTP-сервера.

> [!TIP]
> **Способ 1: VS Code**  
> Установите расширение [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) и нажмите `Go Live` в правом нижнем углу.
> 
> **Способ 2: Python**  
> Выполните в корневой папке проекта:
> ```bash
> python -m http.server 8000
> ```
> Затем откройте в браузере: http://localhost:8000

---

## Лицензия и права

> [!WARNING]
> **Важное разделение прав:**
> - 💻 **Программный код** распространяется под открытой лицензией **MIT**. См. файл [LICENSE](LICENSE).
> - 🎨 **Контент** (тексты, изображения, персонажи, логотипы, истории, название "Честный Эйб") является исключительной интеллектуальной собственностью **ООО «Честный Эйб»** и защищён авторским правом. Использование без письменного разрешения запрещено. Подробнее: [NOTICE.md](NOTICE.md) и страница [Копирайт](https://chestnyyeyb.ru/copyright/).

---

## 📬 Контакты

| Канал | Ссылка |
| :--- | :--- |
| 📧 **Email** | [lincoln@chestnyyeyb.ru](mailto:lincoln@chestnyyeyb.ru) |
| ✈️ **Telegram** | [@ChestnyyEyb](https://t.me/ChestnyyEyb) |
| 🌐 **Сайт** | [chestnyyeyb.ru](https://chestnyyeyb.ru) |

<br>
<div align="center">
  <sub>Сделано с 🎩 и душой в студии «Честный Эйб»</sub>
</div>