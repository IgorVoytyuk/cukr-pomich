# NIGHT-REPORT — 2026-12-21

## Що зроблено
Задача (A): створено чернетку сторінки наступного міста з черги — **Щецин** (Katowice в черзі вже існував як `cukr-katowice.html`, тому наступний — Szczecin; Lublin, Bydgoszcz, Białystok, Rzeszów файлів і night/*-гілок теж не мали).

Новий файл: `cukr-szczecin.html` — структура, стиль, блоки і скрипт `?from=` скопійовані з `cukr-lodz.html` (UA+RU, однакові секції, кнопка бота з `?start=szczecin`).

Сторінку **НЕ** додано в `sitemap.xml` і на неї **НЕ** проставлено лінків з інших сторінок — це робить власник після перевірки, як і вимагалося.

## Мережа
Проксі не блокував зовнішні запити цієї ночі: і `curl`, і `WebSearch`/`WebFetch` працювали нормально (перевірено `curl` на gov.pl та google.com — 200 OK).

## Факти, перевірені напряму (curl/WebFetch, з контекстом «karta pobytu» / «zezwolenie na pobyt»)
Джерело для всіх пунктів нижче — офіційні сторінки **gov.pl/web/uw-zachodniopomorski** (Zachodniopomorski Urząd Wojewódzki w Szczecinie), відкриті напряму через `curl`/`WebFetch` цієї ночі:

- **340 зл (opłata skarbowa):**
  рахунок `20 1020 4795 0000 9302 0277 9429`, отримувач Urząd Miasta Szczecin, Wydział Podatków i Opłat Lokalnych, pl. Armii Krajowej 1, 70-456 Szczecin.
  Джерело: https://www.gov.pl/web/uw-zachodniopomorski/oplaty-skarbowe (рядок «Zezwolenie na pobyt czasowy – pozostałe przypadki — 340 zł»), підтверджено також на https://www.gov.pl/web/uw-zachodniopomorski/pobyt-czasowy-na-terytorium-rp («Opłata skarbowa za udzielenie zezwolenia na pobyt czasowy wynosi 340 PLN»).
- **100 зл (за видачу карти):**
  рахунок `66 1010 1599 0055 9722 3100 0000`, отримувач Zachodniopomorski Urząd Wojewódzki, NBP O/O Szczecin.
  Джерело: https://www.gov.pl/web/uw-zachodniopomorski/oplaty-skarbowe (розділ «Opłata za kartę pobytu»).
- **Титул переказу** — дослівно з тієї ж сторінки: «opłata za udzielenie zezwolenia na pobyt czasowy dla …» і «opłata za wydanie karty pobytu dla …».
- **Адреса/контакти відділу:** Wydział Spraw Obywatelskich i Cudzoziemców, ul. Wały Chrobrego 4, 70-502 Szczecin; години пн 8:00–18:00, вт–пт 8:00–15:00; інфолінія 91 44 12 000 (цілодобова); загальний телефон управління 222 500 109 (будні 8:00–15:00); e-mail wsoim@szczecin.uw.gov.pl.
  Джерела: https://www.gov.pl/web/uw-zachodniopomorski/pobyt-czasowy-na-terytorium-rp та https://www.gov.pl/web/uw-zachodniopomorski/informacje-dla-cudzoziemcow

Усі номери рахунків і текст перевірено двічі: через WebFetch-сумаризацію і повторно через прямий `curl` + `grep` по сирому HTML сторінки (щоб виключити помилку моделі-сумаризатора).

## Що залишилось плейсхолдером / не перевірено
- Можливість і години оплати **100 зл готівкою в касі** воєводського управління — офіційна сторінка про це не говорить (мовчання, не заперечення), тому в тексті сторінки явно написано, що це не вказано, замість вигаданих годин.
- Години роботи **каси Urzędu Miasta Szczecin** для оплати 340 зл — сторінка каже «в касі» без конкретних годин, в тексті це також чесно зазначено без вигаданих даних.
- Пільгова ставка 50 зл за карту (для осіб, які мають право на пільгу) згадана на сторінці оплат, але окремо на сторінку міста не винесена — не додавав, щоб не перевантажувати і не помилитись з умовами пільги.

## Блокери
Немає. Черга міст не вичерпана — Katowice вже був готовий, Szczecin зроблено цієї ночі; залишились Lublin, Bydgoszcz, Białystok, Rzeszów на наступні ночі.
