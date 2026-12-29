---
description: "Подмена сетевого отпечатка p0f для согласования TCP/IP-характеристик прокси с выбранной операционной системой."
icon: fingerprint
---

# Подмена сетевого отпечатка (p0f)

## Что такое p0f и почему он важен

По параметрам TCP/IP сайт может оценить, какая операционная система установила соединение. К таким параметрам относятся TTL, MSS, размер окна TCP и набор опций TCP. Их сочетание называют сетевым отпечатком.

Например, вы открываете `example.com` на компьютере с Windows 11. Браузер указывает Windows в заголовке `User-Agent`. TCP-соединение с сайтом устанавливает прокси-сервер на Linux. Если для `p0f` выбрано значение `Unset`, сайт видит сетевой отпечаток Linux.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-default_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-default_white.svg" alt="При значении Unset сайт example.com получает разные сведения об ОС. В User-Agent указана Windows, а параметры TCP/IP характерны для Linux.">
  </picture>
</figure>

## Как это решает ShardX

В личном кабинете ShardX можно выбрать, какой ОС будет соответствовать сетевой отпечаток прокси.

На второй схеме для `p0f` выбрана `Windows 11`. Прокси-сервер по-прежнему работает на Linux, а `User-Agent` и параметры TCP/IP теперь указывают на Windows.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-windows_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-windows_white.svg" alt="Прокси на Linux использует сетевой отпечаток Windows 11. По обоим признакам сайт example.com определяет ОС как Windows.">
  </picture>
</figure>

По умолчанию в поле `p0f` выбрано `Unset` (Linux). Также доступны `Windows 10`, `Windows 11`, `Mac OS`, `Linux`, `iOS` и `Android`.

### ISP и Datacenter прокси

Откройте заказ, нажмите `p0f` и выберите нужную ОС для каждого IP. Настройка работает одинаково для ISP и Datacenter прокси.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-datacenter-isp_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-datacenter-isp_white.png" alt="Настройка p0f для ISP и Datacenter прокси">
  </picture>
</figure>

### Мобильные прокси

В поле `Signature` выберите ОС, отпечатку которой должен соответствовать прокси. После изменения настройки перезапустите прокси кнопкой `Restart`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-mobile_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-mobile_white.png" alt="Выбор сетевого отпечатка для мобильного прокси">
  </picture>
</figure>

Подмена p0f доступна не во всех мобильных локациях. Актуальный список приведён на странице [Ограничения](restrictions.md).

### Premium Residential

В Premium Residential параметр `Device OS` фильтрует прокси по операционной системе устройства. Это фильтрация пула, а не подмена сетевого отпечатка.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/p0f-premium-residential_black.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/p0f-premium-residential_white.png" alt="Фильтрация Premium Residential по Device OS">
  </picture>
</figure>

Доступность `Device OS` зависит от локации. Подробности приведены на странице [Ограничения](restrictions.md).

{% hint style="warning" %}
Перед сменой p0f закройте все соединения через прокси. Старые соединения продолжат использовать прежний отпечаток и могут помешать применению настройки. После смены p0f подождите 2-3 минуты и только потом подключайтесь.
{% endhint %}

## Как проверить сетевой отпечаток

Откройте [ShardX p0f Checker](https://shardx.com/p0f-checker) через прокси, который хотите проверить. Сравните значения двух полей.

* `Connection says` показывает, какую ОС сервис определил по параметрам TCP/IP.
* `Browser says` показывает, какую ОС сообщает браузер.

Если в обоих полях указана Windows, сведения об ОС совпадают. Точную версию системы по сетевому отпечатку удаётся определить не всегда.

## Проверка при регистрации аккаунта

Вместе с разработчиком [Vision Browser](../setup-guides/antidetect-browsers/vision-browser.md) мы проверили, как проходит регистрация при разных настройках p0f. Профиль браузера оставили прежним. В одном случае сервис предложил подтвердить регистрацию по QR-коду, в другом запросил номер телефона.

## Пример настройки

* [Vision Browser](../setup-guides/antidetect-browsers/vision-browser.md) или бесплатный [ShardBrowser](shardx-launcher.md). Оба браузера поддерживают UDP.
* [ISP-прокси ShardX](isp-proxies.md) с включённой настройкой p0f.

Браузер передаёт сайту сведения о системе. Настройка p0f меняет сетевой отпечаток соединения, а ISP-прокси предоставляет IP-адрес домашнего провайдера.

## Где доступно

Подмена p0f и фильтрация устройств доступны на следующих продуктах:

* [Датацентр прокси](datacenter-proxies.md)
* [ISP прокси](isp-proxies.md)
* [Мобильные прокси](mobile-proxies.md)
* [Premium Residential](residential-proxies/premium-residential.md) - фильтрация устройств по параметру [Device OS](residential-proxies/#nastroika-proksi), без подмены p0f

{% hint style="warning" %}
На некоторых [мобильных прокси](mobile-proxies.md) подмена p0f недоступна. Полный список ограничений смотрите на странице [Ограничения](restrictions.md).
{% endhint %}
