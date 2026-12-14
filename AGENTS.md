# CRONA — заметки о проекте

## Деплой
- Репозиторий: github.com/cronaSpb/CRONA, ветка main.
- На хостинге reg.ru (server78) стоит git-копия: ~/www/crona-spb.com
- Деплой: пользователь открывает SSH (u0829035@server78.hosting.reg.ru) в своём PowerShell,
  команды даём по одной: `cd ~/www/crona-spb.com`, затем `git pull`.
- Пароль SSH знает только пользователь, вводит сам.

## Кэш
- reg.ru отдаёт CSS с Cache-Control: max-age=604800 (7 дней).
- Все ссылки на CSS в HTML имеют версию ?v=YYYYMMDD — при КАЖДОМ изменении CSS
  обязательно поднимать версию во всех HTML (иначе браузеры/телефоны покажут старое).
- На телефоне проверять в режиме инкогнито — обычные вкладки держат старую страницу в памяти.

## Локальный просмотр
- Локальный сервер: http://localhost:5500 (python http.server из корня репо).
- Скриншоты для проверки: headless Edge
  "/c/Program Files (x86)/Microsoft/Edge/Application/msedge.exe" --headless=new --disable-gpu --hide-scrollbars --window-size=W,H --virtual-time-budget=8000 --screenshot=out.png URL
  (минимальная ширина окна ~500px, для меньших ширин использовать iframe-прокладку шириной W).
- Телефон в той же Wi-Fi может открыть http://192.168.0.103:5500 (если не блокирует брандмауэр).

## Структура
- Главная: uhod-za-derevyami.html (+ .css/.js). Страницы cronirovanie, stabilizatsia-vetvey-derevev,
  uhod-lechenie-derevev используют общий footer-ai-styles.css.
- udalenie-derevev и H2O существуют в двух копиях: в корне и в подпапках (udalenie-derevev/, H2O/) — править обе.
- Lesnoy_code/ — отдельная страница со своими стилями; адаптив живёт в помеченном блоке
  «АДАПТИВ (пробный вариант)» в конце Lesnoy_code.css; бэкап в Lesnoy_code/_backup_before_adaptive/.

## Особенности
- Белая полоса над шапкой / прилипание меню лечится display: flow-root у header и .blak
  (сделано на главной; на cronirovanie/stabilizatsia/lechenie та же шапка — возможно, понадобится там).
- Веб-шрифт Caveat Bold лежит локально в fonts/ (woff2, кириллица+латиница),
  подключён в uhod-za-derevyami.css через @font-face; используется в .titles h1.
- Рукописный стек на мобильных (max-width: 900px): body { font-family: Bradley Hand, cursive }
  во всех страничных CSS (кроме Lesnoy — там он на всех ширинах изначально).
- Известная старая проблема: на Lesnoy_code ошибка в консоли $(...).validate is not a function —
  в папке нет js/jquery.validate.min.js (путь в HTML не совпадает). Не исправлено.
- HTML/CSS в репо с CRLF; при правках python'ом писать с newline='' чтобы не было диффа всего файла.
