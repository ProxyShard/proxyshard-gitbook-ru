---
description: "Резидентские прокси ShardX: сравнение Standard, Premium и Unlimited, выбор тарифа, геолокации и режима ротации."
icon: house-signal
---

# Резидентские прокси

<mark style="color:purple;">Резидентские прокси</mark> размещены на реальных домашних устройствах. Идеально подходят для работы с множеством IP домашних провайдеров, поддерживают тонкий таргетинг вплоть до выбора оператора.\
С ограничениями продуктов вы можете ознакомиться [тут](../restrictions.md).

{% hint style="info" %}
Неиспользованный трафик не сгорает в конце месяца: он остаётся на заказе, пока не будет использован полностью.
{% endhint %}

{% hint style="warning" %}
Если устройство выйдет из сети, в режиме `Sticky` IP может смениться. В режиме `Static IP` на Premium сессия сохраняет привязку к прежнему IP, но соединение может стать недоступным. Если один адрес нужен на весь срок аренды, посмотрите [датацентр-прокси](../datacenter-proxies.md) или [ISP-прокси](../isp-proxies.md).
{% endhint %}

{% embed url="https://dashboard.shardx.com/en/residential-main" %}

Пошаговая инструкция по покупке и оплате: [Приобретение резидентских прокси](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## Тарифы

| Параметр                                                                                                           | [Standard](standard-residential.md) | [Unlimited](unlimited-residential-proxy.md)      | [Premium](premium-residential.md) |
| ------------------------------------------------------------------------------------------------------------------ | ----------------------------------- | ------------------------------------------------ | --------------------------------- |
| Размер пула                                                                                                        | 300k - 400k                         | 300k - 400k (= Standard)                         | 3.8M - 4.6M                       |
| Макс. соединений                                                                                                   | 35 000                              | 5 000                                            | -                                 |
| Макс. скорость                                                                                                     | Не ограничена                       | 75 Mbps                                          | Не ограничена                     |
| [Поддержка UDP](../about-udp/) | Есть (кроме США; действуют [ограничения по портам](../restrictions.md)) | Есть (кроме США; действуют [ограничения по портам](../restrictions.md)) | Есть ([кроме отдельных городов и устройств macOS/iOS](../restrictions.md)) |
| [Фильтрация Device OS](../p0f-spoofing.md) | Нет | Нет | Есть |
| [Speed и Fallback](how-to-use-residential-proxies.md) | Есть | Нет | Есть |
| [Выбор оператора и ISP type](how-to-use-residential-proxies.md) | Нет | Нет | Есть |
| [Режимы сессии](how-to-use-residential-proxies.md) | Sticky, Rotating | Sticky, Rotating | Sticky, Rotating, Static IP |
| Безлимитный тариф                                                                                                  | Нет                                 | Есть                                             | Нет                               |
| Тарификация                                                                                                        | За ГБ (Pay as you go)               | День / Неделя / Полмесяца / Месяц                | За ГБ (Pay as you go)             |
| Стоимость                                                                                                          | **$2 / ГБ**                         | **$30** / д · **$199** / нед. · **$399** / полм. · **$699** / мес. | **$3 / ГБ** |

## Доступные страны

### Standard и Unlimited Residential

Доступно **165 стран** и вариант `Random` для автоматического выбора страны.

{% content-ref url="available-countries.md" %}
[available-countries.md](available-countries.md)
{% endcontent-ref %}

### Premium Residential

Доступно **214 стран**.

{% content-ref url="premium-available-countries.md" %}
[premium-available-countries.md](premium-available-countries.md)
{% endcontent-ref %}

## Как приобрести

1. В разделе `Residential Proxy` выберите план `Standard`, `Residential Premium` или `Unlimited`.
2. Для плана с оплатой за трафик укажите количество гигабайт.
3. Если у вас есть промокод, введите его в `Promocode` и нажмите `Apply`.
4. Проверьте стоимость и нажмите `Buy now`.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-purchase-form_white.png" alt="Покупка резидентских прокси">
  </picture>
</figure>

Оплата заказа и пополнение трафика описаны в инструкции [Приобретение резидентских прокси](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## Настройка прокси

Для обычного подключения достаточно выбрать `Country` и нажать `Generate proxy`. Выбор провайдера, режимы сессии, `Speed`, `Fallback` и переключатель `UDP` разобраны в разделе [Сессии и фильтры](how-to-use-residential-proxies.md).

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-settings_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-settings_white.png" alt="Настройка резидентских прокси">
  </picture>
</figure>

1. `Country` выбирает страну.
2. `Region` выбирает регион внутри страны.
3. `City` выбирает город.
4. На [Premium Residential](premium-residential.md) выберите провайдера в поле `ISP` и тип сети в `ISP type`. Регион и город можно не указывать.
5. В поле `Session` выберите `Sticky`, чтобы удерживать IP в течение сессии, или `Rotating`, чтобы при новом соединении IP мог меняться. На Premium режим `Static IP` сохраняет привязку к одному адресу, даже если устройство отключится.
6. `Protocol` выбирает `HTTP` или `SOCKS5`.
7. `Relay` меняет сервер подключения. Используйте его только при проблемах с соединением.
8. `TTL` задаёт время сессии. Значение `0` в кабинете соответствует 24 часам. Вручную можно указать от 60 до 86 400 секунд. Например, `1800` соответствует 30 минутам.
9. `Device OS` фильтрует пул [Premium Residential](premium-residential.md) по операционной системе устройства.
10. `Amount` задаёт количество строк, которые будут созданы за один раз.
11. `UDP` ограничивает выбор устройствами с поддержкой UDP в любом режиме сессии. Если переключатель выключен, поддержка UDP при подборе не проверяется.
12. `Generate proxy` создаёт строки подключения с выбранными параметрами.
13. `Proxy List` показывает созданные строки. Через `Format` можно выбрать их формат, а через `Copy all` скопировать весь список.

На Standard и Premium в поле `Speed` выберите `Medium` для скорости от 10 Мбит/с или `High` для скорости от 25 Мбит/с. По умолчанию в поле `Fallback` выбран режим `Best`. Если ни одно устройство не достигает порога, прокси подберёт ближайшую доступную скорость. Если более низкая скорость вам не подходит, выберите `Fallback → Off`. Тогда при отсутствии устройства с нужной скоростью соединение не установится.

Если скорость не важна, оставьте `Speed → Off`. В этом случае `Fallback` не применяется.

`Presets` сохраняет наборы настроек для повторного использования. Настройте поля, нажмите `Save preset` и выберите сохранённый набор при следующей генерации.

{% hint style="warning" %}
Одновременный выбор `Device OS`, города и провайдера сильно сокращает доступный пул. Для macOS и iOS в странах Tier 2 и Tier 3 подходящих устройств может не оказаться.
{% endhint %}

{% hint style="warning" %}
Если устройство в режиме `Static IP` вышло из сети, дождитесь его возвращения в пределах `TTL`. Если вам подходит другой IP, создайте новую сессию.
{% endhint %}

{% hint style="danger" %}
Кнопка `Regenerate password` меняет пароль заказа. После смены пароля обновите его в приложениях. Новые соединения со старым паролем не установятся. У [саб-пользователей](users.md) сохраняются собственные пароли.
{% endhint %}

При новой генерации содержимое `Proxy List` меняется. Ранее скопированные строки можно использовать повторно, пока действуют данные доступа.

## Формат строки подключения

Стандартный формат выглядит так:

```text
host:port:username:password
```

* `host` указывает сервер подключения, например `relay-eu.shardx.com`.
* `port` выбирается для подключения к серверу и сам по себе не определяет конечный IP.
* `username` содержит логин и выбранные параметры. Для Sticky-сессии в него входит идентификатор `sid`.
* `password` используется для авторизации.

Чтобы изменить город или время сессии вручную, посмотрите [примеры строк подключения](connection-string.md). Готовую строку можно добавить в [браузер или приложение](../../setup-guides/getting-started.md).

## Профили и пользователи

* На вкладке [Profiles](profiles.md) можно сохранить локацию и режим сессии, разрешить подключение по IP без пароля, ограничить расход трафика и получить ссылку для смены IP.
* На вкладке [Users](users.md) можно выдать коллеге отдельный логин и пароль, задать лимит трафика и посмотреть, сколько он уже израсходовал.

## Статистика

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/residential-statistics_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/residential-statistics_white.png" alt="Статистика резидентских прокси">
  </picture>
</figure>

1. Откройте вкладку `Statistics`.
2. Выберите период для графика `Traffic Statistics`.
3. Отдельно выберите период для таблицы `Requests Statistics`.

Данные могут появляться с задержкой 10–20 минут. Статистика хранится один месяц. Через API можно проверить [расход по доменам и число открытых соединений](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-analytics-kind) или получить [статистику отдельного пользователя](https://docs.shardx.com/shardx-api/residential-proxies#get-user-api-proxies-sub-user-user_id-analytics-kind).

## Для каких задач подходит

Социальные сети и мультиаккаунтинг, криптобиржи (Binance, Bybit и другие), Polymarket, web scraping, SEO мониторинг, проверка рекламы (ad verification), e-commerce аналитика, мониторинг цен, геотаргетированное тестирование сайтов.

## Плюсы и минусы Резидентских прокси

#### <mark style="color:green;">Плюсы:</mark>

* **Гибкая тарификация** - Pay as you go или безлимитная подписка (Unlimited)
* **Смена IP** - ротация адресов по требованию или по таймеру (TTL)
* **Широкий геотаргетинг** - выбор страны, региона, города и оператора
* **Адреса домашнего происхождения** - IP зарегистрированы на домашних провайдерах
* **Поддержка UDP** - доступна на Standard, Unlimited и Premium с учётом ограничений продукта

#### <mark style="color:red;">Минусы:</mark>

* **Возможны просадки скорости** - зависит от качества интернета на конечном устройстве, это специфика продукта
* **Динамический IP** - произвольная смена адреса возможна в любой момент; если нужен статический IP - смотрите [ISP](../isp-proxies.md) или [Datacenter](../datacenter-proxies.md)
* **Подмена p0f недоступна** - на Premium Residential доступна только [фильтрация устройств по Device OS](../p0f-spoofing.md)
* **Ограничения UDP** - Standard и Unlimited не поддерживают UDP в США, а на Premium есть исключения для отдельных городов и устройств macOS/iOS. Также действуют общие [ограничения по портам](../restrictions.md)

{% hint style="success" %}
Нужен статический адрес с UDP? Выбирайте [ISP прокси](../isp-proxies.md).
{% endhint %}

{% hint style="info" %}
Примеры настройки прокси собраны в разделе [Инструкция по использованию](../../setup-guides/getting-started.md).
{% endhint %}
