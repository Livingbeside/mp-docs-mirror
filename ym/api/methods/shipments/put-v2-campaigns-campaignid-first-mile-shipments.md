---
title: Получение информации о нескольких отгрузках
api: yandex-market
method: PUT
path: /v2/campaigns/{campaignId}/first-mile/shipments
operation_id: searchShipments
tags:
  - shipments
  - fbs
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: ee9e6693254438ef
---

# Получение информации о нескольких отгрузках

`PUT /v2/campaigns/{campaignId}/first-mile/shipments`

{% include notitle [access](../../_auto/method_scopes/searchShipments.md) %}

Возвращает информацию об отгрузках по заданным параметрам:

* дате;
* статусу;
* идентификаторам заказов.

Результаты возвращаются постранично.

{% include notitle [limit](../../_auto/method_limits/searchShipments.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `campaignId` | path | integer<int64> | да | Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями. |
| `pageToken` | query | string | нет | Идентификатор страницы c результатами. Если параметр не указан, возвращается первая страница. Передавайте значение выходного параметра `nextPageToken`, полученное при последнем запросе. |
| `limit` | query | integer<int32> | нет | — |

## Запрос

**Тело запроса** (`application/json`):

- `dateFrom` — string<date> **обязательный**. Начальная дата для фильтрации по дате отгрузки (включительно). Формат даты: `ДД-ММ-ГГГГ`.
- `dateTo` — string<date> **обязательный**. Конечная дата для фильтрации по дате отгрузки (включительно). Формат даты: `ДД-ММ-ГГГГ`.
- `statuses` — array[string (OUTBOUND_CREATED, OUTBOUND_READY_FOR_CONFIRMATION, OUTBOUND_CONFIRMED, OUTBOUND_SIGNED, FINISHED, ACCEPTED, ACCEPTED_WITH_DISCREPANCIES, ERROR)]. Список статусов отгрузок.
- `orderIds` — array[integer<int64>]. Список идентификаторов заказов из отгрузок.
- `cancelledOrders` — boolean. Возвращать ли отмененные заказы. Значение по умолчанию: `true`. Если возвращать отмененные заказы не нужно, передайте значение `false`. По умолчанию: `True`.

## Ответы

**200** — Найденные отгрузки.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Информация об отгрузках.
  - `shipments` — array[object] **обязательный**. Список с информацией об отгрузках.
    - `id` — integer<int64> **обязательный**. Идентификатор отгрузки.
    - `planIntervalFrom` — string<date-time> **обязательный**. Начало планового интервала отгрузки. Формат даты: ISO 8601 со смещением относительно UTC.
    - `planIntervalTo` — string<date-time> **обязательный**. Конец планового интервала отгрузки. Формат даты: ISO 8601 со смещением относительно UTC.
    - `shipmentType` — string (IMPORT, WITHDRAW). Способ отгрузки заказов.
    - `warehouse` — object. Данные о складе отправления.
      - `id` — integer<int64> **обязательный**. Идентификатор склада отправления.
      - `name` — string. Наименование склада отправления.
      - `address` — string. Адрес склада отправления.
    - `warehouseTo` — object. Данные о складе назначения.
      - `id` — integer<int64> **обязательный**. Идентификатор склада отправления.
      - `name` — string. Наименование склада отправления.
      - `address` — string. Адрес склада отправления.
    - `externalId` — string. Идентификатор отгрузки в вашей системе. Если вы еще не передавали идентификатор, вернется идентификатор из параметра `id`.
    - `deliveryService` — object. Служба доставки.
      - `id` — integer<int64>. Идентификатор службы доставки.
      - `name` — string. Название службы доставки.
    - `palletsCount` — object. Данные о палетах в отгрузке.
      - `planned` — integer<int32>. Количество палет, которое заявил продавец.
      - `fact` — integer<int32>. Количество палет, которое приняли в сортировочном центре.
    - `orderIds` — array[integer<int64>] **обязательный**. Идентификаторы заказов в отгрузке.
    - `draftCount` — integer<int32> **обязательный**. Количество заказов, которое Маркет запланировал к отгрузке.
    - `plannedCount` — integer<int32> **обязательный**. Количество заказов, которое Маркет подтвердил к отгрузке.
    - `factCount` — integer<int32> **обязательный**. Количество заказов, принятых в сортировочном центре или пункте приема.
    - `signature` — object **обязательный**. Информация о подписи акта приема-передачи.
      - `signed` — boolean **обязательный**. Подписан ли акт приема-передачи.
    - `status` — string (OUTBOUND_CREATED, OUTBOUND_READY_FOR_CONFIRMATION, OUTBOUND_CONFIRMED, OUTBOUND_SIGNED, FINISHED, ACCEPTED, ACCEPTED_WITH_DISCREPANCIES, ERROR). Статус отгрузки.
    - `statusDescription` — string. Описание статуса отгрузки.
    - `statusUpdateTime` — string<date-time>. Время последнего изменения статуса отгрузки Формат даты: ISO 8601 со смещением относительно UTC.
  - `paging` — object. Страницы с результатами поиска.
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
