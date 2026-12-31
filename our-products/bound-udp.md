---
description: "Как Bound UDP передаёт трафик HTTP/3 и WebRTC через прокси ShardX. Сравнение с SOCKS5, настройка в ShardBrowser и Vision, примеры интеграции для разработчиков."
icon: network-wired
---

# Bound UDP

**Bound UDP** позволяет приложению обмениваться [UDP-пакетами](about-udp/) с несколькими серверами через один туннель на HTTP-прокси. Прокси закрепляет за туннелем внешний адрес и UDP-порт. Например, если приложение связывается с несколькими серверами по IPv4, все они отвечают на один и тот же IP-адрес и порт прокси.

На схеме браузер открывает сайт по [HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html#section-2). Для этого ему нужен протокол QUIC, который работает поверх UDP. До прокси браузер передаёт пакеты QUIC внутри HTTP-туннеля по TCP. Дальше прокси отправляет их сайту по UDP.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/bound-udp-http3_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/bound-udp-http3_white.svg" alt="Браузер передаёт пакеты QUIC через туннель Bound UDP по TCP до прокси ShardX. Прокси связывается с сайтом по UDP.">
  </picture>
</figure>

## Зачем мы добавили UDP в HTTP-прокси

Для HTTP/3 и видеозвонков WebRTC можно использовать тот же адрес прокси, порт, логин и пароль, что и для обычных запросов к сайтам. Если ваша сеть пропускает до прокси только TCP, браузер всё равно сможет передать через него UDP-пакеты.

**Время до первого ответа.** В SOCKS5 приложение отдельно согласует способ входа, передаёт логин и пароль и запрашивает канал для UDP. С Bound UDP оно передаёт данные для входа в запросе на открытие туннеля. До отправки первого пакета требуется на два обмена с прокси меньше.

**Шифрование до прокси.** При подключении по HTTPS [протокол TLS защищает](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00#section-5.2) данные для входа, адреса получателей и содержимое UDP-пакетов. Обычный HTTP и SOCKS5 с логином и паролем сами по себе этот участок не шифруют.

**Порты и нагрузка на роутер.** Для передачи UDP через SOCKS5 приложению обычно нужен отдельный UDP-сокет помимо управляющего TCP-соединения. С Bound UDP поверх HTTP/1.1 по одному TCP-соединению идут и команды, и данные.

Например, приложение подключается к 100 разным прокси. Если оно открывает по одному каналу на каждый прокси, с SOCKS5 роутер отслеживает 100 TCP-соединений и 100 UDP-потоков. С Bound UDP остаются только 100 TCP-соединений. Если роутер хранит в таблице трансляции адресов (NAT) отдельную запись для каждого потока, в этом примере записей будет на 100 меньше.

<details>

<summary>Почему UDP может не работать через прокси и как помогает Bound UDP</summary>

При подключении к [SOCKS5-прокси](https://www.rfc-editor.org/rfc/rfc1928.html#section-7) приложение проходит авторизацию и отправляет команду `UDP ASSOCIATE` по TCP. Сами UDP-пакеты идут отдельно. Если сеть пропускает до прокси только TCP, авторизация пройдёт, но UDP-пакеты до прокси не дойдут.

**Bound UDP** позволяет отправить те же пакеты внутри HTTP-туннеля по TCP. В этом случае UDP нужен только на участке от прокси до сервера.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/bound-udp-transport_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/bound-udp-transport_white.svg" alt="Сеть пропускает до прокси только TCP. У SOCKS5 работает управляющее соединение, но UDP-пакеты не доходят. С Bound UDP браузер передаёт пакеты по TCP внутри HTTP-туннеля. Прокси отправляет их получателю по UDP.">
  </picture>
</figure>

**Что происходит, если UDP недоступен**

* В [Discord](https://support.discord.com/hc/ru/articles/115001310031) текстовый чат работает, а подключение к голосовому каналу может зависнуть на этапе `RTC Connecting`.
* [Google Meet](https://knowledge.workspace.google.com/admin/meet/prepare-your-network-for-meet-meetings-and-live-streams?hl=ru) переключается на TCP. Из-за этого качество звука и видео может снизиться.
* В [Roblox](https://en.help.roblox.com/hc/en-us/articles/203312880-General-Connection-Problems) страница игры открывается, но при подключении к игровому серверу может появиться ошибка `Could Not Connect`.
* В мессенджере может не появиться уведомление о входящем звонке, если приложение получает [сигнал вызова по SIP через UDP](https://www.mizu-voip.com/Support/Wiki/tabid/99/Default.aspx?topic=Android+SIP+all-time+availability).
* [Удалённый рабочий стол Chrome](https://support.google.com/chrome/a/answer/16364503?hl=ru) переключается на TCP для передачи изображения с экрана.

Приложение и прокси должны поддерживать Bound UDP. Настройки браузера не распространяются на отдельный игровой клиент или мессенджер.

**Пример с WebRTC**

Перед звонком браузер узнаёт у STUN-сервера, с какого адреса приходят его пакеты. По этому адресу браузер собеседника проверяет связь. На схеме STUN-сервер и собеседник видят `203.0.113.8:51025`. Прокси сохраняет этот IPv4-адрес и порт до закрытия туннеля.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/bound-udp-webrtc_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/bound-udp-webrtc_white.svg" alt="Браузер передаёт данные прокси через HTTP-туннель. STUN-сервер и второй участник звонка видят один внешний адрес 203.0.113.8:51025.">
  </picture>
</figure>

</details>

## Что мы добавили к базовому протоколу

В [первой реализации](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-motivation-00#section-1.1) мы использовали CONNECT-UDP. Для каждого нового адресата приходилось открывать отдельный туннель. Базовый [Bound UDP рабочей группы MASQUE](https://datatracker.ietf.org/doc/html/draft-ietf-masque-connect-udp-listen-16#section-1) позволяет добавлять адресатов в открытый туннель, но приложению нужно заранее знать их IP-адреса.

Наша команда [добавила поддержку доменных имён](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00#section-4.1). Например, браузер передаёт прокси имя `example.com`, порт `443` и сразу отправляет первые пакеты. Прокси сохраняет их, пока запрашивает IP-адрес через DNS. Получив ответ, он отправляет пакеты сайту. Браузеру не приходится ждать отдельного ответа на DNS-запрос через туннель.

В [проекте расширений для IETF](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00) мы также описали выбор IPv4 или IPv6, передачу причины отказа и восстановление туннеля с прежним IP и портом. Поддержка этих возможностей зависит от [реализации клиента и прокси](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00#section-12).

## Сравнение с SOCKS5

Мы [измерили время до первого ответа UDP-сервера](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-motivation-00#section-3.2) при обращении по доменному имени. Время загрузки всей страницы в тест не входило.

**RTT** показывает, сколько времени занимает путь от клиента до прокси и обратно. На графике приведены медианы 20 запусков. Оба клиента подключались по логину и паролю без TLS. Bound UDP работал поверх HTTP/1.1. Строка `Bound UDP + ShardX` показывает результат с нашим расширением для доменных имён.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/bound-udp-first-reply_black.svg" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/bound-udp-first-reply_white.svg" alt="Время первого ответа на новом соединении. При RTT 50 мс через SOCKS5 ответ пришёл за 270 мс, с базовым Bound UDP за 220 мс, с расширением ShardX за 170 мс. При RTT 230 мс результаты составили 1170, 940 и 710 мс соответственно.">
  </picture>
</figure>

**При новом подключении** клиенту SOCKS5 потребовалось четыре обмена с прокси до отправки данных. С Bound UDP хватило двух. При RTT 50 мс первый ответ пришёл на **100 мс раньше**, а при RTT 230 мс на **460 мс раньше**. В случае с HTTPS-прокси [полное рукопожатие TLS 1.3](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-motivation-00#section-1.3.1) потребует ещё одного обмена.

**На уже открытом соединении** SOCKS5 и Bound UDP с расширением ShardX показали одинаковое время. При RTT 230 мс запрос к новому домену занял **250 мс**. В базовой версии Bound UDP с отдельным DNS-запросом через туннель потребовалось **480 мс**.

<details>

<summary>Условия теста и время до первого ответа</summary>

Замеры провели на стенде под Linux. Задержку между клиентом и прокси задали с помощью `netem`. От прокси до сервера и обратно пакеты шли 10 мс. Ещё 10 мс занимал DNS-запрос. В каждом замере использовали новые доменные имена, чтобы исключить ответы из кеша.

В столбце Bound UDP показаны результаты с расширением ShardX для доменных имён.

| Условия | SOCKS5 | Bound UDP |
| --- | --- | --- |
| Новое подключение, RTT 50 мс | 270 мс | 170 мс |
| Новое подключение, RTT 230 мс | 1170 мс | 710 мс |
| Канал открыт, RTT 50 мс | 70 мс | 70 мс |
| Канал открыт, RTT 230 мс | 250 мс | 250 мс |

[Методика и результаты замеров](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-motivation-00#section-3)

</details>

## Где работает Bound UDP

В ShardX Bound UDP доступен на [резидентских прокси](residential-proxies/), [Datacenter](datacenter-proxies.md) и [ISP](isp-proxies.md). В поддерживаемых браузерах он включается автоматически. В настройках профиля выберите подходящий тип прокси.

| Браузер | Тип прокси для Bound UDP |
| --- | --- |
| [ShardBrowser](shardx-launcher.md) | `HTTP` или `HTTPS` |
| [Vision Browser](../setup-guides/antidetect-browsers/vision-browser.md) | Только `HTTP` в [профилях на базе Chrome](https://browser.vision/ru/news/update-4-0-28) |

Для проверки WebRTC запустите профиль и откройте [ShardX IP Checker](https://shardx.com/ip-checker). В полях `My IP address` и `WebRTC IP` должен отображаться IP прокси.

## Как добавить Bound UDP в своё приложение

В [репозитории проекта](https://github.com/Kr1tos/bound-udp-ext) есть [патч для Chromium 158](https://github.com/Kr1tos/bound-udp-ext/tree/75fb09a797c75ce5361c26a3ef7dbde66b0b8bde/chromium) и [примеры клиента и прокси на Rust](https://github.com/Kr1tos/bound-udp-ext/tree/75fb09a797c75ce5361c26a3ef7dbde66b0b8bde/rust). Патч реализует протокол поверх HTTP/1.1. Какие сокеты направлять через прокси, определяет ваше приложение.

1. **Подготовьте запрос.** Для HTTPS сначала установите TLS-соединение и проверьте сертификат прокси. В [запрос HTTP/1.1](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00#appendix-A.1) включите следующие заголовки. Последний нужен для работы с доменными именами.

   ```http
   Connection: Upgrade
   Upgrade: connect-udp
   Capsule-Protocol: ?1
   Connect-UDP-Bind: ?1
   Connect-UDP-Bind-Hostnames: ?1
   ```

2. **Проверьте ответ прокси.** Для Bound UDP нужен ответ `101 Switching Protocols` с заголовком `Connect-UDP-Bind: ?1`. Если прокси также вернул `Connect-UDP-Bind-Hostnames: ?1`, можно передавать имя и порт сервера вместе с первыми пакетами. Если туннель открыт, но поддержка имён не подтверждена, используйте IP-адреса.
3. **Подключите UDP-сокеты.** В Chromium создайте `MasqueUdpTunnel` для каждого сокета, отправляйте пакеты через `SendTo()` и передавайте ответы нужному сокету через `on_datagram`. В ShardBrowser для каждого QUIC-соединения мы открываем отдельный туннель.

Если приложение работает через один шлюз, [HTTP/2](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00#section-5.1) позволяет открыть несколько туннелей в разных потоках одного TCP-соединения. Для этого шлюз должен поддерживать расширенный CONNECT.

[Базовый проект Bound UDP](https://datatracker.ietf.org/doc/html/draft-ietf-masque-connect-udp-listen-16) · [Расширения ShardX](https://datatracker.ietf.org/doc/html/draft-shkret-masque-bound-udp-ext-00) · [Тесты на Rust](https://github.com/Kr1tos/bound-udp-ext/tree/75fb09a797c75ce5361c26a3ef7dbde66b0b8bde/rust/tests)
