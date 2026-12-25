---
description: "Premium Residential прокси ShardX с точным геотаргетингом, ротацией IP и оплатой по использованному трафику."
icon: crown
---

# Premium Residential

<mark style="color:purple;">Premium Residential</mark> - пул с более жёсткими критериями отбора устройств. Размер пула примерно в 10–15 раз больше Standard: от 3,8 до 4,6 млн IP-адресов. Предлагает расширенный геотаргетинг вплоть до выбора оператора.

{% embed url="https://dashboard.shardx.com/en/residential-premium" %}

Пошаговая инструкция по покупке и оплате: [Приобретение резидентских прокси](../../site-navigation/buying-and-renewing/buying-residential-proxies.md).

## Характеристики

| Параметр                    | Значение                             |
| --------------------------- | ------------------------------------ |
| Размер пула                 | 3 800 000 - 4 600 000 устройств      |
| [Поддержка UDP](../about-udp/) | Да, [кроме отдельных городов и некоторых сессий на macOS и iOS](../restrictions.md) |
| [Фильтрация Device OS](../p0f-spoofing.md) | Есть |
| Безлимитный тариф           | Нет                                  |
| Тарификация                 | За гигабайты (система Pay as you go) |
| Таргетинг                   | Страна, регион, город, оператор и тип сети (`ISP type`). Оператора и тип сети можно выбрать без региона и города. |
| [Режимы сессии](how-to-use-residential-proxies.md) | Sticky, Rotating и Static IP |
| [Подбор по скорости](how-to-use-residential-proxies.md) | Medium от 10 Мбит/с, High от 25 Мбит/с. При `Fallback → Best` допускается меньшая скорость. |
| Стоимость                   | **$3 / ГБ**                          |

{% hint style="warning" %}
На Premium Residential UDP работает в том числе на macOS и iOS. Пока мы обновляем устройства, в отдельных сессиях на этих ОС UDP может быть недоступен. В некоторых городах действуют [ограничения UDP](../restrictions.md). Безлимитного тарифа нет.
{% endhint %}

## Доступные страны

Доступно **214 стран**.

{% content-ref url="premium-available-countries.md" %}
[premium-available-countries.md](premium-available-countries.md)
{% endcontent-ref %}

## Для каких задач подходит

- Задачи, требующие максимального разнообразия IP
- Тонкое геотаргетирование: страна, регион, город, оператор
- Проверка работы сайта на устройствах с разными ОС в сети одного провайдера
- Задачи с UDP / WebRTC с учётом ограничений продукта

С ограничениями продукта можно ознакомиться [тут](../restrictions.md).
