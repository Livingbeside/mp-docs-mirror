---
title: Отчет по схождению с закрывающими документами
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateClosureDocumentsDetalizationReport.md"
fetched_at: "2026-12-25T02:42:01Z"
content_sha: 590d9b8db94d81fb
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/reference/reports/generateClosureDocumentsDetalizationReport.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateClosureDocumentsDetalizationReport.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/reference/reports/generateClosureDocumentsDetalizationReport.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateClosureDocumentsDetalizationReport.md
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

<!-- source: ru/api/reports/generateClosureDocumentsDetalizationReport.md -->
<div class="openapi">

# Отчет по схождению с закрывающими документами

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
    "monthOfYear": {
      "year": 2025,
      "month": 12
    },
    "contractType": "INCOME"
  }
schema:
  description: |
    Данные, необходимые для генерации отчета.
  type: object
  required:
    - campaignId
    - monthOfYear
    - contractType
  properties:
    campaignId:
      description: "Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия.\n\nЕго можно узнать с помощью запроса [GET\_v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**:\n\n* блок **Идентификатор кампании**;\n* вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**.\n\n⚠️ Не путайте его с:\n- идентификатором магазина, который отображается в личном кабинете продавца;\n- рекламными кампаниями.\n"
      type: integer
      format: int64
      minimum: 1
      x-campaign-id: true
    monthOfYear:
      description: Месяц, за который сформированы необходимые закрывающие документы.
      $ref: '#/$defs/ClosureDocumentsMonthOfYearDTO'
    contractType:
      description: >-
        Тип договора, по которому нужно сгенерировать отчет по схождению с
        закрывающими документами.
      $ref: '#/$defs/ClosureDocumentsContractType'
  $defs:
    /home/sandbox/.ya/build/build_root/61u7/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/reports/schemas.yaml#/ClosureDocumentsMonthOfYearDTO:
      description: |
        Месяц и год.
      type: object
      required:
        - year
        - month
      properties:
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
    /home/sandbox/.ya/build/build_root/61u7/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/reports/schemas.yaml#/ClosureDocumentsContractType:
      description: |
        Тип договора:

        * `INCOME` — договор на размещение.

        * `OUTCOME` — договор на продвижение.
      type: string
      enum:
        - INCOME
        - OUTCOME
        - MARKETING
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
path: v2/reports/closure-documents/detalization/generate
host: https://api.partner.market.yandex.ru

```

<!-- source: ru/_auto/method_scopes/generateClosureDocumentsDetalizationReport.md -->
**Метод доступен для [всех моделей](https://yandex.ru/dev/market/partner-api/doc/ru/overview/business.md).**

{% cut "**Если вы используете API-Key-токен, для вызова метода необходим один из доступов в списке**" %}

* finance-and-accounting — [Просмотр финансовой информации и отчётности](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/finance-and-accounting.md)
* all-methods — Полное управление кабинетом
* all-methods:read-only — Просмотр всех данных

{% endcut %}
<!-- endsource: ru/_auto/method_scopes/generateClosureDocumentsDetalizationReport.md -->

Запускает генерацию отчета по схождению с закрывающими документами в зависимости от типа договора.

Узнать статус генерации и получить ссылку на готовый отчет можно с помощью запроса [POST v3/businesses/{businessId}/reports/info](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/getBusinessReportInfo.md).

{% list tabs %}

- Договор на размещение

  <!-- source: ru/_auto/reports/period_closure/period_closure_income.md -->
  Пояснение к колонкам отчета:

  {% cut "Лист **Отчёт об исполнении поручения** (файл **period_closure_income_summary**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || PAYMENTS | payments | Платежи по отчёту | string ||
  || PAYMENTS_DESCRIPTION | paymentsDescription | Что это за платежи | string ||
  || PAYMENT_SUM | paymentSum | Сумма платежа* | number ||
  |#

  {% endcut %}

  {% cut "Лист **Получено от потребителей** (файл **period_closure_income_payments**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Возвращено потребителям** (файл **period_closure_income_refunds**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Реализовано от имени заказчика** (файл **period_closure_income_sold_refunds**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Возвращено реализованных** (файл **period_closure_income_sold_defect_refunds**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Удержано за услуги Маркета** (файл **period_closure_income_fees**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Удержано штрафов** (файл **period_closure_income_fines**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Возмещение расходов Маркету** (файл **period_closure_income_crossborder_delivery_compensation**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Компенсации от Маркета** (файл **period_closure_income_compensations**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Премия** (файл **period_closure_income_netting**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Корректировка Премии** (файл **period_closure_income_premium_correction**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Зачет взаимных обязательств** (файл **period_closure_income_mutual_liabilities**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Приобретено право требования** (файл **period_closure_income_cession**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Списание задолженности** (файл **period_closure_income_debt_write_off**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Подлежит перечислению вам** (файл **period_closure_income_will_be_paid**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Перечислено на ваш счёт** (файл **period_closure_income_paid**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}
  <!-- endsource: ru/_auto/reports/period_closure/period_closure_income.md -->

- Договор на продвижение

  <!-- source: ru/_auto/reports/period_closure/period_closure_outcome.md -->
  Пояснение к колонкам отчета:

  {% cut "Лист **Акт об услугах по продвижению** (файл **period_closure_outcome_summary**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || SERVICES | services | Услуги в акте | string ||
  || SERVICES_DESCRIPTION | servicesDescription | Что компенсируется по этой услуге | string ||
  || SERVICES_SUM | servicesSum | Стоимость услуг* | number ||
  |#

  {% endcut %}

  {% cut "Лист **Скидки маркетплейса** (файл **period_closure_outcome_subsidy**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Баллы Яндекс Плюса** (файл **period_closure_outcome_plus**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Премия за выполнение вызова** (файл **period_closure_outcome_benefits**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}

  {% cut "Лист **Скидки маркетплейса на доставку** (файл **period_closure_outcome_delivery**)" %}

  #|
  || **Название колонки в CSV** | **Название колонки в JSON** | **Название колонки в XLSX** | **Тип значения** ||
  || BUSINESS_ID | businessId | Информация о бизнесе/ID бизнес-аккаунта | integer ||
  || MODEL | model | Информация о бизнесе/Модели работы | string ||
  || PARTNER_ID | partnerId | Информация о бизнесе/ID магазинов | integer ||
  || SHOP_NAME | shopName | Информация о бизнесе/Названия магазинов | string ||
  || INN | inn | Информация о бизнесе/ИНН | string ||
  || PLACEMENT_CONTRACT | placementContract | Информация о бизнесе/Номера договоров на размещение | string ||
  || PROMOTION_CONTRACT | promotionContract | Информация о бизнесе/Номера договоров на продвижение | string ||
  || TRANSACTION_DATE | transactionDate | Информация о платежах/Дата транзакции | string ||
  || TRANSACTION_ID | transactionId | Информация о платежах/ID транзакции | string ||
  || ORDER_ID | orderId | Информация о платежах/Номер заказа или акта об оказанных услугах | integer ||
  || SHOP_ORDER_ID | shopOrderId | Информация о платежах/Ваш номер заказа | string ||
  ||
  ORDER_CREATION_DATE
  |
  orderCreationDate
  |
  Информация о платежах/Дата оформления заказа или акта об оказанных услугах
  |
  string
  ||
  || CLAIM_NUMBER | claimNumber | Информация о платежах/Номер и дата претензии | string ||
  || ORDER_TYPE | orderType | Информация о платежах/Тип заказа | string ||
  || OFFER_ID | offerId | Информация о платежах/Ваш SKU | string ||
  || OFFER_NAME | offerName | Информация о платежах/Название товара | string ||
  || COUNT | count | Информация о платежах/Количество, шт. | integer ||
  || TRANSACTION_SUM | transactionSum | Информация о платежах/Сумма транзакции | number ||
  || TRANSACTION_TYPE | transactionType | Информация о платежах/Тип транзакции | string ||
  || TRANSACTION_SOURCE | transactionSource | Информация о платежах/Источник транзакции | string ||
  || PAYMENT_STATUS | paymentStatus | Информация о платежах/Статус | string ||
  || BANK_ORDER_DATE | bankOrderDate | Информация о платежах/Дата платёжного поручения | string ||
  || BANK_ORDER_ID | bankOrderId | Информация о платежах/Номер платёжного поручения | integer ||
  ||
  BANK_ORDER_SUM
  |
  bankOrderSum
  |
  Информация о платежах/Сумма платёжного поручения или удерживаемая за услуги сумма
  |
  number
  ||
  |#

  {% endcut %}
  <!-- endsource: ru/_auto/reports/period_closure/period_closure_outcome.md -->

{% endlist %}

**Пошаговые инструкции**

* [Заказать отчёт или документ](https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/reports.md#generate)

<!-- source: ru/_auto/method_limits/generateClosureDocumentsDetalizationReport.md -->
|<div style="text-align: left;">**⚙️ Лимит без подписки:** 1 запрос в 2 минуты<br>**⭐️ [Лимит с подпиской Медиум](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 запрос в минуту</div>|
|-|
<!-- endsource: ru/_auto/method_limits/generateClosureDocumentsDetalizationReport.md -->


## Request

<div class="openapi__requests">

<div class="openapi__request__wrapper" style="--method: var(--dc-openapi-methods-post);margin-bottom: 12px">

<div class="openapi__request">

POST {.openapi__method}
```text translate=no
https://api.partner.market.yandex.ru/v2/reports/closure-documents/detalization/generate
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
  "monthOfYear": {
    "year": 2025,
    "month": 12
  },
  "contractType": "INCOME"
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

_contractType_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [ClosureDocumentsContractType](#entity-ClosureDocumentsContractType)

Тип договора, по которому нужно сгенерировать отчет по схождению с закрывающими документами.

Тип договора:

* `INCOME` — договор на размещение.

* `OUTCOME` — договор на продвижение.


_Enum:_{.json-schema-reset .json-schema-value} `INCOME`, `OUTCOME`, `MARKETING`
{.table-cell}
||
||

_monthOfYear_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [ClosureDocumentsMonthOfYearDTO](#entity-ClosureDocumentsMonthOfYearDTO)

Месяц, за который сформированы необходимые закрывающие документы.

Месяц и год.


{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "year": 2025,
  "month": 12
}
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

### Month {#entity-Month}

Номер месяца.

**Type**: integer

_Min value:_{.json-schema-reset .json-schema-assertion} `1`

_Max value:_{.json-schema-reset .json-schema-assertion} `12`

</div>

<div class="openapi-entity">

### ClosureDocumentsMonthOfYearDTO {#entity-ClosureDocumentsMonthOfYearDTO}

Месяц и год.


#|
|| **Name** | **Description** ||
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
**Type**: integer

Год.
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "year": 2025,
  "month": 12
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### ClosureDocumentsContractType {#entity-ClosureDocumentsContractType}

Тип договора:

* `INCOME` — договор на размещение.

* `OUTCOME` — договор на продвижение.


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `INCOME`, `OUTCOME`, `MARKETING`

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

Запрос содержит неправильные данные. [Подробнее об ошибках в отчетах и документах](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md#reports)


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
<!-- endsource: ru/api/reports/generateClosureDocumentsDetalizationReport.md -->


[*Deprecated]: No longer supported, please use an alternative and newer version.
