---
title: Получить стикеры сборочных заданий
api: wb-orders-fbs
method: POST
path: /api/v3/orders/stickers
operation_id: postV3OrdersStickers
tags:
  - fbsAssemblyOrders
spec_version: order
source: "https://dev.wildberries.ru/docs/openapi/orders-fbs"
deprecated: false
content_sha: 4766efadf81235c1
---

# Получить стикеры сборочных заданий

`POST /api/v3/orders/stickers`

Описание метода

Метод возвращает список стикеров для [сборочных заданий](./orders-fbs#tag/fbsAssemblyOrders) в [статусах](./orders-fbs#tag/fbsAssemblyOrders/operation/postV3OrdersStatus) `confirm` — на сборке и `complete` — в доставке. 

Если за сборочным заданием не закреплён обязательный [номер декларации на товары (ДТ)](./orders-fbs#tag/fbsLabelIdentifiers/operation/putV3OrdersOrderIdMetaCustomsDeclaration), получить стикеры для этого сборочного задания невозможно.

За один запрос можно получить максимум 100 стикеров. 

Можно получить стикер в форматах:
 - SVG
 - ZPLV (вертикальный)
 - ZPLH (горизонтальный)
 - PNG

Доступны размеры:
 - 580x400 px при `width=58&height=40` в запросе
 - 400x300 px при `width=40&height=30` в запросе

Лимит запросов на один профиль продавца для методов сборочных заданий, поставок, пропусков и настроек автовозврата FBS:

| Период | Лимит | Интервал | Всплеск |
| --- | --- | --- | --- |
| 1 мин | 300 запросов | 200 мс | 20 запросов |

Один запрос с кодами ответов 4XX учитывается как 10 запросов.

В песочнице — максимум 1 запрос в секунду суммарно для всех методов Маркетплейса.

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `type` | query | string (svg, zplv, zplh, png) | да | Тип стикера |
| `width` | query | integer (58, 40) | да | Ширина стикера |
| `height` | query | integer (40, 30) | да | Высота стикера |

## Запрос

**Тело запроса** (`application/json`):

- `orders` — array[integer<int64>] **обязательный**. Список ID сборочных заданий

## Ответы

**200** — Успешно

- `stickers` — array[object] **обязательный**
  - `orderId` — integer<int64> **обязательный**. ID сборочного задания
  - `partA` — string **обязательный**. Первая часть ID стикера для печати подписи
  - `partB` — string **обязательный**. Вторая часть ID стикера для печати подписи
  - `barcode` — string **обязательный**. Закодированное значение стикера
  - `file` — string **обязательный**. Полное представление стикера в заданном формате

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

**402** — Требуется платёж

- `title` — string. Заголовок ошибки
- `detail` — string. Детали ошибки. Ошибка возвращается только сервисам из [Каталога решений для бизнеса](/business-solutions)

**403** — Доступ запрещён

- `code` — string. Код ошибки
- `message` — string. Описание ошибки
- `data` — object. Дополнительные данные ошибки

**409** — Конфликт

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
