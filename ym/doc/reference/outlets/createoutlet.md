---
title: Создание точки продаж
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/reference/outlets/createOutlet.md"
fetched_at: "2026-12-25T02:41:49Z"
content_sha: 4f979764c60a2a06
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/reference/outlets/createOutlet.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/reference/outlets/createOutlet.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/reference/outlets/createOutlet.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/reference/outlets/createOutlet.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22860552
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22860552

<!-- source: ru/api/outlets/createOutlet.md -->
<div class="openapi">

# Создание точки продаж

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
    "name": "example",
    "type": "DEPOT",
    "coords": "example",
    "isMain": true,
    "shopOutletCode": "example",
    "visibility": "HIDDEN",
    "address": {
      "regionId": 0,
      "street": "example",
      "number": "example",
      "building": "example",
      "estate": "example",
      "block": "example",
      "additional": "example",
      "km": 0,
      "city": "example"
    },
    "phones": [
      "example"
    ],
    "workingSchedule": {
      "workInHoliday": true,
      "scheduleItems": [
        {
          "startDay": "MONDAY",
          "endDay": null,
          "startTime": "09:59",
          "endTime": "23:59"
        }
      ]
    },
    "deliveryRules": [
      {
        "minDeliveryDays": 0,
        "maxDeliveryDays": 0,
        "deliveryServiceId": 1,
        "orderBefore": 0,
        "priceFreePickup": 0.5,
        "unspecifiedDeliveryInterval": true
      }
    ],
    "storagePeriod": 0
  }
schema:
  type: object
  allOf:
    - description: Информация о точке продаж.
      type: object
      required:
        - name
        - type
        - address
        - phones
        - workingSchedule
      properties:
        name:
          description: |
            Название точки продаж.
          type: string
        type:
          description: >
            Тип точки продаж.


            Возможные значения:


            * `DEPOT` — пункт выдачи заказов.

            * `MIXED` — смешанный тип точки продаж (торговый зал и пункт выдачи
            заказов).

            * `RETAIL` — розничная точка продаж (торговый зал).

            * `NOT_DEFINED` — неизвестный тип точки продажи. При определении
            типа произошла ошибка.
          type: string
          enum:
            - DEPOT
            - MIXED
            - RETAIL
            - NOT_DEFINED
        coords:
          description: >
            Координаты точки продаж.


            Формат: долгота, широта. Разделители: запятая и / или пробел.
            Например, `20.4522144, 54.7104264`.


            Если параметр не передан, координаты будут определены по значениям
            параметров, вложенных в `address`.
          type: string
        isMain:
          description: |
            Признак основной точки продаж.

            Возможные значения:

            * `false` — неосновная точка продаж.
            * `true` — основная точка продаж.
          type: boolean
        shopOutletCode:
          description: Идентификатор точки продаж, присвоенный магазином.
          type: string
        visibility:
          description: >
            Состояние точки продаж.


            Возможные значения:


            * `HIDDEN` — точка продаж выключена.

            * `VISIBLE` — точка продаж включена.

            * `UNKNOWN` — неизвестное состояние точки продажи. При определении
            состояния произошла ошибка.
          type: string
          enum:
            - HIDDEN
            - VISIBLE
            - UNKNOWN
        address:
          description: |
            Адрес точки продаж.
          type: object
          required:
            - regionId
          properties:
            regionId:
              description: "Идентификатор региона.\n\nИдентификатор можно получить c помощью запроса [GET\_v2/regions](../../reference/regions/searchRegionsByName.md).\n\n{% note alert \"Типы регионов при создании и редактировании точек продаж\" %}\n\nУказывайте только регионы типов `VILLAGE` (город), `CITY` (крупный город) и `REPUBLIC_AREA` (район субъекта федерации). Тип региона указан в выходных параметрах `type` запросов [GET\_v2/regions](../../reference/regions/searchRegionsByName.md) и [GET\_v2/regions/{regionId}](../../reference/regions/searchRegionsById.md).\n\n{% endnote %}\n"
              type: integer
              format: int64
            street:
              description: Улица.
              type: string
              maxLength: 512
            number:
              description: Номер дома.
              type: string
              maxLength: 256
            building:
              description: Номер строения.
              type: string
              maxLength: 16
            estate:
              description: Номер владения.
              type: string
              maxLength: 16
            block:
              description: Номер корпуса.
              type: string
              maxLength: 16
            additional:
              description: Дополнительная информация.
              type: string
            km:
              description: >-
                Порядковый номер километра дороги, на котором располагается
                точка продаж, если отсутствует улица.
              type: integer
              format: int32
            city:
              description: >
                {% note warning "Параметр устарел и будет отключен 19.10.2026."
                %}


                В ответах города и населенные пункты возвращаются в параметре
                `regionId`.


                {% endnote %}
              maxLength: 200
              type: string
              deprecated: true
              x-deprecation-config:
                shutdown-date: '2026-10-19'
                replacement-field: regionId
        phones:
          description: >
            Номера телефонов точки продаж.

            Передавайте номер в формате: `+<код страны>(<код
            города>)<номер>[#<добавочный>]`.


            Примеры:

            - `+7 (999) 999-99-99`

            - `+7 (999) 999-99-99#1234`
          type: array
          minItems: 1
          uniqueItems: true
          items:
            type: string
            minLength: 1
        workingSchedule:
          description: |
            Список режимов работы точки продаж.
          type: object
          required:
            - scheduleItems
          properties:
            workInHoliday:
              description: >
                Признак, работает ли точка продаж в дни государственных
                праздников.


                Возможные значения:


                * `false` — точка продаж не работает в дни государственных
                праздников.

                * `true` — точка продаж работает в дни государственных
                праздников.
              type: boolean
            scheduleItems:
              description: |
                Список расписаний работы точки продаж.
              type: array
              minItems: 1
              items:
                description: Расписание работы точки продаж.
                type: object
                required:
                  - startDay
                  - endDay
                  - startTime
                  - endTime
                properties:
                  startDay:
                    description: |
                      Точка продаж работает с указанного дня недели.

                      Возможные значения:

                      * `MONDAY` — понедельник.
                      * `TUESDAY` — вторник.
                      * `WEDNESDAY` — среда.
                      * `THURSDAY` — четверг.
                      * `FRIDAY` — пятница.
                      * `SATURDAY` — суббота.
                      * `SUNDAY` — воскресенье.
                    $ref: '#/$defs/DayOfWeekType'
                  endDay:
                    description: |
                      Точка продаж работает до указанного дня недели.

                      Возможные значения:

                      * `MONDAY` — понедельник.
                      * `TUESDAY` — вторник.
                      * `WEDNESDAY` — среда.
                      * `THURSDAY` — четверг.
                      * `FRIDAY` — пятница.
                      * `SATURDAY` — суббота.
                      * `SUNDAY` — воскресенье.
                    $ref: '#/$defs/DayOfWeekType'
                  startTime:
                    description: |
                      Точка продаж работает c указанного часа.

                      Формат: `ЧЧ:ММ`.
                    type: string
                    pattern: ^([0-1][0-9]|2[0-3]):[0-5][0-9]$
                    example: '09:59'
                  endTime:
                    description: |
                      Точка продаж работает до указанного часа.

                      Формат: `ЧЧ:ММ`.
                    type: string
                    pattern: ^([0-1][0-9]|2[0-3]):[0-5][0-9]$
                    example: '23:59'
        deliveryRules:
          description: |
            Информация об условиях доставки для данной точки продаж.

            Обязательный параметр, если параметр `type=DEPOT` или `type=MIXED`.
          type: array
          nullable: true
          minItems: 1
          items:
            description: Информация об условиях доставки для данной точки продаж.
            type: object
            properties:
              minDeliveryDays:
                description: >
                  Минимальный срок доставки товаров в точку продаж. Указан в
                  рабочих днях.


                  Минимальное значение: `0` — доставка в день заказа.


                  Максимальное значение: `60`.


                  Допустимые сроки доставки (разница между `minDeliveryDays` и
                  `maxDeliveryDays`) зависят от региона.


                  Для доставки по своему региону разница не должна превышать
                  двух дней. Например, если `minDeliveryDays` равно 1, то для
                  `maxDeliveryDays` допускаются значения от 1 до 3.


                  Для доставки в другие регионы:


                  * Если `minDeliveryDays` до 18 дней, разница не должна
                  превышать четырех дней. Например, если `minDeliveryDays` равно
                  10, то для `maxDeliveryDays` допускаются значения от 10 до 14.

                  * Если `minDeliveryDays` больше 18 дней, разница должна быть
                  не больше чем в два раза. Например, если `minDeliveryDays`
                  равно 21, то для `maxDeliveryDays` допускаются значения от 21
                  до 42.


                  Обязательный параметр, если `type="DEPOT"` или `type="MIXED"`.


                  Взаимоисключающий с параметром `unspecifiedDeliveryInterval`.
                type: integer
                format: int32
                minimum: 0
                maximum: 60
              maxDeliveryDays:
                description: >
                  Максимальный срок доставки товаров в точку продаж. Указан в
                  рабочих днях.


                  Минимальное значение: `0` — доставка в день заказа.


                  Максимальное значение: `60`.


                  Допустимые сроки доставки (разница между `minDeliveryDays` и
                  `maxDeliveryDays`) зависят от региона.


                  Для доставки по своему региону разница не должна превышать
                  двух дней. Например, если `minDeliveryDays` равно 1, то для
                  `maxDeliveryDays` допускаются значения от 1 до 3.


                  Для доставки в другие регионы:


                  * Если `minDeliveryDays` до 18 дней, разница не должна
                  превышать четырех дней. Например, если `minDeliveryDays` равно
                  10, то для `maxDeliveryDays` допускаются значения от 10 до 14.

                  * Если `minDeliveryDays` больше 18 дней, разница должна быть
                  не больше чем в два раза. Например, если `minDeliveryDays`
                  равно 21, то для `maxDeliveryDays` допускаются значения от 21
                  до 42.


                  Обязательный параметр, если `type="DEPOT"` или `type="MIXED"`.


                  Взаимоисключающий с параметром `unspecifiedDeliveryInterval`.
                type: integer
                format: int32
                minimum: 0
                maximum: 60
              deliveryServiceId:
                description: "Идентификатор службы доставки товаров в точку продаж.\n\nИнформацию о службе доставки можно получить с помощью запроса [GET\_delivery/services](../../reference/delivery-services/getDeliveryServices.md).\n"
                type: integer
                format: int64
                minimum: 1
              orderBefore:
                description: >
                  Час, до которого покупателю нужно сделать заказ, чтобы он был
                  доставлен в точку продаж в сроки от `minDeliveryDays` до
                  `maxDeliveryDays`.


                  Если покупатель оформит заказ после указанного часа, он будет
                  доставлен в сроки от `minDeliveryDays` + 1 рабочий день до
                  `maxDeliveryDays` + 1 рабочий день.


                  Значение по умолчанию: `24`.
                type: integer
                format: int32
                minimum: 0
                maximum: 24
              priceFreePickup:
                description: >-
                  Цена товара, начиная с которой действует бесплатный самовывоз
                  товара из точки продаж.
                type: number
              unspecifiedDeliveryInterval:
                description: >
                  Признак доставки товаров в точку продаж на заказ.


                  Признак выставлен, если:


                  * точный срок доставки в точку продаж заранее неизвестен
                  (например, если магазин собирает несколько заказов для
                  отправки в точку или населенный пункт);

                  * все товары изготавливаются или поставляются на заказ.


                  Возможные значения:

                  * `true` — товары доставляются в точку продаж на заказ.


                  Параметр указывается только со значением `true`.


                  Взаимоисключающий с параметрами `minDeliveryDays` и
                  `maxDeliveryDays`.
                type: boolean
        storagePeriod:
          description: >-
            Срок хранения заказа в собственном пункте выдачи заказов. Считается
            в днях.
          type: integer
          format: int64
  $defs:
    /home/sandbox/.ya/build/build_root/61u7/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/common/schemas.yaml#/DayOfWeekType:
      description: |
        День недели:

        * `MONDAY` — понедельник.
        * `TUESDAY` — вторник.
        * `WEDNESDAY` — среда.
        * `THURSDAY` — четверг.
        * `FRIDAY` — пятница.
        * `SATURDAY` — суббота.
        * `SUNDAY` — воскресенье.
      type: string
      enum:
        - MONDAY
        - TUESDAY
        - WEDNESDAY
        - THURSDAY
        - FRIDAY
        - SATURDAY
        - SUNDAY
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
path: v2/campaigns/{campaignId}/outlets
host: https://api.partner.market.yandex.ru

```

<!-- source: ru/_auto/method_scopes/createOutlet.md -->
**Метод доступен для модели [DBS](https://yandex.ru/dev/market/partner-api/doc/ru/overview/dbs.md).**

{% cut "**Если вы используете API-Key-токен, для вызова метода необходим один из доступов в списке**" %}

* settings-management — [Настройка магазинов](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/settings-management.md)
* all-methods — Полное управление кабинетом

{% endcut %}
<!-- endsource: ru/_auto/method_scopes/createOutlet.md -->

Создает точку продаж магазина на Маркете.

<!-- source: ru/_auto/method_limits/createOutlet.md -->
|<div style="text-align: left;">**⚙️ Лимит без подписки:** 35 000 запросов в час<br>**⭐️ [Лимит с подпиской Медиум](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 100 000 запросов в час</div>|
|-|
<!-- endsource: ru/_auto/method_limits/createOutlet.md -->


## Request

<div class="openapi__requests">

<div class="openapi__request__wrapper" style="--method: var(--dc-openapi-methods-post);margin-bottom: 12px">

<div class="openapi__request">

POST {.openapi__method}
```text translate=no
https://api.partner.market.yandex.ru/v2/campaigns/{campaignId}/outlets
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
  "name": "example",
  "type": "DEPOT",
  "coords": "example",
  "isMain": true,
  "shopOutletCode": "example",
  "visibility": "HIDDEN",
  "address": {
    "regionId": 0,
    "street": "example",
    "number": "example",
    "building": "example",
    "estate": "example",
    "block": "example",
    "additional": "example",
    "km": 0,
    "city": "example"
  },
  "phones": [
    "example"
  ],
  "workingSchedule": {
    "workInHoliday": true,
    "scheduleItems": [
      {
        "startDay": "MONDAY",
        "endDay": null,
        "startTime": "09:59",
        "endTime": "23:59"
      }
    ]
  },
  "deliveryRules": [
    {
      "minDeliveryDays": 0,
      "maxDeliveryDays": 0,
      "deliveryServiceId": 1,
      "orderBefore": 0,
      "priceFreePickup": 0.5,
      "unspecifiedDeliveryInterval": true
    }
  ],
  "storagePeriod": 0
}
```

{% endcut %}

**Type**: [OutletDTO](#entity-OutletDTO)

</div>

<div class="openapi-entity">

### OutletType {#entity-OutletType}

Тип точки продаж.

Возможные значения:

* `DEPOT` — пункт выдачи заказов.
* `MIXED` — смешанный тип точки продаж (торговый зал и пункт выдачи заказов).
* `RETAIL` — розничная точка продаж (торговый зал).
* `NOT_DEFINED` — неизвестный тип точки продажи. При определении типа произошла ошибка.


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `DEPOT`, `MIXED`, `RETAIL`, `NOT_DEFINED`

</div>

<div class="openapi-entity">

### OutletVisibilityType {#entity-OutletVisibilityType}

Состояние точки продаж.

Возможные значения:

* `HIDDEN` — точка продаж выключена.
* `VISIBLE` — точка продаж включена.
* `UNKNOWN` — неизвестное состояние точки продажи. При определении состояния произошла ошибка.


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `HIDDEN`, `VISIBLE`, `UNKNOWN`

</div>

<div class="openapi-entity">

### OutletAddressDTO {#entity-OutletAddressDTO}

Адрес точки продаж.


#|
|| **Name** | **Description** ||
||

_regionId_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: integer

Идентификатор региона.

Идентификатор можно получить c помощью запроса [GET v2/regions](https://yandex.ru/dev/market/partner-api/doc/ru/reference/regions/searchRegionsByName.md).

{% note alert "Типы регионов при создании и редактировании точек продаж" %}

Указывайте только регионы типов `VILLAGE` (город), `CITY` (крупный город) и `REPUBLIC_AREA` (район субъекта федерации). Тип региона указан в выходных параметрах `type` запросов [GET v2/regions](https://yandex.ru/dev/market/partner-api/doc/ru/reference/regions/searchRegionsByName.md) и [GET v2/regions/{regionId}](https://yandex.ru/dev/market/partner-api/doc/ru/reference/regions/searchRegionsById.md).

{% endnote %}

{.table-cell}
||
||

_additional_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: string

Дополнительная информация.

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
||

_block_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: string

Номер корпуса.

_Max length:_{.json-schema-reset .json-schema-assertion} `16`

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
||

_building_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: string

Номер строения.

_Max length:_{.json-schema-reset .json-schema-assertion} `16`

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
||

_city_{.json-schema-reset .json-schema-property .json-schema-deprecated}_[ ](*Deprecated)_{.openapi-deprecated .openapi-deprecated-compact}
{.table-cell}|
**Type**: string

{% note warning "Параметр устарел и будет отключен 19.10.2026." %}

В ответах города и населенные пункты возвращаются в параметре `regionId`.

{% endnote %}


_Max length:_{.json-schema-reset .json-schema-assertion} `200`

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
||

_estate_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: string

Номер владения.

_Max length:_{.json-schema-reset .json-schema-assertion} `16`

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
||

_km_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: integer

Порядковый номер километра дороги, на котором располагается точка продаж, если отсутствует улица.
{.table-cell}
||
||

_number_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: string

Номер дома.

_Max length:_{.json-schema-reset .json-schema-assertion} `256`

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
||

_street_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: string

Улица.

_Max length:_{.json-schema-reset .json-schema-assertion} `512`

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "regionId": 0,
  "street": "example",
  "number": "example",
  "building": "example",
  "estate": "example",
  "block": "example",
  "additional": "example",
  "km": 0,
  "city": "example"
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### DayOfWeekType {#entity-DayOfWeekType}

День недели:

* `MONDAY` — понедельник.
* `TUESDAY` — вторник.
* `WEDNESDAY` — среда.
* `THURSDAY` — четверг.
* `FRIDAY` — пятница.
* `SATURDAY` — суббота.
* `SUNDAY` — воскресенье.


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `MONDAY`, `TUESDAY`, `WEDNESDAY`, `THURSDAY`, `FRIDAY`, `SATURDAY`, `SUNDAY`

</div>

<div class="openapi-entity">

### OutletWorkingScheduleItemDTO {#entity-OutletWorkingScheduleItemDTO}

Расписание работы точки продаж.

#|
|| **Name** | **Description** ||
||

_endDay_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [DayOfWeekType](#entity-DayOfWeekType)

Точка продаж работает до указанного дня недели.

Возможные значения:

* `MONDAY` — понедельник.
* `TUESDAY` — вторник.
* `WEDNESDAY` — среда.
* `THURSDAY` — четверг.
* `FRIDAY` — пятница.
* `SATURDAY` — суббота.
* `SUNDAY` — воскресенье.


День недели:

* `MONDAY` — понедельник.
* `TUESDAY` — вторник.
* `WEDNESDAY` — среда.
* `THURSDAY` — четверг.
* `FRIDAY` — пятница.
* `SATURDAY` — суббота.
* `SUNDAY` — воскресенье.


_Enum:_{.json-schema-reset .json-schema-value} `MONDAY`, `TUESDAY`, `WEDNESDAY`, `THURSDAY`, `FRIDAY`, `SATURDAY`, `SUNDAY`
{.table-cell}
||
||

_endTime_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: string

Точка продаж работает до указанного часа.

Формат: `ЧЧ:ММ`.


_Pattern:_{.json-schema-reset .json-schema-assertion} `^([0-1][0-9]&#124;2[0-3]):[0-5][0-9]$`

_Example:_{.json-schema-reset .json-schema-example} `23:59`
{.table-cell}
||
||

_startDay_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [DayOfWeekType](#entity-DayOfWeekType)

Точка продаж работает с указанного дня недели.

Возможные значения:

* `MONDAY` — понедельник.
* `TUESDAY` — вторник.
* `WEDNESDAY` — среда.
* `THURSDAY` — четверг.
* `FRIDAY` — пятница.
* `SATURDAY` — суббота.
* `SUNDAY` — воскресенье.


День недели:

* `MONDAY` — понедельник.
* `TUESDAY` — вторник.
* `WEDNESDAY` — среда.
* `THURSDAY` — четверг.
* `FRIDAY` — пятница.
* `SATURDAY` — суббота.
* `SUNDAY` — воскресенье.


_Enum:_{.json-schema-reset .json-schema-value} `MONDAY`, `TUESDAY`, `WEDNESDAY`, `THURSDAY`, `FRIDAY`, `SATURDAY`, `SUNDAY`
{.table-cell}
||
||

_startTime_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: string

Точка продаж работает c указанного часа.

Формат: `ЧЧ:ММ`.


_Pattern:_{.json-schema-reset .json-schema-assertion} `^([0-1][0-9]&#124;2[0-3]):[0-5][0-9]$`

_Example:_{.json-schema-reset .json-schema-example} `09:59`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "startDay": "MONDAY",
  "endDay": null,
  "startTime": "09:59",
  "endTime": "23:59"
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### OutletWorkingScheduleDTO {#entity-OutletWorkingScheduleDTO}

Список режимов работы точки продаж.


#|
|| **Name** | **Description** ||
||

_scheduleItems_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [OutletWorkingScheduleItemDTO](#entity-OutletWorkingScheduleItemDTO)[]

Список расписаний работы точки продаж.


_Min items:_{.json-schema-reset .json-schema-assertion} `1`

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  {
    "startDay": "MONDAY",
    "endDay": null,
    "startTime": "09:59",
    "endTime": "23:59"
  }
]
```

{% endcut %}
{.table-cell}
||
||

_workInHoliday_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: boolean

Признак, работает ли точка продаж в дни государственных праздников.

Возможные значения:

* `false` — точка продаж не работает в дни государственных праздников.
* `true` — точка продаж работает в дни государственных праздников.

{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "workInHoliday": true,
  "scheduleItems": [
    {
      "startDay": "MONDAY",
      "endDay": null,
      "startTime": "09:59",
      "endTime": "23:59"
    }
  ]
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### OutletDeliveryRuleDTO {#entity-OutletDeliveryRuleDTO}

Информация об условиях доставки для данной точки продаж.

#|
|| **Name** | **Description** ||
||

_deliveryServiceId_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: integer

Идентификатор службы доставки товаров в точку продаж.

Информацию о службе доставки можно получить с помощью запроса [GET delivery/services](https://yandex.ru/dev/market/partner-api/doc/ru/reference/delivery-services/getDeliveryServices.md).


_Min value:_{.json-schema-reset .json-schema-assertion} `1`
{.table-cell}
||
||

_maxDeliveryDays_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: integer

Максимальный срок доставки товаров в точку продаж. Указан в рабочих днях.

Минимальное значение: `0` — доставка в день заказа.

Максимальное значение: `60`.

Допустимые сроки доставки (разница между `minDeliveryDays` и `maxDeliveryDays`) зависят от региона.

Для доставки по своему региону разница не должна превышать двух дней. Например, если `minDeliveryDays` равно 1, то для `maxDeliveryDays` допускаются значения от 1 до 3.

Для доставки в другие регионы:

* Если `minDeliveryDays` до 18 дней, разница не должна превышать четырех дней. Например, если `minDeliveryDays` равно 10, то для `maxDeliveryDays` допускаются значения от 10 до 14.
* Если `minDeliveryDays` больше 18 дней, разница должна быть не больше чем в два раза. Например, если `minDeliveryDays` равно 21, то для `maxDeliveryDays` допускаются значения от 21 до 42.

Обязательный параметр, если `type="DEPOT"` или `type="MIXED"`.

Взаимоисключающий с параметром `unspecifiedDeliveryInterval`.


_Min value:_{.json-schema-reset .json-schema-assertion} `0`

_Max value:_{.json-schema-reset .json-schema-assertion} `60`
{.table-cell}
||
||

_minDeliveryDays_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: integer

Минимальный срок доставки товаров в точку продаж. Указан в рабочих днях.

Минимальное значение: `0` — доставка в день заказа.

Максимальное значение: `60`.

Допустимые сроки доставки (разница между `minDeliveryDays` и `maxDeliveryDays`) зависят от региона.

Для доставки по своему региону разница не должна превышать двух дней. Например, если `minDeliveryDays` равно 1, то для `maxDeliveryDays` допускаются значения от 1 до 3.

Для доставки в другие регионы:

* Если `minDeliveryDays` до 18 дней, разница не должна превышать четырех дней. Например, если `minDeliveryDays` равно 10, то для `maxDeliveryDays` допускаются значения от 10 до 14.
* Если `minDeliveryDays` больше 18 дней, разница должна быть не больше чем в два раза. Например, если `minDeliveryDays` равно 21, то для `maxDeliveryDays` допускаются значения от 21 до 42.

Обязательный параметр, если `type="DEPOT"` или `type="MIXED"`.

Взаимоисключающий с параметром `unspecifiedDeliveryInterval`.


_Min value:_{.json-schema-reset .json-schema-assertion} `0`

_Max value:_{.json-schema-reset .json-schema-assertion} `60`
{.table-cell}
||
||

_orderBefore_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: integer

Час, до которого покупателю нужно сделать заказ, чтобы он был доставлен в точку продаж в сроки от `minDeliveryDays` до `maxDeliveryDays`.

Если покупатель оформит заказ после указанного часа, он будет доставлен в сроки от `minDeliveryDays` + 1 рабочий день до `maxDeliveryDays` + 1 рабочий день.

Значение по умолчанию: `24`.


_Min value:_{.json-schema-reset .json-schema-assertion} `0`

_Max value:_{.json-schema-reset .json-schema-assertion} `24`
{.table-cell}
||
||

_priceFreePickup_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: number

Цена товара, начиная с которой действует бесплатный самовывоз товара из точки продаж.
{.table-cell}
||
||

_unspecifiedDeliveryInterval_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: boolean

Признак доставки товаров в точку продаж на заказ.

Признак выставлен, если:

* точный срок доставки в точку продаж заранее неизвестен (например, если магазин собирает несколько заказов для отправки в точку или населенный пункт);
* все товары изготавливаются или поставляются на заказ.

Возможные значения:
* `true` — товары доставляются в точку продаж на заказ.

Параметр указывается только со значением `true`.

Взаимоисключающий с параметрами `minDeliveryDays` и `maxDeliveryDays`.

{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "minDeliveryDays": 0,
  "maxDeliveryDays": 0,
  "deliveryServiceId": 1,
  "orderBefore": 0,
  "priceFreePickup": 0.5,
  "unspecifiedDeliveryInterval": true
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### OutletDTO {#entity-OutletDTO}

Информация о точке продаж.

#|
|| **Name** | **Description** ||
||

_address_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [OutletAddressDTO](#entity-OutletAddressDTO)

Адрес точки продаж.


{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "regionId": 0,
  "street": "example",
  "number": "example",
  "building": "example",
  "estate": "example",
  "block": "example",
  "additional": "example",
  "km": 0,
  "city": "example"
}
```

{% endcut %}
{.table-cell}
||
||

_name_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: string

Название точки продаж.


_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
||

_phones_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: string[]

Номера телефонов точки продаж.
Передавайте номер в формате: `+<код страны>(<код города>)<номер>[#<добавочный>]`.

Примеры:
- `+7 (999) 999-99-99`
- `+7 (999) 999-99-99#1234`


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

_type_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [OutletType](#entity-OutletType)

Тип точки продаж.

Возможные значения:

* `DEPOT` — пункт выдачи заказов.
* `MIXED` — смешанный тип точки продаж (торговый зал и пункт выдачи заказов).
* `RETAIL` — розничная точка продаж (торговый зал).
* `NOT_DEFINED` — неизвестный тип точки продажи. При определении типа произошла ошибка.


_Enum:_{.json-schema-reset .json-schema-value} `DEPOT`, `MIXED`, `RETAIL`, `NOT_DEFINED`
{.table-cell}
||
||

_workingSchedule_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [OutletWorkingScheduleDTO](#entity-OutletWorkingScheduleDTO)

Список режимов работы точки продаж.


{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "workInHoliday": true,
  "scheduleItems": [
    {
      "startDay": "MONDAY",
      "endDay": null,
      "startTime": "09:59",
      "endTime": "23:59"
    }
  ]
}
```

{% endcut %}
{.table-cell}
||
||

_coords_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: string

Координаты точки продаж.

Формат: долгота, широта. Разделители: запятая и / или пробел. Например, `20.4522144, 54.7104264`.

Если параметр не передан, координаты будут определены по значениям параметров, вложенных в `address`.


_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
||

_deliveryRules_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [OutletDeliveryRuleDTO](#entity-OutletDeliveryRuleDTO)[] &#124; null

Информация об условиях доставки для данной точки продаж.

Обязательный параметр, если параметр `type=DEPOT` или `type=MIXED`.


_Min items:_{.json-schema-reset .json-schema-assertion} `1`

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  {
    "minDeliveryDays": 0,
    "maxDeliveryDays": 0,
    "deliveryServiceId": 1,
    "orderBefore": 0,
    "priceFreePickup": 0.5,
    "unspecifiedDeliveryInterval": true
  }
]
```

{% endcut %}
{.table-cell}
||
||

_isMain_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: boolean

Признак основной точки продаж.

Возможные значения:

* `false` — неосновная точка продаж.
* `true` — основная точка продаж.

{.table-cell}
||
||

_shopOutletCode_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: string

Идентификатор точки продаж, присвоенный магазином.

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
||

_storagePeriod_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: integer

Срок хранения заказа в собственном пункте выдачи заказов. Считается в днях.
{.table-cell}
||
||

_visibility_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [OutletVisibilityType](#entity-OutletVisibilityType)

Состояние точки продаж.

Возможные значения:

* `HIDDEN` — точка продаж выключена.
* `VISIBLE` — точка продаж включена.
* `UNKNOWN` — неизвестное состояние точки продажи. При определении состояния произошла ошибка.


_Enum:_{.json-schema-reset .json-schema-value} `HIDDEN`, `VISIBLE`, `UNKNOWN`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "name": "example",
  "type": "DEPOT",
  "coords": "example",
  "isMain": true,
  "shopOutletCode": "example",
  "visibility": "HIDDEN",
  "address": {
    "regionId": 0,
    "street": "example",
    "number": "example",
    "building": "example",
    "estate": "example",
    "block": "example",
    "additional": "example",
    "km": 0,
    "city": "example"
  },
  "phones": [
    "example"
  ],
  "workingSchedule": {
    "workInHoliday": true,
    "scheduleItems": [
      {
        "startDay": "MONDAY",
        "endDay": null,
        "startTime": "09:59",
        "endTime": "23:59"
      }
    ]
  },
  "deliveryRules": [
    {
      "minDeliveryDays": 0,
      "maxDeliveryDays": 0,
      "deliveryServiceId": 1,
      "orderBefore": 0,
      "priceFreePickup": 0.5,
      "unspecifiedDeliveryInterval": true
    }
  ],
  "storagePeriod": 0
}
```

{% endcut %}

</div>

## Responses

<div class="openapi__response__code__200">

## 200 OK

Информация о созданной точке продаж.

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "status": "OK",
  "result": {
    "id": 0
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
  **Type**: [OutletResponseDTO](#entity-OutletResponseDTO)

  Результат выполнения запроса.
  Выводится, если `status="OK"`.


  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "id": 0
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
      "id": 0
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

### OutletResponseDTO {#entity-OutletResponseDTO}

Результат выполнения запроса.
Выводится, если `status="OK"`.


#|
|| **Name** | **Description** ||
||

_id_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: integer

Идентификатор точки продаж, присвоенный Маркетом.
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "id": 0
}
```

{% endcut %}

</div>

</div>

<div class="openapi__response__code__400">

## 400 Bad Request

Запрос содержит неправильные данные. [Подробнее об ошибках при работе с точками продаж](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md#outlets)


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
<!-- endsource: ru/api/outlets/createOutlet.md -->

[*Deprecated]: No longer supported, please use an alternative and newer version.
