---
title: Детальная информация по заказам
api: yandex-market
method: POST
path: /v2/campaigns/{campaignId}/stats/orders
operation_id: getOrdersStats
tags:
  - orders-stats
  - fby
  - fbs
  - dbs
  - express
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: 590709fa3eb49152
---

# Детальная информация по заказам

`POST /v2/campaigns/{campaignId}/stats/orders`

{% include notitle [access](../../_auto/method_scopes/getOrdersStats.md) %}

Возвращает информацию по заказам на Маркете, в которых есть ваши товары.

С помощью нее вы можете собрать статистику по вашим заказам и узнать, например, какие из товаров чаще всего возвращаются покупателями, какие, наоборот, пользуются большим спросом и т. п.

{% note tip "Информация по созданным или обновленным заказам может появиться с задержкой до 40 минут" %}

Чтобы получить данные без задержки, используйте метод [POST v1/businesses/{businessId}/orders](../../reference/orders/getBusinessOrders.md).

{% endnote %}

В одном запросе можно получить информацию не более чем по 200 заказам.

{% include notitle [limit](../../_auto/method_limits/getOrdersStats.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `campaignId` | path | integer<int64> | да | Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями. |
| `pageToken` | query | string | нет | Идентификатор страницы c результатами. Если параметр не указан, возвращается первая страница. Передавайте значение выходного параметра `nextPageToken`, полученное при последнем запросе. |
| `limit` | query | integer<int32> | нет | — |

## Запрос

**Тело запроса** (`application/json`):

- `dateFrom` — string<date>. Начальная дата, когда заказ был сформирован. Формат даты: `ГГГГ‑ММ‑ДД`. Нельзя использовать вместе с параметрами `updateFrom` и `updateTo`.
- `dateTo` — string<date>. Конечная дата, когда заказ был сформирован. Формат даты: `ГГГГ‑ММ‑ДД`. Нельзя использовать вместе с параметрами `updateFrom` и `updateTo`.
- `updateFrom` — string<date>. Начальная дата периода, за который были изменения в заказе (например, статуса или информации о платежах). Формат даты: `ГГГГ‑ММ‑ДД`. Нельзя использовать вместе с параметрами `dateFrom` и `dateTo`.
- `updateTo` — string<date>. Конечная дата периода, за который были изменения в заказе (например, статуса или информации о платежах). Формат даты: `ГГГГ‑ММ‑ДД`. Нельзя использовать вместе с параметрами `dateFrom` и `dateTo`.
- `orders` — array[integer<int64>]. Список идентификаторов заказов.
- `statuses` — array[string (CANCELLED_BEFORE_PROCESSING, CANCELLED_IN_DELIVERY, CANCELLED_IN_PROCESSING, DELIVERY, DELIVERED, PARTIALLY_DELIVERED, PARTIALLY_RETURNED, PENDING, PICKUP, PROCESSING, RESERVED, RETURNED…)]. Список статусов заказов.
- `hasCis` — boolean. Фильтр для получения заказов, в которых есть хотя бы один товар с кодом идентификации в системе [«Честный ЗНАК»](https://честныйзнак.рф/) или [«ASL BELGISI»](https://aslbelgisi.uz) (для продавцов :no-translate[Market Yandex Go]): * `true` — да. * `false` — нет. Такие коды присваиваются товарам, которые подлежат маркировке и относятся к определенным категориям.

## Ответы

**200** — Информация по заказам.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Информация по заказам.
  - `orders` — array[object] **обязательный**. Список заказов.
    - `id` — integer<int64>. Идентификатор заказа.
    - `creationDate` — string<date>. Дата создания заказа. Формат даты: `ГГГГ-ММ-ДД`.
    - `statusUpdateDate` — string<date-time>. Дата и время, когда статус заказа был изменен в последний раз. Формат даты и времени: ISO 8601. Например, `2017-11-21T00:00:00`. Часовой пояс — UTC+03:00 (Москва).
    - `status` — string (CANCELLED_BEFORE_PROCESSING, CANCELLED_IN_DELIVERY, CANCELLED_IN_PROCESSING, DELIVERY, DELIVERED, PARTIALLY_DELIVERED, PARTIALLY_RETURNED, PENDING, PICKUP, PROCESSING, RESERVED, RETURNED…). Текущий статус заказа: * `CANCELLED_BEFORE_PROCESSING` — заказ отменен до начала его обработки. * `CANCELLED_IN_DELIVERY` — заказ отменен во время его доставки. * `CANCELLED_IN_PROCESSING` — заказ отменен во время его обработки. * `DELIVERY` — заказ передан службе доставки. * `DELIVERED` — заказ доставлен. * `PARTIALLY_DELIVERED` — заказ частично доставлен. {% note warning "Статус заказа может перейти в `PARTIALLY_DELIVERED` не сразу" %} Если в доставленном заказе был невыкуп, статус изменится только после получения заказа на складе Маркета. {% endnote %} * `PARTIALLY_RETURNED` — заказ частично возвращен покупателем. * `PENDING` — заказ ожидает подтверждения. * `PICKUP` — заказ доставлен в пункт выдачи. * `PROCESSING` — заказ в обработке. * `RESERVED` — товар зарезервирован на складе. * `RETURNED` — заказ полностью возвращен покупателем. * `UNKNOWN` — неизвестный статус заказа. * `UNPAID` — заказ от юридического лица ожидает оплаты. * `LOST` — заказ утерян.
    - `partnerOrderId` — string. Идентификатор заказа в информационной системе магазина.
    - `paymentType` — string (POSTPAID, PREPAID, UNKNOWN). Тип оплаты заказа.
    - `fake` — boolean. Тип заказа: * `false` — настоящий заказ покупателя. * `true` — [тестовый заказ](../../concepts/sandbox.md) Маркета.
    - `deliveryRegion` — object. Информация о регионе доставки.
      - `id` — integer<int64>. Идентификатор региона доставки.
      - `name` — string. Название региона доставки.
    - `items` — array[object] **обязательный**. Список товаров и услуг магазина в заказе после возможных изменений. Услуги установки, сборки и утилизации по модели DBS возвращаются отдельными позициями с `shopServiceType`. Информация о доставке заказа добавляется отдельным элементом в массиве `items`— параметр `offerName` со значением `Доставка`.
      - `offerName` — string. Название товара или услуги магазина.
      - `shopServiceType` — string (INSTALLATION, ASSEMBLY, UTILIZATION). Тип услуги магазина. Возвращается для отдельной позиции установки, сборки или утилизации по модели DBS.
      - `marketSku` — integer<int64>. Идентификатор карточки товара на Маркете.
      - `shopSku` — string. Ваш SKU — идентификатор товара в вашей системе. Правила использования SKU: * У каждого товара SKU должен быть свой. * Уже заданный SKU нельзя освободить и использовать заново для другого товара. Каждый товар должен получать новый идентификатор, до того никогда не использовавшийся в вашем каталоге. SKU товара можно изменить в кабинете продавца на Маркете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku). {% note warning %} Пробельные символы в начале и конце значения автоматически удаляются. Например, `" SKU123 "` и `"SKU123"` будут обработаны как одинаковые значения. {% endnote %} [Что такое SKU и как его назначать](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)
      - `orderType` — string (PERSON, BUSINESS, EXTERNAL_PERSON, EXTERNAL_BUSINESS, EXPROPRIATION). Тип заказа для позиции товара.
      - `count` — integer<int32>. Количество единиц товара или услуги магазина с учетом удаленных или отмененных единиц. Если из заказа удалены все единицы товара или полностью отменена услуга, позиция попадет только в список `initialItems`.
      - `prices` — array[object]. Цена или скидки на товар или услугу магазина.
        - `type` — string (BUYER, CASHBACK, MARKETPLACE). Тип скидки или цена товара.
        - `costPerItem` — number. Цена или скидка на единицу товара в заказе. Точность — два знака после запятой. Включает НДС.
        - `total` — number. Суммарная цена или скидка на все единицы товара в заказе. Точность — два знака после запятой. Включает НДС.
      - `warehouse` — object. Информация о складе, на котором хранится товар.
        - `id` — integer<int64>. Идентификатор склада.
        - `name` — string. Название склада.
      - `details` — array[object]. Информация об удалении товара из заказа.
        - `itemStatus` — string (REJECTED, RETURNED). Статус товара.
        - `itemCount` — integer<int64>. Количество товара со статусом, указанном в параметре `itemStatus`.
        - `updateDate` — string<date>. **Только для модели FBY** Дата, когда возврат был обработан на складе Маркета. Формат даты: `ГГГГ-ММ-ДД`.
        - `stockType` — string (FIT, DEFECT, EXPIRED). **Только для модели FBY** Тип товара. Возвращается только после обработки возврата на складе Маркета.
      - `cisList` — array[string]. Список кодов идентификации товара в системе [«Честный ЗНАК»](https://честныйзнак.рф/) или [«ASL BELGISI»](https://aslbelgisi.uz) (для продавцов :no-translate[Market Yandex Go]).
      - `initialCount` — integer<int32>. Первоначальное количество единиц товара или услуги магазина.
      - `bidFee` — integer<int32>. Списанная ставка ближайшего конкурента. Указывается в процентах от стоимости товара и умножается на 100. Например, ставка 5% обозначается как 500.
      - `cofinanceThreshold` — number. Порог для скидок с Маркетом на момент оформления заказа. [Что это такое?](https://yandex.ru/support/marketplace/marketing/smart-pricing.html#sponsored-discounts) Точность — два знака после запятой.
      - `cofinanceValue` — number. Скидка с Маркетом. [Что это такое?](https://yandex.ru/support/marketplace/marketing/smart-pricing.html#sponsored-discounts) Точность — два знака после запятой.
    - `initialItems` — array[object]. Список товаров и услуг магазина в заказе с первоначальным количеством. Возвращается, только если было изменение количества товаров или услуг магазина.
      - `offerName` — string. Название товара или услуги магазина.
      - `shopServiceType` — string (INSTALLATION, ASSEMBLY, UTILIZATION). Тип услуги магазина. Возвращается для отдельной позиции установки, сборки или утилизации по модели DBS.
      - `marketSku` — integer<int64>. Идентификатор карточки товара на Маркете.
      - `shopSku` — string. Ваш SKU — идентификатор товара в вашей системе. Правила использования SKU: * У каждого товара SKU должен быть свой. * Уже заданный SKU нельзя освободить и использовать заново для другого товара. Каждый товар должен получать новый идентификатор, до того никогда не использовавшийся в вашем каталоге. SKU товара можно изменить в кабинете продавца на Маркете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku). {% note warning %} Пробельные символы в начале и конце значения автоматически удаляются. Например, `" SKU123 "` и `"SKU123"` будут обработаны как одинаковые значения. {% endnote %} [Что такое SKU и как его назначать](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)
      - `orderType` — string (PERSON, BUSINESS, EXTERNAL_PERSON, EXTERNAL_BUSINESS, EXPROPRIATION). Тип заказа для позиции товара.
      - `count` — integer<int32>. Количество единиц товара или услуги магазина с учетом удаленных или отмененных единиц. Если из заказа удалены все единицы товара или полностью отменена услуга, позиция попадет только в список `initialItems`.
      - `prices` — array[object]. Цена или скидки на товар или услугу магазина.
        - `type` — string (BUYER, CASHBACK, MARKETPLACE). Тип скидки или цена товара.
        - `costPerItem` — number. Цена или скидка на единицу товара в заказе. Точность — два знака после запятой. Включает НДС.
        - `total` — number. Суммарная цена или скидка на все единицы товара в заказе. Точность — два знака после запятой. Включает НДС.
      - `warehouse` — object. Информация о складе, на котором хранится товар.
        - `id` — integer<int64>. Идентификатор склада.
        - `name` — string. Название склада.
      - `details` — array[object]. Информация об удалении товара из заказа.
        - `itemStatus` — string (REJECTED, RETURNED). Статус товара.
        - `itemCount` — integer<int64>. Количество товара со статусом, указанном в параметре `itemStatus`.
        - `updateDate` — string<date>. **Только для модели FBY** Дата, когда возврат был обработан на складе Маркета. Формат даты: `ГГГГ-ММ-ДД`.
        - `stockType` — string (FIT, DEFECT, EXPIRED). **Только для модели FBY** Тип товара. Возвращается только после обработки возврата на складе Маркета.
      - `cisList` — array[string]. Список кодов идентификации товара в системе [«Честный ЗНАК»](https://честныйзнак.рф/) или [«ASL BELGISI»](https://aslbelgisi.uz) (для продавцов :no-translate[Market Yandex Go]).
      - `initialCount` — integer<int32>. Первоначальное количество единиц товара или услуги магазина.
      - `bidFee` — integer<int32>. Списанная ставка ближайшего конкурента. Указывается в процентах от стоимости товара и умножается на 100. Например, ставка 5% обозначается как 500.
      - `cofinanceThreshold` — number. Порог для скидок с Маркетом на момент оформления заказа. [Что это такое?](https://yandex.ru/support/marketplace/marketing/smart-pricing.html#sponsored-discounts) Точность — два знака после запятой.
      - `cofinanceValue` — number. Скидка с Маркетом. [Что это такое?](https://yandex.ru/support/marketplace/marketing/smart-pricing.html#sponsored-discounts) Точность — два знака после запятой.
    - `payments` — array[object] **обязательный**. Информация о расчетах по заказу. Возвращается пустым, если заказ: * только начали обрабатывать (даже если он оплачен); * отменили до момента передачи в доставку. Окончательная информация о расчетах по заказу вернется после его финальной обработки (например, после перехода в статус `DELIVERED`).
      - `id` — string. Идентификатор денежного перевода.
      - `date` — string<date>. Дата денежного перевода. Формат даты: `ГГГГ-ММ-ДД`.
      - `type` — string (PAYMENT, REFUND). Тип денежного перевода.
      - `source` — string (BUYER, CASHBACK, MARKETPLACE, MARKET_CESSION, SPLIT). Способ денежного перевода.
      - `total` — number. Сумма денежного перевода. Точность — два знака после запятой.
      - `paymentOrder` — object. Информация о платежном поручении.
        - `id` — string. Номер платежного поручения.
        - `date` — string<date>. Дата платежного поручения. Формат даты: `ГГГГ‑ММ‑ДД`.
    - `commissions` — array[object] **обязательный**. Информация о стоимости услуг.
      - `type` — string (FEE, FULFILLMENT, LOYALTY_PARTICIPATION_FEE, AUCTION_PROMOTION, INSTALLMENT, DELIVERY_TO_CUSTOMER, DELIVERY_TO_BUSINESS_CUSTOMER, EXPRESS_DELIVERY_TO_CUSTOMER, AGENCY, AGENCY_COMMISSION_3PL, PAYMENT_TRANSFER, RETURNED_ORDERS_STORAGE…). Услуга.
      - `actual` — number. Сумма начисления или корректировки. Корректировки размещения услуг магазина (`SHOP_SERVICE_PLACEMENT`) возвращаются отдельными элементами и могут быть отрицательными. Точность — два знака после запятой.
    - `subsidies` — array[object]. Начисление баллов, которые используются для уменьшения стоимости размещения, и их списание в случае невыкупа или возврата.
      - `operationType` — string (ACCRUAL, DEDUCTION) **обязательный**. Тип операции c баллами, которые используются для уменьшения стоимости размещения.
      - `type` — string (YANDEX_CASHBACK, SUBSIDY, DELIVERY) **обязательный**. Источник баллов, которые используются для уменьшения стоимости размещения.
      - `amount` — number **обязательный**. Количество баллов, которые используются для уменьшения стоимости размещения, с точностью до двух знаков после запятой.
    - `currency` — string (RUR, USD, EUR, UAH, AUD, GBP, BYR, BYN, DKK, ISK, KZT, CAD…) **обязательный**. Валюта, в которой указаны цены в заказе.
  - `paging` — object. Идентификатор следующей страницы.
    - `nextPageToken` — string. Идентификатор следующей страницы результатов.

**400** — Запрос содержит неправильные данные. [Подробнее об ошибках в отчетах и документах](../../concepts/error-codes#reports)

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

**404** — Запрашиваемый ресурс не найден. [Подробнее об ошибке](../../concepts/error-codes.md#404)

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
