---
title: Калькулятор стоимости услуг
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/reference/tariffs/calculateTariffs.md"
fetched_at: "2026-12-30T02:44:38Z"
content_sha: 66ebbbad2ded7ff9
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/reference/tariffs/calculateTariffs.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/reference/tariffs/calculateTariffs.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/reference/tariffs/calculateTariffs.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/reference/tariffs/calculateTariffs.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22920087
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22920087

<!-- source: ru/api/tariffs/calculateTariffs.md -->
<div class="openapi">

# Калькулятор стоимости услуг

<!-- markdownlint-disable-file -->

```openapi-sandbox translate=no
presentation: drawer
pathParams: []
searchParams: []
headers: []
body: |-
  {
    "parameters": {
      "campaignId": 1,
      "sellingProgram": "FBY",
      "frequency": "DAILY",
      "paymentDelayWeeks": 0,
      "currency": "RUR"
    },
    "offers": [
      {
        "categoryId": 0,
        "price": 0,
        "length": 0,
        "width": 0,
        "height": 0,
        "weight": 0,
        "quantity": 1
      }
    ]
  }
schema:
  type: object
  required:
    - parameters
    - offers
  properties:
    parameters:
      description: Параметры для расчета стоимости услуг.
      $ref: '#/$defs/CalculateTariffsParametersDTO'
    offers:
      description: Товары, для которых нужно рассчитать стоимость услуг.
      type: array
      minItems: 1
      maxItems: 200
      items:
        description: Параметры товара, для которого нужно рассчитать стоимость услуг.
        type: object
        required:
          - categoryId
          - price
          - length
          - width
          - height
          - weight
        properties:
          categoryId:
            description: "Идентификатор категории товара на Маркете.\n\nДля расчета стоимости услуг необходимо указать идентификатор [листовой категории](*list-category) товара.\n\nЧтобы узнать идентификатор категории, к которой относится товар, воспользуйтесь запросом [POST\_v2/categories/tree](../../reference/categories/getCategoriesTree.md).\n"
            type: integer
            format: int64
            minimum: 0
            exclusiveMinimum: true
          price:
            description: Цена товара в валюте расчета.
            type: number
            minimum: 0
            exclusiveMinimum: true
          length:
            description: Длина товара в сантиметрах.
            type: number
            minimum: 0
            exclusiveMinimum: true
          width:
            description: Ширина товара в сантиметрах.
            type: number
            minimum: 0
            exclusiveMinimum: true
          height:
            description: Высота товара в сантиметрах.
            type: number
            minimum: 0
            exclusiveMinimum: true
          weight:
            description: Вес товара в килограммах.
            type: number
            minimum: 0
            exclusiveMinimum: true
          quantity:
            description: >-
              Квант продажи — количество единиц товара в одном товарном
              предложении.
            type: integer
            format: int32
            minimum: 1
            default: 1
  $defs:
    /home/sandbox/.ya/build/build_root/n4ui/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/common/schemas.yaml#/SellingProgramType:
      description: |
        Модель работы:

        * `FBY` — FBY.
        * `FBS` — FBS.
        * `DBS` — DBS.
        * `EXPRESS` — Экспресс.
        * `LAAS` — LaaS.
      type: string
      enum:
        - FBY
        - FBS
        - DBS
        - EXPRESS
        - LAAS
    /home/sandbox/.ya/build/build_root/n4ui/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/tariffs/api/calculateTariffs.yaml#/PaymentFrequencyType:
      description: >
        Для магазинов в России доступны только выплаты каждый день (`DAILY`) или
        раз в неделю (`WEEKLY`). Для еженедельных выплат укажите отсрочку в
        параметре `paymentDelayWeeks`.


        Если продаете товары из-за рубежа в Россию по модели `FBS` или `FBY`,
        укажите `WEEKLY` и отсрочку в 1, 2 или 4 недели.


        На Market Yandex Go в Узбекистане выплаты доступны без отсрочки. Кроме
        `DAILY` и `WEEKLY` можно выбрать выплаты раз в 2 недели (`BIWEEKLY`) или
        раз в месяц (`MONTHLY`).


        [Как график выплат влияет на стоимость перевода
        платежей](https://yandex.ru/support/marketplace/ru/introduction/rates/acquiring.html).
      type: string
      enum:
        - DAILY
        - WEEKLY
        - BIWEEKLY
        - MONTHLY
    /home/sandbox/.ya/build/build_root/n4ui/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/common/schemas.yaml#/CurrencyType:
      type: string
      description: |
        Коды валют:

        * `RUR` — российский рубль.
        * `UAH` — украинская гривна.
        * `BYR` — белорусский рубль.
        * `KZT` — казахстанский тенге.
        * `UZS` — узбекский сум.
      enum:
        - RUR
        - USD
        - EUR
        - UAH
        - AUD
        - GBP
        - BYR
        - BYN
        - DKK
        - ISK
        - KZT
        - CAD
        - CNY
        - NOK
        - XDR
        - SGD
        - TRY
        - SEK
        - CHF
        - JPY
        - AZN
        - ALL
        - DZD
        - AOA
        - ARS
        - AMD
        - AFN
        - BHD
        - BGN
        - BOB
        - BWP
        - BND
        - BRL
        - BIF
        - HUF
        - VEF
        - KPW
        - VND
        - GMD
        - GHS
        - GNF
        - HKD
        - GEL
        - AED
        - EGP
        - ZMK
        - ILS
        - INR
        - IDR
        - JOD
        - IQD
        - IRR
        - YER
        - QAR
        - KES
        - KGS
        - COP
        - CDF
        - CRC
        - KWD
        - CUP
        - LAK
        - LVL
        - SLL
        - LBP
        - LYD
        - SZL
        - LTL
        - MUR
        - MRO
        - MKD
        - MWK
        - MGA
        - MYR
        - MAD
        - MXN
        - MZN
        - MDL
        - MNT
        - NPR
        - NGN
        - NIO
        - NZD
        - OMR
        - PKR
        - PYG
        - PEN
        - PLN
        - KHR
        - SAR
        - RON
        - SCR
        - SYP
        - SKK
        - SOS
        - SDG
        - SRD
        - TJS
        - THB
        - TWD
        - BDT
        - TZS
        - TND
        - TMM
        - UGX
        - UZS
        - UYU
        - PHP
        - DJF
        - XAF
        - XOF
        - HRK
        - CZK
        - CLP
        - LKR
        - EEK
        - ETB
        - RSD
        - ZAR
        - KRW
        - NAD
        - TL
        - UE
    /home/sandbox/.ya/build/build_root/n4ui/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/tariffs/api/calculateTariffs.yaml#/CalculateTariffsParametersDTO:
      description: >-
        Параметры для расчета стоимости услуг. Обязательно необходимо указать
        параметр `campaignId` либо `sellingProgram`. Совместное использование
        параметров приведет к ошибке.
      type: object
      properties:
        campaignId:
          description: "Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия.\n\nЕго можно узнать с помощью запроса [GET\_v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**:\n\n* блок **Идентификатор кампании**;\n* вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**.\n\n⚠️ Не путайте его с:\n- идентификатором магазина, который отображается в личном кабинете продавца;\n- рекламными кампаниями.\n"
          type: integer
          format: int64
          minimum: 1
          x-campaign-id: true
        sellingProgram:
          description: >
            Модель работы.


            **Для продавцов Market Yandex Go** недоступны модели DBS и Экспресс.


            Обязательный параметр, если не указан параметр `campaignId`.
            Совместное использование параметров приведет к ошибке.
          $ref: '#/$defs/SellingProgramType'
        frequency:
          description: Частота выплат.
          $ref: '#/$defs/PaymentFrequencyType'
        paymentDelayWeeks:
          description: >
            Отсрочка выплат в неделях.


            Если передаете `paymentDelayWeeks`, обязательно укажите `frequency`.


            Для ежедневных выплат (`DAILY`) в России и для любого графика выплат
            на Market Yandex Go в Узбекистане передайте `0` или пропустите
            параметр.


            Для еженедельных выплат (`WEEKLY`) в России укажите `1`, `2` или
            `4`. Это правило действует и при продажах из-за рубежа в Россию по
            модели `FBS` или `FBY`.
          type: integer
          format: int32
          minimum: 0
          maximum: 4
        currency:
          description: >
            Валюта расчета. Указывайте только вместе с `sellingProgram`.


            По умолчанию стоимость услуг рассчитывается в российских рублях
            (`RUR`). Для расчета в узбекских сумах укажите `UZS`.
          $ref: '#/$defs/CurrencyType'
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
path: v2/tariffs/calculate
host: https://api.partner.market.yandex.ru

```

<!-- source: ru/_auto/method_scopes/calculateTariffs.md -->
**Метод доступен для моделей: [FBY](https://yandex.ru/dev/market/partner-api/doc/ru/overview/fby.md), [FBS](https://yandex.ru/dev/market/partner-api/doc/ru/overview/fbs.md), [Экспресс](https://yandex.ru/dev/market/partner-api/doc/ru/overview/express.md) и [DBS](https://yandex.ru/dev/market/partner-api/doc/ru/overview/dbs.md).**

{% cut "**Если вы используете API-Key-токен, для вызова метода необходим один из доступов в списке**" %}

* pricing — [Управление ценами](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/pricing.md)
* pricing:read-only — [Просмотр цен](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/pricing_read-only.md)
* finance-and-accounting — [Просмотр финансовой информации и отчётности](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/finance-and-accounting.md)
* all-methods — Полное управление кабинетом
* all-methods:read-only — Просмотр всех данных

{% endcut %}
<!-- endsource: ru/_auto/method_scopes/calculateTariffs.md -->

Рассчитывает примерную стоимость услуг Маркета для каждого товара. В ответе товары идут в том же порядке, что и в запросе.

Итоговая стоимость зависит от того, какие услуги Маркет оказал по заказу.

**Как выбрать параметры расчета**

Для своего магазина укажите идентификатор кампании в `campaignId`. Параметры `sellingProgram` и `currency` не передавайте. [Как узнать идентификатор кампании](https://yandex.ru/dev/market/partner-api/doc/ru/reference/campaigns/getCampaigns.md).

Используйте `campaignId`, если продаете товары из-за рубежа в Россию или хотите учесть сниженный тариф по подписке. [Как работает подписка для продавцов](https://yandex.ru/support/marketplace/ru/marketing/subscription).

Для расчета без привязки к магазину укажите модель работы в `sellingProgram` вместо `campaignId`. Для Market Yandex Go дополнительно передайте `UZS` в параметре `currency`.

**Как указать график выплат**

Стоимость перевода платежа покупателя (`PAYMENT_TRANSFER`) зависит от частоты выплат и отсрочки. Чтобы рассчитать стоимость для заданного графика, выберите его из таблицы и передайте значения в `parameters`. При расчете по `campaignId` пропустите `frequency` и `paymentDelayWeeks`, чтобы использовать график выплат по договору магазина.

| Продажи | Частота выплат (`frequency`) | Отсрочка в неделях (`paymentDelayWeeks`) |
| --- | --- | --- |
| В России | `DAILY` | `0` или пропустите параметр |
| В России | `WEEKLY` | `1`, `2` или `4` |
| Из-за рубежа в Россию по модели `FBS` или `FBY` | `WEEKLY` | `1`, `2` или `4` |
| В Узбекистане на Market Yandex Go | `DAILY`, `WEEKLY`, `BIWEEKLY` или `MONTHLY` | `0` или пропустите параметр |

Например, для еженедельных выплат с отсрочкой в 4 недели укажите `WEEKLY` в параметре `frequency` и `4` в `paymentDelayWeeks`.

Если запрос выполнен успешно (`200 OK`), но в списке `tariffs` нет `PAYMENT_TRANSFER`, проверьте, подходит ли график выплат для вашего магазина.

<!-- source: ru/_auto/method_limits/calculateTariffs.md -->
|<div style="text-align: left;">**⚙️ Лимит:** 100 запросов в минуту</div>|
|-|
<!-- endsource: ru/_auto/method_limits/calculateTariffs.md -->


## Request

<div class="openapi__requests">

<div class="openapi__request__wrapper" style="--method: var(--dc-openapi-methods-post);margin-bottom: 12px">

<div class="openapi__request">

POST {.openapi__method}
```text translate=no
https://api.partner.market.yandex.ru/v2/tariffs/calculate
```

</div>

</div>

</div>

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "parameters": {
    "campaignId": 1,
    "sellingProgram": "FBY",
    "frequency": "DAILY",
    "paymentDelayWeeks": 0,
    "currency": "RUR"
  },
  "offers": [
    {
      "categoryId": 0,
      "price": 0,
      "length": 0,
      "width": 0,
      "height": 0,
      "weight": 0,
      "quantity": 1
    }
  ]
}
```

{% endcut %}

#|
|| **Name** | **Description** ||
||

_offers_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [CalculateTariffsOfferDTO](#entity-CalculateTariffsOfferDTO)[]

Товары, для которых нужно рассчитать стоимость услуг.

_Min items:_{.json-schema-reset .json-schema-assertion} `1`

_Max items:_{.json-schema-reset .json-schema-assertion} `200`

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  {
    "categoryId": 0,
    "price": 0,
    "length": 0,
    "width": 0,
    "height": 0,
    "weight": 0,
    "quantity": 1
  }
]
```

{% endcut %}
{.table-cell}
||
||

_parameters_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [CalculateTariffsParametersDTO](#entity-CalculateTariffsParametersDTO)

Параметры для расчета стоимости услуг.

Параметры для расчета стоимости услуг. Обязательно необходимо указать параметр `campaignId` либо `sellingProgram`. Совместное использование параметров приведет к ошибке.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "campaignId": 1,
  "sellingProgram": "FBY",
  "frequency": "DAILY",
  "paymentDelayWeeks": 0,
  "currency": "RUR"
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

### SellingProgramType {#entity-SellingProgramType}

Модель работы:

* `FBY` — FBY.
* `FBS` — FBS.
* `DBS` — DBS.
* `EXPRESS` — Экспресс.
* `LAAS` — LaaS.


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `FBY`, `FBS`, `DBS`, `EXPRESS`, `LAAS`

</div>

<div class="openapi-entity">

### PaymentFrequencyType {#entity-PaymentFrequencyType}

Для магазинов в России доступны только выплаты каждый день (`DAILY`) или раз в неделю (`WEEKLY`). Для еженедельных выплат укажите отсрочку в параметре `paymentDelayWeeks`.

Если продаете товары из-за рубежа в Россию по модели `FBS` или `FBY`, укажите `WEEKLY` и отсрочку в 1, 2 или 4 недели.

На Market Yandex Go в Узбекистане выплаты доступны без отсрочки. Кроме `DAILY` и `WEEKLY` можно выбрать выплаты раз в 2 недели (`BIWEEKLY`) или раз в месяц (`MONTHLY`).

[Как график выплат влияет на стоимость перевода платежей](https://yandex.ru/support/marketplace/ru/introduction/rates/acquiring.html).


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `DAILY`, `WEEKLY`, `BIWEEKLY`, `MONTHLY`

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

### CalculateTariffsParametersDTO {#entity-CalculateTariffsParametersDTO}

Параметры для расчета стоимости услуг. Обязательно необходимо указать параметр `campaignId` либо `sellingProgram`. Совместное использование параметров приведет к ошибке.

#|
|| **Name** | **Description** ||
||

_campaignId_{.json-schema-reset .json-schema-property}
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

_currency_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [CurrencyType](#entity-CurrencyType)

Валюта расчета. Указывайте только вместе с `sellingProgram`.

По умолчанию стоимость услуг рассчитывается в российских рублях (`RUR`). Для расчета в узбекских сумах укажите `UZS`.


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

_frequency_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [PaymentFrequencyType](#entity-PaymentFrequencyType)

Частота выплат.

Для магазинов в России доступны только выплаты каждый день (`DAILY`) или раз в неделю (`WEEKLY`). Для еженедельных выплат укажите отсрочку в параметре `paymentDelayWeeks`.

Если продаете товары из-за рубежа в Россию по модели `FBS` или `FBY`, укажите `WEEKLY` и отсрочку в 1, 2 или 4 недели.

На Market Yandex Go в Узбекистане выплаты доступны без отсрочки. Кроме `DAILY` и `WEEKLY` можно выбрать выплаты раз в 2 недели (`BIWEEKLY`) или раз в месяц (`MONTHLY`).

[Как график выплат влияет на стоимость перевода платежей](https://yandex.ru/support/marketplace/ru/introduction/rates/acquiring.html).


_Enum:_{.json-schema-reset .json-schema-value} `DAILY`, `WEEKLY`, `BIWEEKLY`, `MONTHLY`
{.table-cell}
||
||

_paymentDelayWeeks_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: integer

Отсрочка выплат в неделях.

Если передаете `paymentDelayWeeks`, обязательно укажите `frequency`.

Для ежедневных выплат (`DAILY`) в России и для любого графика выплат на Market Yandex Go в Узбекистане передайте `0` или пропустите параметр.

Для еженедельных выплат (`WEEKLY`) в России укажите `1`, `2` или `4`. Это правило действует и при продажах из-за рубежа в Россию по модели `FBS` или `FBY`.


_Min value:_{.json-schema-reset .json-schema-assertion} `0`

_Max value:_{.json-schema-reset .json-schema-assertion} `4`
{.table-cell}
||
||

_sellingProgram_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [SellingProgramType](#entity-SellingProgramType)

Модель работы.

**Для продавцов Market Yandex Go** недоступны модели DBS и Экспресс.

Обязательный параметр, если не указан параметр `campaignId`. Совместное использование параметров приведет к ошибке.


Модель работы:

* `FBY` — FBY.
* `FBS` — FBS.
* `DBS` — DBS.
* `EXPRESS` — Экспресс.
* `LAAS` — LaaS.


_Enum:_{.json-schema-reset .json-schema-value} `FBY`, `FBS`, `DBS`, `EXPRESS`, `LAAS`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "campaignId": 1,
  "sellingProgram": "FBY",
  "frequency": "DAILY",
  "paymentDelayWeeks": 0,
  "currency": "RUR"
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### CalculateTariffsOfferDTO {#entity-CalculateTariffsOfferDTO}

Параметры товара, для которого нужно рассчитать стоимость услуг.

#|
|| **Name** | **Description** ||
||

_categoryId_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: integer

Идентификатор категории товара на Маркете.

Для расчета стоимости услуг необходимо указать идентификатор [листовой категории](*list-category) товара.

Чтобы узнать идентификатор категории, к которой относится товар, воспользуйтесь запросом [POST v2/categories/tree](https://yandex.ru/dev/market/partner-api/doc/ru/reference/categories/getCategoriesTree.md).


_Min value:_{.json-schema-reset .json-schema-assertion} `0`

_Exclusive min:_{.json-schema-reset .json-schema-assertion} `true`
{.table-cell}
||
||

_height_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: number

Высота товара в сантиметрах.

_Min value:_{.json-schema-reset .json-schema-assertion} `0`

_Exclusive min:_{.json-schema-reset .json-schema-assertion} `true`
{.table-cell}
||
||

_length_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: number

Длина товара в сантиметрах.

_Min value:_{.json-schema-reset .json-schema-assertion} `0`

_Exclusive min:_{.json-schema-reset .json-schema-assertion} `true`
{.table-cell}
||
||

_price_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: number

Цена товара в валюте расчета.

_Min value:_{.json-schema-reset .json-schema-assertion} `0`

_Exclusive min:_{.json-schema-reset .json-schema-assertion} `true`
{.table-cell}
||
||

_weight_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: number

Вес товара в килограммах.

_Min value:_{.json-schema-reset .json-schema-assertion} `0`

_Exclusive min:_{.json-schema-reset .json-schema-assertion} `true`
{.table-cell}
||
||

_width_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: number

Ширина товара в сантиметрах.

_Min value:_{.json-schema-reset .json-schema-assertion} `0`

_Exclusive min:_{.json-schema-reset .json-schema-assertion} `true`
{.table-cell}
||
||

_quantity_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: integer

Квант продажи — количество единиц товара в одном товарном предложении.

_Default:_{.json-schema-reset .json-schema-value} `1`

_Min value:_{.json-schema-reset .json-schema-assertion} `1`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "categoryId": 0,
  "price": 0,
  "length": 0,
  "width": 0,
  "height": 0,
  "weight": 0,
  "quantity": 1
}
```

{% endcut %}

</div>

## Responses

<div class="openapi__response__code__200">

## 200 OK

Стоимость услуг.

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "status": "OK",
  "result": {
    "offers": [
      {
        "offer": {},
        "tariffs": [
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
  **Type**: [CalculateTariffsResponseDTO](#entity-CalculateTariffsResponseDTO)

  Стоимость услуг.

  Расчет стоимости услуг.

  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "offers": [
      {
        "offer": {
          "categoryId": 0,
          "price": 0,
          "length": 0,
          "width": 0,
          "height": 0,
          "weight": 0,
          "quantity": 1
        },
        "tariffs": [
          {
            "type": "AGENCY_COMMISSION",
            "amount": 0.5,
            "currency": "RUR",
            "parameters": [
              null
            ]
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
      "offers": [
        {
          "offer": {
            "categoryId": 0,
            "price": 0,
            "length": 0,
            "width": 0,
            "height": 0,
            "weight": 0,
            "quantity": 1
          },
          "tariffs": [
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

### CalculatedTariffType {#entity-CalculatedTariffType}

Услуга Маркета:

* `AGENCY_COMMISSION` — прием платежа покупателя.

* `PAYMENT_TRANSFER` — перевод платежа покупателя.

* `FEE` — размещение товара на Маркете.

* `DELIVERY_TO_CUSTOMER` — доставка покупателю.

* `CROSSREGIONAL_DELIVERY` — доставка в федеральный округ, город или населенный пункт.

* `EXPRESS_DELIVERY` — экспресс-доставка покупателю.

* `SORTING` — обработка заказа.

* `ORDER_ASSEMBLY` — сборка и распределение заказов.

* `MIDDLE_MILE` — средняя миля.

* `ITEM_BOOKING` — бронирование товара.

Подробнее об услугах Маркета читайте [в Справке Маркета для продавцов](https://yandex.ru/support/marketplace/introduction/rates/index.html).


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `AGENCY_COMMISSION`, `PAYMENT_TRANSFER`, `FEE`, `DELIVERY_TO_CUSTOMER`, `CROSSREGIONAL_DELIVERY`, `EXPRESS_DELIVERY`, `SORTING`, `ORDER_ASSEMBLY`, `MIDDLE_MILE`, `ITEM_BOOKING`

</div>

<div class="openapi-entity">

### TariffParameterDTO {#entity-TariffParameterDTO}

Детали расчета конкретной услуги Маркета.

#|
|| **Name** | **Description** ||
||

_name_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: string

{% cut "Название параметра." %}

Параметр `name` может принимать следующие значения:

**Основные параметры:**
  - `value` — значение тарифа.
  - `billingUnit` — единицы измерения для товара.
  - `valueType` — тип значения тарифа: `absolute` (денежное значение) или `relative` (процент).
  - `priceDependence` — зависимость тарифа от цены товара.

**Параметры диапазонов цен товара:**
- `priceFrom` — минимальная цена товара, от которой применяется тариф.
- `priceTo` — максимальная цена товара, до которой применяется тариф.

**Параметры ограничений значения тарифа:**
- `minValue` — минимальное значение тарифа.
- `maxValue` — максимальное значение тарифа.

**Параметры диапазонов дней:**
- `dayFrom` — день, с которого начинает действовать тариф (для хранения).
- `dayTo` — день, на который тариф прекращает действие (для хранения).

**Параметры маршрута транзитной поставки:**
- `xdocFrom` — начальная точка маршрута.
- `xdocTo` — конечная точка маршрута.

**Параметры частоты:**
- `frequency` — частота выплат.
- `paymentDelayWeeks` — отсрочка выплат при еженедельном графике — сколько недель назад были доставлены заказы, за которые приходит выплата.

**Параметры складов и логистики:**
- `transitWarehouseType` — тип места привоза товаров продавцом.
- `orderCargoType` — тип груза заказа.

**Параметры оборачиваемости:**
- `turnoverFrom` — нижняя граница диапазона оборачиваемости, начиная с которой применяется тариф.
- `turnoverTo` — верхняя граница диапазона оборачиваемости, исключая которую применяется тариф.

**Параметры рейтинга:**
- `ratingLowerBound` — нижняя граница диапазона рейтинга, по которому применяется тариф.
- `ratingUpperBound` — верхняя граница диапазона рейтинга, по которому применяется тариф.

**Параметры количества заказов:**
- `fromOrders` — количество заказов, начиная с которого применяется тариф (включительно).
- `toOrders` — количество заказов, до которого применяется тариф (не включительно).

**Параметры доставки из-за рубежа:**
- `shippingPrice` — стоимость отправления при доставке из-за рубежа.
- `totalSurchargeForWeight` — сумма наценки за вес отправления при доставке из-за рубежа.

{% note info "Не все параметры возвращаются для каждого тарифа." %}

Набор параметров зависит от типа услуги и условий применения тарифа.

{% endnote %}

{% endcut %}


_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
||

_value_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: string

Значение параметра.

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "name": "example",
  "value": "example"
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### CalculatedTariffDTO {#entity-CalculatedTariffDTO}

Информация об услугах Маркета.

#|
|| **Name** | **Description** ||
||

_parameters_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [TariffParameterDTO](#entity-TariffParameterDTO)[]

Параметры расчета тарифа.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  {
    "name": "example",
    "value": "example"
  }
]
```

{% endcut %}
{.table-cell}
||
||

_type_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [CalculatedTariffType](#entity-CalculatedTariffType)

Услуга Маркета.

Услуга Маркета:

* `AGENCY_COMMISSION` — прием платежа покупателя.

* `PAYMENT_TRANSFER` — перевод платежа покупателя.

* `FEE` — размещение товара на Маркете.

* `DELIVERY_TO_CUSTOMER` — доставка покупателю.

* `CROSSREGIONAL_DELIVERY` — доставка в федеральный округ, город или населенный пункт.

* `EXPRESS_DELIVERY` — экспресс-доставка покупателю.

* `SORTING` — обработка заказа.

* `ORDER_ASSEMBLY` — сборка и распределение заказов.

* `MIDDLE_MILE` — средняя миля.

* `ITEM_BOOKING` — бронирование товара.

Подробнее об услугах Маркета читайте [в Справке Маркета для продавцов](https://yandex.ru/support/marketplace/introduction/rates/index.html).


_Enum:_{.json-schema-reset .json-schema-value} `AGENCY_COMMISSION`, `PAYMENT_TRANSFER`, `FEE`, `DELIVERY_TO_CUSTOMER`, `CROSSREGIONAL_DELIVERY`, `EXPRESS_DELIVERY`, `SORTING`, `ORDER_ASSEMBLY`, `MIDDLE_MILE`, `ITEM_BOOKING`
{.table-cell}
||
||

_amount_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: number

Стоимость услуги. Валюта указана в `currency`.
{.table-cell}
||
||

_currency_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [CurrencyType](#entity-CurrencyType)

Валюта, в которой рассчитывается услуга.

Коды валют:

* `RUR` — российский рубль.
* `UAH` — украинская гривна.
* `BYR` — белорусский рубль.
* `KZT` — казахстанский тенге.
* `UZS` — узбекский сум.


_Enum:_{.json-schema-reset .json-schema-value} `RUR`, `USD`, `EUR`, `UAH`, `AUD`, `GBP`, `BYR`, `BYN`, `DKK`, `ISK`, `KZT`, `CAD`, `CNY`, `NOK`, `XDR`, `SGD`, `TRY`, `SEK`, `CHF`, `JPY`, `AZN`, `ALL`, `DZD`, `AOA`, `ARS`, `AMD`, `AFN`, `BHD`, `BGN`, `BOB`, `BWP`, `BND`, `BRL`, `BIF`, `HUF`, `VEF`, `KPW`, `VND`, `GMD`, `GHS`, `GNF`, `HKD`, `GEL`, `AED`, `EGP`, `ZMK`, `ILS`, `INR`, `IDR`, `JOD`, `IQD`, `IRR`, `YER`, `QAR`, `KES`, `KGS`, `COP`, `CDF`, `CRC`, `KWD`, `CUP`, `LAK`, `LVL`, `SLL`, `LBP`, `LYD`, `SZL`, `LTL`, `MUR`, `MRO`, `MKD`, `MWK`, `MGA`, `MYR`, `MAD`, `MXN`, `MZN`, `MDL`, `MNT`, `NPR`, `NGN`, `NIO`, `NZD`, `OMR`, `PKR`, `PYG`, `PEN`, `PLN`, `KHR`, `SAR`, `RON`, `SCR`, `SYP`, `SKK`, `SOS`, `SDG`, `SRD`, `TJS`, `THB`, `TWD`, `BDT`, `TZS`, `TND`, `TMM`, `UGX`, `UZS`, `UYU`, `PHP`, `DJF`, `XAF`, `XOF`, `HRK`, `CZK`, `CLP`, `LKR`, `EEK`, `ETB`, `RSD`, `ZAR`, `KRW`, `NAD`, `TL`, `UE`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "type": "AGENCY_COMMISSION",
  "amount": 0.5,
  "currency": "RUR",
  "parameters": [
    {
      "name": "example",
      "value": "example"
    }
  ]
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### CalculateTariffsOfferInfoDTO {#entity-CalculateTariffsOfferInfoDTO}

Стоимость услуг.

#|
|| **Name** | **Description** ||
||

_offer_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [CalculateTariffsOfferDTO](#entity-CalculateTariffsOfferDTO)

Информация о товаре, которую вы передали в запросе для расчета стоимости услуг.

Параметры товара, для которого нужно рассчитать стоимость услуг.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "categoryId": 0,
  "price": 0,
  "length": 0,
  "width": 0,
  "height": 0,
  "weight": 0,
  "quantity": 1
}
```

{% endcut %}
{.table-cell}
||
||

_tariffs_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [CalculatedTariffDTO](#entity-CalculatedTariffDTO)[]

Список услуг и их стоимость.

По некоторым услугам могут возвращаться несколько разных стоимостей. Например, в модели FBS стоимость услуги `SORTING` (обработка заказа) зависит от способа отгрузки и количества заказов в отгрузке. Подробнее о тарифах на услуги читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/introduction/rates/models/).


{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  {
    "type": "AGENCY_COMMISSION",
    "amount": 0.5,
    "currency": "RUR",
    "parameters": [
      {
        "name": "example",
        "value": "example"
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
  "offer": {
    "categoryId": 0,
    "price": 0,
    "length": 0,
    "width": 0,
    "height": 0,
    "weight": 0,
    "quantity": 1
  },
  "tariffs": [
    {
      "type": "AGENCY_COMMISSION",
      "amount": 0.5,
      "currency": "RUR",
      "parameters": [
        {
          "name": "example",
          "value": "example"
        }
      ]
    }
  ]
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### CalculateTariffsResponseDTO {#entity-CalculateTariffsResponseDTO}

Расчет стоимости услуг.

#|
|| **Name** | **Description** ||
||

_offers_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [CalculateTariffsOfferInfoDTO](#entity-CalculateTariffsOfferInfoDTO)[]

Стоимость услуг.

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
[
  {
    "offer": {
      "categoryId": 0,
      "price": 0,
      "length": 0,
      "width": 0,
      "height": 0,
      "weight": 0,
      "quantity": 1
    },
    "tariffs": [
      {
        "type": "AGENCY_COMMISSION",
        "amount": 0.5,
        "currency": "RUR",
        "parameters": [
          {}
        ]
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
  "offers": [
    {
      "offer": {
        "categoryId": 0,
        "price": 0,
        "length": 0,
        "width": 0,
        "height": 0,
        "weight": 0,
        "quantity": 1
      },
      "tariffs": [
        {
          "type": "AGENCY_COMMISSION",
          "amount": 0.5,
          "currency": "RUR",
          "parameters": [
            null
          ]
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

Запрос содержит неправильные данные. [Подробнее об ошибках при работе с тарифами](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md#tariffs)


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
<!-- endsource: ru/api/tariffs/calculateTariffs.md -->

[*list-category]:
Категория, у которой нет дочерних.

[*Deprecated]: No longer supported, please use an alternative and newer version.
