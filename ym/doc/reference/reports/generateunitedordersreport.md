---
title: Отчет по заказам
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateUnitedOrdersReport.md"
fetched_at: "2026-12-31T02:46:50Z"
content_sha: 2cf57735a5728f03
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/generateUnitedOrdersReport.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateUnitedOrdersReport.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/reference/reports/generateUnitedOrdersReport.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateUnitedOrdersReport.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22935751
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22935751

{% note warning "Структура и содержание отчетов могут изменяться без предварительного уведомления" %}

Например, может добавиться новая колонка или поменяться название листа.

{% endnote %}

<!-- source: ru/api/reports/generateUnitedOrdersReport.md -->
<div class="openapi">

# Отчет по заказам

<!-- markdownlint-disable-file -->

```openapi-sandbox translate=no
presentation: drawer
pathParams: []
searchParams:
  - description: Формат отчета или документа.
    name: format
    in: query
    required: false
    schema:
      $ref: >-
        /home/sandbox/.ya/build/build_root/fk11/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/reports/schemas.yaml#/ReportFormatType
  - description: Язык отчета или документа.
    name: language
    in: query
    required: false
    schema:
      $ref: >-
        /home/sandbox/.ya/build/build_root/fk11/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/reports/schemas.yaml#/ReportLanguageType
headers: []
body: |-
  {
    "businessId": 1,
    "dateFrom": "2025-08-22",
    "dateTo": "2025-01-01",
    "campaignIds": [
      1
    ],
    "promoId": "example"
  }
schema:
  description: |
    Данные, необходимые для генерации отчета.
  type: object
  required:
    - businessId
    - dateFrom
    - dateTo
  properties:
    businessId:
      description: "Идентификатор кабинета. {% if audience == \"partner\" %}Чтобы его узнать, воспользуйтесь запросом [GET\_v2/campaigns](../../reference/campaigns/getCampaigns.md).\n\nℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html)\n{% endif %}\n"
      type: integer
      format: int64
      minimum: 1
      x-business-id: true
    dateFrom:
      type: string
      format: date
      description: |
        Начало периода, включительно.

        Формат даты: `ГГГГ-ММ-ДД`.
      example: '2025-08-22'
    dateTo:
      description: |
        Конец периода, включительно. Максимальный период — 1 год.

        Формат даты: `ГГГГ-ММ-ДД`.
      format: date
      type: string
    campaignIds:
      description: |
        Список идентификаторов кампании тех магазинов, которые нужны в отчете.
      type: array
      nullable: true
      minItems: 1
      uniqueItems: true
      items:
        description: "Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия.\n\nЕго можно узнать с помощью запроса [GET\_v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**:\n\n* блок **Идентификатор кампании**;\n* вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**.\n\n⚠️ Не путайте его с:\n- идентификатором магазина, который отображается в личном кабинете продавца;\n- рекламными кампаниями.\n"
        type: integer
        format: int64
        minimum: 1
    promoId:
      description: Идентификатор акции, товары из которой нужны в отчете.
      type: string
bodyType: application/json
method: post
security:
  - type: apiKey
    name: Api-Key
    in: header
  - type: oauth2
    x-inline: true
    flows:
      implicit:
        authorizationUrl: https://oauth.yandex.ru/authorize
        scopes:
          market:partner-api: API Яндекс.Маркета / Поиска по товарам для партнеров
path: v2/reports/united-orders/generate
host: https://api.partner.market.yandex.ru

```

<!-- source: ru/_auto/method_scopes/generateUnitedOrdersReport.md -->
**Метод доступен для моделей: [FBY](https://yandex.ru/dev/market/partner-api/doc/ru/overview/fby.md), [FBS](https://yandex.ru/dev/market/partner-api/doc/ru/overview/fbs.md), [Экспресс](https://yandex.ru/dev/market/partner-api/doc/ru/overview/express.md) и [DBS](https://yandex.ru/dev/market/partner-api/doc/ru/overview/dbs.md).**

{% cut "**Если вы используете API-Key-токен, для вызова метода необходим один из доступов в списке**" %}

* inventory-and-order-processing — [Обработка заказов и учёт товаров](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/inventory-and-order-processing.md)
* inventory-and-order-processing:read-only — [Просмотр информации о заказах](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/inventory-and-order-processing_read-only.md)
* promotion — [Продвижение товаров](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/promotion.md)
* promotion:read-only — [Просмотр информации о продвижении товаров](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/promotion_read-only.md)
* finance-and-accounting — [Просмотр финансовой информации и отчётности](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/finance-and-accounting.md)
* all-methods — Полное управление кабинетом
* all-methods:read-only — Просмотр всех данных

{% endcut %}
<!-- endsource: ru/_auto/method_scopes/generateUnitedOrdersReport.md -->

Запускает генерацию отчета по заказам за заданный период. [Что это за отчет](https://yandex.ru/support/marketplace/ru/accounting/transactions#get-report)

Узнать статус генерации и получить ссылку на готовый отчет можно с помощью запроса [POST v3/businesses/{businessId}/reports/info](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/getBusinessReportInfo.md).

<!-- source: ru/_auto/reports/united/orders/generator/united_orders.md -->
Пояснение к колонкам отчета:

{% cut "Лист **Транзакции по заказам и товарам** (файл **orders_and_offers_transactions**)" %}

#|
|| **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
|| BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
|| MODEL | model | Информация о бизнесе/Модели работы | string ||
|| PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
|| SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
|| INN | inn | Информация о бизнесе/ИНН | string ||
|| PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
|| PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
|| ORDER_ID | orderId | Информация о заказах/Номер заказа | integer ||
|| PARTNER_ORDER_ID | partnerOrderId | Информация о заказах/Ваш номер заказа | string ||
|| CREATION_DATE | creationDate | Информация о заказах/Дата оформления | string ||
|| ORDER_TYPE | orderType | Информация о заказах/Тип заказа | string ||
|| SHOP_SKU | shopSku | Информация о заказах/Ваш SKU | string ||
|| OFFER_NAME | offerName | Информация о заказах/Название товара | string ||
|| PARTNER_PRICE_FOR_DELIVERY | partnerPriceForDelivery | Информация о заказах/Ваша цена (за шт.) | number ||
|| BILLING_PRICE | billingPrice | Информация о заказах/Цена продажи (за шт.) | number ||
||
COFINANCE_TRESHOLD
|
cofinanceTreshold
|
Информация о заказах/Ваш порог снижения цены для участия в софинансировании на момент оформления заказа (за шт.)
|
number
||
||
COFINANCE_VALUE
|
cofinanceValue
|
Информация о заказах/Ваша скидка, если товар участвовал в софинансировании (за шт.)
|
number
||
||
COFINANCE_SUBSIDY
|
cofinanceSubsidy
|
Информация о заказах/Скидка Маркета, если товар участвовал в софинансировании
|
number
||
|| MARKETPLACE_SUBSIDY | marketplaceSubsidy | Информация о заказах/Другие скидки Маркета (за шт.) | number ||
|| SPASIBO | spasibo | Информация о заказах/Оплата бонусами СберСпасибо (за шт.) | number ||
|| YANDEX_PLUS | yandexPlus | Информация о заказах/Оплата баллами Яндекс Плюса (за шт.) | number ||
|| TRANSFERRED_FOR_DELIVERY | transferredForDelivery | Информация о заказах/Передано в доставку | integer ||
|| DELIVERED_OR_RETURNED | deliveredOrReturned | Информация о заказах/Доставлено или возвращено | integer ||
|| DELIVERY_DATE | deliveryDate | Информация о заказах/Дата доставки заказа | string ||
|| OFFER_STATUS | offerStatus | Информация о заказах/Статус товара | string ||
|| STATUS_CHANGED | statusChanged | Информация о заказах/Статус изменен | string ||
|| PAYMENT_TYPE | paymentType | Информация о заказах/Способ оплаты | string ||
|| SHIPMENT_WAREHOUSE | shipmentWarehouse | Информация о заказах/Склад отгрузки | string ||
|| SHIPMENT_DATE | shipmentDate | Информация о заказах/Дата отгрузки | string ||
|| DELIVERY_REGION | deliveryRegion | Информация о заказах/Регион доставки | string ||
|| BUYER_PAYMENT_AMOUNT | buyerPaymentAmount | Платёж покупателя/Сумма платежа | number ||
||
BUYER_PAYMENT_BANK_ORDER_ID
|
buyerPaymentBankOrderId
|
Платёж покупателя/Номер платежного поручения
|
string
||
||
BUYER_PAYMENT_BANK_ORDER_DATE
|
buyerPaymentBankOrderDate
|
Платёж покупателя/Дата платежного поручения
|
string
||
|| BUYER_PAYMENT_ID | buyerPaymentId | Платёж покупателя/Идентификатор платежа | string ||
|| BUYER_PAYMENT_HANDLING_TIME | buyerPaymentHandlingTime | Платёж покупателя/Дата реестра платежей | string ||
||
MARKETPLACE_DISCOUNT_PAYMENT_AMOUNT
|
marketplaceDiscountPaymentAmount
|
Платёж за скидку Маркета/Сумма платежа
|
number
||
||
MARKETPLACE_DISCOUNT_PAYMENT_BANK_ORDER_ID
|
marketplaceDiscountPaymentBankOrderId
|
Платёж за скидку Маркета/Номер платежного поручения
|
string
||
||
MARKETPLACE_DISCOUNT_PAYMENT_BANK_ORDER_DATE
|
marketplaceDiscountPaymentBankOrderDate
|
Платёж за скидку Маркета/Дата платежного поручения
|
string
||
||
MARKETPLACE_DISCOUNT_PAYMENT_ID
|
marketplaceDiscountPaymentId
|
Платёж за скидку Маркета/Идентификатор платежа
|
string
||
||
MARKETPLACE_DISCOUNT_PAYMENT_HANDLING_TIME
|
marketplaceDiscountPaymentHandlingTime
|
Платёж за скидку Маркета/Дата реестра платежей
|
string
||
||
SPASIBO_PAYMENT_AMOUNT
|
spasiboPaymentAmount
|
Платёж за скидку по бонусам СберСпасибо/Сумма платежа
|
number
||
||
SPASIBO_PAYMENT_BANK_ORDER_ID
|
spasiboPaymentBankOrderId
|
Платёж за скидку по бонусам СберСпасибо/Номер платежного поручения
|
string
||
||
SPASIBO_PAYMENT_BANK_ORDER_DATE
|
spasiboPaymentBankOrderDate
|
Платёж за скидку по бонусам СберСпасибо/Дата платежного поручения
|
string
||
||
SPASIBO_PAYMENT_ID
|
spasiboPaymentId
|
Платёж за скидку по бонусам СберСпасибо/Идентификатор платежа
|
string
||
||
SPASIBO_PAYMENT_HANDLING_TIME
|
spasiboPaymentHandlingTime
|
Платёж за скидку по бонусам СберСпасибо/Дата реестра платежей
|
string
||
|| YANDEX_PLUS_PAYMENT_AMOUNT | yandexPlusPaymentAmount | Платёж за скидку Яндекс Плюс/Сумма платежа | number ||
||
YANDEX_PLUS_PAYMENT_BANK_ORDER_ID
|
yandexPlusPaymentBankOrderId
|
Платёж за скидку Яндекс Плюс/Номер платежного поручения
|
string
||
||
YANDEX_PLUS_PAYMENT_BANK_ORDER_DATE
|
yandexPlusPaymentBankOrderDate
|
Платёж за скидку Яндекс Плюс/Дата платежного поручения
|
string
||
|| YANDEX_PLUS_PAYMENT_ID | yandexPlusPaymentId | Платёж за скидку Яндекс Плюс/Идентификатор платежа | string ||
||
YANDEX_PLUS_PAYMENT_HANDLING_TIME
|
yandexPlusPaymentHandlingTime
|
Платёж за скидку Яндекс Плюс/Дата реестра платежей
|
string
||
|| REFUND_BUYER_PAYMENT_AMOUNT | refundBuyerPaymentAmount | Возврат платежа покупателя/Сумма возврата | number ||
||
REFUND_BUYER_PAYMENT_BANK_ORDER_ID
|
refundBuyerPaymentBankOrderId
|
Возврат платежа покупателя/Номер платежного поручения
|
string
||
||
REFUND_BUYER_PAYMENT_BANK_ORDER_DATE
|
refundBuyerPaymentBankOrderDate
|
Возврат платежа покупателя/Дата платежного поручения
|
string
||
|| REFUND_BUYER_PAYMENT_ID | refundBuyerPaymentId | Возврат платежа покупателя/Идентификатор платежа | string ||
||
REFUND_BUYER_PAYMENT_HANDLING_TIME
|
refundBuyerPaymentHandlingTime
|
Возврат платежа покупателя/Дата реестра платежей
|
string
||
||
REFUND_MARKETPLACE_DISCOUNT_PAYMENT_AMOUNT
|
refundMarketplaceDiscountPaymentAmount
|
Возврат платежа за скидку Маркета/Сумма возврата
|
number
||
||
REFUND_MARKETPLACE_DISCOUNT_PAYMENT_BANK_ORDER_ID
|
refundMarketplaceDiscountPaymentBankOrderId
|
Возврат платежа за скидку Маркета/Номер платежного поручения
|
string
||
||
REFUND_MARKETPLACE_DISCOUNT_PAYMENT_BANK_ORDER_DATE
|
refundMarketplaceDiscountPaymentBankOrderDate
|
Возврат платежа за скидку Маркета/Дата платежного поручения
|
string
||
||
REFUND_MARKETPLACE_DISCOUNT_PAYMENT_ID
|
refundMarketplaceDiscountPaymentId
|
Возврат платежа за скидку Маркета/Идентификатор платежа
|
string
||
||
REFUND_MARKETPLACE_DISCOUNT_PAYMENT_HANDLING_TIME
|
refundMarketplaceDiscountPaymentHandlingTime
|
Возврат платежа за скидку Маркета/Дата реестра платежей
|
string
||
||
REFUND_SPASIBO_PAYMENT_AMOUNT
|
refundSpasiboPaymentAmount
|
Возврат платежа за скидку по бонусам СберСпасибо/Сумма возврата
|
number
||
||
REFUND_SPASIBO_PAYMENT_BANK_ORDER_ID
|
refundSpasiboPaymentBankOrderId
|
Возврат платежа за скидку по бонусам СберСпасибо/Номер платежного поручения
|
string
||
||
REFUND_SPASIBO_PAYMENT_BANK_ORDER_DATE
|
refundSpasiboPaymentBankOrderDate
|
Возврат платежа за скидку по бонусам СберСпасибо/Дата платежного поручения
|
string
||
||
REFUND_SPASIBO_PAYMENT_ID
|
refundSpasiboPaymentId
|
Возврат платежа за скидку по бонусам СберСпасибо/Идентификатор платежа
|
string
||
||
REFUND_SPASIBO_PAYMENT_HANDLING_TIME
|
refundSpasiboPaymentHandlingTime
|
Возврат платежа за скидку по бонусам СберСпасибо/Дата реестра платежей
|
string
||
||
REFUND_YANDEX_PLUS_PAYMENT_AMOUNT
|
refundYandexPlusPaymentAmount
|
Возврат платежа за скидку Яндекс Плюс/Сумма возврата
|
number
||
||
REFUND_YANDEX_PLUS_PAYMENT_BANK_ORDER_ID
|
refundYandexPlusPaymentBankOrderId
|
Возврат платежа за скидку Яндекс Плюс/Номер платежного поручения
|
string
||
||
REFUND_YANDEX_PLUS_PAYMENT_BANK_ORDER_DATE
|
refundYandexPlusPaymentBankOrderDate
|
Возврат платежа за скидку Яндекс Плюс/Дата платежного поручения
|
string
||
||
REFUND_YANDEX_PLUS_PAYMENT_ID
|
refundYandexPlusPaymentId
|
Возврат платежа за скидку Яндекс Плюс/Идентификатор платежа
|
string
||
||
REFUND_YANDEX_PLUS_PAYMENT_HANDLING_TIME
|
refundYandexPlusPaymentHandlingTime
|
Возврат платежа за скидку Яндекс Плюс/Дата реестра платежей
|
string
||
||
DEFECT_REFUND_PAYMENT_AMOUNT
|
defectRefundPaymentAmount
|
Выплата расходов покупателю при возврате товара ненадлежащего качества/Удержанная сумма
|
number
||
||
DEFECT_REFUND_PAYMENT_BANK_ORDER_ID
|
defectRefundPaymentBankOrderId
|
Выплата расходов покупателю при возврате товара ненадлежащего качества/Номер платежного поручения
|
string
||
||
DEFECT_REFUND_PAYMENT_BANK_ORDER_DATE
|
defectRefundPaymentBankOrderDate
|
Выплата расходов покупателю при возврате товара ненадлежащего качества/Дата платежного поручения
|
string
||
||
DEFECT_REFUND_PAYMENT_ID
|
defectRefundPaymentId
|
Выплата расходов покупателю при возврате товара ненадлежащего качества/Идентификатор платежа
|
string
||
||
DEFECT_REFUND_PAYMENT_HANDLING_TIME
|
defectRefundPaymentHandlingTime
|
Выплата расходов покупателю при возврате товара ненадлежащего качества/Дата реестра платежей
|
string
||
|| NETTING_AMOUNT | nettingAmount | Баллы за скидки Маркета и скидки Яндекс Плюс/Сумма баллов | number ||
||
NETTING_TRANSACTION_STATUS
|
nettingTransactionStatus
|
Баллы за скидки Маркета и скидки Яндекс Плюс/Статус (справочно)
|
string
||
|#

{% endcut %}

{% cut "Лист **Услуги и маржа по заказам** (файл **services_and_orders_margin**)" %}

#|
|| **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
|| BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
|| MODEL | model | Информация о бизнесе/Модели работы | string ||
|| PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
|| SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
|| INN | inn | Информация о бизнесе/ИНН | string ||
|| PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
|| PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
|| ORDER_ID | orderId | Информация о заказах/Номер заказа | integer ||
|| PARTNER_ORDER_ID | partnerOrderId | Информация о заказах/Ваш номер заказа | string ||
|| ORDER_STATUS | orderStatus | Информация о заказах/Статус заказа | string ||
|| CREATION_DATE | creationDate | Информация о заказах/Дата оформления | string ||
|| ORDER_TYPE | orderType | Информация о заказах/Тип заказа | string ||
||
SUMMARY_COMMISSION
|
summaryCommission
|
Информация по денежным средствам/Все услуги Маркета за заказы
|
number
||
||
SUM_BILLING_PRICE_OF_ITEMS
|
sumBillingPriceOfItems
|
Информация по денежным средствам/Цена продажи (за шт.)
|
number
||
||
INCOME_WITHOUT_SERVICES
|
incomeWithoutServices
|
Информация по денежным средствам/Доход за вычетом услуг Маркета
|
number
||
||
BUYER_PAYMENT
|
buyerPayment
|
Информация по денежным средствам/Платёж покупателя, не включает скидки Маркета и баллы Плюса
|
number
||
||
BUYER_PAYMENT_STATUS
|
buyerPaymentStatus
|
Информация по денежным средствам/Статус платежа покупателя
|
string
||
|| BANK_ORDER_ID | bankOrderId | Информация по денежным средствам/Номер платежного поручения | string ||
|| SALE_COMMISSION | saleCommission | Информация по услугам/Размещение товаров на витрине | number ||
|| WAREHOUSE_PROCESSING | warehouseProcessing | Информация по услугам/Складская обработка | number ||
|| LOYALTY_PROGRAM | loyaltyProgram | Информация по услугам/Программа лояльности и отзывы | number ||
|| BOOST | boost | Информация по услугам/Буст продаж | number ||
|| INSTALLMENT | installment | Информация по услугам/Рассрочка | number ||
|| BUYER_DELIVERY | buyerDelivery | Информация по услугам/Доставка покупателю | number ||
|| LAAS_DELIVERY | laasDelivery | Информация по услугам/Доставка товаров для внешней площадки | number ||
|| BUSINESS_DELIVERY | businessDelivery | Информация по услугам/Доставка товаров бизнесу | number ||
|| CROSSREGIONAL_DELIVERY | crossregionalDelivery | Информация по услугам/Доставка (средняя миля) | number ||
|| ORDER_ASSEMBLY | orderAssembly | Информация по услугам/Сборка и распределение заказов | number ||
|| BUYER_EXPRESS_DELIVERY | buyerExpressDelivery | Информация по услугам/Экспресс-доставка покупателю | number ||
|| CROSSBORDER_DELIVERY | crossborderDelivery | Информация по услугам/Доставка из-за рубежа | number ||
|| BUYER_PAYMENT_ACCEPT | buyerPaymentAccept | Информация по услугам/Приём платежа покупателя | number ||
|| BUYER_PAYMENT_TRANSFER | buyerPaymentTransfer | Информация по услугам/Перевод платежа покупателя | number ||
|| ORDER_INTAKE | orderIntake | Информация по услугам/Организация забора заказов | number ||
|| ORDER_PROCESSING | orderProcessing | Информация по услугам/Обработка заказов в СЦ или ПВЗ | number ||
|| RESUPPLY_HANDLING | resupplyHandling | Информация по услугам/Хранение невыкупов и возвратов | number ||
|| RETURN_RESUPPLY | returnResupply | Информация по услугам/Обработка заказов на складе | number ||
|| EXPROPRIATION_RESALE | expropriationResale | Информация по услугам/Вознаграждение за продажу товара | number ||
|#

{% endcut %}

{% cut "Лист **Заказы с умн.ценообразованием** (файл **services_with_decoupling**)" %}

#|
|| **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
|| BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
|| MODEL | model | Информация о бизнесе/Модели работы | string ||
|| PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
|| SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
|| INN | inn | Информация о бизнесе/ИНН | string ||
|| PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
|| PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
|| ORDER_ID | orderId | Информация о заказах/Номер заказа | integer ||
|| SHOP_ORDER_ID | shopOrderId | Информация о заказах/Ваш номер заказа | string ||
|| ORDER_STATUS | orderStatus | Информация о заказах/Статус заказа | string ||
|| CREATION_DATE | creationDate | Информация о заказах/Дата оформления | string ||
|| ORDER_TYPE | orderType | Информация о заказах/Тип заказа | string ||
|| SHOP_SKU | shopSku | Информация о заказах/Ваш SKU | string ||
|| OFFER_NAME | offerName | Информация о заказах/Название товара | string ||
|| COUNT | count | Информация о заказах/Количество | integer ||
|| SHOP_PRICE | shopPrice | Информация по денежным средствам/Ваша цена (за шт.) | number ||
|| SELLING_PRICE | sellingPrice | Информация по денежным средствам/Цена продажи (за шт.) | number ||
||
BUYER_PAYMENT
|
buyerPayment
|
Информация по денежным средствам/Платёж покупателя, не включает скидки Маркета и баллы Плюса
|
number
||
||
EXTRA_INCOME
|
extraIncome
|
Информация по денежным средствам/Разница между вашей ценой и ценой продажи
|
number
||
||
SUMMARY_COMMISSION
|
summaryCommission
|
Информация по денежным средствам/Все услуги Маркета за заказы
|
number
||
||
INCOME_WITHOUT_SERVICES
|
incomeWithoutServices
|
Информация по денежным средствам/Доход за вычетом услуг Маркета
|
number
||
||
EXTRA_DECOUPLING_MARGIN
|
extraDecouplingMargin
|
Информация по денежным средствам/Доп.выручка от умного предложения
|
number
||
||
NET_DECOUPLING_GAIN
|
netDecouplingGain
|
Информация по денежным средствам/Доп. доход от умного предложения
|
number
||
|| SALE_COMMISSION | saleCommission | Информация по услугам/Размещение товаров на витрине | number ||
||
EXTRA_DECOUPLING_SALE_COMMISSION
|
extraDecouplingSaleCommission
|
Информация по услугам/Умное предложение (доп.тариф на размещение)
|
number
||
|| WAREHOUSE_HANDLING | warehouseHandling | Информация по услугам/Складская обработка | number ||
|| LOYALTY_PROGRAM | loyaltyProgram | Информация по услугам/Программа лояльности и отзывы | number ||
|| BOOST | boost | Информация по услугам/Буст продаж | number ||
|| INSTALLMENT | installment | Информация по услугам/Рассрочка | number ||
|| DELIVERY | delivery | Информация по услугам/Доставка покупателю | number ||
|| LAAS_DELIVERY | laasDelivery | Информация по услугам/Доставка товаров для внешней площадки | number ||
|| BUSINESS_DELIVERY | businessDelivery | Информация по услугам/Доставка товаров бизнесу | number ||
|| EXPRESS_DELIVERY | expressDelivery | Информация по услугам/Экспресс-доставка покупателю | number ||
|| PAYMENT_ACCEPTING | paymentAccepting | Информация по услугам/Приём платежа покупателя | number ||
|| PAYMENT_TRANSFER | paymentTransfer | Информация по услугам/Перевод платежа покупателя | number ||
|| ORDER_PROCESSING | orderProcessing | Информация по услугам/Обработка заказов в СЦ или ПВЗ | number ||
|| RESUPPLY_STORAGE | resupplyStorage | Информация по услугам/Хранение невыкупов и возвратов | number ||
|| RESUPPLY_RETURN | resupplyReturn | Информация по услугам/Обработка заказов на складе | number ||
|| ORDER_INTAKE | orderIntake | Информация по услугам/Организация забора заказов | number ||
|#

{% endcut %}
<!-- endsource: ru/_auto/reports/united/orders/generator/united_orders.md -->

<!-- source: ru/_includes/common/report-data-period-unchanged.md -->
{% note warning "Ограничения по тарифному плану" %}

Период выгрузки данных и количество одновременно генерирующихся отчетов зависят от вашего тарифного плана:
* **Без подписки или тариф «Лайт»** — доступны данные за последние 90 дней, одновременно может генерироваться 1 отчет
* **Тариф «Медиум»** — одновременно может генерироваться до 10 отчетов

Подробнее о подписке для продавцов читайте [в Справке Маркета для продавцов](https://yandex.ru/support/marketplace/ru/marketing/subscription).

{% endnote %}
<!-- endsource: ru/_includes/common/report-data-period-unchanged.md -->

**Пошаговые инструкции**

* [Заказать отчёт или документ](https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/reports.md#generate)

<!-- source: ru/_auto/method_limits/generateUnitedOrdersReport.md -->
|<div style="text-align: left;">**⚙️ Лимит без подписки:** 1 запрос в 2 минуты<br>**⭐️ [Лимит с подпиской Медиум](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 запрос в минуту</div>|
|-|
<!-- endsource: ru/_auto/method_limits/generateUnitedOrdersReport.md -->


## Request

<div class="openapi__requests">

<div class="openapi__request__wrapper" style="--method: var(--dc-openapi-methods-post);margin-bottom: 12px">

<div class="openapi__request">

POST {.openapi__method}
```text translate=no
https://api.partner.market.yandex.ru/v2/reports/united-orders/generate
```

</div>

</div>

</div>

### Query parameters

#|
|| **Name** | **Description** ||
||

_format_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [ReportFormatType](#entity-ReportFormatType)

Формат отчета или документа.

Формат отчета:

* `FILE` — файл с электронной таблицей (XLSX).
* `CSV` — ZIP-архив с CSV-файлами на каждый лист отчета.
* `JSON` — ZIP-архив с JSON-файлами на каждый лист отчета.


_Default:_{.json-schema-reset .json-schema-value} `FILE`

_Enum:_{.json-schema-reset .json-schema-value} `FILE`, `CSV`, `JSON`
{.table-cell}
||
||

_language_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [ReportLanguageType](#entity-ReportLanguageType)

Язык отчета или документа.

Язык отчета:

* `RU` — русский язык.
* `EN` — английский язык.


_Enum:_{.json-schema-reset .json-schema-value} `RU`, `EN`
{.table-cell}
||
|#{.json-schema-properties}

<div class="openapi-entity">

### ReportFormatType {#entity-ReportFormatType}

Формат отчета:

* `FILE` — файл с электронной таблицей (XLSX).
* `CSV` — ZIP-архив с CSV-файлами на каждый лист отчета.
* `JSON` — ZIP-архив с JSON-файлами на каждый лист отчета.


**Type**: string

_Default:_{.json-schema-reset .json-schema-value} `FILE`

_Enum:_{.json-schema-reset .json-schema-value} `FILE`, `CSV`, `JSON`

</div>

<div class="openapi-entity">

### ReportLanguageType {#entity-ReportLanguageType}

Язык отчета:

* `RU` — русский язык.
* `EN` — английский язык.


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `RU`, `EN`

</div>

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "businessId": 1,
  "dateFrom": "2025-08-22",
  "dateTo": "2025-01-01",
  "campaignIds": [
    1
  ],
  "promoId": "example"
}
```

{% endcut %}

#|
|| **Name** | **Description** ||
||

_businessId_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [AuthorizationBusinessId](#entity-AuthorizationBusinessId)

Идентификатор кабинета. Чтобы его узнать, воспользуйтесь запросом [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/ru/reference/campaigns/getCampaigns.md).

ℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html)


_Min value:_{.json-schema-reset .json-schema-assertion} `1`

_Example:_{.json-schema-reset .json-schema-example} `1`
{.table-cell}
||
||

_dateFrom_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [PeriodDateFrom](#entity-PeriodDateFrom)

Начало периода, включительно.

Формат даты: `ГГГГ-ММ-ДД`.


_Example:_{.json-schema-reset .json-schema-example} `2025-08-22`
{.table-cell}
||
||

_dateTo_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: string&lt;date&gt;

Конец периода, включительно. Максимальный период — 1 год.

Формат даты: `ГГГГ-ММ-ДД`.


_Example:_{.json-schema-reset .json-schema-example} `2025-01-01`
{.table-cell}
||
||

_campaignIds_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [CampaignId](#entity-CampaignId)[] &#124; null

Список идентификаторов кампании тех магазинов, которые нужны в отчете.


_Min items:_{.json-schema-reset .json-schema-assertion} `1`

_Unique items:_{.json-schema-reset .json-schema-assertion} `true`

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  1
]
```

{% endcut %}
{.table-cell}
||
||

_promoId_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: string

Идентификатор акции, товары из которой нужны в отчете.

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
|#{.json-schema-properties}

</div>

<div class="openapi-entity">

### AuthorizationBusinessId {#entity-AuthorizationBusinessId}

Идентификатор кабинета. Чтобы его узнать, воспользуйтесь запросом [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/ru/reference/campaigns/getCampaigns.md).

ℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html)


**Type**: integer

_Min value:_{.json-schema-reset .json-schema-assertion} `1`

</div>

<div class="openapi-entity">

### PeriodDateFrom {#entity-PeriodDateFrom}

Начало периода, включительно.

Формат даты: `ГГГГ-ММ-ДД`.


**Type**: string&lt;date&gt;

_Example:_{.json-schema-reset .json-schema-example} `2025-08-22`

</div>

<div class="openapi-entity">

### CampaignId {#entity-CampaignId}

Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия.

Его можно узнать с помощью запроса [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/ru/reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**:

* блок **Идентификатор кампании**;
* вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**.

⚠️ Не путайте его с:
- идентификатором магазина, который отображается в личном кабинете продавца;
- рекламными кампаниями.


**Type**: integer

_Min value:_{.json-schema-reset .json-schema-assertion} `1`

</div>

## Responses

<div class="openapi__response__code__200">

## 200 OK

В ответ приходит идентификатор, который позволяет узнавать статус генерации и скачать готовый отчет.

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "status": "OK",
  "result": {
    "reportId": "example",
    "estimatedGenerationTime": 0
  }
}
```

{% endcut %}

**Type**: object

{% cut "**All of 2 types**" %}{.json-schema-combinators data-marker=and}

- **Type**: [ApiResponse](#entity-ApiResponse)

  Стандартная обертка для ответов сервера.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "status": "OK"
  }
  ```

  {% endcut %}

- {% cut "**Type**: object" %}

  #|
  ||

  _result_{.json-schema-reset .json-schema-property}
  {.table-cell}|
  **Type**: [GenerateReportDTO](#entity-GenerateReportDTO)

  Идентификатор, который понадобится для отслеживания статуса генерации и получения готового отчета или документа.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "reportId": "example",
    "estimatedGenerationTime": 0
  }
  ```

  {% endcut %}
  {.table-cell}
  ||
  |#{.json-schema-properties}

  {% endcut %}

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "result": {
      "reportId": "example",
      "estimatedGenerationTime": 0
    }
  }
  ```

  {% endcut %}

{% endcut %}

</div>

<div class="openapi-entity">

### ApiResponseStatusType {#entity-ApiResponseStatusType}

Тип ответа.
Возможные значения:
* `OK` — ошибок нет.
* `ERROR` — при обработке запроса произошла ошибка.


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `OK`, `ERROR`

</div>

<div class="openapi-entity">

### ApiResponse {#entity-ApiResponse}

Стандартная обертка для ответов сервера.

#|
|| **Name** | **Description** ||
||

_status_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [ApiResponseStatusType](#entity-ApiResponseStatusType)

Тип ответа.
Возможные значения:
* `OK` — ошибок нет.
* `ERROR` — при обработке запроса произошла ошибка.


_Enum:_{.json-schema-reset .json-schema-value} `OK`, `ERROR`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "status": "OK"
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### ReportId {#entity-ReportId}

Идентификатор отчета или документа, полученный после запуска генерации.

**Type**: string

_Min length:_{.json-schema-reset .json-schema-assertion} `1`

_Max length:_{.json-schema-reset .json-schema-assertion} `255`

_Pattern:_{.json-schema-reset .json-schema-assertion} `^[A-Za-z0-9_-]+$`

_Example:_{.json-schema-reset .json-schema-example} `example`

</div>

<div class="openapi-entity">

### GenerateReportDTO {#entity-GenerateReportDTO}

Идентификатор, который понадобится для отслеживания статуса генерации и получения готового отчета или документа.

#|
|| **Name** | **Description** ||
||

_estimatedGenerationTime_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: integer

Ожидаемая продолжительность генерации в миллисекундах.
{.table-cell}
||
||

_reportId_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [ReportId](#entity-ReportId)

Идентификатор отчета или документа, полученный после запуска генерации.

_Min length:_{.json-schema-reset .json-schema-assertion} `1`

_Max length:_{.json-schema-reset .json-schema-assertion} `255`

_Pattern:_{.json-schema-reset .json-schema-assertion} `^[A-Za-z0-9_-]+$`

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "reportId": "example",
  "estimatedGenerationTime": 0
}
```

{% endcut %}

</div>

</div>

<div class="openapi__response__code__400">

## 400 Bad Request

Запрос содержит неправильные данные. [Подробнее об ошибке](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md#400)

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "status": "OK",
  "errors": [
    {
      "code": "INVALID_FEED_ID",
      "message": "example"
    }
  ]
}
```

{% endcut %}

**Type**: object

{% cut "**All of 1 type**" %}{.json-schema-combinators data-marker=and}

- **Type**: [ApiTypedErrorResponse](#entity-ApiTypedErrorResponse)

  Стандартная обертка для типизированных ошибок сервера.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "status": "OK",
    "errors": [
      {
        "code": "INVALID_FEED_ID",
        "message": "example"
      }
    ]
  }
  ```

  {% endcut %}

{% endcut %}

</div>

<div class="openapi-entity">

### ApiErrorCodeType {#entity-ApiErrorCodeType}

Типизированный код ошибки. Описания возможных значений приведены в разделе [Коды ошибок](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md).


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `INVALID_FEED_ID`, `INVALID_WAREHOUSE_ID`, `GROUPED_WAREHOUSE`, `DUPLICATE_OFFER`, `DUPLICATE_OFFER_ID`, `INVALID_TTL`, `INVALID_COMMENT`, `LIMIT_EXCEEDED`, `METHOD_FAILURE`, `NON_POSITIVE_LIMIT`, `REQUEST_LIMIT_EXCEEDED`, `INVALID_OFFER_ID`, `MISSING_OFFER_ID`, `MISSING_OFFER`, `INVALID_SHOP_SKU`, `AMBIGUOUS_OFFER`, `OFFER_NOT_FOUND`, `MODEL_NOT_FOUND`, `CATEGORY_NOT_FOUND`, `NO_REQUIRED_FIELDS`, `FORBIDDEN_FIELD_DEFINITION`, `PROBLEMS_IN_OTHER_OFFERS`, `AMBIGUOUS_FIELD_DEFINITION`, `INVALID_OUTLET_INFO`, `DUPLICATE_OUTLET_CODE`, `UNKNOWN_REGION`, `WRONG_REGION`, `NOT_SPECIFIED`, `INVALID_PHONE_FORMAT`, `INVALID_TIME_FORMAT`, `COULD_NOT_FIND_COORDS`, `WRONG_OUTLET_GPS_COORDINATES`, `ITEM_NOT_FOUND`, `INVALID_ITEM`, `ITEM_DUPLICATE`, `ITEM_SHIPPED`, `ITEMS_ADDITION_NOT_SUPPORTED`, `CANNOT_REMOVE_LAST_ITEM`, `OTHER_REMOVE_ITEM_ERROR`, `TRACK_CODE_ALREADY_USED`, `TOO_MANY_CISES_FOR_ITEM`, `TOO_FEW_CISES_FOR_ITEM`, `INVALID_CIS`, `DUPLICATE_CIS`, `TOO_MANY_UINS_FOR_ITEM`, `TOO_FEW_UINS_FOR_ITEM`, `INVALID_UIN`, `UIN_VALIDATION_IN_PROGRESS_ERROR`, `CIS_VALIDATION_IN_PROGRESS_ERROR`, `INVALID_RNPT`, `INVALID_GTD`, `INVALID_COUNTRY_CODE`, `COUNTRY_CODE_AND_GTD_ARE_REQUIRED_VALIDATION_ERROR`, `DUPLICATE_UIN`, `DELETED_ITEMS_EXCEEDS_THRESHOLD`, `PROMO_PROHIBITS_DELETE`, `PAYMENT_PROHIBITS_DELETE`, `CANCELLATION_REQUESTED`, `ORDER_IN_TERMINAL_STATE`, `EDIT_COUNT_EXCEEDED`, `DAYS_COUNT_EXCEEDED`, `SAME_DELIVERY_DATES`, `INCORRECT_INN`, `BAD_REQUEST`, `INVALID_REQUEST`, `UNAUTHORIZED`, `UNSUPPORTED_MEDIA_TYPE`, `FORBIDDEN`, `NOT_FOUND`, `METHOD_NOT_ALLOWED`, `LOCKED`, `CONSTRAINT_VIOLATION`, `INVALID_GROUP_IDS`, `DUPLICATE_MARKET_SKU`, `INVALID_MARKET_SKU`, `INVALID_MAPPING`, `MISSING_MAPPING`, `UNKNOWN_PARAMETER`, `UNKNOWN_SIZE_PARAMETER`, `INTERNAL_SERVER_ERROR`, `SERVICE_UNAVAILABLE`, `OUTLET_NOT_FOUND`, `OUTLET_NOT_DBS`, `DUPLICATE_OUTLET_ID`, `CLIENT_CLOSED_REQUEST`, `DUPLICATE_BATCH_KEY`, `MISSING_PARAM`, `DUPLICATE_SHOP_SKU`, `INVALID_CURRENCY`, `INVALID_PAYMENT_SETTINGS`, `OTHER`, `INVALID_CATEGORY`, `INVALID_QUERY_PARAMETER`, `INVALID_PAGE_TOKEN`, `CAMPAIGN_NOT_FOUND`, `PARTNER_NOT_FOUND`, `BUSINESS_NOT_FOUND`, `CAMPAIGN_TYPE_NOT_SUPPORTED`, `BAD_OFFERS`, `ALREADY_CONFIRMED`, `CUTOFF_NOT_REACHED`, `NO_ORDERS`, `BAD_ORDERS`, `NO_BOXES`, `INVALID_ORDER_BEFORE`, `STATUS_NOT_ALLOWED`, `SUBSTATUS_NOT_ALLOWED`, `USER_UNREACHABLE_NOT_ALLOWED`, `ACTION_FORBIDDEN`, `CANT_DELIVER_ORDER_TO_ADDRESS`, `PICKUP_EXPIRED_CANCELLATION_FORBIDDEN`, `INVALID_ORDER_STATUS`, `CODE_NEED_BE_REFRESHED`, `CODE_ALREADY_ACCEPTED`, `NO_EMAIL`, `PROMO_ENDED`, `PROMO_ENTRY_DEADLINE_EXCEEDED`, `PROMO_MECHANICS_NOT_SUPPORTED`, `PROMO_SINGLE_OFFER_TASK_LIMIT_EXCEEDED`, `SUPPLY_REQUEST_NOT_FOUND`, `DOCUMENT_NOT_FOUND`, `EXTERNAL_ORDER_ID_UPDATE_ERROR`, `DECLINE_REASON_ARE_REQUIRED_ERROR`, `CONTRACT_NOT_FOUND`, `CONTRACT_WITH_AGENCY`, `NOT_ENOUGH_STOCK`, `INVALID_DELIVERY_OPTION`, `ORDER_ALREADY_EXISTS`, `ORDER_MODIFICATION_NOT_ALLOWED`, `DELIVERY_TAX_INFO_NO_DBS_PARTNER`, `DELIVERY_TAX_INFO_PARTNER_NOT_ALLOWED`, `DELIVERY_TAX_INFO_INCORRECT_ORDER_STATUS`, `DELIVERY_TAX_INFO_TAX_SYSTEM_IS_NOT_SUPPORTED`, `DELIVERY_TAX_INFO_INCORRECT_DELIVERY_SERVICE`, `DELIVERY_TAX_INFO_INCORRECT_REQUEST`, `RETURN_ALREADY_EXISTS`, `INVALID_RETURN_OFFERS`, `PHOTO_UPLOAD_FAILED`, `INVALID_DELIVERY_TYPE`, `INVALID_RETURN_REASON`, `INVALID_ITEM_DIMENSIONS`, `API_DISABLED`, `RESTRICTED_BY_MARKETPLACE_REGION`, `NO_ACCESS_BY_DEPRECATION_POLICY`, `ORDER_EDIT_ERROR`, `ADVERTISER_STATUS_MISMATCH`, `RESTRICTED_FOR_ADVERTISER`, `SUBSCRIPTION_REQUIRED`, `CIS_HANDLE_MODE_RESTRICTION`

</div>

<div class="openapi-entity">

### ApiTypedErrorDTO {#entity-ApiTypedErrorDTO}

Общий формат типизированной ошибки.

#|
|| **Name** | **Description** ||
||

_code_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [ApiErrorCodeType](#entity-ApiErrorCodeType)

Код ошибки.

Типизированный код ошибки. Описания возможных значений приведены в разделе [Коды ошибок](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md).


_Enum:_{.json-schema-reset .json-schema-value} `INVALID_FEED_ID`, `INVALID_WAREHOUSE_ID`, `GROUPED_WAREHOUSE`, `DUPLICATE_OFFER`, `DUPLICATE_OFFER_ID`, `INVALID_TTL`, `INVALID_COMMENT`, `LIMIT_EXCEEDED`, `METHOD_FAILURE`, `NON_POSITIVE_LIMIT`, `REQUEST_LIMIT_EXCEEDED`, `INVALID_OFFER_ID`, `MISSING_OFFER_ID`, `MISSING_OFFER`, `INVALID_SHOP_SKU`, `AMBIGUOUS_OFFER`, `OFFER_NOT_FOUND`, `MODEL_NOT_FOUND`, `CATEGORY_NOT_FOUND`, `NO_REQUIRED_FIELDS`, `FORBIDDEN_FIELD_DEFINITION`, `PROBLEMS_IN_OTHER_OFFERS`, `AMBIGUOUS_FIELD_DEFINITION`, `INVALID_OUTLET_INFO`, `DUPLICATE_OUTLET_CODE`, `UNKNOWN_REGION`, `WRONG_REGION`, `NOT_SPECIFIED`, `INVALID_PHONE_FORMAT`, `INVALID_TIME_FORMAT`, `COULD_NOT_FIND_COORDS`, `WRONG_OUTLET_GPS_COORDINATES`, `ITEM_NOT_FOUND`, `INVALID_ITEM`, `ITEM_DUPLICATE`, `ITEM_SHIPPED`, `ITEMS_ADDITION_NOT_SUPPORTED`, `CANNOT_REMOVE_LAST_ITEM`, `OTHER_REMOVE_ITEM_ERROR`, `TRACK_CODE_ALREADY_USED`, `TOO_MANY_CISES_FOR_ITEM`, `TOO_FEW_CISES_FOR_ITEM`, `INVALID_CIS`, `DUPLICATE_CIS`, `TOO_MANY_UINS_FOR_ITEM`, `TOO_FEW_UINS_FOR_ITEM`, `INVALID_UIN`, `UIN_VALIDATION_IN_PROGRESS_ERROR`, `CIS_VALIDATION_IN_PROGRESS_ERROR`, `INVALID_RNPT`, `INVALID_GTD`, `INVALID_COUNTRY_CODE`, `COUNTRY_CODE_AND_GTD_ARE_REQUIRED_VALIDATION_ERROR`, `DUPLICATE_UIN`, `DELETED_ITEMS_EXCEEDS_THRESHOLD`, `PROMO_PROHIBITS_DELETE`, `PAYMENT_PROHIBITS_DELETE`, `CANCELLATION_REQUESTED`, `ORDER_IN_TERMINAL_STATE`, `EDIT_COUNT_EXCEEDED`, `DAYS_COUNT_EXCEEDED`, `SAME_DELIVERY_DATES`, `INCORRECT_INN`, `BAD_REQUEST`, `INVALID_REQUEST`, `UNAUTHORIZED`, `UNSUPPORTED_MEDIA_TYPE`, `FORBIDDEN`, `NOT_FOUND`, `METHOD_NOT_ALLOWED`, `LOCKED`, `CONSTRAINT_VIOLATION`, `INVALID_GROUP_IDS`, `DUPLICATE_MARKET_SKU`, `INVALID_MARKET_SKU`, `INVALID_MAPPING`, `MISSING_MAPPING`, `UNKNOWN_PARAMETER`, `UNKNOWN_SIZE_PARAMETER`, `INTERNAL_SERVER_ERROR`, `SERVICE_UNAVAILABLE`, `OUTLET_NOT_FOUND`, `OUTLET_NOT_DBS`, `DUPLICATE_OUTLET_ID`, `CLIENT_CLOSED_REQUEST`, `DUPLICATE_BATCH_KEY`, `MISSING_PARAM`, `DUPLICATE_SHOP_SKU`, `INVALID_CURRENCY`, `INVALID_PAYMENT_SETTINGS`, `OTHER`, `INVALID_CATEGORY`, `INVALID_QUERY_PARAMETER`, `INVALID_PAGE_TOKEN`, `CAMPAIGN_NOT_FOUND`, `PARTNER_NOT_FOUND`, `BUSINESS_NOT_FOUND`, `CAMPAIGN_TYPE_NOT_SUPPORTED`, `BAD_OFFERS`, `ALREADY_CONFIRMED`, `CUTOFF_NOT_REACHED`, `NO_ORDERS`, `BAD_ORDERS`, `NO_BOXES`, `INVALID_ORDER_BEFORE`, `STATUS_NOT_ALLOWED`, `SUBSTATUS_NOT_ALLOWED`, `USER_UNREACHABLE_NOT_ALLOWED`, `ACTION_FORBIDDEN`, `CANT_DELIVER_ORDER_TO_ADDRESS`, `PICKUP_EXPIRED_CANCELLATION_FORBIDDEN`, `INVALID_ORDER_STATUS`, `CODE_NEED_BE_REFRESHED`, `CODE_ALREADY_ACCEPTED`, `NO_EMAIL`, `PROMO_ENDED`, `PROMO_ENTRY_DEADLINE_EXCEEDED`, `PROMO_MECHANICS_NOT_SUPPORTED`, `PROMO_SINGLE_OFFER_TASK_LIMIT_EXCEEDED`, `SUPPLY_REQUEST_NOT_FOUND`, `DOCUMENT_NOT_FOUND`, `EXTERNAL_ORDER_ID_UPDATE_ERROR`, `DECLINE_REASON_ARE_REQUIRED_ERROR`, `CONTRACT_NOT_FOUND`, `CONTRACT_WITH_AGENCY`, `NOT_ENOUGH_STOCK`, `INVALID_DELIVERY_OPTION`, `ORDER_ALREADY_EXISTS`, `ORDER_MODIFICATION_NOT_ALLOWED`, `DELIVERY_TAX_INFO_NO_DBS_PARTNER`, `DELIVERY_TAX_INFO_PARTNER_NOT_ALLOWED`, `DELIVERY_TAX_INFO_INCORRECT_ORDER_STATUS`, `DELIVERY_TAX_INFO_TAX_SYSTEM_IS_NOT_SUPPORTED`, `DELIVERY_TAX_INFO_INCORRECT_DELIVERY_SERVICE`, `DELIVERY_TAX_INFO_INCORRECT_REQUEST`, `RETURN_ALREADY_EXISTS`, `INVALID_RETURN_OFFERS`, `PHOTO_UPLOAD_FAILED`, `INVALID_DELIVERY_TYPE`, `INVALID_RETURN_REASON`, `INVALID_ITEM_DIMENSIONS`, `API_DISABLED`, `RESTRICTED_BY_MARKETPLACE_REGION`, `NO_ACCESS_BY_DEPRECATION_POLICY`, `ORDER_EDIT_ERROR`, `ADVERTISER_STATUS_MISMATCH`, `RESTRICTED_FOR_ADVERTISER`, `SUBSCRIPTION_REQUIRED`, `CIS_HANDLE_MODE_RESTRICTION`
{.table-cell}
||
||

_message_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: string

Описание ошибки.

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "code": "INVALID_FEED_ID",
  "message": "example"
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### ApiTypedErrorResponse {#entity-ApiTypedErrorResponse}

Стандартная обертка для типизированных ошибок сервера.

**Type**: object

{% cut "**All of 2 types**" %}{.json-schema-combinators data-marker=and}

- **Type**: [ApiResponse](#entity-ApiResponse)

  Стандартная обертка для ответов сервера.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "status": "OK"
  }
  ```

  {% endcut %}

- {% cut "**Type**: object" %}

  #|
  ||

  _errors_{.json-schema-reset .json-schema-property}
  {.table-cell}|
  **Type**: [ApiTypedErrorDTO](#entity-ApiTypedErrorDTO)[] &#124; null

  Список ошибок.

  _Min items:_{.json-schema-reset .json-schema-assertion} `1`

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  [
    {
      "code": "INVALID_FEED_ID",
      "message": "example"
    }
  ]
  ```

  {% endcut %}
  {.table-cell}
  ||
  |#{.json-schema-properties}

  {% endcut %}

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "errors": [
      {
        "code": "INVALID_FEED_ID",
        "message": "example"
      }
    ]
  }
  ```

  {% endcut %}

{% endcut %}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "status": "OK",
  "errors": [
    {
      "code": "INVALID_FEED_ID",
      "message": "example"
    }
  ]
}
```

{% endcut %}

</div>

</div>

<div class="openapi__response__code__401">

## 401 Unauthorized

В запросе не указаны данные для авторизации. [Подробнее об ошибке](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md#401)

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "status": "OK",
  "errors": [
    {
      "code": "INVALID_FEED_ID",
      "message": "example"
    }
  ]
}
```

{% endcut %}

**Type**: object

{% cut "**All of 1 type**" %}{.json-schema-combinators data-marker=and}

- **Type**: [ApiTypedErrorResponse](#entity-ApiTypedErrorResponse)

  Стандартная обертка для типизированных ошибок сервера.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "status": "OK",
    "errors": [
      {
        "code": "INVALID_FEED_ID",
        "message": "example"
      }
    ]
  }
  ```

  {% endcut %}

{% endcut %}

</div>

</div>

<div class="openapi__response__code__403">

## 403 Forbidden

Данные для авторизации неверны или доступ к ресурсу запрещен. [Подробнее об ошибке](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md#403)

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "status": "OK",
  "errors": [
    {
      "code": "INVALID_FEED_ID",
      "message": "example"
    }
  ]
}
```

{% endcut %}

**Type**: object

{% cut "**All of 1 type**" %}{.json-schema-combinators data-marker=and}

- **Type**: [ApiTypedErrorResponse](#entity-ApiTypedErrorResponse)

  Стандартная обертка для типизированных ошибок сервера.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "status": "OK",
    "errors": [
      {
        "code": "INVALID_FEED_ID",
        "message": "example"
      }
    ]
  }
  ```

  {% endcut %}

{% endcut %}

</div>

</div>

<div class="openapi__response__code__404">

## 404 Not Found

Запрашиваемый ресурс не найден. [Подробнее об ошибке](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md#404)

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "status": "OK",
  "errors": [
    {
      "code": "INVALID_FEED_ID",
      "message": "example"
    }
  ]
}
```

{% endcut %}

**Type**: object

{% cut "**All of 1 type**" %}{.json-schema-combinators data-marker=and}

- **Type**: [ApiTypedErrorResponse](#entity-ApiTypedErrorResponse)

  Стандартная обертка для типизированных ошибок сервера.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "status": "OK",
    "errors": [
      {
        "code": "INVALID_FEED_ID",
        "message": "example"
      }
    ]
  }
  ```

  {% endcut %}

{% endcut %}

</div>

</div>

<div class="openapi__response__code__420">

## 420 Method Failure

Превышено ограничение на доступ к ресурсу. [Подробнее об ошибке](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md#420)

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "status": "OK",
  "errors": [
    {
      "code": "INVALID_FEED_ID",
      "message": "example"
    }
  ]
}
```

{% endcut %}

**Type**: object

{% cut "**All of 1 type**" %}{.json-schema-combinators data-marker=and}

- **Type**: [ApiTypedErrorResponse](#entity-ApiTypedErrorResponse)

  Стандартная обертка для типизированных ошибок сервера.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "status": "OK",
    "errors": [
      {
        "code": "INVALID_FEED_ID",
        "message": "example"
      }
    ]
  }
  ```

  {% endcut %}

{% endcut %}

</div>

</div>

<div class="openapi__response__code__500">

## 500 Internal Server Error

Внутренняя ошибка Маркета. [Подробнее об ошибке](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md#500)

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "status": "OK",
  "errors": [
    {
      "code": "INVALID_FEED_ID",
      "message": "example"
    }
  ]
}
```

{% endcut %}

**Type**: object

{% cut "**All of 1 type**" %}{.json-schema-combinators data-marker=and}

- **Type**: [ApiTypedErrorResponse](#entity-ApiTypedErrorResponse)

  Стандартная обертка для типизированных ошибок сервера.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "status": "OK",
    "errors": [
      {
        "code": "INVALID_FEED_ID",
        "message": "example"
      }
    ]
  }
  ```

  {% endcut %}

{% endcut %}

</div>

</div>

</div>
<!-- endsource: ru/api/reports/generateUnitedOrdersReport.md -->


[*Deprecated]: No longer supported, please use an alternative and newer version.
