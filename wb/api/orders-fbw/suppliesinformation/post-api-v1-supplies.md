---
title: Список поставок
api: wb-orders-fbw
method: POST
path: /api/v1/supplies
operation_id: postV1Supplies
tags:
  - suppliesInformation
spec_version: ordersfbw
source: "https://dev.wildberries.ru/docs/openapi/orders-fbw"
deprecated: false
content_sha: d590be5c0d460de4
---

# Список поставок

`POST /api/v1/supplies`

Описание метода

Метод возвращает список поставок, по умолчанию — последние 1000 поставок.

Лимит запросов на один профиль продавца:

| Тип | Период | Лимит | Интервал | Всплеск |
| --- | --- | --- | --- | --- |
| Персональный | 1 мин | 30 запросов | 2 сек | 10 запросов |
| Сервисный | 1 мин | 30 запросов | 2 сек | 10 запросов |
| Базовый с секретом | 1 мин | 30 запросов | 2 сек | 10 запросов |
| Базовый | 1 ч | 2 запроса | 30 мин | 1 запрос |

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `limit` | query | integer | нет | Количество записей в ответе |
| `offset` | query | integer | нет | После какого элемента выдавать данные |

## Запрос

**Тело запроса** (`application/json`):

- `dates` — array[object]. Фильтр по датам
  - `from` — string<ISO 8601>. Дата начала периода
  - `till` — string<ISO 8601>. Дата окончания периода
  - `type` — string (factDate, createDate, supplyDate, updatedDate) **обязательный**. Тип дат: - `factDate` — дата фактической отгрузки поставки - `createDate` — дата создания поставки - `supplyDate` — плановая дата отгрузки поставки - `updatedDate` — дата изменения поставки
- `statusIDs` — array[integer (1, 2, 3, 4, 5, 6)]. Фильтр поставок по статусам. Возможные значения: - `1` — Не запланировано - `2` — Запланировано - `3` — Отгрузка разрешена - `4` — Идёт приёмка - `5` — Принято - `6` — Отгружено на воротах

## Ответы

**200** — Успешно

- `phone` — string **обязательный**. Телефон пользователя, создавшего поставку
- `supplyID` — integer. ID поставки. Если `null`, это заказ, тогда используйте значение поля `preorderID`
- `preorderID` — integer **обязательный**. ID заказа (незапланированная поставка). Для всех виртуальных поставок будет `0`
- `createDate` — string. Дата и время создания поставки
- `supplyDate` — string. Плановая дата отгрузки поставки
- `factDate` — string. Дата фактической отгрузки поставки
- `updatedDate` — string. Дата изменения поставки
- `statusID` — integer (1, 2, 3, 4, 5, 6) **обязательный**. ID статуса поставки: - `1` — Не запланировано - `2` — Запланировано - `3` — Отгрузка разрешена - `4` — Идёт приёмка - `5` — Принято - `6` — Отгружено на воротах
- `boxTypeID` — ? **обязательный**. ID типа поставки: - `0` — Без коробов (виртуальная поставка) - `1` и `2` — Короба - `5` — Монопаллеты - `6` — Суперсейф
- `isBoxOnPallet` — boolean. Тип поставки — **Поштучная палета**: - `true` — да - `false` — нет Поле возвращается только при `"boxTypeID": 2`

**400** — Неправильный запрос

- `status` — integer. HTTP статус-код
- `title` — string. ID ошибки
- `detail` — string. Описание ошибки
- `requestId` — string. ID запроса
- `origin` — string. Сервис, вернувший ошибку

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

- `title` — string. Заголовок ошибки
- `detail` — string. Детали ошибки
- `code` — string. Внутренний код ошибки
- `requestId` — string. ID запроса
- `origin` — string. ID внутреннего сервиса WB
- `status` — number. HTTP статус-код
- `statusText` — string. Расшифровка HTTP статус-кода
- `timestamp` — string<date-time>. Дата и время запроса

**429** — Слишком много запросов

- `title` — string. Заголовок ошибки
- `detail` — string. Детали ошибки
- `code` — string. Внутренний код ошибки
- `requestId` — string. Уникальный ID запроса
- `origin` — string. ID внутреннего сервиса WB
- `status` — number. HTTP статус-код
- `statusText` — string. Расшифровка HTTP статус-кода
- `timestamp` — string<date-time>. Дата и время запроса
