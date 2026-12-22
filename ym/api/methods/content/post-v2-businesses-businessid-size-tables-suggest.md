---
title: Подбор таблиц размеров
api: yandex-market
method: POST
path: /v2/businesses/{businessId}/size-tables/suggest
operation_id: suggestContentSizeTables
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
content_sha: 068a239fe6a292d0
---

# Подбор таблиц размеров

`POST /v2/businesses/{businessId}/size-tables/suggest`

{% include notitle [access](../../_auto/method_scopes/suggestContentSizeTables.md) %}

Возвращает таблицы размеров, подходящие для указанной категории, бренда и пола.

Тип `STANDARD` — таблицы, уже созданные Маркетом и автоматически подобранные под выбранные
вами категорию, бренд и пол. Тип `CUSTOM` — таблицы, которые вы создали сами: они подходят,
если у вас свой бренд, уникальная размерная линейка, товары маломерят или большемерят.

Сначала возвращаются созданные бизнесом, затем брендовые, затем стандартные таблицы;
внутри каждой группы — по убыванию идентификатора.

Результаты возвращаются постранично. Для навигации используйте параметры `pageToken` и `limit`.

**Пошаговые инструкции**

* [Подобрать готовую таблицу](../../step-by-step/size-tables.md#suggest)

{% include notitle [limit](../../_auto/method_limits/suggestContentSizeTables.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `businessId` | path | integer<int64> | да | Идентификатор кабинета. {% if audience == "partner" %} Чтобы его узнать, воспользуйтесь запросом [GET v2/campaigns](../../reference/campaigns/getCampaigns.md). ℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html) {% endif %} |
| `pageToken` | query | string | нет | Идентификатор страницы c результатами. Если параметр не указан, возвращается первая страница. Передавайте значение выходного параметра `nextPageToken`, полученное при последнем запросе. |
| `limit` | query | integer<int32> | нет | — |

## Запрос

**Тело запроса** (`application/json`):

- `categoryId` — integer<int32> **обязательный**. Идентификатор категории на Маркете. При изменении категории убедитесь, что характеристики товара и их значения в параметре `parameterValues` вы передаете для новой категории. Список категорий Маркета можно получить с помощью запроса [POST v2/categories/tree](../../reference/categories/getCategoriesTree.md).
- `vendorId` — integer<int64>. Идентификатор бренда: значение характеристики **Бренд** (`id: 7893318`). Чтобы его узнать, воспользуйтесь запросом [POST v2/category/{categoryId}/parameters](../../reference/content/getCategoryContentParameters.md) — идентификатор придет в `parameters[].values[].id`.
- `genderId` — integer<int64>. Идентификатор пола: значение характеристики **Пол** (`id: 14805991`). Чтобы его узнать, воспользуйтесь запросом [POST v2/category/{categoryId}/parameters](../../reference/content/getCategoryContentParameters.md) — идентификатор придет в `parameters[].values[].id`.

## Ответы

**200** — Подходящие таблицы размеров.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Подходящие таблицы размеров.
  - `sizeParameterId` — integer<int64>. Идентификатор размерной характеристики категории. Отсутствует, если у категории нет размерной характеристики — тогда и таблиц нет.
  - `sizeTables` — array[object] **обязательный**. Подходящие таблицы размеров: сначала созданные бизнесом, затем брендовые, затем стандартные; внутри каждой группы — по убыванию идентификатора.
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
