---
description: "Как приобрести или продлить датацентр-прокси ShardX: выбор локации, периода, количества IP и дополнительных опций."
icon: server
---

# Приобретение датацентр-прокси

## Покупка прокси

Чтобы приобрести [датацентр-прокси](https://dashboard.shardx.com/datacenter-proxy):

1. Откройте раздел `Datacenter Proxy`.
2. В поле `Proxy region` выберите страну прокси.
3. В поле `Billing cycle` выберите период оплаты.
4. В поле `Number of proxies` укажите количество прокси.
5. Включите `Auto renew`, если хотите автоматически продлевать заказ.
6. При необходимости включите `Enable p0f settings` и укажите количество слотов для p0f в поле `Total slots`.
7. В блоке `Optional add-ons` проверьте переключатель `Enable latency masking`. По умолчанию [маскировка задержки](../../our-products/latency-masking.md) включена на всех IP. Один слот стоит $0.15 в месяц. Опция доступна при любом сроке аренды.
8. Чтобы изменить количество слотов, нажмите на карандаш рядом с `Total slots` под `Enable latency masking`. Если маскировка не нужна, выключите переключатель.
9. Если у вас есть промокод, введите его в поле `Promocode` и нажмите `Apply`.
10. В блоке `Checkout` проверьте общую сумму в `Total`. Если вы выбрали маскировку, её стоимость за весь период указана в строке `Latency masking`. Нажмите `Buy now`.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-purchase-form_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-purchase-form_white.png" alt="Форма покупки прокси">
  </picture>
</figure>

## Оплата заказа

После нажатия `Buy now` откроется счет со статусом `Unpaid`. Проверьте сумму в строке `Total amount`, затем нажмите `Pay with Wallet`.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-invoice-payment_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-invoice-payment_white.png" alt="Оплата счета с баланса ShardX">
  </picture>
</figure>

После оплаты заказ появится в блоке `Active products` и в разделе [`My orders`](https://dashboard.shardx.com/products). Для активного заказа отображается статус `Active`.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-active-products_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-active-products_white.png" alt="Список активных заказов">
  </picture>
</figure>

{% hint style="warning" %}
Прокси начнут работать в течение 1-2 минут. Это время требуется для синхронизации заказа.
{% endhint %}

## Продление заказа

Заказ можно продлевать автоматически или вручную.

В окне «p0f и маскировка» можно докупить слоты или перенести маскировку на другой IP. Отключение маскировки освобождает слот. Стоимость продления при этом остаётся прежней.

Чтобы уменьшить следующий платёж, откройте `Manage renewal` и укажите, сколько слотов маскировки нужно оставить на следующий период. Проверьте сумму в `Next charge`.

Если включена функция `Auto renew`, система попытается продлить заказ за 1-2 часа до окончания оплаченного периода. При достаточном балансе средства спишутся автоматически, а прокси продолжат работать.

Если автоматическое продление отключено или на балансе недостаточно средств, заказ получит статус `On-hold`. Для ручного продления откройте заказ, нажмите ![](<../../.gitbook/assets/datacenter-renew-button.png>) и оплатите выставленный счет.

<figure>
  <picture>
    <source srcset="../../.gitbook/assets/datacenter-order-details_black.png" media="(prefers-color-scheme: dark)">
    <img src="../../.gitbook/assets/datacenter-order-details_white.png" alt="Ручное продление заказа">
  </picture>
</figure>

{% hint style="danger" %}
Заказ в статусе `Canceled` продлить нельзя. После окончания оплаченного периода месячный заказ можно продлить в течение трёх дней. Заказ с более коротким периодом аренды можно продлить в течение трёх часов. Затем заказ удаляется, и восстановить его или тот же IP-адрес уже нельзя.
{% endhint %}
