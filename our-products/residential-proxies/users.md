---
description: "Как выдать отдельный доступ к прокси, настроить подключение для пользователя, проверить расход и изменить лимит трафика."
icon: users
---

# Пользователи (Users)

Если одним заказом пользуются несколько человек, на вкладке `Users` можно выдать каждому отдельный логин и пароль для прокси, задать лимит трафика и следить за расходом.

Если вам нужно подключаться без пароля с определённого IP или менять IP по ссылке, создайте [профиль](profiles.md).

## Как добавить пользователя

В заказе Premium откройте вкладку [Users](https://dashboard.shardx.com/en/residential-premium?tab=users) и нажмите `Add user` в правом верхнем углу.

<figure><img src="../../.gitbook/assets/residential-users-list.png" alt="Вкладка Users с кнопкой Add user, паролем прокси, расходом и лимитом пользователя"></figure>

В окне `Create user` заполните два поля.

| Поле | Что указать |
| --- | --- |
| `Name (required)` | Имя, по которому вы найдёте пользователя в списке. Это обязательное поле. |
| `Traffic limit (GB)` | Сколько гигабайт разрешено израсходовать. Передвиньте ползунок или введите число в поле справа. |

<figure><img src="../../.gitbook/assets/residential-users-create.png" alt="Окно Create user с полем имени, ползунком и полем для ввода лимита в гигабайтах"></figure>

На скриншоте лимит пока равен `0`. Укажите нужный объём, например `2` для 2 ГБ, и нажмите `Create user`. Пользователь появится в списке.

## Как выдать пользователю прокси

Нажмите `Open` справа от имени пользователя. Проверьте имя вверху страницы рядом с `sub-user`. В `Traffic remaining` на этой странице показан остаток трафика пользователя.

<figure><img src="../../.gitbook/assets/residential-users-proxy-settings.png" alt="Страница пользователя с остатком трафика, кнопкой User Settings и настройками генерации прокси"></figure>

1. В блоке `Location` выберите страну, регион и город. Если локация не важна, оставьте `Random`. На Premium также можно выбрать провайдера и тип сети.
2. В `Session & filters` выберите режим сессии. В режиме `Sticky` время сессии задаётся в `TTL`. В режиме `Rotating` IP может меняться при каждом новом соединении. На Premium доступен и `Static IP`. Отличия режимов и настройки `Speed`, `Fallback` и `Device OS` описаны в разделе [Сессии и фильтры](how-to-use-residential-proxies.md).
3. В `Connection` выберите протокол `Protocol`, сервер `Relay` и порт `Port`. Адрес сервера появится в `Host`. В `Amount` укажите, сколько строк нужно создать. Если нужны устройства с поддержкой UDP, включите `UDP`.
4. Нажмите `Generate proxy` и передайте пользователю готовую [строку подключения](connection-string.md) из `Proxy List`. В ней уже указаны его логин и пароль.

Пароль пользователя можно скопировать отдельно в столбце `Proxy password` на вкладке `Users`. Если вы смените пароль основного заказа, пароль пользователя сохранится.

## Как проверить расход и остаток

Нажмите `Back to users`, чтобы вернуться к списку. В столбце `Used(GB)` указан расход трафика, а в `Allocated` виден лимит пользователя.

Лимит не резервирует трафик. На первом скриншоте у пользователя лимит 23 ГБ, а в заказе осталось 5 ГБ. До пополнения заказа пользователь сможет израсходовать не больше 5 ГБ, даже если на его странице указано `23.00 of 23.00 GB`.

Если трафик расходует только этот пользователь, после первого гигабайта ему останется 22 ГБ по лимиту. В заказе при этом будет доступно 4 ГБ.

## Как изменить имя или лимит

В списке `Users` откройте меню `⋮` рядом с кнопкой `Open`. Если вы уже на странице пользователя, нажмите `User Settings`. Измените `Name` или `Traffic limit (GB)` и сохраните изменения.

Если закончился трафик всего заказа, увеличения лимита пользователя недостаточно. Нажмите `Add Traffic` вверху вкладки `Users` и [пополните заказ](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

Через API можно [создать пользователя](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user), [получить список пользователей](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-sub-users), [увеличить](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-data-add) или [уменьшить](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-data-subtract) лимит трафика и [проверить расход по дням и доменам](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-analytics-kind).

## Профили пользователей для реселлеров

Если у вас аккаунт реселлера, через API можно создавать профили для своих пользователей. Каждый профиль хранит локацию и режим сессии и подключается по своему логину и паролю или с разрешённого IP. Без статуса реселлера API вернёт `403` с кодом `reseller_only`.

1. Возьмите `user_id` из [списка пользователей](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-sub-users).
2. Сгенерируйте UUID для профиля и отправьте [запрос PUT](https://docs.shardx.com/shardx-api/residential-proxies#put-user-api-proxies-sub-user-user_id-profiles-profile_id). Поля те же, что у [обычного профиля](profiles.md). В примере профиль может израсходовать 1 ГБ.

```http
PUT /user/api/proxies/sub-user/{user_id}/profiles/{profile_id}?proxy_type=premium
Authorization: Bearer <API_KEY>
Content-Type: application/json

{
  "name": "Dallas",
  "country": "us",
  "sticky": true,
  "ttl_secs": 1800,
  "cap_bytes": "1073741824"
}
```

3. Возьмите из ответа `proxy_username` и `proxy_password` профиля. Они есть и в списке профилей. Пароль можно отдельно [получить](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-profiles-profile_id-password) или [сменить](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-profiles-profile_id-password).
4. Передайте их пользователю вместе с хостом и портом из `connection`. Если вы указали `allowed_ips`, для подключения достаточно `host` и `port`.

Лимит профиля действует внутри лимита пользователя. Трафик профиля списывается с профиля, с пользователя и с вашего заказа. Если у пользователя закончился трафик, его профили тоже перестанут работать, даже если их собственный лимит не исчерпан.

Соединения и скорость у пользователя и его профилей общие. Ограничения пользователя действуют на них всех вместе.

Одним запросом можно [создать или удалить до 100 профилей](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-profiles-bulk). Лимит профиля [меняется отдельным запросом](https://docs.shardx.com/shardx-api/residential-proxies#post-user-api-proxies-sub-user-user_id-profiles-profile_id-data-op). Чтобы увидеть расход пользователя вместе с профилями, добавьте `include_profiles=true` в [запрос статистики](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-analytics-kind).

Чтобы одним запросом увидеть расход всего аккаунта, добавьте `include_sub_users=true` в [запрос статистики аккаунта](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-analytics-kind). В ответ войдут вы, все ваши пользователи и все их профили, включая удалённые. Перечислять пользователей не нужно, их число не ограничено.

Весь аккаунт:

```http
GET /user/api/proxies/analytics/overall?proxy_type=premium&start=2026-12-01&end=2026-12-27&include_sub_users=true
Authorization: Bearer <API_KEY>
```

Один пользователь с профилями:

```http
GET /user/api/proxies/sub-user/{user_id}/analytics/overall?proxy_type=premium&start=2026-12-01&end=2026-12-27&include_profiles=true
Authorization: Bearer <API_KEY>
```
