---
title: Получение доступных вариантов доставки заказов
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/reference/delivery-options/getDeliveryOptions.md"
fetched_at: "2026-12-26T02:55:14Z"
content_sha: 23069ff602102540
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/reference/delivery-options/getDeliveryOptions.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/reference/delivery-options/getDeliveryOptions.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/reference/delivery-options/getDeliveryOptions.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/reference/delivery-options/getDeliveryOptions.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899

<!-- source: ru/api/delivery-options/getDeliveryOptions.md -->
<div class="openapi">

# Получение доступных вариантов доставки заказов

<!-- markdownlint-disable-file -->

```openapi-sandbox translate=no
presentation: drawer
pathParams:
  - description: "Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия.\n\nЕго можно узнать с помощью запроса [GET\_v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**:\n\n* блок **Идентификатор кампании**;\n* вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**.\n\n⚠️ Не путайте его с:\n- идентификатором магазина, который отображается в личном кабинете продавца;\n- рекламными кампаниями.\n"
    name: campaignId
    in: path
    required: true
    schema:
      type: integer
      format: int64
      minimum: 1
searchParams: []
headers: []
body: |-
  {
    "items": [
      {
        "offerId": "example",
        "count": 1,
        "warehouseId": 1
      }
    ],
    "pickupDelivery": {
      "logisticPointsIds": [
        1
      ]
    },
    "courierDelivery": {
      "fullAddress": "example"
    }
  }
schema:
  type: object
  description: >
    Запрос для получения вариантов доставки.


    Используйте `pickupDelivery` для получения вариантов доставки самовывозом и
    `courierDelivery` для получения вариантов доставки курьером.
  required:
    - items
  properties:
    items:
      type: array
      description: >
        Товары на складах, для которых нужно вернуть варианты доставки.


        В рамках одного запроса все значения `offerId` должны быть уникальными.
        Не допускается передача двух объектов с одинаковым `offerId`.
      minItems: 1
      maxItems: 1000
      items:
        description: Товар, для которого нужно вернуть варианты доставки.
        type: object
        allOf:
          - description: Товар в заказе или возврате.
            type: object
            required:
              - offerId
              - count
            properties:
              offerId:
                description: "Ваш SKU —\_идентификатор товара в вашей системе.\n\nПравила использования SKU:\n\n* У каждого товара SKU должен быть свой.\n\n* Уже заданный SKU нельзя освободить и использовать заново для другого товара. Каждый товар должен получать новый идентификатор, до того никогда не использовавшийся в вашем каталоге.\n\nSKU товара можно изменить в кабинете продавца на Маркете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).\n\n{% note warning %}\n\nПробельные символы в начале и конце значения автоматически удаляются. Например, `\"  SKU123  \"` и `\"SKU123\"` будут обработаны как одинаковые значения.\n\n{% endnote %}\n\n[Что такое SKU и как его назначать](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)\n"
                type: string
                pattern: ^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$
                x-transform: trim
                minLength: 1
                maxLength: 255
              count:
                description: Количество единиц товара.
                type: integer
                format: int32
                minimum: 1
                maximum: 1000
          - properties:
              warehouseId:
                description: >
                  Идентификатор фулфилмент-склада Маркета.


                  Передайте этот параметр, чтобы вернулись варианты доставки для
                  указанного склада. Иначе Маркет сам выберет склад.


                  [Как узнать остатки товаров на
                  складах](../../reference/stocks/getStocks.md)
                type: integer
                format: int64
                minimum: 1
    pickupDelivery:
      type: object
      description: |
        Информация о доставке в пункт выдачи.

        Не передавайте вместе с `courierDelivery`.
      required:
        - logisticPointsIds
      properties:
        logisticPointsIds:
          description: Идентификаторы пунктов выдачи.
          type: array
          minItems: 1
          maxItems: 20
          uniqueItems: true
          items:
            type: integer
            description: "Идентификатор пункта выдачи.\n\nЕго можно узнать с помощью метода [POST\_v1/businesses/{businessId}/logistics-points](../../reference/logistic-points/getLogisticPoints.md).\n"
            format: int64
            minimum: 1
    courierDelivery:
      type: object
      description: |
        Информация о курьерской доставке.

        Не передавайте вместе с `pickupDelivery`.
      required:
        - fullAddress
      properties:
        fullAddress:
          type: string
          description: Полный адрес с точностью до номера дома.
          minLength: 1
          maxLength: 512
    fake:
      x-hidden: true
      type: boolean
      description: >
        Скрытый параметр. Если `true`, то гарантированно возвращает опции для
        дефолтного склада, вне зависимости от наличия остатков.
      default: false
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
path: v1/campaigns/{campaignId}/delivery-options
host: https://api.partner.market.yandex.ru

```

<!-- source: ru/_auto/method_scopes/getDeliveryOptions.md -->
**Метод доступен для модели [LaaS](https://yandex.ru/dev/market/partner-api/doc/ru/overview/laas.md).**

Пока недоступен для продавцов Market Yandex Go.

{% cut "**Если вы используете API-Key-токен, для вызова метода необходим один из доступов в списке**" %}

* inventory-and-order-processing — [Обработка заказов и учёт товаров](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/inventory-and-order-processing.md)
* inventory-and-order-processing:read-only — [Просмотр информации о заказах](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/inventory-and-order-processing_read-only.md)
* pricing — [Управление ценами](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/pricing.md)
* pricing:read-only — [Просмотр цен](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/pricing_read-only.md)
* all-methods — Полное управление кабинетом
* all-methods:read-only — Просмотр всех данных

{% endcut %}
<!-- endsource: ru/_auto/method_scopes/getDeliveryOptions.md -->

Возвращает список вариантов для доставки заказов. Выберите подходящий вариант доставки из ответа и передайте его при создании заказа.

Укажите `courierDelivery` для курьерской доставки или `pickupDelivery` для доставки в пункт выдачи. Не передавайте оба параметра одновременно.

**Пошаговые инструкции**

* [Создать заказ LaaS](https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/laas-order.md#create)

<!-- source: ru/_auto/method_limits/getDeliveryOptions.md -->
|<div style="text-align: left;">**⚙️ Лимит:** 1 000 запросов в минуту</div>|
|-|
<!-- endsource: ru/_auto/method_limits/getDeliveryOptions.md -->


## Request

<div class="openapi__requests">

<div class="openapi__request__wrapper" style="--method: var(--dc-openapi-methods-post);margin-bottom: 12px">

<div class="openapi__request">

POST {.openapi__method}
```text translate=no
https://api.partner.market.yandex.ru/v1/campaigns/{campaignId}/delivery-options
```

</div>

</div>

</div>

### Path parameters

#|
|| **Name** | **Description** ||
||

_campaignId_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: integer

Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия.

Его можно узнать с помощью запроса [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/ru/reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**:

* блок **Идентификатор кампании**;
* вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**.

⚠️ Не путайте его с:
- идентификатором магазина, который отображается в личном кабинете продавца;
- рекламными кампаниями.


_Min value:_{.json-schema-reset .json-schema-assertion} `1`
{.table-cell}
||
|#{.json-schema-properties}

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "items": [
    {
      "offerId": "example",
      "count": 1,
      "warehouseId": 1
    }
  ],
  "pickupDelivery": {
    "logisticPointsIds": [
      1
    ]
  },
  "courierDelivery": {
    "fullAddress": "example"
  }
}
```

{% endcut %}

#|
|| **Name** | **Description** ||
||

_items_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [GetDeliveryOptionsItemDTO](#entity-GetDeliveryOptionsItemDTO)[]

Товары на складах, для которых нужно вернуть варианты доставки.

В рамках одного запроса все значения `offerId` должны быть уникальными. Не допускается передача двух объектов с одинаковым `offerId`.


_Min items:_{.json-schema-reset .json-schema-assertion} `1`

_Max items:_{.json-schema-reset .json-schema-assertion} `1000`

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  {
    "offerId": "example",
    "count": 1,
    "warehouseId": 1
  }
]
```

{% endcut %}
{.table-cell}
||
||

_courierDelivery_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [CourierDeliveryParametersDTO](#entity-CourierDeliveryParametersDTO)

Информация о курьерской доставке.

Не передавайте вместе с `pickupDelivery`.


{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "fullAddress": "example"
}
```

{% endcut %}
{.table-cell}
||
||

_pickupDelivery_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [PickupDeliveryParametersDTO](#entity-PickupDeliveryParametersDTO)

Информация о доставке в пункт выдачи.

Не передавайте вместе с `courierDelivery`.


{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "logisticPointsIds": [
    1
  ]
}
```

{% endcut %}
{.table-cell}
||
|#{.json-schema-properties}

</div>

<div class="openapi-entity">

### ShopSku {#entity-ShopSku}

Ваш SKU — идентификатор товара в вашей системе.

Правила использования SKU:

* У каждого товара SKU должен быть свой.

* Уже заданный SKU нельзя освободить и использовать заново для другого товара. Каждый товар должен получать новый идентификатор, до того никогда не использовавшийся в вашем каталоге.

SKU товара можно изменить в кабинете продавца на Маркете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).

{% note warning %}

Пробельные символы в начале и конце значения автоматически удаляются. Например, `"  SKU123  "` и `"SKU123"` будут обработаны как одинаковые значения.

{% endnote %}

[Что такое SKU и как его назначать](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)


**Type**: string

_Min length:_{.json-schema-reset .json-schema-assertion} `1`

_Max length:_{.json-schema-reset .json-schema-assertion} `255`

_Pattern:_{.json-schema-reset .json-schema-assertion} `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`

_Example:_{.json-schema-reset .json-schema-example} `example`

</div>

<div class="openapi-entity">

### BasicOrderItemDTO {#entity-BasicOrderItemDTO}

Товар в заказе или возврате.

#|
|| **Name** | **Description** ||
||

_count_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: integer

Количество единиц товара.

_Min value:_{.json-schema-reset .json-schema-assertion} `1`

_Max value:_{.json-schema-reset .json-schema-assertion} `1000`
{.table-cell}
||
||

_offerId_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [ShopSku](#entity-ShopSku)

Ваш SKU — идентификатор товара в вашей системе.

Правила использования SKU:

* У каждого товара SKU должен быть свой.

* Уже заданный SKU нельзя освободить и использовать заново для другого товара. Каждый товар должен получать новый идентификатор, до того никогда не использовавшийся в вашем каталоге.

SKU товара можно изменить в кабинете продавца на Маркете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku).

{% note warning %}

Пробельные символы в начале и конце значения автоматически удаляются. Например, `"  SKU123  "` и `"SKU123"` будут обработаны как одинаковые значения.

{% endnote %}

[Что такое SKU и как его назначать](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)


_Min length:_{.json-schema-reset .json-schema-assertion} `1`

_Max length:_{.json-schema-reset .json-schema-assertion} `255`

_Pattern:_{.json-schema-reset .json-schema-assertion} `^(?=.*\S.*)[^\x00-\x08\x0A-\x1f\x7f]{1,255}$`

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "offerId": "example",
  "count": 1
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### GetDeliveryOptionsItemDTO {#entity-GetDeliveryOptionsItemDTO}

Товар, для которого нужно вернуть варианты доставки.

**Type**: object

{% cut "**All of 2 types**" %}{.json-schema-combinators data-marker=and}

- **Type**: [BasicOrderItemDTO](#entity-BasicOrderItemDTO)

  Товар в заказе или возврате.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "offerId": "example",
    "count": 1
  }
  ```

  {% endcut %}

- {% cut "**Type**: object" %}

  #|
  ||

  _warehouseId_{.json-schema-reset .json-schema-property}
  {.table-cell}|
  **Type**: integer

  Идентификатор фулфилмент-склада Маркета.

  Передайте этот параметр, чтобы вернулись варианты доставки для указанного склада. Иначе Маркет сам выберет склад.

  [Как узнать остатки товаров на складах](https://yandex.ru/dev/market/partner-api/doc/ru/reference/stocks/getStocks.md)


  _Min value:_{.json-schema-reset .json-schema-assertion} `1`
  {.table-cell}
  ||
  |#{.json-schema-properties}

  {% endcut %}

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "warehouseId": 1
  }
  ```

  {% endcut %}

{% endcut %}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "offerId": "example",
  "count": 1,
  "warehouseId": 1
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### LogisticPointId {#entity-LogisticPointId}

Идентификатор пункта выдачи.

Его можно узнать с помощью метода [POST v1/businesses/{businessId}/logistics-points](https://yandex.ru/dev/market/partner-api/doc/ru/reference/logistic-points/getLogisticPoints.md).


**Type**: integer

_Min value:_{.json-schema-reset .json-schema-assertion} `1`

</div>

<div class="openapi-entity">

### PickupDeliveryParametersDTO {#entity-PickupDeliveryParametersDTO}

Информация о доставке в пункт выдачи.

Не передавайте вместе с `courierDelivery`.


#|
|| **Name** | **Description** ||
||

_logisticPointsIds_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [LogisticPointId](#entity-LogisticPointId)[]

Идентификаторы пунктов выдачи.

_Min items:_{.json-schema-reset .json-schema-assertion} `1`

_Max items:_{.json-schema-reset .json-schema-assertion} `20`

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
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "logisticPointsIds": [
    1
  ]
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### CourierDeliveryParametersDTO {#entity-CourierDeliveryParametersDTO}

Информация о курьерской доставке.

Не передавайте вместе с `pickupDelivery`.


#|
|| **Name** | **Description** ||
||

_fullAddress_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: string

Полный адрес с точностью до номера дома.

_Min length:_{.json-schema-reset .json-schema-assertion} `1`

_Max length:_{.json-schema-reset .json-schema-assertion} `512`

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "fullAddress": "example"
}
```

{% endcut %}

</div>

## Responses

<div class="openapi__response__code__200">

## 200 OK

Список доступных вариантов доставки с разных складов.

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "status": "OK",
  "result": {
    "warehousesDeliveryOptions": [
      {
        "warehouseId": 1,
        "deliveryOptions": {},
        "items": [
          null
        ]
      }
    ]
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
  **Type**: [GetDeliveryOptionsDTO](#entity-GetDeliveryOptionsDTO)

  Список доступных вариантов для разных складов.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "warehousesDeliveryOptions": [
      {
        "warehouseId": 1,
        "deliveryOptions": {
          "pickupDelivery": {
            "pickupOptions": [
              null
            ]
          },
          "courierDelivery": {
            "courierDeliveryOptions": [
              null
            ]
          }
        },
        "items": [
          {
            "offerId": "example",
            "count": 1
          }
        ]
      }
    ]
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
      "warehousesDeliveryOptions": [
        {
          "warehouseId": 1,
          "deliveryOptions": {
            "pickupDelivery": {},
            "courierDelivery": {}
          },
          "items": [
            {}
          ]
        }
      ]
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

### WarehouseId {#entity-WarehouseId}

Идентификатор фулфилмент-склада Маркета.

**Type**: integer

_Min value:_{.json-schema-reset .json-schema-assertion} `1`

</div>

<div class="openapi-entity">

### DeliveryDateIntervalDTO {#entity-DeliveryDateIntervalDTO}

Интервал дат доставки.

#|
|| **Name** | **Description** ||
||

_fromDate_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: string&lt;date&gt;

Начало интервала.

Формат даты: `ГГГГ-ММ-ДД`.


_Example:_{.json-schema-reset .json-schema-example} `2025-01-01`
{.table-cell}
||
||

_toDate_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: string&lt;date&gt;

Конец интервала.

Формат даты: `ГГГГ-ММ-ДД`.


_Example:_{.json-schema-reset .json-schema-example} `2025-01-01`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "fromDate": "2025-01-01",
  "toDate": "2025-01-01"
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### CurrencyType {#entity-CurrencyType}

Коды валют:

* `RUR` — российский рубль.
* `UAH` — украинская гривна.
* `BYR` — белорусский рубль.
* `KZT` — казахстанский тенге.
* `UZS` — узбекский сум.


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE`

</div>

<div class="openapi-entity">

### CurrencyValueDTO {#entity-CurrencyValueDTO}

Валюта и ее значение.

#|
|| **Name** | **Description** ||
||

_currencyId_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [CurrencyType](#entity-CurrencyType)

Валюта.

Коды валют:

* `RUR` — российский рубль.
* `UAH` — украинская гривна.
* `BYR` — белорусский рубль.
* `KZT` — казахстанский тенге.
* `UZS` — узбекский сум.


_Enum:_{.json-schema-reset .json-schema-value} `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE`
{.table-cell}
||
||

_value_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: number

Значение.
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "value": 0.5,
  "currencyId": "RUR"
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### DeliveryOptionPriceDTO {#entity-DeliveryOptionPriceDTO}

Стоимость, которую магазин должен заплатить за доставку с выбранным вариантом.

**Type**: object

{% cut "**All of 1 type**" %}{.json-schema-combinators data-marker=and}

- **Type**: [CurrencyValueDTO](#entity-CurrencyValueDTO)

  Валюта и ее значение.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "value": 0.5,
    "currencyId": "RUR"
  }
  ```

  {% endcut %}

{% endcut %}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "value": 0.5,
  "currencyId": "RUR"
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### PickupOptionDTO {#entity-PickupOptionDTO}

Временной интервал и стоимость доставки.

#|
|| **Name** | **Description** ||
||

_deliveryDateInterval_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [DeliveryDateIntervalDTO](#entity-DeliveryDateIntervalDTO)

Интервал дат доставки.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "fromDate": "2025-01-01",
  "toDate": "2025-01-01"
}
```

{% endcut %}
{.table-cell}
||
||

_price_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [DeliveryOptionPriceDTO](#entity-DeliveryOptionPriceDTO)

Стоимость, которую магазин должен заплатить за доставку с выбранным вариантом.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "value": 0.5,
  "currencyId": "RUR"
}
```

{% endcut %}
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "deliveryDateInterval": {
    "fromDate": "2025-01-01",
    "toDate": "2025-01-01"
  },
  "price": {
    "value": 0.5,
    "currencyId": "RUR"
  }
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### DeliveryPaymentType {#entity-DeliveryPaymentType}

Тип оплаты заказа:

* `PREPAID` — оплата при оформлении заказа.


**Type**: string

_Const:_{.json-schema-reset .json-schema-value} `PREPAID`

_Example:_{.json-schema-reset .json-schema-example} `example`

</div>

<div class="openapi-entity">

### PickupOptionsDTO {#entity-PickupOptionsDTO}

Временной интервал, идентификатор пункта выдачи и способ оплаты.

#|
|| **Name** | **Description** ||
||

_logisticPointId_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [LogisticPointId](#entity-LogisticPointId)

Идентификатор пункта выдачи.

Его можно узнать с помощью метода [POST v1/businesses/{businessId}/logistics-points](https://yandex.ru/dev/market/partner-api/doc/ru/reference/logistic-points/getLogisticPoints.md).


_Min value:_{.json-schema-reset .json-schema-assertion} `1`

_Example:_{.json-schema-reset .json-schema-example} `1`
{.table-cell}
||
||

_options_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [PickupOptionDTO](#entity-PickupOptionDTO)[]

Варианты доставки в ПВЗ.

_Min items:_{.json-schema-reset .json-schema-assertion} `1`

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  {
    "deliveryDateInterval": {
      "fromDate": "2025-01-01",
      "toDate": "2025-01-01"
    },
    "price": {
      "value": 0.5,
      "currencyId": "RUR"
    }
  }
]
```

{% endcut %}
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "logisticPointId": 1,
  "options": [
    {
      "deliveryDateInterval": {
        "fromDate": "2025-01-01",
        "toDate": "2025-01-01"
      },
      "price": {
        "value": 0.5,
        "currencyId": "RUR"
      }
    }
  ]
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### PickupDeliveryOptionsDTO {#entity-PickupDeliveryOptionsDTO}

Информация о доставке в пункт выдачи.

#|
|| **Name** | **Description** ||
||

_pickupOptions_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [PickupOptionsDTO](#entity-PickupOptionsDTO)[]

Информация о доставке в пункт выдачи.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  {
    "logisticPointId": 1,
    "options": [
      {
        "deliveryDateInterval": {
          "fromDate": "2025-01-01",
          "toDate": "2025-01-01"
        },
        "price": {}
      }
    ]
  }
]
```

{% endcut %}
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "pickupOptions": [
    {
      "logisticPointId": 1,
      "options": [
        {
          "deliveryDateInterval": {},
          "price": {}
        }
      ]
    }
  ]
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### TimeIntervalDTO {#entity-TimeIntervalDTO}

Интервал времени доставки.

#|
|| **Name** | **Description** ||
||

_fromTime_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: string

Начало интервала.

Формат: `ЧЧ:ММ`.


_Pattern:_{.json-schema-reset .json-schema-assertion} `^([0-1][0-9]&#124;2[0-3]):[0-5][0-9]$`

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
||

_toTime_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: string

Конец интервала.

Формат: `ЧЧ:ММ`.


_Pattern:_{.json-schema-reset .json-schema-assertion} `^([0-1][0-9]&#124;2[0-3]):[0-5][0-9]$`

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "fromTime": "example",
  "toTime": "example"
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### CourierDeliveryOptionDTO {#entity-CourierDeliveryOptionDTO}

Временные интервалы и способ оплаты.

#|
|| **Name** | **Description** ||
||

_deliveryDateInterval_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [DeliveryDateIntervalDTO](#entity-DeliveryDateIntervalDTO)

Интервал дат доставки.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "fromDate": "2025-01-01",
  "toDate": "2025-01-01"
}
```

{% endcut %}
{.table-cell}
||
||

_deliveryTimeInterval_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [TimeIntervalDTO](#entity-TimeIntervalDTO)

Интервал времени доставки.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "fromTime": "example",
  "toTime": "example"
}
```

{% endcut %}
{.table-cell}
||
||

_price_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [DeliveryOptionPriceDTO](#entity-DeliveryOptionPriceDTO)

Стоимость, которую магазин должен заплатить за доставку с выбранным вариантом.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "value": 0.5,
  "currencyId": "RUR"
}
```

{% endcut %}
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "deliveryDateInterval": {
    "fromDate": "2025-01-01",
    "toDate": "2025-01-01"
  },
  "deliveryTimeInterval": {
    "fromTime": "example",
    "toTime": "example"
  },
  "price": {
    "value": 0.5,
    "currencyId": "RUR"
  }
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### CourierDeliveryOptionsDTO {#entity-CourierDeliveryOptionsDTO}

Информация о курьерской доставке.

#|
|| **Name** | **Description** ||
||

_courierDeliveryOptions_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [CourierDeliveryOptionDTO](#entity-CourierDeliveryOptionDTO)[]

Информация о курьерской доставке.

_Min items:_{.json-schema-reset .json-schema-assertion} `1`

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  {
    "deliveryDateInterval": {
      "fromDate": "2025-01-01",
      "toDate": "2025-01-01"
    },
    "deliveryTimeInterval": {
      "fromTime": "example",
      "toTime": "example"
    },
    "price": {
      "value": 0.5,
      "currencyId": "RUR"
    }
  }
]
```

{% endcut %}
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "courierDeliveryOptions": [
    {
      "deliveryDateInterval": {
        "fromDate": "2025-01-01",
        "toDate": "2025-01-01"
      },
      "deliveryTimeInterval": {
        "fromTime": "example",
        "toTime": "example"
      },
      "price": {
        "value": 0.5,
        "currencyId": "RUR"
      }
    }
  ]
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### WarehouseDeliveryOptionsDTO {#entity-WarehouseDeliveryOptionsDTO}

Варианты доставки.

#|
|| **Name** | **Description** ||
||

_courierDelivery_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [CourierDeliveryOptionsDTO](#entity-CourierDeliveryOptionsDTO)

Информация о курьерской доставке.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "courierDeliveryOptions": [
    {
      "deliveryDateInterval": {
        "fromDate": "2025-01-01",
        "toDate": "2025-01-01"
      },
      "deliveryTimeInterval": {
        "fromTime": "example",
        "toTime": "example"
      },
      "price": {
        "value": 0.5,
        "currencyId": "RUR"
      }
    }
  ]
}
```

{% endcut %}
{.table-cell}
||
||

_pickupDelivery_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [PickupDeliveryOptionsDTO](#entity-PickupDeliveryOptionsDTO)

Информация о доставке в пункт выдачи.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "pickupOptions": [
    {
      "logisticPointId": 1,
      "options": [
        {
          "deliveryDateInterval": {},
          "price": {}
        }
      ]
    }
  ]
}
```

{% endcut %}
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "pickupDelivery": {
    "pickupOptions": [
      {
        "logisticPointId": 1,
        "options": [
          {}
        ]
      }
    ]
  },
  "courierDelivery": {
    "courierDeliveryOptions": [
      {
        "deliveryDateInterval": {
          "fromDate": "2025-01-01",
          "toDate": "2025-01-01"
        },
        "deliveryTimeInterval": {
          "fromTime": "example",
          "toTime": "example"
        },
        "price": {}
      }
    ]
  }
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### WarehousesDeliveryOptionsDTO {#entity-WarehousesDeliveryOptionsDTO}

Варианты доставки со склада.

#|
|| **Name** | **Description** ||
||

_deliveryOptions_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [WarehouseDeliveryOptionsDTO](#entity-WarehouseDeliveryOptionsDTO)

Варианты доставки.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "pickupDelivery": {
    "pickupOptions": [
      {
        "logisticPointId": 1,
        "options": [
          {}
        ]
      }
    ]
  },
  "courierDelivery": {
    "courierDeliveryOptions": [
      {
        "deliveryDateInterval": {
          "fromDate": "2025-01-01",
          "toDate": "2025-01-01"
        },
        "deliveryTimeInterval": {
          "fromTime": "example",
          "toTime": "example"
        },
        "price": {}
      }
    ]
  }
}
```

{% endcut %}
{.table-cell}
||
||

_items_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [BasicOrderItemDTO](#entity-BasicOrderItemDTO)[]

Товары в заказе.

_Min items:_{.json-schema-reset .json-schema-assertion} `1`

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  {
    "offerId": "example",
    "count": 1
  }
]
```

{% endcut %}
{.table-cell}
||
||

_warehouseId_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [WarehouseId](#entity-WarehouseId)

Идентификатор фулфилмент-склада Маркета.

_Min value:_{.json-schema-reset .json-schema-assertion} `1`

_Example:_{.json-schema-reset .json-schema-example} `1`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "warehouseId": 1,
  "deliveryOptions": {
    "pickupDelivery": {
      "pickupOptions": [
        {
          "logisticPointId": 1,
          "options": [
            null
          ]
        }
      ]
    },
    "courierDelivery": {
      "courierDeliveryOptions": [
        {
          "deliveryDateInterval": {},
          "deliveryTimeInterval": {},
          "price": {}
        }
      ]
    }
  },
  "items": [
    {
      "offerId": "example",
      "count": 1
    }
  ]
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### GetDeliveryOptionsDTO {#entity-GetDeliveryOptionsDTO}

Список доступных вариантов для разных складов.

#|
|| **Name** | **Description** ||
||

_warehousesDeliveryOptions_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [WarehousesDeliveryOptionsDTO](#entity-WarehousesDeliveryOptionsDTO)[]

Варианты доставки для разных складов.

_Min items:_{.json-schema-reset .json-schema-assertion} `1`

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  {
    "warehouseId": 1,
    "deliveryOptions": {
      "pickupDelivery": {
        "pickupOptions": [
          {}
        ]
      },
      "courierDelivery": {
        "courierDeliveryOptions": [
          {}
        ]
      }
    },
    "items": [
      {
        "offerId": "example",
        "count": 1
      }
    ]
  }
]
```

{% endcut %}
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "warehousesDeliveryOptions": [
    {
      "warehouseId": 1,
      "deliveryOptions": {
        "pickupDelivery": {
          "pickupOptions": [
            null
          ]
        },
        "courierDelivery": {
          "courierDeliveryOptions": [
            null
          ]
        }
      },
      "items": [
        {
          "offerId": "example",
          "count": 1
        }
      ]
    }
  ]
}
```

{% endcut %}

</div>

</div>

<div class="openapi__response__code__400">

## 400 Bad Request

Запрос содержит неправильные данные. [Подробнее об ошибках при работе с заказами](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md#orders)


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
<!-- endsource: ru/api/delivery-options/getDeliveryOptions.md -->


[*Deprecated]: No longer supported, please use an alternative and newer version.
