---
title: Получить статусы обработки ЭТрН поставок
api: wb-orders-fbs
method: POST
path: /api/marketplace/v3/fbs/supplies/waybill/status
operation_id: postV3FbsSuppliesWaybillStatus
tags:
  - fbsSupplies
spec_version: order
source: "https://dev.wildberries.ru/docs/openapi/orders-fbs"
deprecated: false
content_sha: 090962ef50e3dbc1
---

# Получить статусы обработки ЭТрН поставок

`POST /api/marketplace/v3/fbs/supplies/waybill/status`

Описание метода

Метод возвращает статусы обработки ЭТрН — электронной транспортной накладной. Чтобы использовать метод, установите [ID ЭТрН поставки](./orders-fbs#tag/fbsSupplies/operation/patchV3FbsSuppliesWaybill).

В запросе можно указать максимум 100 поставок. Результат обработки возвращается для каждой поставки отдельно.

Доступно только для продавцов из РФ.

Лимит запросов на один профиль продавца для методов сборочных заданий, поставок, пропусков и настроек автовозврата FBS:

| Период | Лимит | Интервал | Всплеск |
| --- | --- | --- | --- |
| 1 мин | 300 запросов | 200 мс | 20 запросов |

Один запрос с кодами ответов 4XX учитывается как 10 запросов.

В песочнице — максимум 1 запрос в секунду суммарно для всех методов Маркетплейса.

## Запрос

**Тело запроса** (`application/json`):

- `supplyIds` — array[string] **обязательный**. ID поставок

## Ответы

**200** — Успешно

- `results` — array[object] **обязательный**
  - `error` — object. Ошибка обработки запроса для поставки. Возможные варианты ошибок: - `400 IncorrectRequestBody` — некорректный ID поставки - `404 NotFound` — поставка не найдена - `409 WaybillUUIDNotSpecified` — не указан ЭТрН поставки
    - `code` — integer **обязательный**. Код ошибки
    - `detail` — string **обязательный**. Дополнительная информация об ошибке
  - `status` — string (processing, complete, error, inconsistentTareType). Статус обработки ЭТрН: - `processing` — в обработке - `complete` — обработка завершена - `error` — ошибка обработки или подписи - `inconsistentTareType` — заявленный тип грузомест не соответствует фактическому на приёмке
  - `success` — boolean. Успешна ли обработка запроса для данной поставки. Может быть только `true`
  - `supplyId` — string **обязательный**. ID поставки
  - `waybillUuid` — string<uuid>. ID ЭТрН

**400** — Неправильный запрос

- `code` — string. Код ошибки
- `message` — string. Описание ошибки
- `data` — object. Дополнительные данные ошибки

**401** — Не авторизован

- `title` — string. Заголовок ошибки
- `detail` — string. Детали ошибки
- `code` — string. Внутренний код ошибки
- `requestId` — string. Уникальный ID запроса
- `origin` — string. ID внутреннего сервиса WB
- `status` — number. HTTP статус-код
- `statusText` — string. Расшифровка HTTP статус-кода
- `timestamp` — string<date-time>. Дата и время запроса

**403** — Доступ запрещён

- `code` — string. Код ошибки
- `message` — string. Описание ошибки
- `data` — object. Дополнительные данные ошибки

**429** — Слишком много запросов

- `title` — string. Заголовок ошибки
- `detail` — string. Детали ошибки
- `code` — string. Внутренний код ошибки
- `requestId` — string. Уникальный ID запроса
- `origin` — string. ID внутреннего сервиса WB
- `status` — number. HTTP статус-код
- `statusText` — string. Расшифровка HTTP статус-кода
- `timestamp` — string<date-time>. Дата и время запроса
