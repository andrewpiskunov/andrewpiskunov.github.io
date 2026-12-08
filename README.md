# Страницы

Сайт на GitHub Pages: https://andrewpiskunov.github.io/

| Адрес | Что это | Откуда |
|---|---|---|
| `/ben-mishen/` | Бен Мишень — интерактивный лист персонажа (Корни НРИ) | собирается в проекте `Root-RPG-Ben-Mishen` (`python build/build_web.py`), файл `Бен Мишень — приложение.html` копируется сюда как `ben-mishen/index.html` |
| `/sexy-battle-wizards/` | Секси-боевые маги — зеркало призыва: генератор персонажей-коллажей, игровой стол, депеша для ведущего | собирается в проекте `sexy-battle-wizards` (`python tools/build.py`), файл `sexy-battle-wizards.html` копируется сюда как `sexy-battle-wizards/index.html`; рядом `preview.jpg` — картинка для превью ссылки |
| `/ten-candles/` | Десять свечей — вводный сайт для игроков: мир, правила, кости, мастерская выжившего | собирается в проекте `ten-candles-site` (`python tools/build.py`), файл `index.html` копируется сюда как `ten-candles/index.html`; рядом `preview.jpg` — картинка для превью ссылки (делается из `assets/raw/hero.png`, лежит в проекте как `assets/preview.jpg`) |
| `/feeding-plan/` | План прикорма — план ввода продуктов, дневник реакций и анализ | локальный файл `План прикорма.html` копируется сюда как `feeding-plan/index.html` |
| `/sleep-diary/` | Дневник Магнуса — режим сна с подсказками, окна бодрствования и нормы по месяцам, кормление, скачки роста | локальный файл `Дневник Магнуса.html` копируется сюда как `sleep-diary/index.html`; рядом `apple-touch-icon.png` — иконка для экрана «Домой» |

Каждая страница — один самодостаточный HTML-файл, без сборки на стороне GitHub (`.nojekyll`).

Рядом с `ben-mishen/index.html` лежат `favicon.png` и `apple-touch-icon.png` (иконка для экрана «Домой»; берутся из `art/icon_64.png` и `art/icon_180.png` проекта, их делает `build/make_icons.py`).
Открытое приложение само замечает новую версию: при запуске и при возвращении к нему сверяет метку `<meta name="build">` из начала страницы на сайте со своей и перезагружается. Отметки при этом не теряются.
