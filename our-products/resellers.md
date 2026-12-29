---
description: "Оптовые условия для реселлеров резидентских прокси ShardX. Как получить тестовый трафик, подключить свой домен и управлять доступом клиентов через API."
icon: handshake
---

# Возможности для реселлеров

Более 14 прокси-сервисов уже продают резидентские прокси ShardX. Вы можете выдавать прокси на своём домене и сохранить привычный для клиентов формат логина. Через [ShardX API](https://docs.shardx.com/shardx-api/residential-proxies) можно показывать в своей панели число доступных устройств по локациям и учитывать расход трафика каждого клиента.

## Условия и тестовый трафик

**Оптовые цены действуют при покупке от 500 ГБ.** Минимального ежемесячного оборота нет. Трафик не сгорает в конце месяца и остаётся на заказе, пока вы его не израсходуете.

Чтобы получить **тестовый трафик**, уточните у [поддержки ShardX](../contact-us.md), как связаться с менеджером по работе с реселлерами. С ним можно согласовать условия теста и узнать оптовую цену для вашего объёма.

В правом нижнем углу [личного кабинета](https://dashboard.shardx.com/) нажмите значок чата (1) и выберите `New conversation` (2).

<figure>
  <picture>
    <source srcset="../.gitbook/assets/contact-live-chat_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/contact-live-chat_white.png" alt="Чат поддержки в личном кабинете ShardX. Справа показаны значок чата (1) и кнопка New conversation (2).">
  </picture>
  <figcaption><p>Live-chat на сайте shardx.com</p></figcaption>
</figure>

На тарифах [Standard](residential-proxies/standard-residential.md) и [Premium](residential-proxies/premium-residential.md) можно создавать профили, задавать лимиты трафика и вести статистику по каждому клиенту. Если нужен выбор оператора, типа сети, ОС устройства или режим `Static IP`, выбирайте Premium.

## Свой домен для подключения

Вместо адреса ShardX клиенты могут указывать в настройках прокси ваш домен, например `proxy.example.com`. Подключить его можно двумя способами.

* **Через CNAME.** В настройках DNS создайте для поддомена `proxy` запись `CNAME`. В качестве значения укажите доменное имя релейного сервера ShardX.
* **Через свой релейный сервер.** Направьте поддомен на свой сервер. Он будет принимать подключения клиентов и передавать трафик в сеть ShardX.

## Свой формат логина

Откройте заказ резидентских прокси и перейдите на вкладку `Login format`. Здесь можно задать названия параметров и разделители, которые уже используют ваши клиенты в своих скриптах.

Например, для страны можно использовать `geo` вместо `country`, для сессии `id` вместо `sid`, а для её длительности `time` вместо `ttl`. В обеих строках ниже задана одна и та же сессия на 30 минут.

| Формат | Логин |
| --- | --- |
| Стандартный | `demo-country-us-city-los_angeles-sid-Ab12cd34-ttl-30m` |
| Ваш | `demo_geo-us_city-los_angeles_id-Ab12cd34_time-30m` |

В начале строки остаётся логин заказа или саб-пользователя. В примерах это `demo`. Пароли при смене формата сохраняются.

### Названия параметров и разделители

<figure>
  <picture>
    <source srcset="../.gitbook/assets/reseller-login-format_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/reseller-login-format_white.png" alt="Login format. Цифрами с 1 по 5 отмечены текущий формат, включение своего формата, два разделителя и названия параметров.">
  </picture>
  <figcaption><p>Верхняя часть вкладки Login format. На примере показаны разделители «_» и «-».</p></figcaption>
</figure>

| № | Поле | Что можно настроить |
| --- | --- | --- |
| 1 | `Current format` | Показывает действующий формат логина и варианты строк, которые сейчас принимает прокси. |
| 2 | `Own format` | Включает настройку собственного формата для вашего аккаунта и всех саб-пользователей. |
| 3 | `Sign between parameters` | Разделитель между параметрами. Если выбрать `_` и сохранить исходные названия, получится `demo_country-us_city-los_angeles`. |
| 4 | `Sign before a value` | Разделитель между названием параметра и его значением. С дефисом получится `country-us`, со знаком равенства `country=us`. |
| 5 | `Key names` | Впишите свои названия. Пустое поле сохраняет стандартное название. |

В обоих полях разделителя можно выбрать `-`, `_`, `.`, `~`, `;`, `,` или `=`. Каждому параметру нужно уникальное название длиной до 16 символов. Допустимы строчные латинские буквы, цифры и `_`.

В блоке `Key names` можно переименовать параметры [строки подключения](residential-proxies/connection-string.md).

* `country`, `region`, `city` задают страну, регион и город.
* `isp` и `type` задают провайдера и тип сети. `os` отвечает за ОС устройства.
* `sid`, `ttl` и `session_mode` задают идентификатор, длительность и режим сессии.
* `speed` и `fallback` управляют подбором по скорости. Флаг `udp` включает отбор устройств с поддержкой UDP.

### Как сохранить ранее выданные строки

<figure>
  <picture>
    <source srcset="../.gitbook/assets/reseller-login-access_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/reseller-login-access_white.png" alt="Accepted strings, Example string, Save и Reset на вкладке Login format.">
  </picture>
  <figcaption><p>В нижней части вкладки можно проверить новую строку и разрешить ранее выданные варианты.</p></figcaption>
</figure>

| № | Поле | Как работает |
| --- | --- | --- |
| 6 | `plan-… strings` | Разрешает строки, которые начинаются с названия пакета, например `plan-premium`. |
| 7 | `Standard string` | Разрешает стандартные строки с логином и параметрами через дефис, например `demo-country-us`. |
| 8 | `Example string` | Показывает результат с выбранными разделителями и названиями до сохранения. |
| 9 | `Save` | Применяет изменения в течение секунды. Открытые соединения продолжают работать. |
| 10 | `Reset` | Сразу возвращает стандартный формат. Повторно нажимать `Save` не нужно. |

Если вы уже выдавали клиентам оба варианта строк, оставьте оба переключателя в `Accepted strings` включёнными. Отключайте старый формат, когда все клиенты перейдут на новый.

## Саб-пользователи и лимиты трафика

Создайте для каждого клиента отдельного саб-пользователя на вкладке [Users](residential-proxies/users.md) или через API. У клиента будут свои логин, пароль и лимит трафика. В столбце `Used(GB)` виден расход, в `Allocated` указан лимит.

Лимит определяет, сколько трафика может потратить клиент. Этот объём не резервируется в заказе. Если у клиента по лимиту осталось 10 ГБ, а в заказе 3 ГБ, до пополнения заказа он сможет использовать не больше 3 ГБ.

Через API можно [найти клиента по имени или логину](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-sub-users), [сменить его пароль](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-password), [увеличить](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-data-add) или [уменьшить](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-data-subtract) лимит. Если трафик закончился в самом заказе, [докупите его через API](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-orders-id-add-bandwidth).

## Статистика потребления

На вкладке `Statistics` (1) график `Traffic Statistics` (2) показывает расход трафика за выбранный период. В таблице `Requests Statistics` (3) видно, сколько запросов и трафика пришлось на каждый домен. Периоды для графика и таблицы выбираются отдельно.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/residential-statistics_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/residential-statistics_white.png" alt="График Traffic Statistics и таблица Requests Statistics с выбором периода для каждого отчёта.">
  </picture>
  <figcaption><p>В таблице видны домен, число запросов и расход трафика в гигабайтах.</p></figcaption>
</figure>

Данные в кабинете могут появляться с задержкой от 10 до 20 минут. История хранится один месяц.

### Что показывать в своей панели

| Данные | Как получить через API |
| --- | --- |
| Расход одного клиента | В [статистике саб-пользователя](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-analytics-kind) передайте `include_profiles=true`. Без этого параметра расход профилей не попадёт в отчёт. |
| Расход всего сервиса | В [статистике аккаунта](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-analytics-kind) передайте `include_sub_users=true`. В отчёт войдёт трафик вашего аккаунта, всех клиентов и их профилей. Если вы удалите клиента или профиль, его расход за выбранный период сохранится в отчёте. |
| Остаток клиента | В [данных саб-пользователя](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id) поля `data`, `data_spent` и `data_remain` содержат лимит, расход и остаток в байтах. |

В обоих методах укажите `overall`, чтобы получить расход и число запросов по интервалам времени, или `domains` для разбивки по доменам. Максимальный период запроса составляет 31 день. Чтобы узнать, сколько соединений открыто сейчас, используйте `connections` без дат.

**Как учитывается перерасход.** Если клиент превысил лимит, `data_remain` может быть отрицательным. Перерасход вычитается из следующего пополнения. Например, при перерасходе 0,2 ГБ после начисления 1 ГБ клиенту останется 0,8 ГБ.

## Профили клиентов и смена IP

[Профиль](residential-proxies/profiles.md) позволяет выдавать резидентские прокси по тому же принципу, что и [мобильные](mobile-proxies.md). Клиент один раз добавляет прокси в приложение. Вы можете изменить страну, город, оператора или режим сессии через API. При следующем подключении применятся новые настройки, а данные в приложении останутся прежними.

На Standard и Premium создавать профили для собственного заказа может любой клиент. Реселлер может [создавать профили для своих саб-пользователей](https://docs.shardx.com/shardx-api/residential-proxies#put-user-api-proxies-sub-user-user_id-profiles-profile_id). У одного клиента может быть несколько профилей с разными настройками.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/residential-profiles-setup_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/residential-profiles-setup_white.png" alt="Форма Create profile с полями локации, режима сессии, фильтров, доступа и лимита.">
  </picture>
  <figcaption><p>Одна форма создания профиля. Слева поля с 1 по 10, справа продолжение с 11 по 16.</p></figcaption>
</figure>

* **Авторизация.** Выдайте клиенту отдельный логин и пароль профиля или укажите в `IP whitelist` до 64 внешних IP-адресов или подсетей. С разрешённых адресов для подключения достаточно хоста и порта.
* **Лимит профиля.** Ограничьте расход профиля в `Traffic limit (GB)`. Все профили клиента работают в пределах его общего лимита. Когда этот лимит исчерпан, все профили клиента перестают работать.
* **Массовая выдача.** Одним запросом можно [создать до 100 профилей с одинаковыми настройками](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-profiles-bulk). Каждый получит свои данные подключения. Для разных настроек используйте отдельные запросы.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/residential-profiles-overview_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/residential-profiles-overview_white.png" alt="Профиль с авторизацией по IP, адресом прокси, ссылкой для смены IP и лимитом трафика.">
  </picture>
  <figcaption><p>В списке профилей видны адрес и порт (6), способ доступа (7), ссылка для смены IP (8), локация (9) и лимит (10).</p></figcaption>
</figure>

В режиме `Sticky` передайте клиенту ссылку из `IP rotation link` (8). Он сможет сменить IP из браузера или приложения раз в минуту для каждого профиля. При смене IP открытые соединения профиля переподключатся.

Если ссылка попала к постороннему, её можно [отозвать](https://docs.shardx.com/shardx-api/residential-proxies#delete-user-api-proxies-sub-user-user_id-profiles-profile_id-rotation) или [выпустить заново](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-profiles-profile_id-rotation) через API. Пароль профиля также можно [сменить отдельно](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-profiles-profile_id-password).

## География и доступность устройств

В вашей панели можно показать клиенту список [стран](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-countries), [регионов](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-regions), [городов](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-cities) и [провайдеров](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-isps) с доступными устройствами.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/residential-country-availability_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/residential-country-availability_white.png" alt="Список стран в кабинете с уровнями доступности High, Medium и Low.">
  </picture>
  <figcaption><p>Доступность устройств в списке стран.</p></figcaption>
</figure>

В кабинете `Low`, `Medium` и `High` показывают доступность устройств. При `Low` выбор ограничен, при `High` доступно больше всего устройств. Скорость подключения задаётся отдельно.

В ответах API для реселлеров поле `devices` показывает число доступных устройств. Значение `null` означает, что количество неизвестно. В запросах можно отфильтровать список по числу устройств или типу сети.

* `min_count=51` оставит в выдаче локации, где доступно больше 50 устройств. Верхнюю границу можно задать через `max_count`.
* `min_count=0` включит в список и локации, в которых сейчас нет устройств.
* `type=mobile` отберёт локации с мобильными операторами. Для домашних провайдеров укажите `type=resi`.

## Таргетинг, сессии и UDP

На [Premium Residential](residential-proxies/premium-residential.md) клиент может выбрать провайдера по всей стране. Для этого достаточно указать `Country` (3) и `ISP` (6). В полях `Region` (4) и `City` (5) можно оставить `Random`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/residential-configuration_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/residential-configuration_white.png" alt="Настройки Premium Residential. Локация и провайдер отмечены цифрами с 3 по 7, сессия и фильтры с 8 по 11.">
  </picture>
  <figcaption><p>Настройки Premium Residential на вкладке Configuration.</p></figcaption>
</figure>

| Настройка | Что доступно клиенту |
| --- | --- |
| `ISP type` (7) | На Premium можно выбрать мобильную сеть (`Mobile`) или любого домашнего провайдера (`Any`). |
| `Session` (8) | В `Sticky` IP сохраняется на время сессии, пока устройство в сети. В `Rotating` прокси подбирает IP при каждом новом соединении. |
| `Static IP` | В этом режиме на Premium IP закрепляется за сессией. Если устройство отключится, прокси будет ждать его возвращения до конца сессии. |
| `TTL` (9) | Длительность сессии в секундах. Значение `0` соответствует 24 часам. В профиле время указывают в минутах. |
| `Speed` (10) | На Standard и Premium порог `Medium` составляет 10 Мбит/с, `High` составляет 25 Мбит/с. При `Off` скорость не учитывается. |
| `Device OS` (11) | На Premium можно выбирать устройства с нужной ОС. Доступны Windows, macOS, Linux, Android и iOS. При `Unset` подойдут все ОС. |

### Что произойдёт, если нужной скорости нет

Допустим, клиент выбрал `High`, но под остальные фильтры подходят только устройства со скоростью 8, 12 и 17 Мбит/с.

* При `Fallback → Best` прокси выберет устройство со скоростью 17 Мбит/с. Остальные фильтры сохранятся. Этот режим включён по умолчанию.
* При `Fallback → Off` подключение не установится, пока не найдётся устройство со скоростью от 25 Мбит/с.

Если клиент отключил `Speed`, настройка `Fallback` не действует.

### Поддержка UDP

Для передачи UDP через резидентские прокси приложению нужна поддержка `UDP ASSOCIATE` через SOCKS5. Включите `UDP`, чтобы отбирать только устройства с такой поддержкой. На Standard и Unlimited доступен ограниченный набор UDP-портов. На Premium доступность зависит от города и устройства. [Ограничения UDP](restrictions.md).

В режиме `Rotating` прокси не проверяет скорость и поддержку UDP. Для отбора по этим параметрам выберите `Sticky`. На Premium также доступен `Static IP`. Подробнее о [сессиях и фильтрах](residential-proxies/how-to-use-residential-proxies.md).

## Интеграция через ShardX API

Через [API резидентских прокси](https://docs.shardx.com/shardx-api/residential-proxies) можно автоматизировать выдачу доступа и учёт трафика на Standard и Premium. [Настройте авторизацию](../proxyshard-api/getting-started.md) на сервере своего сервиса. В параметре `proxy_type` передавайте `standart` для Standard и `premium` для Premium.

| Задача | Что учесть при интеграции |
| --- | --- |
| Контролировать запас трафика | [Проверяйте заказ](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-profile) перед выдачей нового пакета. В ответе есть статус, срок действия, доступный трафик и параметры тарифа. |
| Выдавать доступ после оплаты | [Создайте саб-пользователя](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user) и сохраните его `user_id` в карточке клиента. По этому ID можно менять лимит и запрашивать статистику. |
| Обновлять формат логина | [Получите текущие настройки](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-login-format). Если `available=true`, передайте `revision` в поле `expected_revision` при [сохранении формата](https://docs.shardx.com/shardx-api/residential-proxies#put-user-api-proxies-login-format). |
| Повторять запросы без двойного начисления | При создании клиента или изменении лимита через `data/add` и `data/subtract` передавайте `Idempotency-Key`. Если ответ не дошёл, повторите тот же запрос с тем же ключом в течение 24 часов. Для нового начисления используйте новый ключ. |

### Как определить причину ошибки подключения

При ошибке подключения через HTTP-прокси ваша поддержка может узнать причину по заголовкам ответа `X-Error-Code` и `X-Error-Message`.

| Код | Что проверить |
| --- | --- |
| `1004` | Закончился трафик. Проверьте остаток заказа, лимит клиента и лимит профиля. |
| `4001` | Для выбранной локации нет доступных устройств. Предложите клиенту расширить географию. |
| `4004` | Устройство текущей сессии не поддерживает UDP. Создайте новую сессию с включённым фильтром `UDP`. |

## Персональный менеджер и поддержка 24/7

После обсуждения условий мы закрепим за вами менеджера и создадим два отдельных чата.

* **Чат с менеджером.** Здесь можно обсудить оптовые цены, объёмы трафика и доработки под вашу платформу.
* **Чат технической поддержки.** Команда ShardX отвечает круглосуточно, в том числе в выходные. Поможем подключить API, проверить формат логина и разобраться в расхождениях по трафику.
