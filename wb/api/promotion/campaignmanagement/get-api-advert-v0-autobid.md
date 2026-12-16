---
title: Получить настройки автобиддера
api: wb-promotion
method: GET
path: /api/advert/v0/autobid
operation_id: getV0Autobid
tags:
  - campaignManagement
spec_version: promotion
source: "https://dev.wildberries.ru/docs/openapi/promotion"
deprecated: false
content_sha: 43ba79729741d061
---

# Получить настройки автобиддера

`GET /api/advert/v0/autobid`

Описание метода

 Метод [доступен](./api-information#tag/authorization/Pravila-ispolzovaniya-tokenov-dostupa-k-API) по
 Персональному токену, 
 Сервисному токену, 
 Базовому токену с секретом

Метод возвращает настройки автобиддера по ID кампаний с оплатой за клики — `cpc`.

Автобиддер автоматически регулирует ставки, чтобы карточка товара занимала выбранные позиции в поисковой выдаче.

Лимит запросов на один профиль продавца:

| Период | Лимит | Интервал | Всплеск |
| --- | --- | --- | --- |
| 1 сек | 5 запросов | 200 мс | 1 запрос |

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `advertIds` | query | string | да | ID кампаний |

## Ответы

**200** — Успешно

- `settings` — array[object] **обязательный**. Настройки автобиддера
  - `advertId` — integer<int64> **обязательный**. ID кампании
  - `nmId` — integer<int64> **обязательный**. Артикул WB
  - `enabled` — boolean **обязательный**. Статус автобиддера: - `true` — включен - `false` — выключен
  - `positionRange` — object. Диапазон позиций в поиске, который удерживает автобиддер
    - `from` — integer<int32> **обязательный**. Начало диапазона
    - `to` — integer<int32> **обязательный**. Конец диапазона
  - `maxBid` — integer<int64> **обязательный**. Максимальная ставка за клик в разменных единицах — 0,01 от базовой валюты [профиля продавца](https://cmp.wildberries.ru/campaigns/finances)
  - `currency` — string<ISO 4217> **обязательный**. Код валюты

**400** — Неправильный запрос

- `detail` — string **обязательный**. Детали ошибки
- `origin` — string **обязательный**. ID внутреннего сервиса WB
- `request_id` — string **обязательный**. Уникальный ID запроса
- `status` — integer **обязательный**. HTTP статус-код
- `title` — string **обязательный**. Заголовок ошибки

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

- `title` — string **обязательный**. Заголовок ошибки
- `detail` — string **обязательный**. Детали ошибки
- `code` — string. Внутренний код ошибки
- `requestId` — string **обязательный**. ID запроса
- `origin` — string **обязательный**. ID внутреннего сервиса WB
- `status` — number **обязательный**. HTTP статус-код
- `statusText` — string **обязательный**. Расшифровка HTTP статус-кода
- `timestamp` — string<date-time> **обязательный**. Дата и время запроса

**429** — Слишком много запросов

- `title` — string. Заголовок ошибки
- `detail` — string. Детали ошибки
- `code` — string. Внутренний код ошибки
- `requestId` — string. Уникальный ID запроса
- `origin` — string. ID внутреннего сервиса WB
- `status` — number. HTTP статус-код
- `statusText` — string. Расшифровка HTTP статус-кода
- `timestamp` — string<date-time>. Дата и время запроса
