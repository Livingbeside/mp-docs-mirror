---
title: Рекомендованные ставки для заданных товаров
api: yandex-market
method: POST
path: /v2/businesses/{businessId}/bids/recommendations
operation_id: getBidsRecommendations
tags:
  - bids
  - dbs
  - fbs
  - fby
  - express
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: 40908f8edffe0458
---

# Рекомендованные ставки для заданных товаров

`POST /v2/businesses/{businessId}/bids/recommendations`

{% include notitle [access](../../_auto/method_scopes/getBidsRecommendations.md) %}

Возвращает рекомендованные ставки для заданных товаров, что обеспечивает вашим предложениям определенную долю показов, и дополнительные инструменты продвижения.

Для одного товара может возвращаться одна рекомендованная ставка или несколько. Во втором случае разные ставки предназначены для достижения разной доли показов и получения дополнительных инструментов продвижения.

Если товар только добавлен в каталог, но пока не продается, рекомендованной ставки для него не будет.

В одном запросе может быть максимум 1500 товаров.

**Пошаговые инструкции**

* [Как получить рекомендованные ставки](../../step-by-step/boost.md#recommendations)

{% include notitle [limit](../../_auto/method_limits/getBidsRecommendations.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `businessId` | path | integer<int64> | да | Идентификатор кабинета. {% if audience == "partner" %} Чтобы его узнать, воспользуйтесь запросом [GET v2/campaigns](../../reference/campaigns/getCampaigns.md). ℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html) {% endif %} |

## Запрос

**Тело запроса** (`application/json`):

- `skus` — array[string] **обязательный**. Список товаров, для которых нужно получить рекомендации по ставкам.

## Ответы

**200** — Рекомендованные ставки для заданных товаров.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Список товаров с рекомендованными ставками.
  - `recommendations` — array[object] **обязательный**. Список товаров с рекомендованными ставками.
    - `sku` — string **обязательный**. SKU товара, которому соответствует ставка из параметра `bid`.
    - `bid` — integer<int32> **обязательный**. Значение рекомендованной ставки для товара из параметра `sku`, от 50 до 9999. Указывается в процентах от стоимости товара и умножается на 100. Например, ставка 5% обозначается как 500. {% note tip "В ответе присутствует не пустой `bidRecommendations`" %} Не обращайте внимания на это поле. {% endnote %}
    - `bidRecommendations` — array[object]. Список рекомендованных ставок с соответствующими долями показов и доступными дополнительными инструментами продвижения. Чем больше ставка, тем большую долю показов она помогает получить и тем больше дополнительных инструментов продвижения доступно.
      - `bid` — integer<int32> **обязательный**. Значение рекомендованной ставки для товара из параметра `sku`, от 50 до 9999. Указывается в процентах от стоимости товара и умножается на 100. Например, ставка 5% обозначается как 500.
      - `showPercent` — integer<int64> **обязательный**. Доля показов.
      - `benefits` — array[string (BESTS, SPLIT_0_0_4, SPLIT_0_0_6, SPLIT_0_0_12, MARKET_SUBSIDY_1_4, MARKET_SUBSIDY_5_9, MARKET_SUBSIDY_10)]. Список доступных субсидий. Чтобы получить необходимый инструмент продвижения, установите ставку, которая будет рекомендована для этого инструмента или выше.
    - `priceRecommendations` — array[object]. {% note warning "Параметр устарел и будет отключен 12.10.2026." %}   {% endnote %} Рекомендованные цены.
      - `campaignId` — integer<int64> **обязательный**. Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями.
      - `price` — number **обязательный**. Рекомендованная цена товара. Чтобы продвижение хорошо работало, цена товара должна быть не выше этого значения. [Подробно о рекомендованных ценах](https://yandex.ru/support/marketplace/marketing/campaigns.html#prices)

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
