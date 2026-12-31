# Ночной отчёт — 2026-12-31

## Задача
(A) Черновик страницы следующего города из очереди (Katowice, Szczecin, Lublin, Bydgoszcz, Białystok, Rzeszów).

Katowice уже существовал в репозитории (`cukr-katowice.html`), веток `night/*` в `git branch -r` не было. Следующий в очереди без файла — **Szczecin**. Создан файл `cukr-szczecin.html` по структуре и стилю `cukr-lodz.html` (тот же шаблон, блоки, сниппет `?from=`, ссылки на бота с `?start=szczecin`).

Страница **не добавлена** в `sitemap.xml` и на неё **не поставлены ссылки** с других страниц — по заданию это делает владелец после проверки.

## Сеть
WebFetch и `curl` работали нормально (без EGRESS_BLOCKED) — все факты ниже проверены прямым чтением официальных страниц (WebFetch + сырой HTML через `curl`, двойная проверка grep'ом по скачанному HTML), а не по сниппетам поисковика.

## Факты, проверенные напрямую (с указанием URL)

Источник: **https://www.gov.pl/web/uw-zachodniopomorski/oplaty-skarbowe** (скачан через curl, числа подтверждены в сыром HTML):

- Счёт **340 зл** (opłata skarbowa за «zezwolenie na pobyt czasowy – pozostałe przypadki»): получатель **Urząd Miasta Szczecin, Wydział Podatków i Opłat Lokalnych, pl. Armii Krajowej 1, 70-456 Szczecin**, счёt **20 1020 4795 0000 9302 0277 9429**. Цитата со страницы: «Opłaty skarbowe za udzielenie zezwoleń na pobyt... wnosisz w kasie organu podatkowego – Urzędu Miasta Szczecin – albo na rachunek... Nr rachunku: 20 1020 4795 0000 9302 0277 9429».
- Счёт **100 зл** (opłata za wydanie lub wymianę karty pobytu): получатель **Zachodniopomorski Urząd Wojewódzki, NBP O/O Szczecin**, счёт **66 1010 1599 0055 9722 3100 0000**. Цитата: «Opłatę za wydanie lub wymianę karty pobytu wnosisz na rachunek:... Nr rachunku: 66 1010 1599 0055 9722 3100 0000... Wydanie lub wymiana karty pobytu 100 zł».
- Формулировки титула переказу — обе взяты дословно со страницы (приведены в тексте HTML).

Источник: **https://www.gov.pl/web/uw-zachodniopomorski/informacje-dla-cudzoziemcow** (curl + grep):

- Адрес управления: **ul. Wały Chrobrego 4, 70-502 Szczecin**.
- Общий телефон: **222 500 109**, рабочие дни 8:00–15:00.
- Инфолиния для иностранцев: **91 44 12 000**, круглосуточная автоматическая, со страницы: «mogą występować czasowe przerwy w działaniu Infolinii dla Cudzoziemców» (возможны временные перерывы) — это предупреждение включено в текст страницы.
- Выдача карт в головном офисе в Щецине возобновлена (цитата: «Przywrócono możliwość wydawania kart pobytu w siedzibie Zachodniopomorskiego Urzędu Wojewódzkiego w Szczecinie»). Отдельного расписания/кабинета для выдачи карт на странице НЕ нашёл — в текст страницы такое не включал, вместо этого написано «уточните по телефону».

Источник: **https://mos.cudzoziemcy.gov.pl/urzedy-wojewodzkie/zachodniopomorski/** — подтверждено название отдела (Wydział Spraw Obywatelskich i Cudzoziemców) и что банковских реквизитов там нет (это только справочник контактов воеводств).

Источник: **https://www.gov.pl/web/udsc/CUKR-procedura** (curl + grep, уже использовался в существующих страницах) — подтверждены общие по стране факты: подача через MOS онлайн, подпись (profil zaufany / kwalifikowany podpis / podpis osobisty), правило 60 дней на получение карты с аннулированием карты при просрочке, обе оплаты — на разные счета.

## Оставлено как плейсхолдер / не включено
Ничего не оставлено плейсхолдером — оба счёта найдены и подтверждены напрямую на официальной странице `oplaty-skarbowe`. Не включены (во избежание выдумывания):
- Email управления в Щецине (на странице указан email только делегатуры в Кошалине — `delegatura@zuw.szczecin.uw.gov.pl`, он относится не к Щецину, поэтому в текст НЕ попал).
- Точный кабинет/часы выдачи готовых карт в Щецине (на официальной странице не нашёл отдельного расписания — явно сказано в тексте «уточните по телефону», без выдумывания часов).

## Блокеры
Нет. Страница готова, факты по обоим счетам подтверждены напрямую.

## Что осталось владельцу
- Проверить черновик `cukr-szczecin.html` (стиль, ссылки, тон).
- Добавить страницу в `sitemap.xml` и поставить перелинковку с других страниц (`cukr-lodz.html`, `cukr-gdansk.html` и т.п.), если всё устраивает.
- Задеплоить.
