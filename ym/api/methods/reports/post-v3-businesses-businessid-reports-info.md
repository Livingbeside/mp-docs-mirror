---
title: Получение информации об отчетах и документах кабинета
api: yandex-market
method: POST
path: /v3/businesses/{businessId}/reports/info
operation_id: getBusinessReportInfo
tags:
  - reports
  - fby
  - dbs
  - fbs
  - express
  - laas
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: 03eae6e2721df0fa
---

# Получение информации об отчетах и документах кабинета

`POST /v3/businesses/{businessId}/reports/info`

{% include notitle [access](../../_auto/method_scopes/getBusinessReportInfo.md) %}

Возвращает статус генерации каждого запрошенного отчета или документа и ссылку для скачивания, если она доступна.

Для каждого уникального идентификатора вы получите либо результат генерации, либо ошибку. Порядок элементов в ответе может отличаться от порядка запроса.

Сначала запустите генерацию отчета или документа.

{% include notitle [examples](../../_includes/common/get-business-report-info-example.md) %}

[Как заказать отчет или документ](../../step-by-step/reports.md#generate)

{% include notitle [limit](../../_auto/method_limits/getBusinessReportInfo.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `businessId` | path | integer<int64> | да | Идентификатор кабинета. {% if audience == "partner" %} Чтобы его узнать, воспользуйтесь запросом [GET v2/campaigns](../../reference/campaigns/getCampaigns.md). ℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html) {% endif %} |
| `sourceType` | query | string (SELLER, ADVERTISER) | нет | Признак типа кабинета, от имени которого вызывается метод: {% if audience == "partner" %} - `SELLER` — продавец. {% endif %} - `ADVERTISER` — рекламодатель. {% if audience == "advertiser" %} {% note info "Обязательно указывайте sourceType=ADVERTISER в каждом запросе." %}   {% endnote %} {% endif %} |

## Запрос

**Тело запроса** (`application/json`):

- `reportIds` — array[string] **обязательный**. Уникальные идентификаторы отчетов и документов.

## Ответы

**200** — Результаты получения информации об отчетах и документах. {% note tip "Ошибка генерации или отсутствие данных" %} Если `result.reports[].report.status` равен `FAILED` или `result.reports[].report.subStatus` равен `NO_DATA`, проверьте запрос на генерацию. Например, проверьте идентификатор магазина, период или номер платежного поручения. {% endnote %} {% note tip "Отчет или документ не найден" %} Если вы получили ошибку `NOT_FOUND`, проверьте, что передали идентификатор, полученный при запуске генерации отчета или документа. Убедитесь, что отчет или документ относится к кабинету, указанному в запросе. {% endnote %}

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object **обязательный**. Результаты получения информации об отчетах и документах.
  - `reports` — array[object] **обязательный**. По одному элементу на каждый уникальный идентификатор из запроса. Порядок произвольный.
    - `reportId` — string **обязательный**. Идентификатор отчета или документа, полученный после запуска генерации.
    - `report` — object. Статус генерации и ссылка на готовый отчет или документ.
      - `status` — string (PENDING, PROCESSING, FAILED, DONE) **обязательный**. Статус генерации: * `PENDING` — ожидает генерации. * `PROCESSING` — генерируется. * `FAILED` — во время генерации произошла ошибка. * `DONE` — генерация завершена.
      - `subStatus` — string (NO_DATA, TOO_LARGE, RESOURCE_NOT_FOUND). Подстатус генерации: * `NO_DATA` — для такого отчета или документа нет данных. * `TOO_LARGE` — отчет или документ превысил допустимый размер — укажите меньший период времени или уточните условия запроса. * `RESOURCE_NOT_FOUND` — для такого отчета или документа не удалось найти часть сущностей.
      - `generationRequestedAt` — string<date-time> **обязательный**. Дата и время запроса на генерацию.
      - `generationFinishedAt` — string<date-time>. Дата и время завершения генерации.
      - `file` — string. Ссылка на готовый отчет или документ. Поле может отсутствовать, даже если генерация завершена со статусом `DONE`. {% note warning "Срок действия ссылки" %} Ссылка актуальна **60 минут** с момента получения ответа. При каждом запросе информации о готовом отчете или документе генерируется новая ссылка, срок действия которой ограничен. **Рекомендация для интеграций:** сразу после получения ссылки скачайте отчет и сохраните его у себя. Не сохраняйте ссылку для последующего использования — она станет недействительной после истечения срока действия. {% endnote %}
      - `estimatedGenerationTime` — integer<int64>. Ожидаемая продолжительность генерации в миллисекундах.
    - `error` — object. Общий формат типизированной ошибки.
      - `code` — string (INVALID_FEED_ID, INVALID_WAREHOUSE_ID, GROUPED_WAREHOUSE, DUPLICATE_OFFER, DUPLICATE_OFFER_ID, INVALID_TTL, INVALID_COMMENT, LIMIT_EXCEEDED, METHOD_FAILURE, NON_POSITIVE_LIMIT, REQUEST_LIMIT_EXCEEDED, INVALID_OFFER_ID…) **обязательный**. Код ошибки.
      - `message` — string. Описание ошибки.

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
