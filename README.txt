DIGITAL STUDIO: сайт, готовий до публікації
=============================================

Що всередині
  index.html            сам сайт (усі тексти, стилі й логіка в одному файлі)
  fonts/                шрифт Manrope (з українською кирилицею)
  media/                19 робіт: .mp4 (720p) + .jpg обкладинки, скриншот кейсу
  favicon.svg, apple-touch-icon.png   іконка вкладки
  og-image.jpg          прев'ю, яке показується, коли кидаєш посилання в Telegram/Instagram

Сайт статичний: ні сервера, ні бази не треба. Підійде будь-який хостинг статики.

ЯК ОПУБЛІКУВАТИ (найпростіше, безкоштовно)
  Netlify:  app.netlify.com/drop → перетягнути всю папку digital-studio-site у вікно.
            Через хвилину буде посилання виду ваша-назва.netlify.app.
            Свій домен: Site settings → Domain management.
  Vercel:   vercel.com → Add New → Project → завантажити папку (або через GitHub).
  Cloudflare Pages: dash.cloudflare.com → Workers & Pages → Create → Pages → Upload assets.

Важливо
  • Відкривати index.html подвійним кліком не варто: відео й шрифти можуть не підвантажитись.
    Для перевірки на компʼютері: у Терміналі в цій папці  python3 -m http.server 8000
    і відкрити http://localhost:8000
  • Після публікації на своєму домені впишіть повну адресу в og:image в index.html
    (напр. https://вашдомен.com/og-image.jpg), щоб прев'ю в месенджерах точно спрацювало.
  • Вага папки ~110 МБ (через відео). Для Netlify/Vercel/Cloudflare це нормально.

ЯК ДОДАТИ ВІДГУК
  В index.html знайти масив  const REVIEWS=[...]  і додати рядок за зразком:
  {n:'Імʼя',c:'#65aadd',t:'Текст відгуку',tm:'14:20'},
  (або просто надішліть скриншот, я вставлю)

ЯК ДОДАТИ / ЗМІНИТИ РОБОТУ
  Покласти відео й обкладинку в media/ з однаковою назвою (назва.mp4 + назва.jpg)
  і додати рядок у масив ALL в index.html (там є приклади, тексти трьома мовами).

Контакти на сайті: Telegram t.me/stastimche, Instagram instagram.com/t1mche.s15
