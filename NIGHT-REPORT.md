# Ночной отчёт — 2026-12-30

## Что сделано

Создан черновик страницы **cukr-szczecin.html** (Щецин) — следующий город в очереди
(Katowice, Szczecin, Lublin, Bydgoszcz, Białystok, Rzeszów). `cukr-katowice.html` уже
существовал в репозитории, активных веток `night/*` не было — поэтому взят **Szczecin**.

Структура и стиль скопированы с `cukr-lodz.html` (тот же шаблон, те же блоки,
сниппет `?from=` → `?start=`, кнопки бота с `?start=szczecin`). Страница **не**
добавлена в `sitemap.xml` и ссылок на неё с других страниц (index.html и т.д.) не
ставил — это решение владельца после проверки.

## Сеть

WebFetch и curl через agent-proxy работали (после первой неудачной попытки curl
напрямую на `www.szczecin.uw.gov.pl` — `ws_closed_mid_exchange`, но WebFetch на
`gov.pl` страницы прошёл нормально). Все факты ниже получены через WebFetch —
сам открыл официальные страницы, а не брал цифры из сниппетов поиска.

## Факты, проверенные напрямую (URL → что проверено)

1. **https://www.gov.pl/web/uw-zachodniopomorski/oplaty-skarbowe**
   - Счёт за **wydanie karty pobytu** (100 зл, льгота 50 зл для подтверждённых
     случаев): `66 1010 1599 0055 9722 3100 0000`, получатель Zachodniopomorski
     Urząd Wojewódzki (NBP O/O Szczecin). Цитата со страницы: «Opłatę za wydanie
     lub wymianę karty pobytu wnosisz na rachunek: …».
   - Счёт за **opłatę skarbową za udzielenie zezwolenia na pobyt** (340 зл,
     «pozostałe przypadki»): `20 1020 4795 0000 9302 0277 9429`, получатель
     Urząd Miasta Szczecin, Wydział Podatków i Opłat Lokalnych, pl. Armii
     Krajowej 1, 70-456 Szczecin.
   - Формулировки титула переказу для обеих оплат — процитированы дословно
     (с заменой «…» на имя/фамилию иностранца).
   - Льгота 50 зл относится только к карте, не к мину 340 зл (страница этого
     не описывает для 340 зл).

2. **https://www.gov.pl/web/uw-zachodniopomorski/informacje-dla-cudzoziemcow**
   и **https://www.gov.pl/web/uw-zachodniopomorski/pobyt-czasowy-na-terytorium-rp**
   — адрес ZUW (ul. Wały Chrobrego 4, 70-502 Szczecin), часы приёма
   (пн 8:00–18:00, вт–пт 8:00–15:00), телефон 91 44 12 000, email
   wsoim@szczecin.uw.gov.pl.

3. **https://www.gov.pl/web/udsc/CUKR-procedura** — общенациональные факты
   (используются и на других городских страницах): подача только онлайн через
   MOS, 60 дней на получение готовой карты после уведомления, иначе разрешение
   не будет получено, а карта аннулируется. Процитировано дословно по-польски.

## Важно: не включено в текст страницы, но стоит проверить владельцу

На странице **informacje-dla-cudzoziemcow** в момент проверки (30.12.2026, ночь)
было упоминание о **временной приостановке выдачи карт pobytu в Щецине из-за
технического сбоя системы** («do odrębnego zawiadomienia»). Это time-sensitive
информация, которая может устареть к утру или уже быть неактуальной — **не
стал вставлять в текст страницы**, чтобы не публиковать то, что может быть уже
снято. Оставил HTML-комментарий в `cukr-szczecin.html` (в блоке «Воєводське
управління») с URL для повторной проверки перед деплоем:
`https://www.gov.pl/web/uw-zachodniopomorski/informacje-dla-cudzoziemcow`.

## Плейсхолдеры

Нет — оба счёта для Щецина подтверждены напрямую через WebFetch на официальных
страницах gov.pl, плейсхолдеры `[СЧЁТ ... ПРОВЕРИТЬ]` не понадобились.

## Блокеры / что нужно от владельца

1. Проверить, снята ли приостановка выдачи карт в Щецине (см. выше) — на
   случай, если стоит добавить предупреждение на страницу.
2. Решить, когда добавлять `cukr-szczecin.html` в `sitemap.xml` и ставить
   перелинковку с `index.html` / других страниц городов.
3. Deploy делает владелец сам.
