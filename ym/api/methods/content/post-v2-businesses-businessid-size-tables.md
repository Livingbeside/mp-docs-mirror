---
title: Таблицы размеров по идентификаторам
api: yandex-market
method: POST
path: /v2/businesses/{businessId}/size-tables
operation_id: getContentSizeTables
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
content_sha: ea9a22ca4bc70bcb
---

# Таблицы размеров по идентификаторам

`POST /v2/businesses/{businessId}/size-tables`

{% include notitle [access](../../_auto/method_scopes/getContentSizeTables.md) %}

Возвращает таблицы размеров по их идентификаторам. Идентификаторы возвращает метод
подбора таблиц размеров. Если `sizeTableIds` не передан, возвращает все таблицы размеров,
созданные бизнесом.

Сначала возвращаются созданные бизнесом, затем брендовые, затем стандартные таблицы;
внутри каждой группы — по убыванию идентификатора.

Результаты возвращаются постранично. Для навигации используйте параметры `pageToken` и `limit`.
В каждом следующем запросе передавайте тот же набор `sizeTableIds`, что и в первом:
`pageToken` привязан к нему, и с другим набором запрос будет отклонен. Порядок
идентификаторов значения не имеет.

Идентификаторы, по которым таблицу вернуть не удалось — такой таблицы нет или она
принадлежит другому бизнесу, — возвращаются в `notFoundSizeTableIds` на первой странице.

**Пошаговые инструкции**

* [Таблицы размеров](../../step-by-step/size-tables.md)

{% include notitle [limit](../../_auto/method_limits/getContentSizeTables.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `businessId` | path | integer<int64> | да | Идентификатор кабинета. {% if audience == "partner" %} Чтобы его узнать, воспользуйтесь запросом [GET v2/campaigns](../../reference/campaigns/getCampaigns.md). ℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html) {% endif %} |
| `pageToken` | query | string | нет | Идентификатор страницы c результатами. Если параметр не указан, возвращается первая страница. Передавайте значение выходного параметра `nextPageToken`, полученное при последнем запросе. |
| `limit` | query | integer<int32> | нет | — |

## Запрос

**Тело запроса** (`application/json`):

- `sizeTableIds` — array[integer<int64>]. Идентификаторы таблиц размеров. Если параметр не передан, возвращаются все таблицы, созданные бизнесом.

## Ответы

**200** — Таблицы размеров.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Таблицы размеров.
  - `sizeTables` — array[object] **обязательный**. Таблицы размеров: сначала созданные бизнесом, затем брендовые, затем стандартные; внутри каждой группы — по убыванию идентификатора.
    - `sizeTableId` — integer<int64> **обязательный**. Идентификатор таблицы размеров.
    - `sizeTableName` — string **обязательный**. Название таблицы размеров.
    - `sizeTableType` — string (CUSTOM, STANDARD) **обязательный**. Тип таблицы размеров: * `CUSTOM` — таблица, созданная бизнесом. * `STANDARD` — таблица Маркета: стандартная или подобранная под бренд.
    - `sizeParameterId` — integer<int64> **обязательный**. Идентификатор размерной характеристики, к которой относятся размеры из таблицы.
    - `editable` — boolean **обязательный**. Может ли бизнес редактировать таблицу: `true` — для таблиц, созданных бизнесом, `false` — для таблиц Маркета.
    - `key` — object. Условия подбора таблицы. Возвращаются, только если таблица подобрана по категории.
      - `categoryId` — integer<int64> **обязательный**. Идентификатор категории из запроса.
      - `vendorId` — integer<int64>. Идентификатор бренда на Маркете. Возвращается только для таблиц бренда.
      - `genderId` — integer<int64>. Идентификатор пола на Маркете.
    - `sizeCharts` — array[object] **обязательный**. Колонки таблицы: размерные сетки и обмеры. Колонки без значений не возвращаются.
      - `sizeChartId` — integer<int64> **обязательный**. Идентификатор размерной сетки или обмера. У сеток и обмеров общее пространство идентификаторов.
      - `sizeChartName` — string **обязательный**. Название размерной сетки или обмера.
      - `columnType` — string (SIZE_CHART, MEASUREMENT) **обязательный**. Тип колонки таблицы размеров: * `SIZE_CHART` — размерная сетка, по которой определяется размер товара. * `MEASUREMENT` — обмер, например обхват груди или длина стопы. В определении размера товара не участвует.
      - `sizes` — array[object] **обязательный**. Значения колонки в порядке строк таблицы. Пустые ячейки не возвращаются.
        - `sizeValueId` — integer<int64>. Идентификатор значения размера. Возвращается, только если у колонки есть справочник значений — это стандартные размерные сетки Маркета. В сетках, созданных бизнесом, брендовых сетках и обмерах значение задается только текстом.
        - `sizeValue` — string **обязательный**. Значение размера или обмера.
        - `rowIndex` — integer<int32> **обязательный**. Номер строки таблицы, начиная с 0. Значения с одинаковым `rowIndex` в разных колонках описывают один размер. Номера могут идти с пропусками, а порядок строк может не совпадать с порядком размеров. Собирайте строки по значению `rowIndex`, а не по позиции значения в `sizes`.
  - `notFoundSizeTableIds` — array[integer<int64>] **обязательный**. Идентификаторы из запроса, по которым таблицу вернуть не удалось: такой таблицы нет или она принадлежит другому бизнесу. Заполняется только на первой странице. На следующих страницах и в запросе без `sizeTableIds` список пустой.
  - `paging` — object **обязательный**. Идентификатор следующей страницы.
    - `nextPageToken` — string. Идентификатор следующей страницы результатов.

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
