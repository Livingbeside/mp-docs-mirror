---
title: Отчет по реализации
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateGoodsRealizationReport.md"
fetched_at: "2026-12-25T02:41:58Z"
content_sha: 7be5e0b558c5c735
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/generateGoodsRealizationReport.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateGoodsRealizationReport.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/reference/reports/generateGoodsRealizationReport.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateGoodsRealizationReport.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22860552
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22860552

{% note warning "Структура и содержание отчетов могут изменяться без предварительного уведомления" %}

Например, может добавиться новая колонка или поменяться название листа.

{% endnote %}

<!-- source: ru/api/reports/generateGoodsRealizationReport.md -->
<div class="openapi">

# Отчет по реализации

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
        /home/sandbox/.ya/build/build_root/61u7/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/reports/schemas.yaml#/ReportFormatType
headers: []
body: |-
  {
    "campaignId": 1,
    "year": 2025,
    "month": 12,
    "inns": [
      "example"
    ],
    "placementPrograms": [
      "FBS"
    ],
    "placementContracts": [
      "example"
    ]
  }
schema:
  description: >
    Данные, необходимые для генерации отчета: идентификатор кампании и период,
    за который нужен отчет.
  type: object
  required:
    - campaignId
    - year
    - month
  properties:
    campaignId:
      description: "Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия.\n\nЕго можно узнать с помощью запроса [GET\_v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**:\n\n* блок **Идентификатор кампании**;\n* вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**.\n\n⚠️ Не путайте его с:\n- идентификатором магазина, который отображается в личном кабинете продавца;\n- рекламными кампаниями.\n"
      type: integer
      format: int64
      minimum: 1
      x-campaign-id: true
    year:
      description: Год.
      type: integer
      format: int32
      example: 2025
    month:
      description: Номер месяца.
      type: integer
      format: int32
      minimum: 1
      maximum: 12
      example: 12
    inns:
      description: Список ИНН (доступно продавцам-резидентам РФ).
      type: array
      nullable: true
      minItems: 1
      uniqueItems: true
      items:
        type: string
        pattern: ^([0-9]{10}|[0-9]{12})$
    placementPrograms:
      description: Список моделей размещения.
      type: array
      nullable: true
      minItems: 1
      uniqueItems: true
      items:
        description: |
          Модель, по которой работает магазин:

          * `FBS` — FBS или Экспресс.
          * `FBY` — FBY.
          * `DBS` — DBS.
          * `LAAS` — LaaS.
        type: string
        enum:
          - FBS
          - FBY
          - DBS
          - LAAS
    placementContracts:
      description: Список номеров договоров на размещение.
      type: array
      nullable: true
      minItems: 1
      uniqueItems: true
      items:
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
path: v2/reports/goods-realization/generate
host: https://api.partner.market.yandex.ru

```

<!-- source: ru/_auto/method_scopes/generateGoodsRealizationReport.md -->
**Метод доступен для моделей: [FBY](https://yandex.ru/dev/market/partner-api/doc/ru/overview/fby.md), [FBS](https://yandex.ru/dev/market/partner-api/doc/ru/overview/fbs.md), [Экспресс](https://yandex.ru/dev/market/partner-api/doc/ru/overview/express.md) и [DBS](https://yandex.ru/dev/market/partner-api/doc/ru/overview/dbs.md).**

{% cut "**Если вы используете API-Key-токен, для вызова метода необходим один из доступов в списке**" %}

* finance-and-accounting — [Просмотр финансовой информации и отчётности](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/finance-and-accounting.md)
* all-methods — Полное управление кабинетом
* all-methods:read-only — Просмотр всех данных

{% endcut %}
<!-- endsource: ru/_auto/method_scopes/generateGoodsRealizationReport.md -->

Запускает генерацию отчета по реализации за заданный период. [Что это за отчет](https://yandex.ru/support/marketplace/ru/accounting/transactions#sales-report)

Узнать статус генерации и получить ссылку на готовый отчет можно с помощью запроса [POST v3/businesses/{businessId}/reports/info](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/getBusinessReportInfo.md).

{% list tabs %}

- FBY, FBS, Экспресс

  <!-- source: ru/_auto/reports/united/statistics/generator/united_statistics_v2.md -->
  Пояснение к колонкам отчета:

  {% cut "Лист **Товары, переданные в доставку** (файл **transferred_to_delivery**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || ORDER_ID | orderId | Заказы/Номер заказа | integer ||
  || YOUR_ORDER_ID | yourOrderId | Заказы/Ваш номер заказа | string ||
  || ORDER_TYPE | orderType | Заказы/Тип заказа | string ||
  || OFFER_NAME | offerName | Заказы/Название товара | string ||
  || YOUR_SKU | yourSku | Заказы/Ваш SKU | string ||
  || SHOP_SKU | shopSku | Заказы/${mbi.reports.statistics:mbi.reports.statistics.column.shop.sku} | string ||
  ||
  TRANSFERRED_TO_DELIVERY_COUNT
  |
  transferredToDeliveryCount
  |
  Заказы/Количество переданных в доставку, шт.
  |
  integer
  ||
  || ORDER_CREATION_DATE | orderCreationDate | Заказы/Дата оформления заказа | string ||
  || TRANSFERRED_TO_DELIVERY_DATE | transferredToDeliveryDate | Заказы/Дата передачи товара в доставку | string ||
  || DELIVERY_DATE | deliveryDate | Заказы/Дата доставки товара | string ||
  || PAYMENT_TYPE | paymentType | Заказы/Способ оплаты | string ||
  || VAT | vat | Заказы/Ставка НДС | string ||
  ||
  PRICE_WITH_VAT_AND_NO_DISCOUNT
  |
  priceWithVatAndNoDiscount
  |
  Заказы/Цена c НДС без учёта скидок за шт.
  |
  number
  ||
  ||
  SHOP_MARKETPLACE_DISCOUNT
  |
  shopMarketplaceDiscount
  |
  Заказы/Ваша скидка по акции маркетплейса на 1 шт.
  |
  number
  ||
  || SPASIBO_DISCOUNT | spasiboDiscount | Заказы/Ваша скидка по бонусам СберСпасибо (за шт.) на 1 шт. | number ||
  || YANDEX_PLUS_DISCOUNT | yandexPlusDiscount | Заказы/Ваша скидка по баллам Яндекс.Плюса на 1 шт. | number ||
  ||
  PRICE_WITH_VAT_AND_ALL_DISCOUNTS
  |
  priceWithVatAndAllDiscounts
  |
  Заказы/Цена с НДС с учётом всех скидок за шт.
  |
  number
  ||
  ||
  TRANSFERRED_TO_DELIVERY_PRICE_SUM_WITH_VAT_AND_NO_DISCOUNTS
  |
  transferredToDeliveryPriceSumWithVatAndNoDiscounts
  |
  Заказы/Стоимость всех переданных в доставку штук с НДС без учёта скидок
  |
  number
  ||
  ||
  TRANSFERRED_TO_DELIVERY_DISCOUNT_SUM
  |
  transferredToDeliveryDiscountSum
  |
  Заказы/Сумма всех скидок для переданных в доставку штук
  |
  number
  ||
  ||
  TRANSFERRED_TO_DELIVERY_PRICE_SUM_WITH_VAT_AND_DISCOUNTS
  |
  transferredToDeliveryPriceSumWithVatAndDiscounts
  |
  Заказы/Стоимость всех переданных в доставку штук с НДС с учётом всех скидок
  |
  number
  ||
  ||
  RNPT
  |
  rnpt
  |
  Заказы/Регистрационный номер таможенной декларации или Регистрационный номер партии товара, подлежащего прослеживаемости (РНПТ)
  |
  string
  ||
  || RECEIPT_ID | receiptId | Заказы/Номер чека | string ||
  || RECEIPT_LINK | receiptLink | Заказы/Ссылка на чек | string ||
  || RECEIPT_DATETIME | receiptDatetime | Заказы/Дата печати чека | string ||
  || ORGANIZATION | organization | Продажи бизнесу/Информация о покупателе/Наименование организации | string ||
  || INN | inn | Продажи бизнесу/Информация о покупателе/ИНН | string ||
  || KPP | kpp | Продажи бизнесу/Информация о покупателе/КПП | string ||
  ||
  ORGANIZATION_JUR_ADDRESS
  |
  organizationJurAddress
  |
  Продажи бизнесу/Информация о покупателе/Юридический адрес
  |
  string
  ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Электронный документооборот/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Электронный документооборот/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Электронный документооборот/Номер УПД | string ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Документы/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Документы/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Документы/Номер УПД | string ||
  || UKD_STATUS | ukdStatus | Продажи бизнесу/Документы/Статус УКД | string ||
  || UKD_DATE | ukdDate | Продажи бизнесу/Документы/Дата УКД | string ||
  || UKD_NUMBER | ukdNumber | Продажи бизнесу/Документы/Номер УКД | string ||
  ||
  CONSIGNMENT_NOTE_DATE
  |
  consignmentNoteDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата товарной накладной
  |
  string
  ||
  ||
  CONSIGNMENT_NOTE_NUMBER
  |
  consignmentNoteNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер товарной накладной
  |
  string
  ||
  || INVOICE_DATE | invoiceDate | Продажи бизнесу/Бумажный документооборот/Дата счёта-фактуры | string ||
  || INVOICE_NUMBER | invoiceNumber | Продажи бизнесу/Бумажный документооборот/Номер счёта фактуры | string ||
  |#

  {% endcut %}

  {% cut "Лист **Доставленные товары** (файл **delivered**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || ORDER_ID | orderId | Заказы/Номер заказа | integer ||
  || YOUR_ORDER_ID | yourOrderId | Заказы/Ваш номер заказа | string ||
  || ORDER_TYPE | orderType | Заказы/Тип заказа | string ||
  || OFFER_NAME | offerName | Заказы/Название товара | string ||
  || YOUR_SKU | yourSku | Заказы/Ваш SKU | string ||
  || SHOP_SKU | shopSku | Заказы/${mbi.reports.statistics:mbi.reports.statistics.column.shop.sku} | string ||
  ||
  TRANSFERRED_TO_DELIVERY_COUNT
  |
  transferredToDeliveryCount
  |
  Заказы/Количество переданных в доставку, шт.
  |
  integer
  ||
  || DELIVERED_COUNT | deliveredCount | Заказы/Доставлено, шт. | integer ||
  || ORDER_CREATION_DATE | orderCreationDate | Заказы/Дата оформления заказа | string ||
  || TRANSFERRED_TO_DELIVERY_DATE | transferredToDeliveryDate | Заказы/Дата передачи товара в доставку | string ||
  || DELIVERY_DATE | deliveryDate | Заказы/Дата доставки товара | string ||
  || PAYMENT_TYPE | paymentType | Заказы/Способ оплаты | string ||
  || VAT | vat | Заказы/Ставка НДС | string ||
  ||
  PRICE_WITH_VAT_AND_NO_DISCOUNT
  |
  priceWithVatAndNoDiscount
  |
  Заказы/Цена c НДС без учёта скидок за шт.
  |
  number
  ||
  ||
  SHOP_MARKETPLACE_DISCOUNT
  |
  shopMarketplaceDiscount
  |
  Заказы/Ваша скидка по акции маркетплейса на 1 шт.
  |
  number
  ||
  || SPASIBO_DISCOUNT | spasiboDiscount | Заказы/Ваша скидка по бонусам СберСпасибо (за шт.) на 1 шт. | number ||
  || YANDEX_PLUS_DISCOUNT | yandexPlusDiscount | Заказы/Ваша скидка по баллам Яндекс.Плюса на 1 шт. | number ||
  ||
  PRICE_WITH_VAT_AND_ALL_DISCOUNTS
  |
  priceWithVatAndAllDiscounts
  |
  Заказы/Цена с НДС с учётом всех скидок за шт.
  |
  number
  ||
  ||
  DELIVERED_PRICE_SUM_WITH_VAT_AND_NO_DISCOUNTS
  |
  deliveredPriceSumWithVatAndNoDiscounts
  |
  Заказы/Стоимость всех доставленных штук с НДС без учёта скидок
  |
  number
  ||
  || DELIVERED_DISCOUNT_SUM | deliveredDiscountSum | Заказы/Сумма всех скидок для доставленных штук | number ||
  ||
  DELIVERED_PRICE_SUM_WITH_VAT_AND_DISCOUNTS
  |
  deliveredPriceSumWithVatAndDiscounts
  |
  Заказы/Стоимость всех доставленных штук с НДС с учётом всех скидок
  |
  number
  ||
  ||
  RNPT
  |
  rnpt
  |
  Заказы/Регистрационный номер таможенной декларации или Регистрационный номер партии товара, подлежащего прослеживаемости (РНПТ)
  |
  string
  ||
  || RECEIPT_ID | receiptId | Заказы/Номер чека | string ||
  || RECEIPT_LINK | receiptLink | Заказы/Ссылка на чек | string ||
  || RECEIPT_DATETIME | receiptDatetime | Заказы/Дата печати чека | string ||
  || ORGANIZATION | organization | Продажи бизнесу/Информация о покупателе/Наименование организации | string ||
  || INN | inn | Продажи бизнесу/Информация о покупателе/ИНН | string ||
  || KPP | kpp | Продажи бизнесу/Информация о покупателе/КПП | string ||
  ||
  ORGANIZATION_JUR_ADDRESS
  |
  organizationJurAddress
  |
  Продажи бизнесу/Информация о покупателе/Юридический адрес
  |
  string
  ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Электронный документооборот/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Электронный документооборот/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Электронный документооборот/Номер УПД | string ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Документы/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Документы/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Документы/Номер УПД | string ||
  ||
  CONSIGNMENT_NOTE_DATE
  |
  consignmentNoteDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата товарной накладной
  |
  string
  ||
  ||
  CONSIGNMENT_NOTE_NUMBER
  |
  consignmentNoteNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер товарной накладной
  |
  string
  ||
  || INVOICE_DATE | invoiceDate | Продажи бизнесу/Бумажный документооборот/Дата счёта-фактуры | string ||
  || INVOICE_NUMBER | invoiceNumber | Продажи бизнесу/Бумажный документооборот/Номер счёта фактуры | string ||
  |#

  {% endcut %}

  {% cut "Лист **Невыкупленные товары** (файл **unredeemed**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || ORDER_ID | orderId | Заказы/Номер заказа | integer ||
  || YOUR_ORDER_ID | yourOrderId | Заказы/Ваш номер заказа | string ||
  || ORDER_TYPE | orderType | Заказы/Тип заказа | string ||
  || OFFER_NAME | offerName | Заказы/Название товара | string ||
  || YOUR_SKU | yourSku | Заказы/Ваш SKU | string ||
  || SHOP_SKU | shopSku | Заказы/${mbi.reports.statistics:mbi.reports.statistics.column.shop.sku} | string ||
  ||
  TRANSFERRED_TO_DELIVERY_COUNT
  |
  transferredToDeliveryCount
  |
  Заказы/Количество переданных в доставку, шт.
  |
  integer
  ||
  || UNREDEEMED_COUNT | unredeemedCount | Заказы/Не выкуплено, шт. | integer ||
  || ORDER_CREATION_DATE | orderCreationDate | Заказы/Дата оформления заказа | string ||
  || TRANSFERRED_TO_DELIVERY_DATE | transferredToDeliveryDate | Заказы/Дата передачи товара в доставку | string ||
  || DELIVERY_DATE | deliveryDate | Заказы/Дата доставки товара | string ||
  ||
  UNREDEEMED_WAREHOUSE_OR_SC_ACCEPT_DATE
  |
  unredeemedWarehouseOrScAcceptDate
  |
  Заказы/Дата приёма невыкупа складом или сортировочным центром
  |
  string
  ||
  || PAYMENT_TYPE | paymentType | Заказы/Способ оплаты | string ||
  || VAT | vat | Заказы/Ставка НДС | string ||
  ||
  PRICE_WITH_VAT_AND_NO_DISCOUNT
  |
  priceWithVatAndNoDiscount
  |
  Заказы/Цена c НДС без учёта скидок за шт.
  |
  number
  ||
  ||
  SHOP_MARKETPLACE_DISCOUNT
  |
  shopMarketplaceDiscount
  |
  Заказы/Ваша скидка по акции маркетплейса на 1 шт.
  |
  number
  ||
  || SPASIBO_DISCOUNT | spasiboDiscount | Заказы/Ваша скидка по бонусам СберСпасибо (за шт.) на 1 шт. | number ||
  || YANDEX_PLUS_DISCOUNT | yandexPlusDiscount | Заказы/Ваша скидка по баллам Яндекс.Плюса на 1 шт. | number ||
  ||
  PRICE_WITH_VAT_AND_ALL_DISCOUNTS
  |
  priceWithVatAndAllDiscounts
  |
  Заказы/Цена с НДС с учётом всех скидок за шт.
  |
  number
  ||
  ||
  UNREDEEMED_PRICE_SUM_WITH_VAT_AND_NO_DISCOUNTS
  |
  unredeemedPriceSumWithVatAndNoDiscounts
  |
  Заказы/Стоимость всех невыкупленных штук с НДС без учёта скидок
  |
  number
  ||
  || UNREDEEMED_DISCOUNT_SUM | unredeemedDiscountSum | Заказы/Сумма всех скидок для невыкупленных штук | number ||
  ||
  UNREDEEMED_PRICE_SUM_WITH_VAT_AND_DISCOUNTS
  |
  unredeemedPriceSumWithVatAndDiscounts
  |
  Заказы/Стоимость всех невыкупленных штук с НДС с учётом всех скидок
  |
  number
  ||
  ||
  RNPT
  |
  rnpt
  |
  Заказы/Регистрационный номер таможенной декларации или Регистрационный номер партии товара, подлежащего прослеживаемости (РНПТ)
  |
  string
  ||
  || RECEIPT_ID | receiptId | Заказы/Номер чека | string ||
  || RECEIPT_LINK | receiptLink | Заказы/Ссылка на чек | string ||
  || RECEIPT_DATETIME | receiptDatetime | Заказы/Дата печати чека | string ||
  || ORGANIZATION | organization | Продажи бизнесу/Информация о покупателе/Наименование организации | string ||
  || INN | inn | Продажи бизнесу/Информация о покупателе/ИНН | string ||
  || KPP | kpp | Продажи бизнесу/Информация о покупателе/КПП | string ||
  ||
  ORGANIZATION_JUR_ADDRESS
  |
  organizationJurAddress
  |
  Продажи бизнесу/Информация о покупателе/Юридический адрес
  |
  string
  ||
  || UKD_STATUS | ukdStatus | Продажи бизнесу/Электронный документооборот/Статус УКД | string ||
  || UKD_DATE | ukdDate | Продажи бизнесу/Электронный документооборот/Дата УКД | string ||
  || UKD_NUMBER | ukdNumber | Продажи бизнесу/Электронный документооборот/Номер УКД | string ||
  ||
  CONSIGNMENT_NOTE_DATE
  |
  consignmentNoteDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата товарной накладной
  |
  string
  ||
  ||
  CONSIGNMENT_NOTE_NUMBER
  |
  consignmentNoteNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер товарной накладной
  |
  string
  ||
  || INVOICE_DATE | invoiceDate | Продажи бизнесу/Бумажный документооборот/Дата счёта-фактуры | string ||
  || INVOICE_NUMBER | invoiceNumber | Продажи бизнесу/Бумажный документооборот/Номер счёта фактуры | string ||
  ||
  ADJUSTMENT_INVOICE_DATE
  |
  adjustmentInvoiceDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата корректировочного счёта-фактуры
  |
  string
  ||
  ||
  ADJUSTMENT_INVOICE_NUMBER
  |
  adjustmentInvoiceNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер корректировочного счёта фактуры
  |
  string
  ||
  || REDEEMED_PRICE | redeemedPrice | Продажи бизнесу/Стоимость выкупленного товара | string ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Электронный документооборот/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Электронный документооборот/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Электронный документооборот/Номер УПД | string ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Документы/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Документы/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Документы/Номер УПД | string ||
  || UKD_STATUS | ukdStatus | Продажи бизнесу/Документы/Статус УКД | string ||
  || UKD_DATE | ukdDate | Продажи бизнесу/Документы/Дата УКД | string ||
  || UKD_NUMBER | ukdNumber | Продажи бизнесу/Документы/Номер УКД | string ||
  || REDEEMED_PRICE | redeemedPrice | Продажи бизнесу/Документы/Стоимость выкупленного товара | string ||
  |#

  {% endcut %}

  {% cut "Лист **Возвращенные товары** (файл **returned**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || ORDER_ID | orderId | Заказы/Номер заказа | integer ||
  || YOUR_ORDER_ID | yourOrderId | Заказы/Ваш номер заказа | string ||
  || ORDER_TYPE | orderType | Заказы/Тип заказа | string ||
  || OFFER_NAME | offerName | Заказы/Название товара | string ||
  || YOUR_SKU | yourSku | Заказы/Ваш SKU | string ||
  || SHOP_SKU | shopSku | Заказы/${mbi.reports.statistics:mbi.reports.statistics.column.shop.sku} | string ||
  || DELIVERED_COUNT | deliveredCount | Заказы/Количество доставленных, шт. | integer ||
  || RETURNED_COUNT | returnedCount | Заказы/Возвращено, шт. | integer ||
  || ORDER_CREATION_DATE | orderCreationDate | Заказы/Дата оформления заказа | string ||
  || TRANSFERRED_TO_DELIVERY_DATE | transferredToDeliveryDate | Заказы/Дата передачи товара в доставку | string ||
  || DELIVERY_DATE | deliveryDate | Заказы/Дата доставки товара | string ||
  ||
  RETURN_WAREHOUSE_OR_SC_ACCEPT_DATE
  |
  returnWarehouseOrScAcceptDate
  |
  Заказы/Дата приёма возврата складом или сортировочным центром
  |
  string
  ||
  || PAYMENT_TYPE | paymentType | Заказы/Способ оплаты | string ||
  || VAT | vat | Заказы/Ставка НДС | string ||
  ||
  PRICE_WITH_VAT_AND_NO_DISCOUNT
  |
  priceWithVatAndNoDiscount
  |
  Заказы/Цена c НДС без учёта скидок за шт.
  |
  number
  ||
  ||
  SHOP_MARKETPLACE_DISCOUNT
  |
  shopMarketplaceDiscount
  |
  Заказы/Ваша скидка по акции маркетплейса на 1 шт.
  |
  number
  ||
  || SPASIBO_DISCOUNT | spasiboDiscount | Заказы/Ваша скидка по бонусам СберСпасибо (за шт.) на 1 шт. | number ||
  || YANDEX_PLUS_DISCOUNT | yandexPlusDiscount | Заказы/Ваша скидка по баллам Яндекс.Плюса на 1 шт. | number ||
  ||
  PRICE_WITH_VAT_AND_ALL_DISCOUNTS
  |
  priceWithVatAndAllDiscounts
  |
  Заказы/Цена с НДС с учётом всех скидок за шт.
  |
  number
  ||
  ||
  RETURN_PRICE_SUM_WITH_VAT_AND_NO_DISCOUNTS
  |
  returnPriceSumWithVatAndNoDiscounts
  |
  Заказы/Стоимость всех возвращённых штук с НДС без учёта скидок
  |
  number
  ||
  || RETURN_DISCOUNT_SUM | returnDiscountSum | Заказы/Сумма всех скидок для возвращённых штук | number ||
  ||
  RETURN_PRICE_SUM_WITH_VAT_AND_DISCOUNTS
  |
  returnPriceSumWithVatAndDiscounts
  |
  Заказы/Стоимость всех возвращённых штук с НДС с учётом всех скидок
  |
  number
  ||
  || ORGANIZATION | organization | Продажи бизнесу/Информация о покупателе/Наименование организации | string ||
  || INN | inn | Продажи бизнесу/Информация о покупателе/ИНН | string ||
  || KPP | kpp | Продажи бизнесу/Информация о покупателе/КПП | string ||
  ||
  ORGANIZATION_JUR_ADDRESS
  |
  organizationJurAddress
  |
  Продажи бизнесу/Информация о покупателе/Юридический адрес
  |
  string
  ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Документы/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Документы/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Документы/Номер УПД | string ||
  || UKD_STATUS | ukdStatus | Продажи бизнесу/Документы/Статус УКД | string ||
  || UKD_DATE | ukdDate | Продажи бизнесу/Документы/Дата УКД | string ||
  || UKD_NUMBER | ukdNumber | Продажи бизнесу/Документы/Номер УКД | string ||
  || REDEEMED_PRICE | redeemedPrice | Продажи бизнесу/Документы/Стоимость выкупленного товара | number ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Электронный документооборот/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Электронный документооборот/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Электронный документооборот/Номер УПД | string ||
  || UKD_STATUS | ukdStatus | Продажи бизнесу/Электронный документооборот/Статус УКД | string ||
  || UKD_DATE | ukdDate | Продажи бизнесу/Электронный документооборот/Дата УКД | string ||
  || UKD_NUMBER | ukdNumber | Продажи бизнесу/Электронный документооборот/Номер УКД | string ||
  ||
  CONSIGNMENT_NOTE_DATE
  |
  consignmentNoteDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата товарной накладной
  |
  string
  ||
  ||
  CONSIGNMENT_NOTE_NUMBER
  |
  consignmentNoteNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер товарной накладной
  |
  string
  ||
  || INVOICE_DATE | invoiceDate | Продажи бизнесу/Бумажный документооборот/Дата счёта-фактуры | string ||
  || INVOICE_NUMBER | invoiceNumber | Продажи бизнесу/Бумажный документооборот/Номер счёта фактуры | string ||
  ||
  ADJUSTMENT_INVOICE_DATE
  |
  adjustmentInvoiceDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата корректировочного счёта-фактуры
  |
  string
  ||
  ||
  ADJUSTMENT_INVOICE_NUMBER
  |
  adjustmentInvoiceNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер корректировочного счёта фактуры
  |
  string
  ||
  || REDEEMED_PRICE | redeemedPrice | Продажи бизнесу/Стоимость выкупленного товара | number ||
  ||
  RNPT
  |
  rnpt
  |
  Заказы/Регистрационный номер таможенной декларации или Регистрационный номер партии товара, подлежащего прослеживаемости (РНПТ)
  |
  string
  ||
  || RECEIPT_ID | receiptId | Заказы/Номер чека | string ||
  || RECEIPT_LINK | receiptLink | Заказы/Ссылка на чек | string ||
  || RECEIPT_DATETIME | receiptDatetime | Заказы/Дата печати чека | string ||
  |#

  {% endcut %}

  {% cut "Лист **Товары, утраченные в доставке** (файл **lost_items**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || ORDER_ID | orderId | Заказы/Номер заказа | integer ||
  || YOUR_ORDER_ID | yourOrderId | Заказы/Ваш номер заказа | string ||
  || ORDER_TYPE | orderType | Заказы/Тип заказа | string ||
  || OFFER_NAME | offerName | Заказы/Название товара | string ||
  || YOUR_SKU | yourSku | Заказы/Ваш SKU | string ||
  || SHOP_SKU | shopSku | Заказы/${mbi.reports.statistics:mbi.reports.statistics.column.shop.sku} | string ||
  ||
  TRANSFERRED_TO_DELIVERY_COUNT
  |
  transferredToDeliveryCount
  |
  Заказы/Количество переданных в доставку, шт.
  |
  integer
  ||
  || ORDER_CREATION_DATE | orderCreationDate | Заказы/Дата оформления заказа | string ||
  || TRANSFERRED_TO_DELIVERY_DATE | transferredToDeliveryDate | Заказы/Дата передачи товара в доставку | string ||
  || DELIVERY_DATE | deliveryDate | Заказы/Дата доставки товара | string ||
  || PAYMENT_TYPE | paymentType | Заказы/Способ оплаты | string ||
  || VAT | vat | Заказы/Ставка НДС | string ||
  ||
  PRICE_WITH_VAT_AND_NO_DISCOUNT
  |
  priceWithVatAndNoDiscount
  |
  Заказы/Цена c НДС без учёта скидок за шт.
  |
  number
  ||
  ||
  SHOP_MARKETPLACE_DISCOUNT
  |
  shopMarketplaceDiscount
  |
  Заказы/Ваша скидка по акции маркетплейса на 1 шт.
  |
  number
  ||
  || SPASIBO_DISCOUNT | spasiboDiscount | Заказы/Ваша скидка по бонусам СберСпасибо (за шт.) на 1 шт. | number ||
  || YANDEX_PLUS_DISCOUNT | yandexPlusDiscount | Заказы/Ваша скидка по баллам Яндекс.Плюса на 1 шт. | number ||
  ||
  PRICE_WITH_VAT_AND_ALL_DISCOUNTS
  |
  priceWithVatAndAllDiscounts
  |
  Заказы/Цена с НДС с учётом всех скидок за шт.
  |
  number
  ||
  ||
  TRANSFERRED_TO_DELIVERY_PRICE_SUM_WITH_VAT_AND_NO_DISCOUNTS
  |
  transferredToDeliveryPriceSumWithVatAndNoDiscounts
  |
  Заказы/Стоимость всех переданных в доставку штук с НДС без учёта скидок
  |
  number
  ||
  ||
  TRANSFERRED_TO_DELIVERY_DISCOUNT_SUM
  |
  transferredToDeliveryDiscountSum
  |
  Заказы/Сумма всех скидок для переданных в доставку штук
  |
  number
  ||
  ||
  TRANSFERRED_TO_DELIVERY_PRICE_SUM_WITH_VAT_AND_DISCOUNTS
  |
  transferredToDeliveryPriceSumWithVatAndDiscounts
  |
  Заказы/Стоимость всех переданных в доставку штук с НДС с учётом всех скидок
  |
  number
  ||
  ||
  RNPT
  |
  rnpt
  |
  Заказы/Регистрационный номер таможенной декларации или Регистрационный номер партии товара, подлежащего прослеживаемости (РНПТ)
  |
  string
  ||
  || RECEIPT_ID | receiptId | Заказы/Номер чека | string ||
  || RECEIPT_LINK | receiptLink | Заказы/Ссылка на чек | string ||
  || RECEIPT_DATETIME | receiptDatetime | Заказы/Дата печати чека | string ||
  || COMPENSATION_DATE | compensationDate | Компенсации/Дата автокомпенсации  | string ||
  || COMPENSATION_AMOUNT | compensationAmount | Компенсации/Сумма автокомпенсации | number ||
  ||
  LOST_RETURN_RECEIVED_DATE
  |
  lostReturnReceivedDate
  |
  Компенсации/Дата приёма заказа складом Маркета или выдачи продавцу с СЦ 
  |
  string
  ||
  || DECOMPENSATION_DATE | decompensationDate | Компенсации/Дата декомпенсации  | string ||
  || DECOMPENSATION_AMOUNT | decompensationAmount | Компенсации/Сумма декомпенсации | number ||
  || ORGANIZATION | organization | Продажи бизнесу/Информация о покупателе/Наименование организации | string ||
  || INN | inn | Продажи бизнесу/Информация о покупателе/ИНН | string ||
  || KPP | kpp | Продажи бизнесу/Информация о покупателе/КПП | string ||
  ||
  ORGANIZATION_JUR_ADDRESS
  |
  organizationJurAddress
  |
  Продажи бизнесу/Информация о покупателе/Юридический адрес
  |
  string
  ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Электронный документооборот/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Электронный документооборот/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Электронный документооборот/Номер УПД | string ||
  ||
  CONSIGNMENT_NOTE_DATE
  |
  consignmentNoteDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата товарной накладной
  |
  string
  ||
  ||
  CONSIGNMENT_NOTE_NUMBER
  |
  consignmentNoteNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер товарной накладной
  |
  string
  ||
  || INVOICE_DATE | invoiceDate | Продажи бизнесу/Бумажный документооборот/Дата счёта-фактуры | string ||
  || INVOICE_NUMBER | invoiceNumber | Продажи бизнесу/Бумажный документооборот/Номер счёта фактуры | string ||
  || UKD_STATUS | ukdStatus | Продажи бизнесу/Электронный документооборот/Статус УКД | string ||
  || UKD_DATE | ukdDate | Продажи бизнесу/Электронный документооборот/Дата УКД | string ||
  || UKD_NUMBER | ukdNumber | Продажи бизнесу/Электронный документооборот/Номер УКД | string ||
  ||
  ADJUSTMENT_INVOICE_DATE
  |
  adjustmentInvoiceDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата корректировочного счёта-фактуры
  |
  string
  ||
  ||
  ADJUSTMENT_INVOICE_NUMBER
  |
  adjustmentInvoiceNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер корректировочного счёта фактуры
  |
  string
  ||
  |#

  {% endcut %}
  <!-- endsource: ru/_auto/reports/united/statistics/generator/united_statistics_v2.md -->

- DBS

  <!-- source: ru/_auto/reports/united/statistics/generator/united_statistics_v2_dbs.md -->
  Пояснение к колонкам отчета:

  {% cut "Лист **Товары, переданные в доставку** (файл **transferred_to_delivery**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || ORDER_ID | orderId | Заказы/Номер заказа | integer ||
  || YOUR_ORDER_ID | yourOrderId | Заказы/Ваш номер заказа | string ||
  || ORDER_TYPE | orderType | Заказы/Тип заказа | string ||
  || OFFER_NAME | offerName | Заказы/Название | string ||
  || YOUR_SKU | yourSku | Заказы/Ваш SKU | string ||
  || SHOP_SKU | shopSku | Заказы/${mbi.reports.statistics:mbi.reports.statistics.column.shop.sku} | string ||
  ||
  TRANSFERRED_TO_DELIVERY_COUNT
  |
  transferredToDeliveryCount
  |
  Заказы/Количество переданных в доставку, шт.
  |
  integer
  ||
  || ORDER_CREATION_DATE | orderCreationDate | Заказы/Дата оформления заказа | string ||
  || TRANSFERRED_TO_DELIVERY_DATE | transferredToDeliveryDate | Заказы/Дата передачи товара в доставку | string ||
  || DELIVERY_DATE | deliveryDate | Заказы/Дата доставки товара | string ||
  || PAYMENT_TYPE | paymentType | Заказы/Способ оплаты | string ||
  || VAT | vat | Заказы/Ставка НДС | string ||
  ||
  PRICE_WITH_VAT_AND_NO_DISCOUNT
  |
  priceWithVatAndNoDiscount
  |
  Заказы/Цена c НДС без учёта скидок за шт.
  |
  number
  ||
  ||
  SHOP_MARKETPLACE_DISCOUNT
  |
  shopMarketplaceDiscount
  |
  Заказы/Ваша скидка по акции маркетплейса на 1 шт.
  |
  number
  ||
  || SPASIBO_DISCOUNT | spasiboDiscount | Заказы/Ваша скидка по бонусам СберСпасибо (за шт.) на 1 шт. | number ||
  || YANDEX_PLUS_DISCOUNT | yandexPlusDiscount | Заказы/Ваша скидка по баллам Яндекс.Плюса на 1 шт. | number ||
  ||
  PRICE_WITH_VAT_AND_ALL_DISCOUNTS
  |
  priceWithVatAndAllDiscounts
  |
  Заказы/Цена с НДС с учётом всех скидок за шт.
  |
  number
  ||
  ||
  TRANSFERRED_TO_DELIVERY_PRICE_SUM_WITH_VAT_AND_NO_DISCOUNTS
  |
  transferredToDeliveryPriceSumWithVatAndNoDiscounts
  |
  Заказы/Стоимость всех переданных в доставку штук с НДС без учёта скидок
  |
  number
  ||
  ||
  TRANSFERRED_TO_DELIVERY_DISCOUNT_SUM
  |
  transferredToDeliveryDiscountSum
  |
  Заказы/Сумма всех скидок для переданных в доставку штук
  |
  number
  ||
  ||
  TRANSFERRED_TO_DELIVERY_PRICE_SUM_WITH_VAT_AND_DISCOUNTS
  |
  transferredToDeliveryPriceSumWithVatAndDiscounts
  |
  Заказы/Стоимость всех переданных в доставку штук с НДС с учётом всех скидок
  |
  number
  ||
  ||
  RNPT
  |
  rnpt
  |
  Заказы/Регистрационный номер таможенной декларации или Регистрационный номер партии товара, подлежащего прослеживаемости (РНПТ)
  |
  string
  ||
  || RECEIPT_ID | receiptId | Заказы/Номер чека | string ||
  || RECEIPT_LINK | receiptLink | Заказы/Ссылка на чек | string ||
  || RECEIPT_DATETIME | receiptDatetime | Заказы/Дата печати чека | string ||
  || ORGANIZATION | organization | Продажи бизнесу/Информация о покупателе/Наименование организации | string ||
  || INN | inn | Продажи бизнесу/Информация о покупателе/ИНН | string ||
  || KPP | kpp | Продажи бизнесу/Информация о покупателе/КПП | string ||
  ||
  ORGANIZATION_JUR_ADDRESS
  |
  organizationJurAddress
  |
  Продажи бизнесу/Информация о покупателе/Юридический адрес
  |
  string
  ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Электронный документооборот/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Электронный документооборот/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Электронный документооборот/Номер УПД | string ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Документы/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Документы/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Документы/Номер УПД | string ||
  || UKD_STATUS | ukdStatus | Продажи бизнесу/Документы/Статус УКД | string ||
  || UKD_DATE | ukdDate | Продажи бизнесу/Документы/Дата УКД | string ||
  || UKD_NUMBER | ukdNumber | Продажи бизнесу/Документы/Номер УКД | string ||
  ||
  CONSIGNMENT_NOTE_DATE
  |
  consignmentNoteDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата товарной накладной
  |
  string
  ||
  ||
  CONSIGNMENT_NOTE_NUMBER
  |
  consignmentNoteNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер товарной накладной
  |
  string
  ||
  || INVOICE_DATE | invoiceDate | Продажи бизнесу/Бумажный документооборот/Дата счёта-фактуры | string ||
  || INVOICE_NUMBER | invoiceNumber | Продажи бизнесу/Бумажный документооборот/Номер счёта фактуры | string ||
  |#

  {% endcut %}

  {% cut "Лист **Доставленные товары** (файл **delivered**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || ORDER_ID | orderId | Заказы/Номер заказа | integer ||
  || YOUR_ORDER_ID | yourOrderId | Заказы/Ваш номер заказа | string ||
  || ORDER_TYPE | orderType | Заказы/Тип заказа | string ||
  || OFFER_NAME | offerName | Заказы/Название | string ||
  || YOUR_SKU | yourSku | Заказы/Ваш SKU | string ||
  || SHOP_SKU | shopSku | Заказы/${mbi.reports.statistics:mbi.reports.statistics.column.shop.sku} | string ||
  ||
  TRANSFERRED_TO_DELIVERY_COUNT
  |
  transferredToDeliveryCount
  |
  Заказы/Количество переданных в доставку, шт.
  |
  integer
  ||
  || DELIVERED_COUNT | deliveredCount | Заказы/Доставлено, шт. | integer ||
  || ORDER_CREATION_DATE | orderCreationDate | Заказы/Дата оформления заказа | string ||
  || TRANSFERRED_TO_DELIVERY_DATE | transferredToDeliveryDate | Заказы/Дата передачи товара в доставку | string ||
  || DELIVERY_DATE | deliveryDate | Заказы/Дата доставки товара | string ||
  || PAYMENT_TYPE | paymentType | Заказы/Способ оплаты | string ||
  || VAT | vat | Заказы/Ставка НДС | string ||
  ||
  PRICE_WITH_VAT_AND_NO_DISCOUNT
  |
  priceWithVatAndNoDiscount
  |
  Заказы/Цена c НДС без учёта скидок за шт.
  |
  number
  ||
  ||
  SHOP_MARKETPLACE_DISCOUNT
  |
  shopMarketplaceDiscount
  |
  Заказы/Ваша скидка по акции маркетплейса на 1 шт.
  |
  number
  ||
  || SPASIBO_DISCOUNT | spasiboDiscount | Заказы/Ваша скидка по бонусам СберСпасибо (за шт.) на 1 шт. | number ||
  || YANDEX_PLUS_DISCOUNT | yandexPlusDiscount | Заказы/Ваша скидка по баллам Яндекс.Плюса на 1 шт. | number ||
  ||
  PRICE_WITH_VAT_AND_ALL_DISCOUNTS
  |
  priceWithVatAndAllDiscounts
  |
  Заказы/Цена с НДС с учётом всех скидок за шт.
  |
  number
  ||
  ||
  DELIVERED_PRICE_SUM_WITH_VAT_AND_NO_DISCOUNTS
  |
  deliveredPriceSumWithVatAndNoDiscounts
  |
  Заказы/Стоимость всех доставленных штук с НДС без учёта скидок
  |
  number
  ||
  || DELIVERED_DISCOUNT_SUM | deliveredDiscountSum | Заказы/Сумма всех скидок для доставленных штук | number ||
  ||
  DELIVERED_PRICE_SUM_WITH_VAT_AND_DISCOUNTS
  |
  deliveredPriceSumWithVatAndDiscounts
  |
  Заказы/Стоимость всех доставленных штук с НДС с учётом всех скидок
  |
  number
  ||
  ||
  RNPT
  |
  rnpt
  |
  Заказы/Регистрационный номер таможенной декларации или Регистрационный номер партии товара, подлежащего прослеживаемости (РНПТ)
  |
  string
  ||
  || RECEIPT_ID | receiptId | Заказы/Номер чека | string ||
  || RECEIPT_LINK | receiptLink | Заказы/Ссылка на чек | string ||
  || RECEIPT_DATETIME | receiptDatetime | Заказы/Дата печати чека | string ||
  || ORGANIZATION | organization | Продажи бизнесу/Информация о покупателе/Наименование организации | string ||
  || INN | inn | Продажи бизнесу/Информация о покупателе/ИНН | string ||
  || KPP | kpp | Продажи бизнесу/Информация о покупателе/КПП | string ||
  ||
  ORGANIZATION_JUR_ADDRESS
  |
  organizationJurAddress
  |
  Продажи бизнесу/Информация о покупателе/Юридический адрес
  |
  string
  ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Электронный документооборот/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Электронный документооборот/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Электронный документооборот/Номер УПД | string ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Документы/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Документы/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Документы/Номер УПД | string ||
  ||
  CONSIGNMENT_NOTE_DATE
  |
  consignmentNoteDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата товарной накладной
  |
  string
  ||
  ||
  CONSIGNMENT_NOTE_NUMBER
  |
  consignmentNoteNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер товарной накладной
  |
  string
  ||
  || INVOICE_DATE | invoiceDate | Продажи бизнесу/Бумажный документооборот/Дата счёта-фактуры | string ||
  || INVOICE_NUMBER | invoiceNumber | Продажи бизнесу/Бумажный документооборот/Номер счёта фактуры | string ||
  |#

  {% endcut %}

  {% cut "Лист **Невыкупленные товары** (файл **unredeemed**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || ORDER_ID | orderId | Заказы/Номер заказа | integer ||
  || YOUR_ORDER_ID | yourOrderId | Заказы/Ваш номер заказа | string ||
  || ORDER_TYPE | orderType | Заказы/Тип заказа | string ||
  || OFFER_NAME | offerName | Заказы/Название | string ||
  || YOUR_SKU | yourSku | Заказы/Ваш SKU | string ||
  || SHOP_SKU | shopSku | Заказы/${mbi.reports.statistics:mbi.reports.statistics.column.shop.sku} | string ||
  ||
  TRANSFERRED_TO_DELIVERY_COUNT
  |
  transferredToDeliveryCount
  |
  Заказы/Количество переданных в доставку, шт.
  |
  integer
  ||
  || UNREDEEMED_COUNT | unredeemedCount | Заказы/Невыкуплено, шт. | integer ||
  || ORDER_CREATION_DATE | orderCreationDate | Заказы/Дата оформления заказа | string ||
  || TRANSFERRED_TO_DELIVERY_DATE | transferredToDeliveryDate | Заказы/Дата передачи товара в доставку | string ||
  || DELIVERY_DATE | deliveryDate | Заказы/Дата доставки товара | string ||
  ||
  UNREDEEMED_WAREHOUSE_OR_SC_ACCEPT_DATE
  |
  unredeemedWarehouseOrScAcceptDate
  |
  Заказы/Дата приёма невыкупа складом или сортировочным центром
  |
  string
  ||
  || PAYMENT_TYPE | paymentType | Заказы/Способ оплаты | string ||
  || VAT | vat | Заказы/Ставка НДС | string ||
  ||
  PRICE_WITH_VAT_AND_NO_DISCOUNT
  |
  priceWithVatAndNoDiscount
  |
  Заказы/Цена c НДС без учёта скидок за шт.
  |
  number
  ||
  ||
  SHOP_MARKETPLACE_DISCOUNT
  |
  shopMarketplaceDiscount
  |
  Заказы/Ваша скидка по акции маркетплейса на 1 шт.
  |
  number
  ||
  || SPASIBO_DISCOUNT | spasiboDiscount | Заказы/Ваша скидка по бонусам СберСпасибо (за шт.) на 1 шт. | number ||
  || YANDEX_PLUS_DISCOUNT | yandexPlusDiscount | Заказы/Ваша скидка по баллам Яндекс.Плюса на 1 шт. | number ||
  ||
  PRICE_WITH_VAT_AND_ALL_DISCOUNTS
  |
  priceWithVatAndAllDiscounts
  |
  Заказы/Цена с НДС с учётом всех скидок за шт.
  |
  number
  ||
  ||
  UNREDEEMED_PRICE_SUM_WITH_VAT_AND_NO_DISCOUNTS
  |
  unredeemedPriceSumWithVatAndNoDiscounts
  |
  Заказы/Стоимость всех невыкупленных штук с НДС без учёта скидок
  |
  number
  ||
  || UNREDEEMED_DISCOUNT_SUM | unredeemedDiscountSum | Заказы/Сумма всех скидок для невыкупленных штук | number ||
  ||
  UNREDEEMED_PRICE_SUM_WITH_VAT_AND_DISCOUNTS
  |
  unredeemedPriceSumWithVatAndDiscounts
  |
  Заказы/Стоимость всех невыкупленных штук с НДС с учётом всех скидок
  |
  number
  ||
  ||
  RNPT
  |
  rnpt
  |
  Заказы/Регистрационный номер таможенной декларации или Регистрационный номер партии товара, подлежащего прослеживаемости (РНПТ)
  |
  string
  ||
  || RECEIPT_ID | receiptId | Заказы/Номер чека | string ||
  || RECEIPT_LINK | receiptLink | Заказы/Ссылка на чек | string ||
  || RECEIPT_DATETIME | receiptDatetime | Заказы/Дата печати чека | string ||
  || ORGANIZATION | organization | Продажи бизнесу/Информация о покупателе/Наименование организации | string ||
  || INN | inn | Продажи бизнесу/Информация о покупателе/ИНН | string ||
  || KPP | kpp | Продажи бизнесу/Информация о покупателе/КПП | string ||
  ||
  ORGANIZATION_JUR_ADDRESS
  |
  organizationJurAddress
  |
  Продажи бизнесу/Информация о покупателе/Юридический адрес
  |
  string
  ||
  || UKD_STATUS | ukdStatus | Продажи бизнесу/Электронный документооборот/Статус УКД | string ||
  || UKD_DATE | ukdDate | Продажи бизнесу/Электронный документооборот/Дата УКД | string ||
  || UKD_NUMBER | ukdNumber | Продажи бизнесу/Электронный документооборот/Номер УКД | string ||
  ||
  CONSIGNMENT_NOTE_DATE
  |
  consignmentNoteDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата товарной накладной
  |
  string
  ||
  ||
  CONSIGNMENT_NOTE_NUMBER
  |
  consignmentNoteNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер товарной накладной
  |
  string
  ||
  || INVOICE_DATE | invoiceDate | Продажи бизнесу/Бумажный документооборот/Дата счёта-фактуры | string ||
  || INVOICE_NUMBER | invoiceNumber | Продажи бизнесу/Бумажный документооборот/Номер счёта фактуры | string ||
  ||
  ADJUSTMENT_INVOICE_DATE
  |
  adjustmentInvoiceDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата корректировочного счёта-фактуры
  |
  string
  ||
  ||
  ADJUSTMENT_INVOICE_NUMBER
  |
  adjustmentInvoiceNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер корректировочного счёта фактуры
  |
  string
  ||
  || REDEEMED_PRICE | redeemedPrice | Продажи бизнесу/Стоимость выкупленного товара | string ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Электронный документооборот/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Электронный документооборот/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Электронный документооборот/Номер УПД | string ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Документы/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Документы/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Документы/Номер УПД | string ||
  || UKD_STATUS | ukdStatus | Продажи бизнесу/Документы/Статус УКД | string ||
  || UKD_DATE | ukdDate | Продажи бизнесу/Документы/Дата УКД | string ||
  || UKD_NUMBER | ukdNumber | Продажи бизнесу/Документы/Номер УКД | string ||
  || REDEEMED_PRICE | redeemedPrice | Продажи бизнесу/Документы/Стоимость выкупленного товара | string ||
  |#

  {% endcut %}

  {% cut "Лист **Возвращенные товары** (файл **returned**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || ORDER_ID | orderId | Заказы/Номер заказа | integer ||
  || YOUR_ORDER_ID | yourOrderId | Заказы/Ваш номер заказа | string ||
  || ORDER_TYPE | orderType | Заказы/Тип заказа | string ||
  || OFFER_NAME | offerName | Заказы/Название | string ||
  || YOUR_SKU | yourSku | Заказы/Ваш SKU | string ||
  || SHOP_SKU | shopSku | Заказы/${mbi.reports.statistics:mbi.reports.statistics.column.shop.sku} | string ||
  || DELIVERED_COUNT | deliveredCount | Заказы/Количество доставленных, шт. | integer ||
  || RETURNED_COUNT | returnedCount | Заказы/Возвращено, шт. | integer ||
  || ORDER_CREATION_DATE | orderCreationDate | Заказы/Дата оформления заказа | string ||
  || TRANSFERRED_TO_DELIVERY_DATE | transferredToDeliveryDate | Заказы/Дата передачи товара в доставку | string ||
  || DELIVERY_DATE | deliveryDate | Заказы/Дата доставки товара | string ||
  ||
  RETURN_WAREHOUSE_OR_SC_ACCEPT_DATE
  |
  returnWarehouseOrScAcceptDate
  |
  Заказы/Дата выдачи возврата вам
  |
  string
  ||
  || PAYMENT_TYPE | paymentType | Заказы/Способ оплаты | string ||
  || VAT | vat | Заказы/Ставка НДС | string ||
  ||
  PRICE_WITH_VAT_AND_NO_DISCOUNT
  |
  priceWithVatAndNoDiscount
  |
  Заказы/Цена c НДС без учёта скидок за шт.
  |
  number
  ||
  ||
  SHOP_MARKETPLACE_DISCOUNT
  |
  shopMarketplaceDiscount
  |
  Заказы/Ваша скидка по акции маркетплейса на 1 шт.
  |
  number
  ||
  || SPASIBO_DISCOUNT | spasiboDiscount | Заказы/Ваша скидка по бонусам СберСпасибо (за шт.) на 1 шт. | number ||
  || YANDEX_PLUS_DISCOUNT | yandexPlusDiscount | Заказы/Ваша скидка по баллам Яндекс.Плюса на 1 шт. | number ||
  ||
  PRICE_WITH_VAT_AND_ALL_DISCOUNTS
  |
  priceWithVatAndAllDiscounts
  |
  Заказы/Цена с НДС с учётом всех скидок за шт.
  |
  number
  ||
  ||
  RETURN_PRICE_SUM_WITH_VAT_AND_NO_DISCOUNTS
  |
  returnPriceSumWithVatAndNoDiscounts
  |
  Заказы/Стоимость всех возвращённых штук с НДС без учёта скидок
  |
  number
  ||
  || RETURN_DISCOUNT_SUM | returnDiscountSum | Заказы/Сумма всех скидок для возвращённых штук | number ||
  ||
  RETURN_PRICE_SUM_WITH_VAT_AND_DISCOUNTS
  |
  returnPriceSumWithVatAndDiscounts
  |
  Заказы/Стоимость всех возвращённых штук с НДС с учётом всех скидок
  |
  number
  ||
  || ORGANIZATION | organization | Продажи бизнесу/Информация о покупателе/Наименование организации | string ||
  || INN | inn | Продажи бизнесу/Информация о покупателе/ИНН | string ||
  || KPP | kpp | Продажи бизнесу/Информация о покупателе/КПП | string ||
  ||
  ORGANIZATION_JUR_ADDRESS
  |
  organizationJurAddress
  |
  Продажи бизнесу/Информация о покупателе/Юридический адрес
  |
  string
  ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Документы/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Документы/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Документы/Номер УПД | string ||
  || UKD_STATUS | ukdStatus | Продажи бизнесу/Документы/Статус УКД | string ||
  || UKD_DATE | ukdDate | Продажи бизнесу/Документы/Дата УКД | string ||
  || UKD_NUMBER | ukdNumber | Продажи бизнесу/Документы/Номер УКД | string ||
  || REDEEMED_PRICE | redeemedPrice | Продажи бизнесу/Документы/Стоимость выкупленного товара | number ||
  || UPD_STATUS | updStatus | Продажи бизнесу/Электронный документооборот/Статус УПД | string ||
  || UPD_DATE | updDate | Продажи бизнесу/Электронный документооборот/Дата УПД | string ||
  || UPD_NUMBER | updNumber | Продажи бизнесу/Электронный документооборот/Номер УПД | string ||
  || UKD_STATUS | ukdStatus | Продажи бизнесу/Электронный документооборот/Статус УКД | string ||
  || UKD_DATE | ukdDate | Продажи бизнесу/Электронный документооборот/Дата УКД | string ||
  || UKD_NUMBER | ukdNumber | Продажи бизнесу/Электронный документооборот/Номер УКД | string ||
  ||
  CONSIGNMENT_NOTE_DATE
  |
  consignmentNoteDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата товарной накладной
  |
  string
  ||
  ||
  CONSIGNMENT_NOTE_NUMBER
  |
  consignmentNoteNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер товарной накладной
  |
  string
  ||
  || INVOICE_DATE | invoiceDate | Продажи бизнесу/Бумажный документооборот/Дата счёта-фактуры | string ||
  || INVOICE_NUMBER | invoiceNumber | Продажи бизнесу/Бумажный документооборот/Номер счёта фактуры | string ||
  ||
  ADJUSTMENT_INVOICE_DATE
  |
  adjustmentInvoiceDate
  |
  Продажи бизнесу/Бумажный документооборот/Дата корректировочного счёта-фактуры
  |
  string
  ||
  ||
  ADJUSTMENT_INVOICE_NUMBER
  |
  adjustmentInvoiceNumber
  |
  Продажи бизнесу/Бумажный документооборот/Номер корректировочного счёта фактуры
  |
  string
  ||
  || REDEEMED_PRICE | redeemedPrice | Продажи бизнесу/Стоимость выкупленного товара | number ||
  ||
  RNPT
  |
  rnpt
  |
  Заказы/Регистрационный номер таможенной декларации или Регистрационный номер партии товара, подлежащего прослеживаемости (РНПТ)
  |
  string
  ||
  || RECEIPT_ID | receiptId | Заказы/Номер чека | string ||
  || RECEIPT_LINK | receiptLink | Заказы/Ссылка на чек | string ||
  || RECEIPT_DATETIME | receiptDatetime | Заказы/Дата печати чека | string ||
  |#

  {% endcut %}
  <!-- endsource: ru/_auto/reports/united/statistics/generator/united_statistics_v2_dbs.md -->

{% endlist %}

**Пошаговые инструкции**

* [Заказать отчёт или документ](https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/reports.md#generate)

<!-- source: ru/_auto/method_limits/generateGoodsRealizationReport.md -->
|<div style="text-align: left;">**⚙️ Лимит без подписки:** 1 запрос в 2 минуты<br>**⭐️ [Лимит с подпиской Медиум](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 запрос в минуту</div>|
|-|
<!-- endsource: ru/_auto/method_limits/generateGoodsRealizationReport.md -->


## Request

<div class="openapi__requests">

<div class="openapi__request__wrapper" style="--method: var(--dc-openapi-methods-post);margin-bottom: 12px">

<div class="openapi__request">

POST {.openapi__method}
```text translate=no
https://api.partner.market.yandex.ru/v2/reports/goods-realization/generate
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

### Body

{% cut "application/json" %}

```json translate=no
{
  "campaignId": 1,
  "year": 2025,
  "month": 12,
  "inns": [
    "example"
  ],
  "placementPrograms": [
    "FBS"
  ],
  "placementContracts": [
    "example"
  ]
}
```

{% endcut %}

#|
|| **Name** | **Description** ||
||

_campaignId_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [AuthorizationCampaignId](#entity-AuthorizationCampaignId)

Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия.

Его можно узнать с помощью запроса [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/ru/reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**:

* блок **Идентификатор кампании**;
* вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**.

⚠️ Не путайте его с:
- идентификатором магазина, который отображается в личном кабинете продавца;
- рекламными кампаниями.


_Min value:_{.json-schema-reset .json-schema-assertion} `1`

_Example:_{.json-schema-reset .json-schema-example} `1`
{.table-cell}
||
||

_month_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [Month](#entity-Month)

Номер месяца.

_Min value:_{.json-schema-reset .json-schema-assertion} `1`

_Max value:_{.json-schema-reset .json-schema-assertion} `12`

_Example:_{.json-schema-reset .json-schema-example} `12`
{.table-cell}
||
||

_year_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [Year](#entity-Year)

Год.

_Example:_{.json-schema-reset .json-schema-example} `2025`
{.table-cell}
||
||

_inns_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: string[] &#124; null

Список ИНН (доступно продавцам-резидентам РФ).

_Min items:_{.json-schema-reset .json-schema-assertion} `1`

_Unique items:_{.json-schema-reset .json-schema-assertion} `true`

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  "example"
]
```

{% endcut %}
{.table-cell}
||
||

_placementContracts_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: string[] &#124; null

Список номеров договоров на размещение.

_Min items:_{.json-schema-reset .json-schema-assertion} `1`

_Unique items:_{.json-schema-reset .json-schema-assertion} `true`

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  "example"
]
```

{% endcut %}
{.table-cell}
||
||

_placementPrograms_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [PlacementType](#entity-PlacementType)[] &#124; null

Список моделей размещения.

_Min items:_{.json-schema-reset .json-schema-assertion} `1`

_Unique items:_{.json-schema-reset .json-schema-assertion} `true`

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  "FBS"
]
```

{% endcut %}
{.table-cell}
||
|#{.json-schema-properties}

</div>

<div class="openapi-entity">

### AuthorizationCampaignId {#entity-AuthorizationCampaignId}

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

<div class="openapi-entity">

### Year {#entity-Year}

Год.

**Type**: integer

</div>

<div class="openapi-entity">

### Month {#entity-Month}

Номер месяца.

**Type**: integer

_Min value:_{.json-schema-reset .json-schema-assertion} `1`

_Max value:_{.json-schema-reset .json-schema-assertion} `12`

</div>

<div class="openapi-entity">

### PlacementType {#entity-PlacementType}

Модель, по которой работает магазин:

* `FBS` — FBS или Экспресс.
* `FBY` — FBY.
* `DBS` — DBS.
* `LAAS` — LaaS.


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `FBS`, `FBY`, `DBS`, `LAAS`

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
<!-- endsource: ru/api/reports/generateGoodsRealizationReport.md -->


[*Deprecated]: No longer supported, please use an alternative and newer version.
