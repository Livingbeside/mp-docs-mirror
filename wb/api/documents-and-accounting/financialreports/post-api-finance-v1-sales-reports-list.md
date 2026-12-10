---
title: Список отчётов реализации
api: wb-documents-and-accounting
method: POST
path: /api/finance/v1/sales-reports/list
operation_id: postV1SalesReportsList
tags:
  - financialReports
spec_version: finances
source: "https://dev.wildberries.ru/docs/openapi/documents-and-accounting"
deprecated: false
content_sha: b2c515d2ae0d8790
---

# Список отчётов реализации

`POST /api/finance/v1/sales-reports/list`

Описание метода

 Метод [доступен](./api-information#tag/authorization/Pravila-ispolzovaniya-tokenov-dostupa-k-API) по
 Персональному токену, 
 Сервисному токену, 
 Базовому токену с секретом

Метод возвращает список отчётов релизации по формату [таблицы отчётов](https://seller.wildberries.ru/suppliers-mutual-settlements).

Данные доступны с 29 января 2024 года.

Лимит запросов на один профиль продавца:

| Период | Лимит | Интервал | Всплеск |
| --- | --- | --- | --- |
| 1 мин | 1 запрос | 1 мин | 1 запрос |

## Запрос

**Тело запроса** (`application/json`):

- `dateFrom` — string **обязательный**. Начальная дата отчёта. Можно передать дату или дату со временем. Время можно указывать с точностью до секунд или миллисекунд. Дата передаётся в формате [RFC3339](https://datatracker.ietf.org/doc/html/rfc3339), время — в часовом поясе Москва `UTC+3`. Примеры: - `2025-06-20` - `2025-06-20T23:59:59` - `2025-06-20T00:00:00.12345` - `2025-06-20T00:00:00`
- `dateTo` — string **обязательный**. Конечная дата отчёта. Дата в формате [RFC3339](https://datatracker.ietf.org/doc/html/rfc3339). Можно передать дату или дату со временем. Время можно указывать с точностью до секунд или миллисекунд. Время передаётся в часовом поясе Москва `UTC+3`. Примеры: - `2025-06-20` - `2025-06-20T23:59:59` - `2025-06-20T00:00:00.12345` - `2025-06-20T00:00:00`
- `limit` — integer. Количество отчётов в ответе По умолчанию: `1000`.
- `offset` — integer. Сколько элементов пропустить. Например, для значения `10` ответ начнётся с 11 элемента По умолчанию: `0`.
- `period` — string (daily, weekly). Периодичность отчётов: - `weekly` — еженедельные - `daily` — ежедневные По умолчанию: `weekly`.

## Ответы

**200** — Успешно

- `reportId` — integer<int64> **обязательный**. ID отчёта
- `sellerFinanceName` — string **обязательный**. Наименование продавца
- `dateFrom` — string<date> **обязательный**. Дата начала отчётного периода
- `dateTo` — string<date> **обязательный**. Дата конца отчётного периода
- `createDate` — string<date> **обязательный**. Дата формирования отчёта
- `currency` — string **обязательный**. Валюта отчёта
- `reportType` — integer (1, 2) **обязательный**. Тип отчёта: - `1` — основной - `2` — по выкупам
- `retailAmountSum` — string **обязательный**. Продажа
- `forPaySum` — string **обязательный**. К перечислению за товар
- `avgSalePercent` — number **обязательный**. Согласованная скидка, %
- `deliveryServiceSum` — string **обязательный**. Стоимость доставки
- `paidStorageSum` — string **обязательный**. Стоимость хранения
- `paidAcceptanceSum` — string **обязательный**. Стоимость операций при приёмке
- `deductionSum` — string **обязательный**. Прочие удержания/выплаты
- `penaltySum` — string **обязательный**. Общая сумма штрафов
- `additionalPaymentSum` — string **обязательный**. Корректировка Вознаграждения Wildberries (ВВ)
- `cashbackAmountSum` — string **обязательный**. Сумма баллов, удержанных по программе лояльности
- `cashbackDiscountSum` — string **обязательный**. Компенсация скидки по программе лояльности
- `cashbackCommissionChangeSum` — string **обязательный**. Стоимость участия в программе лояльности
- `paymentSchedule` — string **обязательный**. Разовое изменение срока перечисления денежных средств
- `bankPaymentSum` — string **обязательный**. Итого к оплате

**204** — Нет данных

**400** — Неправильный запрос

- `status` — integer **обязательный**. HTTP статус-код
- `title` — string **обязательный**. Заголовок ошибки
- `detail` — string **обязательный**. Детали ошибки
- `requestId` — string **обязательный**. ID запроса
- `origin` — string **обязательный**. ID внутреннего сервиса WB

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
