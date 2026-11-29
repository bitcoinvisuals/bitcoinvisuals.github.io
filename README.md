# bitcoinvisuals.github.io

Статичный сайт лаунчера Bitcoin Visuals на GitHub Pages: `https://bitcoinvisuals.github.io/`.

## Как опубликовать

1. Создай на GitHub репозиторий с именем `bitcoinvisuals.github.io` и сделай его публичным.
2. Загрузи в него содержимое этой папки (без `.git` и без EXE).
3. Открой **Settings → Pages** и выбери **Deploy from a branch** → `main` / `root` → Save.
4. Через 1–2 минуты сайт будет доступен по адресу `https://bitcoinvisuals.github.io/`.

Файл `.nojekyll` уже создан — он отключает обработку Jekyll и сохраняет служебные файлы как есть.

## Скачивание лаунчера

Инсталлятор ~1 ГБ не хранится в репозитории. Кнопка «Скачать лаунчер» ведёт на:

`https://github.com/bitcoinvisuals/bitcoinvisuals.github.io/releases/latest`

Загрузи EXE в **Releases** этого репозитория. Если файл скачивается по прямой ссылке, замени `href` кнопки в `index.html` на неё.

## Если позже появится домен bitcoinvisuals.pro

1. Купи домен и добавь CNAME `www` → `bitcoinvisuals.github.io` и A-записи GitHub Pages:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
2. В **Settings → Pages → Custom domain** укажи `bitcoinvisuals.pro`.
3. Включи **Enforce HTTPS**.
4. Замени в `index.html`, `robots.txt` и `sitemap.xml` адрес `https://bitcoinvisuals.github.io/` на `https://bitcoinvisuals.pro/`.

## Структура

- `index.html` — страница
- `styles.css` — стили
- `script.js` — мобильное меню, FAQ, анимации, копирование пути
- `robots.txt`, `sitemap.xml` — для поисковиков
- `.nojekyll` — конфигурация GitHub Pages
- `.gitignore` — исключает EXE из репозитория
