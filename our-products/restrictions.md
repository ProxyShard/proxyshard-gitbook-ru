---
description: "Ограничения прокси ShardX: запрещённые сценарии, лимиты подключений, правила использования и доступность сайтов."
icon: hand
---

# Ограничения

На этой странице перечислены все действующие ограничения по нашим продуктам.

***

## Блокировка отдельных сайтов

Через прокси недоступны:

* Банковские сайты (онлайн-банкинг, личные кабинеты банков)
* Государственные порталы и сайты, а также сайты в доменных зонах `.gov` и `.edu`
* Платежные процессоры: <mark style="color:purple;">Stripe</mark>, <mark style="color:purple;">PayPal</mark> (в том числе <mark style="color:purple;">Yahoo</mark>)

Это требование регуляторов, направленное на ограничение мошеннических действий. Как правило, блокировка **не распространяется** на криптосервисы, например биржи. Отдельные исключения для Premium Residential перечислены ниже.

{% hint style="warning" %}
Касается всех продуктов, **кроме** [Mobile proxy](mobile-proxies.md).

Stripe и PayPal доступны на датацентровых и ISP-прокси.
{% endhint %}

Дополнительные ограничения на резидентских прокси:

* На [Standard Residential](https://docs.shardx.com/our-products/residential-proxies/standard-residential) / [Unlimited Residential](https://docs.shardx.com/our-products/residential-proxies/unlimited-residential-proxy) / [Premium Residential](https://docs.shardx.com/our-products/residential-proxies/premium-residential) недоступны сервисы Microsoft и Apple.
* На Premium Residential дополнительно недоступны Coinbase, CoinGate и DeBank.

***

## UDP на резидентских прокси

### Ограничение UDP-портов для Standard и Unlimited

На [Standard Residential](residential-proxies/standard-residential.md) и [Unlimited Residential](residential-proxies/unlimited-residential-proxy.md) UDP работает во всех локациях. Временно разрешены только целевые порты `8443`, `8080`, `3478` и `19302`.

На [Premium Residential](residential-proxies/premium-residential.md) этого ограничения по портам нет. В отдельных городах UDP недоступен.

### Static IP и поддержка UDP на macOS и iOS <a href="#static_mode2-i-ustroistva-macos-ios" id="static_mode2-i-ustroistva-macos-ios"></a>

В генераторе прокси на тарифе Premium откройте `Session & filters` и выберите `Session → Static IP`. В [логине прокси](residential-proxies/connection-string.md) появится `-session_mode-2`. Чтобы выбрать этот режим (`static_mode2`) через [API профилей](residential-proxies/profiles.md), передайте `"sticky": true` и `"session_mode": 2`.

В режиме `Static IP` сессия сохраняет привязку к одному устройству. Если оно отключится, подключение прервётся. Продолжить с тем же IP можно, если устройство вернётся в сеть до окончания `TTL`. После окончания `TTL` прокси выберет другое устройство для следующего подключения. Чтобы сразу получить другой IP, нажмите `Generate proxy` и используйте новую строку подключения.

{% hint style="info" %}
На устройствах с **macOS и iOS** UDP работает. Мы ещё обновляем часть устройств, поэтому в отдельных сессиях UDP может быть недоступен. Если вам нужен UDP, перед генерацией включите [переключатель `UDP`](residential-proxies/how-to-use-residential-proxies.md) в блоке `Connection`.
{% endhint %}

Фильтр `Device OS: macOS` или `iOS` заметно сокращает доступный пул. При одновременном выборе города и провайдера подходящих устройств может не оказаться, особенно в странах Tier 2 и Tier 3.

***

## Подмена p0f на мобильных прокси

Подмена отпечатка устройства (p0f) недоступна в некоторых странах и у отдельных операторов:

| Страна                    | Оператор        |
| ------------------------- | --------------- |
| Великобритания :flag\_gb: | Все операторы   |
| Ирландия :flag\_ie:       | Vodafone        |
| Германия :flag\_de:       | Все операторы   |
| Франция :flag\_fr:        | Все операторы   |
| Италия :flag\_it:         | Vodafone, WIND  |
| Польша :flag\_pl:         | Orange          |
| Индонезия :flag\_id:      | Все операторы   |
| Новая Зеландия :flag\_nz: | OneNZ           |
| Украина :flag\_ua:        | Life (Lifecell) |

Во всех остальных локациях и у других операторов подмена p0f работает в штатном режиме.

***

## Лимит подключений на DC и ISP прокси

На [Датацентр прокси](datacenter-proxies.md) и [ISP прокси](isp-proxies.md) действует лимит: **2 500 подключений на один IP**.

## Использование канала на Datacenter и ISP

При длительной высокой нагрузке на канал ShardX может ограничить скорость соединения. При нарушении правил сервис может приостановить доступ к прокси. Подробности приведены в [условиях использования ShardX](https://shardx.com/ru/terms).

***

## Закрытые порты

{% hint style="info" %}
Касается всех продуктов.\
IMAP (993) доступен на датацентровых и ISP-прокси.
{% endhint %}

Чтобы защитить сторонние сервисы от атак, мы блокируем подключения к некоторым служебным портам. В таблице указана только часть заблокированных портов.

| Порт | Протокол |
| ---- | -------- |
| 21   | FTP      |
| 22   | SSH      |
| 23   | Telnet   |
| 25   | SMTP     |

***

## Ограничения на безлимитных резидентских прокси

* На тарифах Unlimited доступно до 5 000 одновременных соединений. Лимит учитывает все состояния соединений, включая `ESTAB`, `FIN_WAIT` и другие. Увеличить его сейчас нельзя. Выделенные тарифы находятся в разработке и пока недоступны.
* Максимальная скорость на заказ = 75 **Mbps**
