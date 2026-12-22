---
title: Создание заказа
api: yandex-market
method: POST
path: /v1/campaigns/{campaignId}/orders/create
operation_id: createOrder
tags:
  - orders
  - laas
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: 25239c144fece126
---

# Создание заказа

`POST /v1/campaigns/{campaignId}/orders/create`

{% include notitle [access](../../_auto/method_scopes/createOrder.md) %}

Создает новый заказ, если на складе Маркета есть нужное количество товаров.

Укажите `courierDelivery` для курьерской доставки или `pickupDelivery` для доставки в пункт выдачи. Не передавайте оба параметра одновременно.

Значение параметра `draft`:

* `true` — Маркет создаст заказ в статусе `RESERVED` и будет ждать подтверждения от магазина. Когда будете готовы, передайте статус `PROCESSING` с подстатусом `STARTED` в методе [PUT v2/campaigns/{campaignId}/orders/{orderId}/status](../../reference/orders/updateOrderStatus.md). Если не сделать это в течение часа после создания заказа, Маркет отменит его.
* `false` — Маркет создаст заказ в статусе `PROCESSING` с подстатусом `STARTED`, подтверждение не требуется.

Значение параметра `fake`:

* `true` — тестовый заказ. Позволяет проверить работу магазина и его API на [тестовых заказах](../../concepts/sandbox.md). Такой заказ не будет отгружен и не влияет на остатки.
* `false` — настоящий заказ.

{% note warning "Перед вызовом метода" %}

Получите доступные варианты доставки — [POST v2/campaigns/{campaignId}/delivery-options](../../reference/delivery-options/getDeliveryOptions.md).

{% endnote %}

**Пошаговые инструкции**

* [Создать заказ LaaS](../../step-by-step/laas-order.md#create)

{% include notitle [limit](../../_auto/method_limits/createOrder.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `campaignId` | path | integer<int64> | да | Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями. |

## Запрос

**Тело запроса** (`application/json`):

- `order` — object **обязательный**. Информация о заказе. Передайте выбранный вариант доставки из ответа метода [POST v1/campaigns/{campaignId}/delivery-options](../../reference/delivery-options/getDeliveryOptions.md).
  - `externalOrderId` — string **обязательный**. Внешний идентификатор заказа в системе магазина.
  - `itemsDelivery` — array[object] **обязательный**. Список товаров в заказе.
    - `warehouseId` — integer<int64> **обязательный**. Идентификатор фулфилмент-склада Маркета. Получите его с помощью метода [POST v2/campaigns/{campaignId}/delivery-options](../../reference/delivery-options/getDeliveryOptions.md).
    - `items` — array[object] **обязательный**. Список товаров в заказе. В рамках одного запроса все значения `offerId` должны быть уникальными. Не допускается передача двух объектов с одинаковым `offerId`.
      - `offerId` — string **обязательный**. Ваш SKU — идентификатор товара в вашей системе. Правила использования SKU: * У каждого товара SKU должен быть свой. * Уже заданный SKU нельзя освободить и использовать заново для другого товара. Каждый товар должен получать новый идентификатор, до того никогда не использовавшийся в вашем каталоге. SKU товара можно изменить в кабинете продавца на Маркете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku). {% note warning %} Пробельные символы в начале и конце значения автоматически удаляются. Например, `" SKU123 "` и `"SKU123"` будут обработаны как одинаковые значения. {% endnote %} [Что такое SKU и как его назначать](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)
      - `count` — integer<int32> **обязательный**. Количество единиц товара.
      - `price` — object. Цена товара.
        - `value` — number **обязательный**. Цена товара.
        - `currencyId` — string (RUR, USD, EUR, UAH, AUD, GBP, BYR, BYN, DKK, ISK, KZT, CAD…) **обязательный**. Валюта.
    - `deliveryDateInterval` — object **обязательный**. Интервал дат доставки.
      - `fromDate` — string<date> **обязательный**. Начало интервала. Формат даты: `ГГГГ-ММ-ДД`.
      - `toDate` — string<date> **обязательный**. Конец интервала. Формат даты: `ГГГГ-ММ-ДД`.
    - `deliveryTimeInterval` — object. Интервал времени доставки. Обязателен для курьерской доставки.
      - `fromTime` — string **обязательный**. Начало интервала. Формат: `ЧЧ:ММ`.
      - `toTime` — string **обязательный**. Конец интервала. Формат: `ЧЧ:ММ`.
  - `destination` — object **обязательный**. Информация о доставке. Не передавайте одновременно `courierDelivery` и `pickupDelivery`.
    - `pickupDelivery` — object. Информация о доставке в пункт выдачи. Не передавайте вместе с `courierDelivery`.
      - `logisticPointId` — integer<int64> **обязательный**. Идентификатор пункта выдачи. Его можно узнать с помощью метода [POST v1/businesses/{businessId}/logistics-points](../../reference/logistic-points/getLogisticPoints.md).
    - `courierDelivery` — object. Информация о курьерской доставке. Не передавайте вместе с `pickupDelivery`.
      - `address` — object **обязательный**. Адрес доставки.
        - `fullAddress` — string **обязательный**. Полный адрес с точностью до номера дома.
        - `entrance` — string. Номер подъезда.
        - `floor` — integer<int32>. Этаж.
        - `apartment` — string. Номер квартиры или офиса.
      - `notes` — string. Комментарий к заказу.
  - `customer` — object **обязательный**. Данные получателя заказа или отправителя возврата.
    - `firstName` — string **обязательный**. Имя.
    - `lastName` — string **обязательный**. Фамилия.
    - `middleName` — string. Отчество.
    - `phone` — string **обязательный**. Номер телефона. Формат: `+ `.
  - `packaging` — object **обязательный**. Правила упаковки товаров в заказе.
    - `packageType` — string (WHITELABEL, BRAND). Требования к упаковке: * `WHITELABEL` — коробка. * `BRAND` — [брендированная упаковка](*brand-package) магазина. Если не передать `packageType`, заказ приедет в коробке или без упаковки.
  - `paymentType` — string (PREPAID) **обязательный**. Тип оплаты заказа: * `PREPAID` — оплата при оформлении заказа.
  - `draft` — boolean. Признак создания черновика заказа. * `true` — Маркет создаст заказ в статусе `RESERVED` и будет ждать подтверждения от магазина. * `false` — Маркет создаст заказ в статусе `PROCESSING` с подстатусом `STARTED` и начнёт его обработку, дополнительных подтверждений не требуется. По умолчанию: `False`.
  - `fake` — boolean. Признак тестового заказа. * `true` — позволяет проверить работу магазина и его API на [тестовых заказах](../../concepts/sandbox.md). Такой заказ не будет отгружен и не влияет на остатки. * `false` — настоящий заказ. По умолчанию: `False`.

## Ответы

**200** — Информация о созданных заказах.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Информация о созданных заказах. По одному заказу для каждого склада.
  - `orders` — array[object] **обязательный**. Созданные заказы.
    - `id` — integer<int64> **обязательный**. Идентификатор заказа.

**400** — Запрос содержит неправильные данные. [Подробнее об ошибках при работе с заказами](../../concepts/error-codes.md#orders)

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `errors` — array[object]. Список ошибок.
  - `code` — string (INVALID_FEED_ID, INVALID_WAREHOUSE_ID, GROUPED_WAREHOUSE, DUPLICATE_OFFER, DUPLICATE_OFFER_ID, INVALID_TTL, INVALID_COMMENT, LIMIT_EXCEEDED, METHOD_FAILURE, NON_POSITIVE_LIMIT, REQUEST_LIMIT_EXCEEDED, INVALID_OFFER_ID…) **обязательный**. Код ошибки.
  - `message` — string. Описание ошибки.

**401** — В запросе не указаны данные для авторизации. [Подробнее об ошибке](../../concepts/error-codes.md#401)

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `errors` — array[object]. Список ошибок.
  - `code` — string (INVALID_FEED_ID, INVALID_WAREHOUSE_ID, GROUPED_WAREHOUSE, DUPLICATE_OFFER, DUPLICATE_OFFER_ID, INVALID_TTL, INVALID_COMMENT, LIMIT_EXCEEDED, METHOD_FAILURE, NON_POSITIVE_LIMIT, REQUEST_LIMIT_EXCEEDED, INVALID_OFFER_ID…) **обязательный**. Код ошибки.
  - `message` — string. Описание ошибки.

**403** — Данные для авторизации неверны или доступ к ресурсу запрещен. [Подробнее об ошибке](../../concepts/error-codes.md#403)

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `errors` — array[object]. Список ошибок.
  - `code` — string (INVALID_FEED_ID, INVALID_WAREHOUSE_ID, GROUPED_WAREHOUSE, DUPLICATE_OFFER, DUPLICATE_OFFER_ID, INVALID_TTL, INVALID_COMMENT, LIMIT_EXCEEDED, METHOD_FAILURE, NON_POSITIVE_LIMIT, REQUEST_LIMIT_EXCEEDED, INVALID_OFFER_ID…) **обязательный**. Код ошибки.
  - `message` — string. Описание ошибки.

**420** — Превышено ограничение на доступ к ресурсу. [Подробнее об ошибке](../../concepts/error-codes.md#420)

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `errors` — array[object]. Список ошибок.
  - `code` — string (INVALID_FEED_ID, INVALID_WAREHOUSE_ID, GROUPED_WAREHOUSE, DUPLICATE_OFFER, DUPLICATE_OFFER_ID, INVALID_TTL, INVALID_COMMENT, LIMIT_EXCEEDED, METHOD_FAILURE, NON_POSITIVE_LIMIT, REQUEST_LIMIT_EXCEEDED, INVALID_OFFER_ID…) **обязательный**. Код ошибки.
  - `message` — string. Описание ошибки.

**500** — Внутренняя ошибка Маркета. [Подробнее об ошибке](../../concepts/error-codes.md#500)

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `errors` — array[object]. Список ошибок.
  - `code` — string (INVALID_FEED_ID, INVALID_WAREHOUSE_ID, GROUPED_WAREHOUSE, DUPLICATE_OFFER, DUPLICATE_OFFER_ID, INVALID_TTL, INVALID_COMMENT, LIMIT_EXCEEDED, METHOD_FAILURE, NON_POSITIVE_LIMIT, REQUEST_LIMIT_EXCEEDED, INVALID_OFFER_ID…) **обязательный**. Код ошибки.
  - `message` — string. Описание ошибки.
