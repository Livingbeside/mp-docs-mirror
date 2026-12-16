---
title: Управление автобиддером
api: wb-promotion
method: PUT
path: /api/advert/v0/autobid
operation_id: putV0Autobid
tags:
  - campaignManagement
spec_version: promotion
source: "https://dev.wildberries.ru/docs/openapi/promotion"
deprecated: false
content_sha: ba7c133836e9e679
---

# Управление автобиддером

`PUT /api/advert/v0/autobid`

Описание метода

 Метод [доступен](./api-information#tag/authorization/Pravila-ispolzovaniya-tokenov-dostupa-k-API) по
 Персональному токену, 
 Сервисному токену, 
 Базовому токену с секретом

Метод включает или выключает автобиддер, а также обновляет его настройки для кампаний с типом оплаты `cpc` — за клики.

Для кампаний в статусах `4`, `9` и `11`.

Автобиддер автоматически регулирует ставки, чтобы карточка товара занимала выбранные позиции в поисковой выдаче.

Лимит запросов на один профиль продавца:

| Период | Лимит | Интервал | Всплеск |
| --- | --- | --- | --- |
| 1 сек | 1 запрос | 1 сек | 1 запрос |

## Запрос

**Тело запроса** (`application/json`):

- `advertId` — integer<int64> **обязательный**. ID кампании
- `settings` — array[object] **обязательный**. Настройки автобиддера
  - `nmId` — integer<int64> **обязательный**. Артикул WB
  - `enabled` — boolean **обязательный**. Установить статус автобиддера: - `true` — включен - `false` — выключен. При выключении автобиддера его текущие настройки сохраняются и применяются при повторном запуске
  - `positionRange` — object. Диапазон позиций в поиске, который удерживает автобиддер. Параметр обязателен при `"enabled":true`. Допустимые диапазоны: - `"from": 1,"to": 2` - `"from": 3,"to": 10` - `"from": 11,"to": 34`
    - `from` — integer<int32> **обязательный**. Начало диапазона
    - `to` — integer<int32> **обязательный**. Конец диапазона
  - `maxBid` — integer<int64>. Максимальная ставка за клик в разменных единицах — 0,01 от базовой валюты [профиля продавца](https://cmp.wildberries.ru/campaigns/finances). Параметр обязателен при `"enabled":true` и должен быть кратным шагу ставки. Чтобы получить максимально допустимое значение ставки и её шаг, используйте метод получения [конфигурационных значений продвижения](./docs/openapi/promotion#tag/campaignManagement/operation/getV1Config): - `cpcMaxBid` — максимальная ставка - `cpcStep` — шаг ставки Чтобы получить минимально допустимое значение ставки, используйте метод получения [минимальных ставок для карточек товаров](./docs/openapi/promotion#tag/creatingCampaigns/operation/postV1BidsMin). В запросе укажите `"type":"search"`

## Ответы

**200** — Успешно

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
