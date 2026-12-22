---
title: Обновление таблиц размеров
api: yandex-market
method: POST
path: /v2/businesses/{businessId}/size-tables/update
operation_id: updateContentSizeTables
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
content_sha: bda5c419e7878f2a
---

# Обновление таблиц размеров

`POST /v2/businesses/{businessId}/size-tables/update`

{% include notitle [access](../../_auto/method_scopes/updateContentSizeTables.md) %}

Полностью заменяет названия и содержимое таблиц размеров, созданных бизнесом. За один запрос можно обновить
до 10 таблиц, в которых суммарно не больше 5000 ячеек. Если таблиц или ячеек больше, запрос отклоняется
с ошибкой `BAD_REQUEST` и ни одна таблица не обновляется.

{% note warning "Передавайте полное содержимое таблицы" %}

Все отсутствующие строки и колонки будут удалены.

{% endnote %}

Изменить можно только таблицы, созданные бизнесом, — у них в ответе метода
`POST v2/businesses/{businessId}/size-tables` указано `editable: true`. Если таблицы нет, для нее возвращается
ошибка `NOT_FOUND`, если это таблица Маркета (`sizeTableType: STANDARD`) — ошибка `FORBIDDEN`.

Размерную характеристику таблицы изменить нельзя: колонки и значения проверяются по характеристике, указанной
при создании таблицы. Размерные сетки и обмеры, которые можно использовать в таблице, их значения и обязательные
сетки возвращает метод `POST v2/businesses/{businessId}/size-tables/charts`.

Идентификаторы таблиц не должны повторяться в одном запросе. Если они повторяются, запрос отклоняется
с ошибкой `BAD_REQUEST` и ни одна таблица не обновляется.

{% cut "Как заполнить таблицу" %}

{% include notitle [size-tables-filling](../../_includes/common/size-tables-filling.md) %}

{% endcut %}

{% cut "Чем сохраненная таблица отличается от переданной" %}

{% include notitle [size-tables-saved-differences](../../_includes/common/size-tables-saved-differences.md) %}

Значения из ответа можно без изменений передать в этот метод: поля `columnType` и `rowIndex` в нем не учитываются.

{% endcut %}

{% note warning "Сохраняется содержимое из последнего запроса" %}

Версии таблицы не сравниваются. Если таблицу изменили в кабинете после того, как вы ее получили,
эти изменения будут перезаписаны без предупреждения. Ошибка `CONCURRENT_MODIFICATION` возвращается, только если
таблицу изменили во время обработки вашего запроса. В этом случае повторите запрос.

{% endnote %}

Новое содержимое таблицы применяется к привязанным к ней товарам автоматически через некоторое время.
Передавать товары повторно не нужно.

Если запрос завершился ошибкой с кодом 5xx, его можно повторить: таблицы заменятся тем же содержимым.

**Пошаговые инструкции**

* [Создать свою таблицу](../../step-by-step/size-tables.md#create)

{% include notitle [limit](../../_auto/method_limits/updateContentSizeTables.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `businessId` | path | integer<int64> | да | Идентификатор кабинета. {% if audience == "partner" %} Чтобы его узнать, воспользуйтесь запросом [GET v2/campaigns](../../reference/campaigns/getCampaigns.md). ℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html) {% endif %} |

## Запрос

**Тело запроса** (`application/json`):

- `sizeTables` — array[object] **обязательный**. Таблицы размеров с новым содержимым. Обрабатываются по порядку, каждая независимо от остальных. Идентификаторы таблиц не должны повторяться в одном запросе. Если идентификаторы повторяются, запрос не обрабатывается. Суммарно во всех таблицах — не больше 5000 ячеек. Если ячеек больше, запрос не обрабатывается.
  - `sizeTableId` — integer<int64> **обязательный**. Идентификатор таблицы размеров, созданной бизнесом.
  - `sizeTableName` — string **обязательный**. Новое название таблицы размеров. Пробелы в начале и в конце удаляются. Название из одних пробелов — ошибка `INVALID_REQUEST`.
  - `rows` — array[object] **обязательный**. Все строки таблицы: каждая описывает один размер. Строки и колонки, которых нет в запросе, удаляются. При сохранении порядок строк может измениться.
    - `values` — array[object] **обязательный**. Ячейки строки в любом порядке. Каждая размерная сетка или обмер — не больше одного раза в строке, иначе вернется ошибка `INVALID_REQUEST`. Ячейку без значения можно не передавать или передать с пустым `sizeValue`: она сохранится как «нет значения». В обязательной размерной сетке это ошибка `EMPTY_CELL`.
      - `sizeChartId` — integer<int64>. Идентификатор размерной сетки или обмера из ответа метода `POST v2/businesses/{businessId}/size-tables/charts`. У сеток и обмеров общее пространство идентификаторов. Обязателен, если не передан `sizeChartName`.
      - `sizeChartName` — string. Название размерной сетки или обмера из ответа метода `POST v2/businesses/{businessId}/size-tables/charts`. Сравнивается без учета регистра и пробелов в начале и в конце. Обязательно, если не передан `sizeChartId`.
      - `sizeValueId` — integer<int64>. Идентификатор значения из справочника размерной сетки. Справочник есть только у стандартных размерных сеток Маркета.
      - `sizeValue` — string. Значение размера или обмера. В колонках без справочника — не длиннее 20 символов.

## Ответы

**200** — Результаты обновления таблиц в порядке запроса. Если хотя бы одну таблицу не удалось обновить, поле `status` принимает значение `ERROR`. Остальные таблицы при этом обрабатываются и сохраняются.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Результаты сохранения таблиц размеров.
  - `results` — array[object] **обязательный**. Результаты по таблицам из запроса в том же порядке: `results[i]` относится к `sizeTables[i]`.
    - `sizeTableId` — integer<int64>. Идентификатор сохраненной таблицы размеров.
    - `sizeTableName` — string. Название сохраненной таблицы размеров.
    - `errors` — array[object]. Ошибки, из-за которых таблица не сохранена. Сначала проверяются структура таблицы, ее колонки и значения ячеек — ошибки `INVALID_REQUEST`, `UNKNOWN_SIZE_CHART` и `INVALID_SIZE_VALUE`. Если они есть, остальные проверки не выполняются, поэтому после исправления могут вернуться другие ошибки.
      - `code` — string (INVALID_REQUEST, UNKNOWN_SIZE_CHART, INVALID_SIZE_VALUE, EMPTY_TABLE, EMPTY_CELL, NONE_COLUMN, DUPLICATE_ROWS, DUPLICATE_SIZES, DUPLICATE_MEASURES, ABSENT_MANDATORY_SIZE_CHART, LIMIT_TABLES, NOT_FOUND…) **обязательный**. Код ошибки сохранения таблицы размеров: * `INVALID_REQUEST` — нарушена структура таблицы: название из одних пробелов, ячейка без `sizeChartId` и `sizeChartName` (`rowIndex`), повтор колонки в строке, ячейка без `sizeValueId` и `sizeValue` или ячейка, в которой `sizeChartName` не совпадает с названием колонки `sizeChartId` (`rowIndex`, `sizeChartId`). * `UNKNOWN_SIZE_CHART` — размерных сеток или обмеров из `sizeChartIds` нет среди доступных для размерной характеристики таблицы, а названиям из `sizeChartNames` не нашлось ровно одной такой колонки. * `INVALID_SIZE_VALUE` — значение не подходит колонке (`rowIndex`, `sizeChartId`). * `EMPTY_TABLE` — в таблице нет ни одной ячейки. Для запросов, которые соответствуют схеме, не возвращается. Если в колонке только «нет значения», возвращается `NONE_COLUMN`. * `EMPTY_CELL` — не заполнена ячейка обязательной размерной сетки (`rowIndex`, `sizeChartId`). * `NONE_COLUMN` — в колонках из `sizeChartIds` нет ни одного значения, кроме «нет значения». * `DUPLICATE_ROWS` — строки из `rowIndices` совпадают. * `DUPLICATE_SIZES` — значения повторяются в размерных сетках из `sizeChartIds`. Зависит от размерной характеристики: для одних характеристик ошибка возвращается при повторах в любой сетке, для других — только если повторы есть во всех сетках таблицы. * `DUPLICATE_MEASURES` — значения повторяются в обмерах из `sizeChartIds`. Зависит от размерной характеристики: для некоторых характеристик повторы в обмерах допускаются. * `ABSENT_MANDATORY_SIZE_CHART` — в таблице нет обязательной размерной сетки. * `LIMIT_TABLES` — у бизнеса уже максимальное количество таблиц. Только при создании. * `NOT_FOUND` — таблицы нет. Только при обновлении. * `FORBIDDEN` — это таблица Маркета (`sizeTableType: STANDARD`), ее нельзя изменить. Только при обновлении. * `CONCURRENT_MODIFICATION` — таблицу изменили во время обработки запроса. Повторите запрос. Только при обновлении. * `INTERNAL_ERROR` — внутренняя ошибка, таблица не сохранена.
      - `rowIndex` — integer<int32>. Номер строки с ошибкой в `rows` запроса, начиная с 0. Может не совпадать с `rowIndex` сохраненной таблицы.
      - `sizeChartId` — integer<int64>. Идентификатор размерной сетки или обмера, в колонке которого ошибка.
      - `sizeChartIds` — array[integer<int64>]. Идентификаторы размерных сеток и обмеров, в колонках которых ошибка.
      - `sizeChartNames` — array[string]. Названия колонок из `sizeChartName` запроса, которым не нашлось ровно одной размерной сетки или обмера.
      - `rowIndices` — array[integer<int32>]. Номера совпадающих строк в `rows` запроса, начиная с 0.

**400** — Запрос содержит неправильные данные, ни одна таблица не обновляется. [Подробнее об ошибке](../../concepts/error-codes.md#400) Код ошибки — `BAD_REQUEST`: запрос не соответствует описанию метода или идентификаторы таблиц повторяются.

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
