# Сайт AirMates (air-mates.co.uk)

Статический сайт для GitHub Pages. Сборка не нужна: файлы загружаются в репозиторий как есть.

## Что заполнить перед публикацией

Откройте файлы в любом текстовом редакторе и замените заглушки через «Найти и заменить».

| Заглушка | Где | На что заменить |
|---|---|---|
| `07XXX XXXXXX` | index.html | Телефон в обычном виде, например `07123 456789` |
| `+447XXXXXXXXX` | index.html | Тот же номер для кнопки звонка: `+44`, затем номер без первого нуля |
| `447XXXXXXXXX` | index.html (ссылка WhatsApp) | То же самое, но без `+` |
| `[REFCOM number]` | index.html, privacy.html | Номер сертификата REFCOM |
| `[Business address]` | index.html, privacy.html | Адрес для клиентов (по закону на сайте должен быть адрес) |

Почта на сайте: `support@air-mates.co.uk`. Проверьте, что такой ящик есть в Zoho, или замените адрес во всех файлах.

## Файлы

- `index.html` — главная страница
- `privacy.html` — политика конфиденциальности
- `404.html` — страница «не найдено»
- `CNAME` — домен для GitHub Pages (не удалять)
- `assets/` — стили, логотипы, шрифт Outfit (лицензия OFL, файл `assets/fonts/OFL.txt`)
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` — иконки
- `robots.txt`, `sitemap.xml` — для Google

## Публикация на GitHub Pages

1. Создайте публичный репозиторий, например `air-mates-site`.
2. Add file → Upload files → перетащите всё содержимое этой папки, включая папку `assets`. Нажмите Commit changes.
3. Settings → Pages → Source: Deploy from a branch → `main`, папка `/ (root)` → Save.
4. Там же, в Custom domain, укажите `air-mates.co.uk` → Save.
5. В Krystal (My Domains → air-mates.co.uk → DNS Records) добавьте записи. Записи MX и TXT для Zoho не трогайте.

| Тип | Имя | Значение |
|---|---|---|
| A | air-mates.co.uk | 185.199.108.153 |
| A | air-mates.co.uk | 185.199.109.153 |
| A | air-mates.co.uk | 185.199.110.153 |
| A | air-mates.co.uk | 185.199.111.153 |
| CNAME | www | ВАШ-ЛОГИН.github.io |

6. Когда GitHub покажет, что проверка DNS прошла (обычно от нескольких минут до 24 часов), включите Enforce HTTPS.
7. Рекомендуется: подтвердите домен в настройках аккаунта GitHub (Settings → Pages → Add a domain). GitHub выдаст TXT-запись, её нужно добавить в Krystal. Это защищает домен от захвата.

## Как менять текст

Откройте `index.html` в GitHub, нажмите на значок карандаша, исправьте текст и нажмите Commit changes. Сайт обновится примерно через минуту.
