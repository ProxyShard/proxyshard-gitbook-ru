---
description: "Приложения для работы с WebRTC через SOCKS5-прокси с поддержкой UDP, включая Vision, Octo Browser и ShardBrowser."
icon: git-alt
---

# Программные решения для включения WebRTC

#### Для полноценной работы WebRTC требуется программное обеспечение с поддержкой UDP ASSOCIATE.

Примеры поддерживаемого софта для разных операционных систем:

<mark style="color:purple;">**Антидетект-браузеры:**</mark>

* [<mark style="color:$success;">Vision</mark>](../../setup-guides/antidetect-browsers/vision-browser.md): доступное и надёжное решение среди платных браузеров с поддержкой UDP, QUIC, Smart Fingerprint и других полезных функций. Более 60% команд на нашем сайте выбирают именно его.
* [Octo Browser](https://blog.octobrowser.net/udp-proxy-support-in-octo-browser): передаёт UDP через SOCKS5 с версии 3.0.6. Если прокси поддерживает UDP, после проверки рядом с IP появится значок `UDP`.
* [<mark style="color:$tint;">ShardBrowser</mark>](../shardx-launcher.md): наше бесплатное решение с открытым исходным кодом, большим выбором профилей и корректной поддержкой UDP и QUIC.

{% hint style="success" %}
Для работы с UDP в [Vision](../../setup-guides/antidetect-browsers/vision-browser.md), [Octo Browser](https://blog.octobrowser.net/udp-proxy-support-in-octo-browser) или бесплатном [ShardBrowser](../shardx-launcher.md) рекомендуем подключить [ISP Proxy](https://dashboard.shardx.com/en/isp-proxy) по протоколу SOCKS5. На ISP-прокси также можно менять сетевой отпечаток [p0f](../p0f-spoofing.md).
{% endhint %}

<mark style="color:purple;">**Windows:**</mark>

* ProxiFyre + Windows Packet Filter
* Win2Socks
* Netch
* [ClashX](../../setup-guides/windows/clashx.md)
* [V2rayN](../../setup-guides/windows/v2rayn.md)

<mark style="color:purple;">**macOS:**</mark>

* [V2Box](../../setup-guides/ios-android/v2box.md)

<mark style="color:purple;">**iOS:**</mark>

* [V2Box](../../setup-guides/ios-android/v2box.md)
* [Potatso](../../setup-guides/ios-android/potatso.md)

<mark style="color:purple;">**Linux:**</mark>

* proxychains-NG + go-tun2socks
* redsocks-ng

<mark style="color:purple;">**Android:**</mark>

* Clash for Android
* SocksDroid
* [Super Proxy](../../setup-guides/ios-android/super-proxy.md)
* [V2Box](../../setup-guides/ios-android/v2box.md)

{% hint style="info" %}
Актуальный список приложений доступен в [Инструкции по использованию](../../setup-guides/getting-started.md).
{% endhint %}
