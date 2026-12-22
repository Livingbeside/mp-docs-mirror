---
title: Размерные сетки и обмеры для таблиц размеров
api: yandex-market
method: POST
path: /v2/businesses/{businessId}/size-tables/charts
operation_id: getContentSizeCharts
tags:
  - content
  - dbs
  - fby
  - fbs
  - express
  - laas
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: a4c4caedf8d3598c
---

# Размерные сетки и обмеры для таблиц размеров

`POST /v2/businesses/{businessId}/size-tables/charts`

{% include notitle [access](../../_auto/method_scopes/getContentSizeCharts.md) %}

Возвращает размерные сетки и обмеры, из которых можно составить таблицу размеров для указанной размерной
характеристики. Их идентификаторы передаются в `sizeChartId` ячеек в методах создания и обновления таблиц
размеров `POST v2/businesses/{businessId}/size-tables/create` и `POST v2/businesses/{businessId}/size-tables/update`.

В список входят:

* стандартные размерные сетки Маркета — значения в них выбираются из справочника `sizeValues`;
* размерные сетки, значения в которых задаются текстом;
* обмеры — значения в них тоже задаются текстом.

Брендовые размерные сетки в список не входят, и использовать их в своих таблицах нельзя: для них
возвращается ошибка `UNKNOWN_SIZE_CHART`.

Обязательные размерные сетки отмечены `required: true`. В таблице должна быть хотя бы одна из них,
а каждую обязательную сетку в таблице нужно заполнить во всех строках.

Для неизвестного идентификатора размерной характеристики возвращается ошибка `UNKNOWN_SIZE_PARAMETER`.

**Пошаговые инструкции**

* [Таблицы размеров](../../step-by-step/size-tables.md)

{% include notitle [limit](../../_auto/method_limits/getContentSizeCharts.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `businessId` | path | integer<int64> | да | Идентификатор кабинета. {% if audience == "partner" %} Чтобы его узнать, воспользуйтесь запросом [GET v2/campaigns](../../reference/campaigns/getCampaigns.md). ℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html) {% endif %} |

## Запрос

**Тело запроса** (`application/json`):

- `sizeParameterId` — integer<int64> **обязательный**. Идентификатор размерной характеристики.

## Ответы

**200** — Размерные сетки и обмеры размерной характеристики.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Размерные сетки и обмеры размерной характеристики.
  - `sizeParameterId` — integer<int64> **обязательный**. Идентификатор размерной характеристики из запроса.
  - `sizeCharts` — array[object] **обязательный**. Размерные сетки и обмеры, которые можно использовать в таблицах размеров: сначала сетки, затем обмеры.
    - `sizeChartId` — integer<int64> **обязательный**. Идентификатор размерной сетки или обмера. Передавайте его в `sizeChartId` ячейки таблицы.
    - `sizeChartName` — string **обязательный**. Название размерной сетки или обмера.
    - `columnType` — string (SIZE_CHART, MEASUREMENT) **обязательный**. Тип колонки таблицы размеров: * `SIZE_CHART` — размерная сетка, по которой определяется размер товара. * `MEASUREMENT` — обмер, например обхват груди или длина стопы. В определении размера товара не участвует.
    - `required` — boolean **обязательный**. Обязательная ли размерная сетка. В таблице должна быть хотя бы одна обязательная сетка, а каждую обязательную сетку в таблице нужно заполнить во всех строках. У обмеров всегда `false`.
    - `sizeValues` — array[object] **обязательный**. Справочник значений размерной сетки. Заполнен только у стандартных размерных сеток Маркета: в ячейке такой колонки передавайте значение из справочника. Если список пустой, значение задается текстом.
      - `sizeValueId` — integer<int64> **обязательный**. Идентификатор значения. Передавайте его в `sizeValueId` ячейки таблицы.
      - `sizeValue` — string **обязательный**. Текст значения.

**400** — Запрос содержит неправильные данные. [Подробнее об ошибке](../../concepts/error-codes.md#400) Коды ошибок: * `BAD_REQUEST` — запрос не соответствует описанию метода. * `UNKNOWN_SIZE_PARAMETER` — `sizeParameterId` не из списка допустимых значений.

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
