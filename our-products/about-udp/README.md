---
description: "Для чего нужен UDP, как настроить подключение через SOCKS5 и проверить, какой IP использует WebRTC."
icon: shield-exclamation
---

# О протоколе UDP

### **Содержание**

* [Как работает утечка через WebRTC](how-webrtc-leak-works.md)
* [Через что можно проверить утечку или работоспособность WebRTC](webrtc-leak-check-tools.md)
* [Что меняется при блокировке WebRTC](why-blocking-webrtc-doesnt-help.md)
* [Как установить Tampermonkey и скрипт для отладки WebRTC](tampermonkey-webrtc-debug.md)
* [Результаты наших полевых тестов](field-test-results.md)
* [Программные решения для включения WebRTC](webrtc-software-solutions.md)
* [В каких продуктах доступен UDP](#v-kakikh-produktakh-dostupen-udp)
* [FAQ (Частые вопросы)](../../faq-and-support/faq/)

## Зачем прокси нужен UDP

UDP используют многие онлайн-игры, а также протокол QUIC, на котором работает HTTP/3. Браузер может передавать по UDP и трафик WebRTC. Если приложение отправляет эти пакеты напрямую, сервис может увидеть внешний IP вашей сети, даже когда сайт открывается через прокси.

Перед настройкой проверьте, поддерживает ли игра или приложение передачу UDP через SOCKS5 и [доступен ли нужный порт на вашем тарифе](../restrictions.md).

## В каких продуктах доступен UDP

| Продукт | Поддержка UDP |
| --- | --- |
| [Datacenter](../datacenter-proxies.md) | Есть во всех локациях |
| [ISP](../isp-proxies.md) | Есть во всех локациях |
| [Mobile](../mobile-proxies.md) | Есть |
| [Standard Residential](../residential-proxies/standard-residential.md) | Есть, кроме США; действуют [ограничения по портам](../restrictions.md) |
| [Unlimited Residential](../residential-proxies/unlimited-residential-proxy.md) | Есть, кроме США; действуют [ограничения по портам](../restrictions.md) |
| [Premium Residential](../residential-proxies/premium-residential.md) | Есть во всех локациях, [кроме отдельных городов и устройств macOS/iOS](../restrictions.md) |

Для передачи UDP используйте SOCKS5 и приложение с поддержкой `UDP ASSOCIATE`. Подходящие варианты перечислены в разделе [Программные решения для включения WebRTC](webrtc-software-solutions.md).

Полный список исключений и закрытых портов приведён на странице [Ограничения](../restrictions.md).
