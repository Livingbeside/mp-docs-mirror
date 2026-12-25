---
title: Создание, изменение и удаление ответа или комментария
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/reference/goods-questions/updateGoodsQuestionTextEntity.md"
fetched_at: "2026-12-25T02:42:04Z"
content_sha: 1ed10063bd22a87f
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/reference/goods-questions/updateGoodsQuestionTextEntity.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/reference/goods-questions/updateGoodsQuestionTextEntity.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/reference/goods-questions/updateGoodsQuestionTextEntity.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/reference/goods-questions/updateGoodsQuestionTextEntity.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22860552
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22860552

<!-- source: ru/api/goods-questions/updateGoodsQuestionTextEntity.md -->
<div class="openapi">

# Создание, изменение и удаление ответа или комментария

<!-- markdownlint-disable-file -->

```openapi-sandbox translate=no
presentation: drawer
pathParams:
  - description: "Идентификатор кабинета.\n\n{% if audience == \"partner\" %}\n\nЧтобы его узнать, воспользуйтесь запросом [GET\_v2/campaigns](../../reference/campaigns/getCampaigns.md).\n\nℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html)\n\n{% endif %}\n"
    name: businessId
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
    "entityId": {
      "id": 1,
      "type": "QUESTION"
    },
    "parentEntityId": null,
    "text": "example",
    "operationType": "UPDATE"
  }
schema:
  type: object
  required:
    - operationType
  description: |
    Запрос на создание, обновление или удаление вопроса, ответа или комментария.

    **Параметры для разных операций:**

    * `CREATE` — создание ответа или комментария:
      * Обязательно: `operationType`, `parentEntityId`, `text`.
      * `parentEntityId` — идентификатор родителя (для ответа — вопроса, для комментария — ответа).

    * `UPDATE` — обновление ответа или комментария:
      * Обязательно: `operationType`, `entityId`, `text`.
      * `entityId` — идентификатор ответа или комментария.

    * `DELETE` — удаление ответа или комментария:
      * Обязательно: `operationType`, `entityId`.
      * `text` не требуется.
  properties:
    entityId:
      description: |
        Идентификатор обновляемого или удаляемого ответа или комментария.

        Обязателен для операций `UPDATE` и `DELETE`.
      $ref: '#/$defs/TypedQuestionsTextEntityIdDTO'
    parentEntityId:
      description: >
        Идентификатор родительского вопроса или ответа.


        Обязателен для операции `CREATE`. Используется для создания ответа или
        комментария:

        * При создании ответа — указывайте идентификатор вопроса.

        * При создании комментария к ответу — указывайте идентификатор ответа.
      $ref: '#/$defs/TypedQuestionsTextEntityIdDTO'
    text:
      description: >
        Текст ответа или комментария.


        Обязателен для операций `CREATE` и `UPDATE`. Не требуется для операции
        `DELETE`.
      $ref: '#/$defs/QuestionsTextContent'
    operationType:
      description: |
        Операция над ответом или комментарием.
        * `UPDATE` — обновление.
        * `CREATE` — создание.
        * `DELETE` — удаление.
      type: string
      enum:
        - UPDATE
        - CREATE
        - DELETE
  $defs:
    /home/sandbox/.ya/build/build_root/61u7/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/goods-questions/api/updateGoodsQuestionTextEntity.yaml#/QuestionsTextEntityType:
      description: |
        Тип сущности:

        * `QUESTION` — вопрос о товаре.
        * `ANSWER` — ответ на вопрос.
        * `COMMENT` — комментарий к ответу.
      type: string
      enum:
        - QUESTION
        - ANSWER
        - COMMENT
    /home/sandbox/.ya/build/build_root/61u7/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/goods-questions/api/updateGoodsQuestionTextEntity.yaml#/TypedQuestionsTextEntityIdDTO:
      type: object
      description: |
        Идентификатор вопроса, ответа или комментария.
      required:
        - id
        - type
      properties:
        id:
          description: Идентификатор вопроса, ответа или комментария.
          type: integer
          format: int64
          minimum: 1
        type:
          description: Тип сущности (вопрос, ответ или комментарий).
          $ref: '#/$defs/QuestionsTextEntityType'
    /home/sandbox/.ya/build/build_root/61u7/00000c/market/mbi/docs/partner-api/docfiles/__docsbuild/.tmp_input/ru/openapi/partner-api-spec/goods-questions/schemas.yaml#/QuestionsTextContent:
      description: |
        Текстовое содержимое.
      type: string
      minLength: 1
      maxLength: 5000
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
path: v1/businesses/{businessId}/goods-questions/update
host: https://api.partner.market.yandex.ru

```

<!-- source: ru/_auto/method_scopes/updateGoodsQuestionTextEntity.md -->
**Метод доступен для моделей: [FBY, FBS, Экспресс и DBS](https://yandex.ru/dev/market/partner-api/doc/ru/overview/business.md).**

{% cut "**Если вы используете API-Key-токен, для вызова метода необходим один из доступов в списке**" %}

* communication — [Общение с покупателями](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/communication.md)
* all-methods — Полное управление кабинетом

{% endcut %}
<!-- endsource: ru/_auto/method_scopes/updateGoodsQuestionTextEntity.md -->

Создание, изменение и удаление ответа или комментария.

**Пошаговые инструкции**

* [Вопросы и ответы о товарах](https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/goods-questions.md)

<!-- source: ru/_auto/method_limits/updateGoodsQuestionTextEntity.md -->
|<div style="text-align: left;">**⚙️ Лимит без подписки:** 500 запросов в час<br>**⭐️ [Лимит с подпиской Медиум](https://yandex.ru/support/marketplace/ru/marketing/subscription):** 1 000 запросов в час</div>|
|-|
<!-- endsource: ru/_auto/method_limits/updateGoodsQuestionTextEntity.md -->


## Request

<div class="openapi__requests">

<div class="openapi__request__wrapper" style="--method: var(--dc-openapi-methods-post);margin-bottom: 12px">

<div class="openapi__request">

POST {.openapi__method}
```text translate=no
https://api.partner.market.yandex.ru/v1/businesses/{businessId}/goods-questions/update
```

</div>

</div>

</div>

### Path parameters

#|
|| **Name** | **Description** ||
||

_businessId_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: integer

Идентификатор кабинета.


Чтобы его узнать, воспользуйтесь запросом [GET v2/campaigns](https://yandex.ru/dev/market/partner-api/doc/ru/reference/campaigns/getCampaigns.md).

ℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html)



_Min value:_{.json-schema-reset .json-schema-assertion} `1`
{.table-cell}
||
|#{.json-schema-properties}

<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "entityId": {
    "id": 1,
    "type": "QUESTION"
  },
  "parentEntityId": null,
  "text": "example",
  "operationType": "UPDATE"
}
```

{% endcut %}

#|
|| **Name** | **Description** ||
||

_operationType_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [QuestionsTextEntityOperationType](#entity-QuestionsTextEntityOperationType)

Операция над ответом или комментарием.
* `UPDATE` — обновление.
* `CREATE` — создание.
* `DELETE` — удаление.


_Enum:_{.json-schema-reset .json-schema-value} `UPDATE`, `CREATE`, `DELETE`
{.table-cell}
||
||

_entityId_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [TypedQuestionsTextEntityIdDTO](#entity-TypedQuestionsTextEntityIdDTO)

Идентификатор обновляемого или удаляемого ответа или комментария.

Обязателен для операций `UPDATE` и `DELETE`.


Идентификатор вопроса, ответа или комментария.


{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "id": 1,
  "type": "QUESTION"
}
```

{% endcut %}
{.table-cell}
||
||

_parentEntityId_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [TypedQuestionsTextEntityIdDTO](#entity-TypedQuestionsTextEntityIdDTO)

Идентификатор родительского вопроса или ответа.

Обязателен для операции `CREATE`. Используется для создания ответа или комментария:
* При создании ответа — указывайте идентификатор вопроса.
* При создании комментария к ответу — указывайте идентификатор ответа.


Идентификатор вопроса, ответа или комментария.


{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "id": 1,
  "type": "QUESTION"
}
```

{% endcut %}
{.table-cell}
||
||

_text_{.json-schema-reset .json-schema-property}
{.table-cell}|
**Type**: [QuestionsTextContent](#entity-QuestionsTextContent)

Текст ответа или комментария.

Обязателен для операций `CREATE` и `UPDATE`. Не требуется для операции `DELETE`.


Текстовое содержимое.


_Min length:_{.json-schema-reset .json-schema-assertion} `1`

_Max length:_{.json-schema-reset .json-schema-assertion} `5000`

_Example:_{.json-schema-reset .json-schema-example} `example`
{.table-cell}
||
|#{.json-schema-properties}

</div>

<div class="openapi-entity">

### QuestionsTextEntityType {#entity-QuestionsTextEntityType}

Тип сущности:

* `QUESTION` — вопрос о товаре.
* `ANSWER` — ответ на вопрос.
* `COMMENT` — комментарий к ответу.


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `QUESTION`, `ANSWER`, `COMMENT`

</div>

<div class="openapi-entity">

### TypedQuestionsTextEntityIdDTO {#entity-TypedQuestionsTextEntityIdDTO}

Идентификатор вопроса, ответа или комментария.


#|
|| **Name** | **Description** ||
||

_id_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: integer

Идентификатор вопроса, ответа или комментария.

_Min value:_{.json-schema-reset .json-schema-assertion} `1`
{.table-cell}
||
||

_type_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [QuestionsTextEntityType](#entity-QuestionsTextEntityType)

Тип сущности (вопрос, ответ или комментарий).

Тип сущности:

* `QUESTION` — вопрос о товаре.
* `ANSWER` — ответ на вопрос.
* `COMMENT` — комментарий к ответу.


_Enum:_{.json-schema-reset .json-schema-value} `QUESTION`, `ANSWER`, `COMMENT`
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "id": 1,
  "type": "QUESTION"
}
```

{% endcut %}

</div>

<div class="openapi-entity">

### QuestionsTextContent {#entity-QuestionsTextContent}

Текстовое содержимое.


**Type**: string

_Min length:_{.json-schema-reset .json-schema-assertion} `1`

_Max length:_{.json-schema-reset .json-schema-assertion} `5000`

_Example:_{.json-schema-reset .json-schema-example} `example`

</div>

<div class="openapi-entity">

### QuestionsTextEntityOperationType {#entity-QuestionsTextEntityOperationType}

Операция над ответом или комментарием.
* `UPDATE` — обновление.
* `CREATE` — создание.
* `DELETE` — удаление.


**Type**: string

_Enum:_{.json-schema-reset .json-schema-value} `UPDATE`, `CREATE`, `DELETE`

</div>

## Responses

<div class="openapi__response__code__200">

## 200 OK

Информация о созданном ответе или комментарии.

Возвращается только при операции создания (`operationType` = `CREATE`). При обновлении и удалении возвращается пустой ответ.


<div class="openapi-entity">

### Body

{% cut "application/json" %}

```json translate=no
{
  "status": "OK",
  "result": {
    "entity": {
      "id": 1,
      "type": "QUESTION"
    }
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
  **Type**: [UpdateGoodsQuestionTextEntityDTO](#entity-UpdateGoodsQuestionTextEntityDTO)

  Информация о созданном ответе или комментария.

  Возвращается только для запроса создания.


  {% cut "**Example**" %}{.json-schema-example}

  ```json translate=no
  {
    "entity": {
      "id": 1,
      "type": "QUESTION"
    }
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
      "entity": {
        "id": 1,
        "type": "QUESTION"
      }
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

### UpdateGoodsQuestionTextEntityDTO {#entity-UpdateGoodsQuestionTextEntityDTO}

Информация о созданном ответе или комментария.

Возвращается только для запроса создания.


#|
|| **Name** | **Description** ||
||

_entity_{.json-schema-reset .json-schema-property .json-schema-required}
{.table-cell}|
**Type**: [TypedQuestionsTextEntityIdDTO](#entity-TypedQuestionsTextEntityIdDTO)

Идентификатор вопроса, ответа или комментария.


{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "id": 1,
  "type": "QUESTION"
}
```

{% endcut %}
{.table-cell}
||
|#{.json-schema-properties}

{% cut "**Example**" %}{.json-schema-example}

```json translate=no
{
  "entity": {
    "id": 1,
    "type": "QUESTION"
  }
}
```

{% endcut %}

</div>

</div>

<div class="openapi__response__code__400">

## 400 Bad Request

Запрос содержит неправильные данные. [Подробнее об ошибке](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/error-codes.md#questions)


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
<!-- endsource: ru/api/goods-questions/updateGoodsQuestionTextEntity.md -->



[*Deprecated]: No longer supported, please use an alternative and newer version.
