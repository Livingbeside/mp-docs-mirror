---
title: Изменение статуса одного заказа
api: yandex-market
method: PUT
path: /v2/campaigns/{campaignId}/orders/{orderId}/status
operation_id: updateOrderStatus
tags:
  - orders
  - fbs
  - dbs
  - laas
  - express
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: 1ed97ab97c480c68
---

# Изменение статуса одного заказа

`PUT /v2/campaigns/{campaignId}/orders/{orderId}/status`

{% include notitle [access](../../_auto/method_scopes/updateOrderStatus.md) %}

Изменяет статус заказа. Возможные изменения статусов:

* Если магазин подтвердил и подготовил заказ к отправке, то заказ из статуса `"status": "PROCESSING"` и этапа обработки `"substatus": "STARTED"` нужно перевести в статус `"status": "PROCESSING"` и этап обработки `"substatus": "READY_TO_SHIP"`.
* Если магазин подтвердил заказ, но не может его выполнить (например, товар числится в базе, но отсутствует на складе или нет нужного цвета), то заказ из статуса `"status": "PROCESSING"` и этапа обработки `"substatus": "STARTED"` нужно перевести в статус `"status": "CANCELLED"` с причиной отмены заказа `"substatus": "SHOP_FAILED"`.
* Если магазин подготовил заказ к отгрузке, но не может его выполнить (например, последний товар был поврежден или оказался с браком), то заказ из статуса `"status": "PROCESSING"` и этапа обработки `"substatus": "READY_TO_SHIP"` нужно перевести в статус `"status": "CANCELLED"` с причиной отмены заказа `"substatus": "SHOP_FAILED"`.

{% cut "**Как подтвердить LaaS-заказ**" %}

Для подтверждения черновика заказа передайте статус `"status": "PROCESSING"` с подстатусом `"substatus": "STARTED"`.

Подтверждение заказа, созданного с параметром `draft` равным `false`, не требуется.

{% endcut %}

{% cut "**Как отменить LaaS-заказ**" %}

Передайте статус `"status": "CANCELLED"` с причиной отмены заказа `"substatus": "SHOP_FAILED"`.

При успешном выполнении запроса отмена произойдет через некоторое время. [Как проверить статус операции](../../reference/operations/getOperations.md)

{% endcut %}

**Пошаговые инструкции**

* [Обработка FBS-заказов](../../step-by-step/fbs.md)
* [Обработка Экспресс-заказов](../../step-by-step/express.md)
* [Изменить статус DBS-заказа](../../concepts/dbs-order-status-model.md)
* [Обработка заказов с цифровыми товарами](../../step-by-step/digital.md)
* [Работа с LaaS-заказом](../../step-by-step/laas-order.md)
* [Изменить статус LaaS-заказа](../../step-by-step/laas-order-status-model.md)

{% include notitle [limit](../../_auto/method_limits/updateOrderStatus.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `campaignId` | path | integer<int64> | да | Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями. |
| `orderId` | path | integer<int64> | да | Идентификатор заказа. |

## Запрос

**Тело запроса** (`application/json`):

- `order` — object **обязательный**. Заказ.
  - `status` — string (PLACING, RESERVED, UNPAID, PROCESSING, DELIVERY, PICKUP, DELIVERED, CANCELLED, PENDING, PARTIALLY_RETURNED, RETURNED, UNKNOWN) **обязательный**. Статус заказа: * `PLACING` — оформляется, подготовка к резервированию. * `RESERVED` — зарезервирован, но недооформлен (только для LaaS). * `UNPAID` — оформлен, но еще не оплачен (если выбрана оплата при оформлении). * `PROCESSING` — находится в обработке. * `DELIVERY` — передан в службу доставки. * `PICKUP` — доставлен в пункт выдачи. * `DELIVERED` — получен покупателем. * `CANCELLED` — отменен. * `PENDING` — ожидает обработки со стороны продавца. * `PARTIALLY_RETURNED` — возвращен частично. * `RETURNED` — возвращен полностью. * `UNKNOWN` — неизвестный статус. Также могут возвращаться другие значения. Обрабатывать их не нужно.
  - `substatus` — string (RESERVATION_EXPIRED, USER_NOT_PAID, USER_UNREACHABLE, USER_CHANGED_MIND, USER_REFUSED_DELIVERY, USER_REFUSED_PRODUCT, SHOP_FAILED, USER_REFUSED_QUALITY, REPLACING_ORDER, PROCESSING_EXPIRED, PENDING_EXPIRED, SHOP_PENDING_CANCELLED…). Этап обработки заказа (статус `PROCESSING`) или причина отмены заказа (статус `CANCELLED`). * Значения для заказа в статусе `PROCESSING`: * `STARTED` — заказ подтвержден, его можно начать обрабатывать. * `READY_TO_SHIP` — заказ собран и готов к отправке. * Значения для заказа в статусе `CANCELLED`: * `RESERVATION_EXPIRED` — покупатель не завершил оформление зарезервированного заказа в течение 10 минут. * `USER_NOT_PAID` — покупатель не оплатил заказ (для типа оплаты `PREPAID`) в течение 30 минут. * `USER_UNREACHABLE` — не удалось связаться с покупателем. Для отмены с этой причиной необходимо выполнить условия: * не менее 3 звонков с 8 до 21 в часовом поясе покупателя; * перерыв между первым и третьим звонком не менее 90 минут; * соединение не короче 5 секунд. Если хотя бы одно из этих условий не выполнено (кроме случая, когда номер недоступен), отменить заказ не получится. Вернется ответ с кодом ошибки 400. * `USER_CHANGED_MIND` — покупатель отменил заказ по личным причинам. * `USER_REFUSED_DELIVERY` — покупателя не устроили условия доставки. * `USER_REFUSED_PRODUCT` — покупателю не подошел товар. * `SHOP_FAILED` — магазин не может выполнить заказ. * `USER_REFUSED_QUALITY` — покупателя не устроило качество товара. * `USER_IDENTIFICATION_MISMATCH` — идентификационный документ покупателя не совпадает с данными в заказе. * `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED` — заказ участвовал в групповой покупке и был отменен, потому что не было достигнуто нужное количество покупок. * `REPLACING_ORDER` — покупатель решил заменить товар другим по собственной инициативе. * `PROCESSING_EXPIRED` — значение более не используется. * `PICKUP_EXPIRED` — закончился срок хранения заказа в пункт выдачи. * `TOO_MANY_DELIVERY_DATE_CHANGES` — заказ переносили слишком много раз. * `TOO_LONG_DELIVERY` — заказ доставляется слишком долго. * `INCORRECT_PERSONAL_DATA` — для заказа из-за рубежа указаны неправильные данные получателя, заказ не пройдет проверку на таможне. * `PAYMENT_ATTEMPT_REPLACED` — покупатель решил поменять тип оплаты, текущий зарезервированный заказ отменен. * `TECHNICAL_ERROR` — техническая ошибка на стороне Маркета. Обратитесь в поддержку. Также могут возвращаться другие значения. Обрабатывать их не нужно.
  - `delivery` — object. Информация о доставке.
    - `dates` — object. Диапазон дат доставки.
      - `realDeliveryDate` — string<date>. **Только для модели DBS** Фактическая дата доставки. Когда передавать параметр `realDeliveryDate`: * Не передавайте параметр, если: * переводите заказ в любой статус, кроме `PICKUP` или `DELIVERED`; * меняете статус заказа на `PICKUP` или `DELIVERED` в день доставки — будет указана дата выполнения запроса. * Передавайте дату доставки, если переводите заказ в статус `PICKUP` или `DELIVERED` не в день доставки. Нельзя указывать дату доставки в будущем. {% note warning "Передача статуса после установленного срока снижает индекс качества" %} О сроках читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/quality/tech#dbs). {% endnote %}   Формат даты: `ГГГГ-ММ-ДД`.

## Ответы

**200** — В случае успешного изменения статуса заказа возвращается обновленная информация о заказе.

- `order` — object. Заказ.
  - `id` — integer<int64> **обязательный**. Идентификатор заказа.
  - `externalOrderId` — string. Внешний идентификатор заказа, который вы передали в [POST v2/campaigns/{campaignId}/orders/{orderId}/external-id](../../reference/orders/updateExternalOrderId.md).
  - `status` — string (PLACING, RESERVED, UNPAID, PROCESSING, DELIVERY, PICKUP, DELIVERED, CANCELLED, PENDING, PARTIALLY_RETURNED, RETURNED, UNKNOWN) **обязательный**. Статус заказа: * `PLACING` — оформляется, подготовка к резервированию. * `RESERVED` — зарезервирован, но недооформлен (только для LaaS). * `UNPAID` — оформлен, но еще не оплачен (если выбрана оплата при оформлении). * `PROCESSING` — находится в обработке. * `DELIVERY` — передан в службу доставки. * `PICKUP` — доставлен в пункт выдачи. * `DELIVERED` — получен покупателем. * `CANCELLED` — отменен. * `PENDING` — ожидает обработки со стороны продавца. * `PARTIALLY_RETURNED` — возвращен частично. * `RETURNED` — возвращен полностью. * `UNKNOWN` — неизвестный статус. Также могут возвращаться другие значения. Обрабатывать их не нужно.
  - `substatus` — string (RESERVATION_EXPIRED, USER_NOT_PAID, USER_UNREACHABLE, USER_CHANGED_MIND, USER_REFUSED_DELIVERY, USER_REFUSED_PRODUCT, SHOP_FAILED, USER_REFUSED_QUALITY, REPLACING_ORDER, PROCESSING_EXPIRED, PENDING_EXPIRED, SHOP_PENDING_CANCELLED…) **обязательный**. Этап обработки заказа (статус `PROCESSING`) или причина отмены заказа (статус `CANCELLED`). * Значения для заказа в статусе `PROCESSING`: * `STARTED` — заказ подтвержден, его можно начать обрабатывать. * `READY_TO_SHIP` — заказ собран и готов к отправке. * Значения для заказа в статусе `CANCELLED`: * `RESERVATION_EXPIRED` — покупатель не завершил оформление зарезервированного заказа в течение 10 минут. * `USER_NOT_PAID` — покупатель не оплатил заказ (для типа оплаты `PREPAID`) в течение 30 минут. * `USER_UNREACHABLE` — не удалось связаться с покупателем. Для отмены с этой причиной необходимо выполнить условия: * не менее 3 звонков с 8 до 21 в часовом поясе покупателя; * перерыв между первым и третьим звонком не менее 90 минут; * соединение не короче 5 секунд. Если хотя бы одно из этих условий не выполнено (кроме случая, когда номер недоступен), отменить заказ не получится. Вернется ответ с кодом ошибки 400. * `USER_CHANGED_MIND` — покупатель отменил заказ по личным причинам. * `USER_REFUSED_DELIVERY` — покупателя не устроили условия доставки. * `USER_REFUSED_PRODUCT` — покупателю не подошел товар. * `SHOP_FAILED` — магазин не может выполнить заказ. * `USER_REFUSED_QUALITY` — покупателя не устроило качество товара. * `USER_IDENTIFICATION_MISMATCH` — идентификационный документ покупателя не совпадает с данными в заказе. * `PURCHASE_GROUP_THRESHOLD_NOT_REACHED_CANCELLED` — заказ участвовал в групповой покупке и был отменен, потому что не было достигнуто нужное количество покупок. * `REPLACING_ORDER` — покупатель решил заменить товар другим по собственной инициативе. * `PROCESSING_EXPIRED` — значение более не используется. * `PICKUP_EXPIRED` — закончился срок хранения заказа в пункт выдачи. * `TOO_MANY_DELIVERY_DATE_CHANGES` — заказ переносили слишком много раз. * `TOO_LONG_DELIVERY` — заказ доставляется слишком долго. * `INCORRECT_PERSONAL_DATA` — для заказа из-за рубежа указаны неправильные данные получателя, заказ не пройдет проверку на таможне. * `PAYMENT_ATTEMPT_REPLACED` — покупатель решил поменять тип оплаты, текущий зарезервированный заказ отменен. * `TECHNICAL_ERROR` — техническая ошибка на стороне Маркета. Обратитесь в поддержку. Также могут возвращаться другие значения. Обрабатывать их не нужно.
  - `creationDate` — string<date-dd-MM-yyyy-HH-mm-ss> **обязательный**. Дата и время оформления заказа. Формат даты и времени: `ДД-ММ-ГГГГ ЧЧ:ММ:СС`. Часовой пояс — UTC+03:00 (Москва).
  - `updatedAt` — string<date-dd-MM-yyyy-HH-mm-ss>. Дата и время последнего обновления заказа. Формат даты и времени: `ДД-ММ-ГГГГ ЧЧ:ММ:СС`. Часовой пояс — UTC+03:00 (Москва).
  - `currency` — string (RUR, USD, EUR, UAH, AUD, GBP, BYR, BYN, DKK, ISK, KZT, CAD…) **обязательный**. Валюта, в которой указаны цены на товары в заказе.
  - `itemsTotal` — number **обязательный**. Платеж покупателя.
  - `deliveryTotal` — number **обязательный**. Стоимость доставки.
  - `buyerItemsTotal` — number. {% note warning "Параметр устарел и будет отключен 05.10.2026." %} Вместо него используйте `itemsTotal`. {% endnote %} Стоимость всех товаров в заказе в валюте покупателя после применения скидок и без учета стоимости доставки.
  - `buyerTotal` — number. {% note warning "Параметр устарел и будет отключен 05.10.2026." %}   {% endnote %} Стоимость всех товаров в заказе в валюте покупателя после применения скидок и с учетом стоимости доставки.
  - `buyerItemsTotalBeforeDiscount` — number **обязательный**. Стоимость всех товаров в заказе в валюте покупателя без учета стоимости доставки и до применения скидок по: * акциям; * купонам; * промокодам.
  - `buyerTotalBeforeDiscount` — number. {% note warning "Параметр устарел и будет отключен 05.10.2026." %}   {% endnote %} Стоимость всех товаров в заказе в валюте покупателя до применения скидок и с учетом стоимости доставки (`buyerItemsTotalBeforeDiscount` + стоимость доставки).
  - `paymentType` — string (PREPAID, POSTPAID, UNKNOWN) **обязательный**. Тип оплаты заказа: * `PREPAID` — оплата при оформлении заказа. * `POSTPAID` — оплата при получении заказа. * `UNKNOWN` — неизвестный тип. Если параметр отсутствует, заказ будет оплачен при получении.
  - `paymentMethod` — string (CASH_ON_DELIVERY, CARD_ON_DELIVERY, BOUND_CARD_ON_DELIVERY, BNPL_BANK_ON_DELIVERY, BNPL_ON_DELIVERY, YANDEX, APPLE_PAY, EXTERNAL_CERTIFICATE, CREDIT, GOOGLE_PAY, TINKOFF_CREDIT, SBP…) **обязательный**. Способ оплаты заказа: * Значения, если выбрана оплата при оформлении заказа (`"paymentType": "PREPAID"`): * `YANDEX` — банковской картой. * `APPLE_PAY` — Apple Pay (не используется). * `GOOGLE_PAY` — Google Pay (не используется). * `CREDIT` — в кредит. * `TINKOFF_CREDIT` — в кредит в Тинькофф Банке. * `TINKOFF_INSTALLMENTS` — рассрочка в Тинькофф Банке. * `EXTERNAL_CERTIFICATE` — подарочным сертификатом (например, из приложения «Сбербанк Онлайн»). * `SBP` — через систему быстрых платежей. * `B2B_ACCOUNT_PREPAYMENT` — заказ оплачивает организация. * `MICROCREDIT` - Сплит на основе МКК (Микрокредитной компании). * `BNPL_TBC` - BNPL через внешний банк TBC. * `DIGITAL_RUBLE` - Цифровой рубль. * `CERTIFICATE` - Оплата сертификатом. * Значения, если выбрана оплата при получении заказа (`"paymentType": "POSTPAID"`): * `CARD_ON_DELIVERY` — банковской картой. * `BOUND_CARD_ON_DELIVERY` — привязанной картой при получении. * `BNPL_BANK_ON_DELIVERY` — супер Сплитом. * `BNPL_ON_DELIVERY` — Сплитом. * `BNPL_TBYB` - Оплата после доставки на основе Сплита. * `SBP_ON_DELIVERY` — постоплата через СБП. * `CASH_ON_DELIVERY` — наличными. * `B2B_ACCOUNT_POSTPAYMENT` — заказ оплачивает организация после доставки. * `UNKNOWN` — неизвестный тип. Значение по умолчанию: `CASH_ON_DELIVERY`.
  - `fake` — boolean **обязательный**. Тип заказа: * `false` — настоящий заказ покупателя. * `true` — [тестовый заказ](../../concepts/sandbox.md) Маркета.
  - `items` — array[object] **обязательный**. Список товаров в заказе.
    - `id` — integer<int64> **обязательный**. Идентификатор товара в заказе. Позволяет идентифицировать товар в рамках заказа.
    - `offerId` — string **обязательный**. Идентификатор вашего товарного предложения для определенного товара. [Описание поля в Справке Маркета для продавцов](https://yandex.ru/support/marketplace/assortment/fields/index.html#sku)
    - `offerName` — string **обязательный**. Название товара.
    - `price` — number **обязательный**. Цена товара в валюте заказа без учета вознаграждения продавцу за скидки по промокодам, купонам и акциям (параметр `subsidies`). Включает НДС.
    - `buyerPrice` — number **обязательный**. Цена товара в валюте покупателя. В цене уже учтены скидки по: * акциям; * купонам; * промокодам.
    - `buyerPriceBeforeDiscount` — number **обязательный**. Стоимость товара в валюте покупателя до применения скидок по: * акциям; * купонам; * промокодам. Это зачеркнутая цена, которая отображается покупателю на карточке товара до применения скидок.
    - `priceBeforeDiscount` — number. {% note warning "Параметр устарел и будет отключен 05.10.2026." %}   {% endnote %} Стоимость товара в валюте магазина до применения скидок.
    - `count` — integer **обязательный**. Количество единиц товара.
    - `vat` — string (NO_VAT, VAT_0, VAT_10, VAT_10_110, VAT_20, VAT_20_120, VAT_18, VAT_18_118, VAT_12, VAT_05, VAT_07, VAT_22…). НДС на товар.
    - `shopSku` — string. {% note warning "Параметр устарел и будет отключен 05.10.2026." %} Вместо него используйте `offerId`. {% endnote %} Ваш SKU — идентификатор товара в вашей системе.
    - `subsidy` — number. {% note warning "Параметр устарел и будет отключен 05.10.2026." %} Вместо него используйте `subsidies`. {% endnote %} Общее вознаграждение продавцу за DBS-доставку и все скидки на товар: * по промокодам; * по купонам; * по баллам Плюса; * по акциям.
    - `partnerWarehouseId` — string. **Только для моделей FBY и LaaS** Идентификатор склада, на который сформирован заказ.
    - `promos` — array[object]. Информация о вознаграждении продавцу за скидки на товар по промокодам, купонам и акциям.
      - `type` — string (DIRECT_DISCOUNT, BLUE_SET, BLUE_FLASH, GENERIC_BUNDLE, MARKET_COUPON, MARKET_PROMOCODE, MARKET_BLUE, MARKET_COIN, PRICE_DROP_AS_YOU_SHOP, SECRET_SALE, CHEAPEST_AS_GIFT, CASHBACK…) **обязательный**. Тип скидки.
      - `discount` — number. Размер пользовательской скидки в валюте покупателя.
      - `subsidy` — number **обязательный**. Вознаграждение продавцу от Маркета за товар, проданный в рамках акции.
      - `shopPromoId` — string. Идентификатор акции поставщика.
      - `marketPromoId` — string. Идентификатор акции в рамках соглашения на оказание услуг по продвижению сервиса между Маркетом и продавцом.
    - `instances` — array[object]. Информация о маркировке единиц товара. Возвращаются данные для маркировки, переданные в запросе: * Для DBS — [PUT v2/campaigns/{campaignId}/orders/{orderId}/identifiers](../../reference/orders/provideOrderItemIdentifiers.md) или [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](../../reference/orders/setOrderBoxLayout.md). * Для FBS и EXPRESS — [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](../../reference/orders/setOrderBoxLayout.md). Для FBY возвращаются коды маркировки, переданные во время поставки. Если магазин еще не передавал коды для этого заказа, `instances` отсутствует.
      - `cis` — string. Код идентификации единицы товара в системе [«Честный ЗНАК»](https://честныйзнак.рф/) без криптохвоста или [«ASL BELGISI»](https://aslbelgisi.uz) (для продавцов Market Yandex Go).
      - `cisFull` — string. Код идентификации единицы товара в системе [«Честный ЗНАК»](https://честныйзнак.рф/) с криптохвостом.
      - `uin` — string. УИН ювелирного изделия (16-значный код) Производитель получает УИН, когда регистрирует изделие в системе контроля за оборотом драгоценных металлов и камней — ГИИС ДМДК.
      - `rnpt` — string. Регистрационный номер партии товара. Представляет собой строку из четырех чисел, разделенных косой чертой: ХХХХХХХХ/ХХХХХХ/ХХХХХХХ/ХХХ. Первая часть — код таможни, которая зарегистрировала декларацию на партию товара. Далее — дата, номер декларации и номер маркированного товара в декларации.
      - `gtd` — string. Грузовая таможенная декларация. Представляет собой строку из трех чисел, разделенных косой чертой: ХХХХХХХХ/ХХХХХХ/ХХХХХХХ. Первая часть — код таможни, которая зарегистрировала декларацию на ввезенные товары. Далее — дата и номер декларации.
      - `countryCode` — string. Страна производства в формате ISO 3166-1 alpha-2. [Как получить](../../reference/regions/getRegionsCodes.md)
    - `details` — array[object]. {% note warning "Параметр устарел и будет отключен 05.10.2026." %} Для получения информации о невыкупах и возвратах используйте [GET v2/campaigns/{campaignId}/returns](../../reference/returns/getReturns.md). {% endnote %} Информация о невыкупленных или возвращенных товарах в заказе.
      - `itemCount` — integer<int64> **обязательный**. Количество единиц товара.
      - `itemStatus` — string (REJECTED, RETURNED) **обязательный**. Невыкупленный или возвращенный товар: * `REJECTED` — невыкупленный. * `RETURNED` — возвращенный.
      - `updateDate` — string<date-dd-MM-yyyy> **обязательный**. Формат даты: `ДД-ММ-ГГГГ`.
    - `subsidies` — array[object]. Список субсидий по типам.
      - `type` — string (YANDEX_CASHBACK, SUBSIDY) **обязательный**. Тип субсидии: * `YANDEX_CASHBACK` — скидка по подписке Яндекс Плюс. * `SUBSIDY` — скидка Маркета (по акциям, промокодам, купонам и т. д.).
      - `amount` — number **обязательный**. Сумма субсидии.
    - `requiredInstanceTypes` — array[string (CIS, CIS_OPTIONAL, UIN, RNPT, GTD)]. Список необходимых маркировок товара.
    - `tags` — array[string (ULTIMA, SAFE_TAG)]. Признаки товара.
  - `subsidies` — array[object]. Список субсидий по типам.
    - `type` — string (YANDEX_CASHBACK, SUBSIDY, DELIVERY) **обязательный**. Тип субсидии: * `YANDEX_CASHBACK` — скидка по подписке Яндекс Плюс. * `SUBSIDY` — скидка Маркета (по акциям, промокодам, купонам и т. д.) * `DELIVERY` — скидка за доставку (DBS).
    - `amount` — number **обязательный**. Сумма субсидии.
  - `delivery` — object **обязательный**. Информация о доставке.
    - `id` — string. {% note warning "Параметр устарел и будет отключен 05.10.2026." %}   {% endnote %} Идентификатор доставки, присвоенный магазином. Указывается, только если магазин передал данный идентификатор в ответе на запрос методом `POST cart`.
    - `type` — string (DELIVERY, PICKUP, POST, DIGITAL, UNKNOWN) **обязательный**. Способ доставки заказа.
    - `serviceName` — string **обязательный**. Название службы доставки.
    - `price` — number. {% note warning "Параметр устарел и будет отключен 05.10.2026." %} Стоимость доставки смотрите в параметре `deliveryTotal`. {% endnote %} Стоимость доставки в валюте заказа.
    - `deliveryPartnerType` — string (SHOP, YANDEX_MARKET, UNKNOWN) **обязательный**. Тип сотрудничества со службой доставки в рамках указанного заказа.
    - `courier` — object. Информация о курьере.
      - `fullName` — string. Полное имя.
      - `phone` — string. Номер телефона.
      - `phoneExtension` — string. Добавочный номер телефона.
      - `vehicleNumber` — string. Номер транспортного средства.
      - `vehicleDescription` — string. Описание транспортного средства. Например, модель и цвет.
    - `dates` — object. Диапазон дат доставки.
      - `fromDate` — string<date-dd-MM-yyyy> **обязательный**. Ближайшая дата доставки. Формат даты: `ДД-ММ-ГГГГ`.
      - `toDate` — string<date-dd-MM-yyyy>. Самая поздняя дата доставки. Если `toDate` не указан, считается дата в параметре `fromDate`. Формат даты: `ДД-ММ-ГГГГ`.
      - `fromTime` — string<time>. Начало интервала времени доставки. Передается только вместе с параметром `type=DELIVERY`. Формат времени: 24-часовой, `ЧЧ:ММ`. Вместо `ММ` всегда указывайте `00` (исключение — `23:59`). Минимальное значение: `00:00`.
      - `toTime` — string<time>. Конец интервала времени доставки. Передается только вместе с параметром `type=DELIVERY`. Формат времени: 24-часовой, `ЧЧ:ММ`. Вместо `ММ` всегда указывайте `00` (исключение — `23:59`). Максимальное значение: `23:59`.
      - `realDeliveryDate` — string<date-dd-MM-yyyy>. Дата, когда товар доставлен до пункта выдачи (в случае самовывоза) или до покупателя (если заказ доставляет курьер).
    - `region` — object. Регион доставки.
      - `id` — integer<int64> **обязательный**. Идентификатор региона.
      - `name` — string **обязательный**. Название региона.
      - `type` — string (OTHER, CONTINENT, REGION, COUNTRY, COUNTRY_DISTRICT, REPUBLIC, CITY, VILLAGE, CITY_DISTRICT, SUBWAY_STATION, REPUBLIC_AREA) **обязательный**. Тип региона.
      - `parent` — object. (циклическая ссылка ./RegionDTO.yaml)
    - `address` — object. Адрес доставки. Указывается, если параметр `type` принимает значение `DELIVERY`, `POST` или `PICKUP` (только для модели DBS). Если `type=PICKUP`, возвращается адрес пункта выдачи.
      - `country` — string. Страна.
      - `postcode` — string. Почтовый индекс. Указывается, если выбрана доставка почтой (`delivery type=POST`).
      - `city` — string. Город или населенный пункт.
      - `district` — string. Район.
      - `subway` — string. Станция метро.
      - `street` — string. Улица.
      - `house` — string. Номер дома.
      - `estate` — string. Номер владения.
      - `block` — string. Корпус.
      - `building` — string. Строение.
      - `entrance` — string. Номер подъезда.
      - `entryphone` — string. Код домофона.
      - `floor` — string. Этаж.
      - `apartment` — string. Номер квартиры или офиса.
      - `phone` — string. Телефон получателя заказа.
      - `recipient` — string. Фамилия, имя и отчество получателя заказа.
      - `gps` — object. GPS-координаты.
        - `latitude` — number **обязательный**. Широта.
        - `longitude` — number **обязательный**. Долгота.
    - `vat` — string (NO_VAT, VAT_0, VAT_10, VAT_10_110, VAT_20, VAT_20_120, VAT_18, VAT_18_118, VAT_12, VAT_05, VAT_07, VAT_22…). НДС на товар или доставку: * `NO_VAT` — НДС не облагается, используется только для отдельных видов услуг. * `VAT_0` — НДС 0%. Например, используется при продаже товаров, вывезенных в таможенной процедуре экспорта, или при оказании услуг по международной перевозке товаров. * `VAT_10` — НДС 10%. Например, используется при реализации отдельных продовольственных и медицинских товаров. * `VAT_10_110` — НДС 10/110. НДС 10%, применяется только при предоплате. * `VAT_20` — НДС 20%. Основной НДС с 2019 года до 1 января 2026 года. * `VAT_20_120` — НДС 20/120. НДС 20%, применяется только при предоплате. * `VAT_18` — НДС 18%. Основной НДС до 2019 года. * `VAT_18_118` — НДС 18/118. НДС использовался до 1 января 2019 года при предоплате. * `VAT_12` — НДС 12%. Используется только в Узбекистане. * `VAT_05` — НДС 5%. НДС для упрощенной системы налогообложения (УСН). * `VAT_07` — НДС 7%. НДС для упрощенной системы налогообложения (УСН). * `VAT_22` — НДС 22%. Основной НДС с 1 января 2026 года. * `UNKNOWN_VALUE` — неизвестный тип.
    - `deliveryServiceId` — integer<int64> **обязательный**. Идентификатор службы доставки.
    - `liftType` — string (NOT_NEEDED, MANUAL, ELEVATOR, CARGO_ELEVATOR, FREE, UNKNOWN). Тип подъема заказа на этаж: * `NOT_NEEDED` — не требуется. * `MANUAL` — ручной. * `ELEVATOR` — лифт. * `CARGO_ELEVATOR` — грузовой лифт. * `FREE` — любой из перечисленных выше, если включена опция бесплатного подъема. * `UNKNOWN` — неизвестный тип.
    - `liftPrice` — number. Стоимость подъема на этаж.
    - `outletCode` — string. Идентификатор пункта выдачи, присвоенный магазином.
    - `outletStorageLimitDate` — string<date-dd-MM-yyyy>. Дата, до которой заказ будет храниться в пункте выдачи. Возвращается, когда заказ переходит в статус `PICKUP`. Один раз дату можно поменять с помощью метода [PUT v2/campaigns/{campaignId}/orders/{orderId}/delivery/storage-limit](../../reference/order-delivery/updateOrderStorageLimit.md).
    - `dispatchType` — string (UNKNOWN, BUYER, MARKET_BRANDED_OUTLET, SHOP_OUTLET). Способ доставки: * `BUYER` — курьерская доставка покупателю. * `MARKET_BRANDED_OUTLET` — доставка в пункт выдачи заказов Маркета. * `SHOP_OUTLET` — доставка в пункт выдачи заказов магазина. * `UNKNOWN` — неизвестный тип.
    - `tracks` — array[object]. Информация для отслеживания посылки.
      - `trackCode` — string. Трек‑номер посылки.
      - `deliveryServiceId` — integer<int64> **обязательный**. Идентификатор службы доставки. Информацию о службе доставки можно получить с помощью запроса [GET delivery/services](../../reference/delivery-services/getDeliveryServices.md).
    - `shipments` — array[object]. Информация о посылках.
      - `id` — integer<int64>. {% note warning "Параметр устарел и будет отключен 05.10.2026." %}   {% endnote %} Идентификатор посылки, присвоенный Маркетом.
      - `shipmentDate` — string<date-dd-MM-yyyy>. День, в который нужно отгрузить заказ службе доставки. Формат даты: `ДД-ММ-ГГГГ`. Если заказ сделан организацией, параметр не возвращается до согласования даты доставки. {% cut "Иногда Маркет может перенести дату отгрузки" %} У таких заказов обновится параметр `updatedAt`. Чтобы найти их, в запросе [POST v1/businesses/{businessId}/orders](../../reference/orders/getBusinessOrders.md) укажите параметры `updateDateFrom` и `updateDateTo`. {% endcut %}
      - `shipmentTime` — string. **Только для модели Экспресс** Время, к которому магазин должен упаковать заказ и перевести его в статус `READY_TO_SHIP`. После смены статуса за заказом приедет курьер. Поле может появиться не сразу. Запрашивайте информацию о заказе в течении 5–10 минут, пока оно не вернется. Формат времени: 24-часовой, `ЧЧ:ММ`. Если заказ сделан организацией, параметр не возвращается до согласования даты доставки.
      - `tracks` — array[object]. **Только для модели DBS** Информация для отслеживания посылки.
        - `trackCode` — string. Трек‑номер посылки.
        - `deliveryServiceId` — integer<int64> **обязательный**. Идентификатор службы доставки. Информацию о службе доставки можно получить с помощью запроса [GET delivery/services](../../reference/delivery-services/getDeliveryServices.md).
      - `boxes` — array[object]. Список грузовых мест.
        - `id` — integer<int64> **обязательный**. Идентификатор грузового места.
        - `fulfilmentId` — string **обязательный**. Идентификатор грузового места в системе магазина.
    - `estimated` — boolean. Приблизительная ли дата доставки.
    - `eacType` — string (MERCHANT_TO_COURIER, COURIER_TO_MERCHANT, CHECKING_BY_MERCHANT). Тип кода подтверждения ЭАПП.
    - `eacCode` — string. Код подтверждения ЭАПП (для типа `MERCHANT_TO_COURIER`).
    - `receiveCode` — string. **Только для модели LaaS** Код получения заказа на ПВЗ.
  - `buyer` — object **обязательный**. Информация о покупателе. Параметры `id`, `lastName`, `firstName` и `middleName` возвращаются, только если вы работаете по модели DBS.
    - `id` — string. Идентификатор покупателя.
    - `lastName` — string. Фамилия.
    - `firstName` — string. Имя.
    - `middleName` — string. Отчество.
    - `type` — string (PERSON, BUSINESS) **обязательный**. Тип покупателя: физическое лицо или организация. Только для FBS- и FBY-магазинов, которые размещают товары на витрине [business.market.yandex.ru](https://business.market.yandex.ru).
  - `notes` — string. Комментарий к заказу.
  - `taxSystem` — string (OSN, USN, USN_MINUS_COST, ENVD, ECHN, PSN, NPD, AUSN, AUSN_MINUS_COST, UNKNOWN_VALUE) **обязательный**. Система налогообложения (СНО) магазина на момент оформления заказа: * `ECHN` — единый сельскохозяйственный налог (ЕСХН). * `ENVD` — единый налог на вмененный доход (ЕНВД). * `OSN` — общая система налогообложения (ОСН). * `PSN` — патентная система налогообложения (ПСН). * `USN` — упрощенная система налогообложения (УСН). * `USN_MINUS_COST` — упрощенная система налогообложения, доходы, уменьшенные на величину расходов (УСН «Доходы минус расходы»). * `NPD` — налог на профессиональный доход (НПД). * `AUSN` — автоматизированная упрощенная система налогообложения (АУСН). * `AUSN_MINUS_COST` — автоматизированная упрощенная система налогообложения, доходы, уменьшенные на величину расходов (АУСН «Доходы минус расходы»). * `UNKNOWN_VALUE` — неизвестное значение.
  - `cancelRequested` — boolean. **Только для модели DBS** Запрошена ли отмена.
  - `expiryDate` — string<date-dd-MM-yyyy-HH-mm-ss>. Дата, после которой заказ будет отменен, если не сменит статус. Формат даты: `ДД-ММ-ГГГГ`.
- `operation` — object. **Только для модели LaaS** Информация о запущенной операции по обновлению статуса.
  - `id` — string **обязательный**. Идентификатор операции.
  - `type` — string (ORDER_RECIPIENT_UPDATE, ORDER_DELIVERY_INTERVAL_UPDATE, ORDER_STORAGE_LIMIT_DATE_UPDATE, ORDER_STATUS_UPDATE, RETURN_CANCELLATION) **обязательный**. Тип операции: * `ORDER_RECIPIENT_UPDATE` — изменение данных получателя. * `ORDER_DELIVERY_INTERVAL_UPDATE` — изменение интервала дат доставки. * `ORDER_STORAGE_LIMIT_DATE_UPDATE` — продление срока хранения заказа. * `ORDER_STATUS_UPDATE` — обновление статуса заказа для его отмены. * `RETURN_CANCELLATION` — отмена возврата.

**400** — Запрос содержит неправильные данные. [Подробнее об ошибке](../../concepts/error-codes.md#400)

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
