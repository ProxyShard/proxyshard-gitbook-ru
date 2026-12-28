---
description: "Быстрое начало работы с прокси ShardX: получение данных заказа, выбор протокола и настройка подключения."
icon: clipboard-list
---

# Инструкция по настройке

Прежде чем добавлять прокси в программу, скопируйте строку подключения из заказа.

{% hint style="info" %}
Для датацентровых и ISP-прокси HTTP и SOCKS5 работают на одном порту. Переключатель HTTP / SOCKS5 в заказе меняет только формат отображаемой строки и оставлен для совместимости со старыми настройками. В программе выберите нужный протокол и используйте порт, указанный в заказе.
{% endhint %}

## Резидентские прокси

[Откройте заказ](https://dashboard.shardx.com/en/residential-premium) и перейдите на вкладку `Configuration`.

1. В поле `Country` выберите страну или оставьте `Random`, если подойдёт любая.
2. В блоке `Connection` нажмите `Generate proxy`.
3. Скопируйте готовую строку из `Proxy List` и вставьте её в настройки прокси в программе.

После перезагрузки страницы `Proxy List` очистится. Чтобы сохранить все строки, нажмите `Copy all` или выгрузите их в файл через `Export All`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/residential-quick-start_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/residential-quick-start_white.png" alt="Выбор страны, кнопка Generate proxy и готовая строка подключения в Proxy List.">
  </picture>
</figure>

## Датацентр- и ISP-прокси

Откройте [заказ](https://dashboard.shardx.com/products) и скопируйте строку подключения из блока `Proxy List`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/static-proxy-setup_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/static-proxy-setup_white.png" alt="Данные подключения для датацентр- и ISP-прокси">
  </picture>
</figure>

## Формат строки подключения

Стандартный формат: `server:port:login:password`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/proxy-format-breakdown_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/proxy-format-breakdown_white.png" alt="Структура строки подключения к прокси">
  </picture>
</figure>

| Поле | Описание |
|---|---|
| `Server / Host` | IP-адрес или домен прокси-сервера |
| `Port` | Порт подключения |
| `Login` | Имя пользователя. Для резидентских прокси оно также может содержать параметры таргетинга |
| `Password` | Пароль доступа |

Если программа не поддерживает вставку всей строки, заполните эти поля отдельно.

## Выбор протокола

Для датацентр- и ISP-прокси переключите формат в блоке `Proxy List`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/proxy-protocol-toggle_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/proxy-protocol-toggle_white.png" alt="Переключение протокола в списке прокси">
  </picture>
</figure>

Для резидентских прокси в блоке `Connection` откройте список `Protocol` и выберите тот же протокол, что и в программе (`HTTP` или `SOCKS5`). Затем нажмите `Generate proxy`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/residential-protocol_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/residential-protocol_white.png" alt="Поле Protocol в блоке Connection. В примере выбран HTTP.">
  </picture>
</figure>

Мобильные прокси принимают HTTP- и SOCKS5-подключения на выданном порту. Дополнительно переключать формат в заказе не требуется.
