# 🎩 Честный Эйб (Chestnyy Eyb)

Исходный код официального сайта инди-студии разработки мобильных игр и приложений **«Честный Эйб»**.

**Живая версия:** [chestnyyeyb.ru](https://chestnyyeyb.ru/)

<div align="center">

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-222222?logo=github)
![PageSpeed](https://img.shields.io/badge/PageSpeed-100%2F100-brightgreen)
![AI Ready](https://img.shields.io/badge/AI_Friendly-llms.txt-blue)

</div>

---

## 🛹 О студии

Студия названа в честь 16-го президента США Авраама Линкольна, известного под прозвищем «Честный Эйб» (Honest Abe). Это независимая студия одного человека (Чуткого), который в одиночку пишет код, создаёт пиксель-арт, придумывает сюжеты и отвечает на письма.

**Философия:** Создание честных, глубоких и качественных игр и приложений для Android. Без конвейера. С душой.

## 🎮 Проекты

- **HeroSkAge (В разработке):** Главная игра студии. Вселенная уличных экстремалов (скейтборды, BMX, ролики). Герои противостоят злой корпорации `Eidovyrex`.
- **Рассказы дядюшки Эйба:** Читалка коротких авторских рассказов.
  - [Google Play](https://play.google.com/store/apps/dev?id=6551827899764541510)
  - [RuStore](https://www.rustore.ru/catalog/developer/9qrgofwk)
  - [GetApps](https://global.app.mi.com/developer?id=1156139)
- **КвадроТактика:** Тактическая игра в кубики.
  - [Google Play](https://play.google.com/store/apps/dev?id=6551827899764541510)
  - [RuStore](https://www.rustore.ru/catalog/developer/9qrgofwk)
  - [GetApps](https://global.app.mi.com/developer?id=1156139)

## 🛠 Технологии

Сайт написан на чистом стеке без тяжёлых фреймворков для максимальной производительности и SEO:

- **HTML5**
- **CSS3** (Vanilla)
- **JavaScript** (Vanilla, ES5-совместимый для широкой поддержки)
- **Шрифты:** `.woff2` (единственный формат)

## ✨ Ключевые особенности

- ⚡ **Производительность:** 100/100 в PageSpeed Insights на десктопе, 98/100 на мобильных. Оптимизация шрифтов (`.woff2`, `preload`, `font-display: swap`), `lazy loading` изображений, критический CSS.
- 🌐 **Доступность (a11y):** Skip-link, `aria-label`, видимый фокус, поддержка `prefers-reduced-motion`, `prefers-contrast`, `forced-colors`. Отдельные файлы `a11y.css` и `a11y.js`.
- 🔍 **SEO и AI:** Микроразметка Schema.org (`Organization`), `sitemap.xml`, `robots.txt`, `canonical`, Open Graph, Twitter Cards и современный `llms.txt` для LLM-краулеров.
- 🛡️ **Безопасность:** Строгий Content Security Policy (CSP) и Referrer-Policy через meta-теги на всех страницах, принудительный HTTPS (Enforce HTTPS в настройках GitHub Pages), gzip-сжатие и кэширование. Cookie-баннер с отложенной загрузкой Google Analytics.
- 📱 **PWA-основа:** `manifest.json` с иконками, `theme-color`, `shortcuts`.

## 📁 Структура проекта

```text
.
├── index.html              # Главная страница
├── 404.html                # Страница ошибки 404
├── manifest.json           # Манифест PWA
├── robots.txt              # Правила для краулеров
├── sitemap.xml             # Карта сайта
├── llms.txt                # Описание для LLM
├── LICENSE                 # Лицензия MIT (только для кода)
├── NOTICE.md               # Уточнение про права на контент
├── README.md               # Этот файл
├── about/                  # О компании
├── contacts/               # Контакты
├── cooperation/            # Мастерская
├── copyright/              # Копирайт
├── development/            # Разработка
├── privacy/                # Политика конфиденциальности
├── requisites/             # Реквизиты
├── share/                  # Поделиться
├── terms/                  # Пользовательское соглашение
├── css/
│   ├── index.css           # Стили главной
│   ├── page.css            # Стили внутренних страниц
│   ├── cookie.css          # Стили cookie-баннера
│   └── a11y.css            # Стили доступности
├── js/
│   ├── index.js            # Скрипты главной
│   ├── page.js             # Скрипты внутренних страниц
│   ├── cookie.js           # Логика cookie и GA
│   └── a11y.js             # Улучшения доступности
├── fonts/
│   ├── Montserrat_0.woff2
│   └── BuyanRegular.woff2
└── images/
    ├── favicon/
    ├── Cookie/
    ├── Hero/
    └── og/
```

## 🚀 Запуск локально

Так как это статический сайт, для локального запуска достаточно использовать любой локальный сервер. Например, через расширение **Live Server** в VS Code, или через Python:

```bash
python -m http.server 8000
```

Затем откройте http://localhost:8000 в браузере.

## 📄 Лицензия

- **Код** распространяется под лицензией **MIT** — см. файл [LICENSE](LICENSE).
- **Контент** (тексты, изображения, персонажи, логотипы, истории) является интеллектуальной собственностью ООО «Честный Эйб» и защищён авторским правом. Подробнее — в файле [NOTICE.md](NOTICE.md) и на странице [Копирайт](https://chestnyyeyb.ru/copyright/).

## 📬 Контакты

- **Email:** [lincoln@chestnyyeyb.ru](mailto:lincoln@chestnyyeyb.ru)
- **Telegram:** [@ChestnyyEyb](https://t.me/ChestnyyEyb)
- **Сайт:** [chestnyyeyb.ru](https://chestnyyeyb.ru/)