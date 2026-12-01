---
title: Получить список новых сборочных заданий
api: wb-in-store-pickup
method: GET
path: /api/v3/click-collect/orders/new
operation_id: getV3ClickCollectOrdersNew
tags:
  - inStorePickupAssemblyOrders
spec_version: instorepickup
source: "https://dev.wildberries.ru/docs/openapi/in-store-pickup"
deprecated: false
content_sha: 340c1fe2a78d73c3
---

# Получить список новых сборочных заданий

`GET /api/v3/click-collect/orders/new`

Описание метода

Метод возвращает список всех новых [сборочных заданий](./in-store-pickup#tag/inStorePickupAssemblyOrders), которые есть у продавца на момент запроса.

Лимит запросов на один профиль продавца для методов сборочных заданий Самовывоз:

| Период | Лимит | Интервал | Всплеск |
| --- | --- | --- | --- |
| 1 мин | 300 запросов | 200 мс | 20 запросов |

Один запрос с кодами ответов 4XX учитывается как 10 запросов.

В песочнице — максимум 1 запрос в секунду суммарно для всех методов Маркетплейса.

## Ответы

**200** — Успешно

- `orders` — array[object] **обязательный**. Список сборочных заданий
  - `ddate` — string **обязательный**. Планируемая дата доставки
  - `salePrice` — integer **обязательный**. Цена продавца в валюте продажи с учётом скидки продавца, без учёта скидки WB Клуба, умноженная на 100. Предоставляется в информационных целях
  - `requiredMeta` — array[string] **обязательный**. Список идентификаторов маркировки, доступных для сборочного задания
  - `article` — string **обязательный**. Артикул продавца
  - `rid` — string **обязательный**. Уникальный ID заказа. Примечание: `rid` — это `srid` в ответах методов: - [Заявки покупателей на возврат](./customer-communication#tag/buyersReturns/operation/getV1Claims) - [Лента заказов](./analytics#tag/orderFeed/operation/postV1OrderFeed) - [Заказы](./reports#tag/mainReports/operation/getV1SupplierOrders) - [Продажи](./reports#tag/mainReports/operation/getV1SupplierSales) - [Отчет о возвратах и перемещении товаров](./reports#tag/returnsAndItemMovementReport) - [Детализации к отчётам реализации по ID отчётов](./documents-and-accounting#tag/financialReports/operation/postV1SalesReportsDetailedReportId) - [Детализации к отчётам реализации за период](./documents-and-accounting#tag/financialReports/operation/postV1SalesReportsDetailed) - [Детализации к отчётам об издержках на приём платежей по ID отчётов](./documents-and-accounting#tag/financialReports/operation/postV1AcquiringDetailedReportId) - [Детализации к отчётам об издержках на приём платежей за период](./documents-and-accounting#tag/financialReports/operation/postV1AcquiringDetailed)
  - `createdAt` — string<date-time> **обязательный**. Дата и время создания сборочного задания
  - `warehouseAddress` — string **обязательный**. Адрес магазина (склада продавца), на который поступило сборочное задание
  - `orderCode` — string **обязательный**. Уникальный ID заказа покупателя
  - `payMode` — string **обязательный**. Режим оплаты: - `prepaid` — предоплатный - `postpaid` — постоплатный - `unknown` — неизвестный
  - `skus` — array[string] **обязательный**. Массив баркодов товара
  - `id` — integer **обязательный**. ID сборочного задания
  - `warehouseId` — integer **обязательный**. ID склада продавца, на который поступило сборочное задание
  - `nmId` — integer **обязательный**. Артикул WB
  - `chrtId` — integer<uint64> **обязательный**. ID размера товара в системе WB
  - `price` — integer **обязательный**. Цена в валюте продажи с учетом всех скидок, кроме скидки по WB Кошельку, умноженная на 100. Код валюты продажи указан в поле `currencyCode`. Предоставляется в информационных целях
  - `finalPrice` — integer **обязательный**. Сумма к оплате покупателем в валюте продажи с учётом всех скидок, умноженная на 100. Код валюты продажи указан в поле `currencyCode`. Предоставляется в информационных целях. Используйте значение поля `finalPrice`, только если в ответе метода получения [цены продавца и суммы к оплате](./in-store-pickup#tag/inStorePickupAssemblyOrders/operation/postV3ClickCollectOrdersFinalPrice) вернулось `"data": null`. Во всех остальных случаях используйте значение поля `originalFinalPrice` из ответа указанного метода
  - `convertedPrice` — integer **обязательный**. Цена в валюте страны продавца с учетом всех скидок, кроме скидки по WB Кошельку, умноженная на 100. Код валюты продажи указан в поле `currencyCode`. Предоставляется в информационных целях
  - `convertedFinalPrice` — integer **обязательный**. Сумма к оплате покупателем в валюте страны продавца с учетом всех скидок, умноженная на 100. Предоставляется в информационных целях. Используйте значение поля `convertedFinalPrice`, только если в ответе метода получения [цены продавца и суммы к оплате](./in-store-pickup#tag/inStorePickupAssemblyOrders/operation/postV3ClickCollectOrdersFinalPrice) вернулось `"data": null`. Во всех остальных случаях используйте значение поля `convertedOriginalFinalPrice` из ответа того же метода
  - `currencyCode` — integer<ISO 4217> **обязательный**. Код валюты продажи
  - `convertedCurrencyCode` — integer<ISO 4217> **обязательный**. Код валюты страны продавца
  - `cargoType` — integer (1, 2, 3) **обязательный**. Тип товара: - `1` — малогабаритный товар (МГТ) - `2` — сверхгабаритный товар (СГТ) - `3` — крупногабаритный товар (КГТ+)
  - `isZeroOrder` — boolean **обязательный**. Признак заказа товара с нулевым остатком: - `false` — заказ сделан на товар с ненулевым остатком - `true` — заказ сделан на товар с нулевым остатком. Такой заказ можно отменить без штрафа за отмену
  - `tireService` — boolean. Указал ли покупатель, что ему требуется услуга шиномонтажа: - `false` — нет, услуга шиномонтажа не требуется - `true` — да, услуга шиномонтажа требуется
  - `options` — object **обязательный**. Опции заказа
    - `isB2b` — boolean **обязательный**. Признак B2B-продажи: - `false` — не B2B-продажа - `true` — B2B-продажа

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

- `code` — string **обязательный**. Код ошибки
- `message` — string **обязательный**. Описание ошибки
- `data` — object. Дополнительные данные, обогащающие ошибку

**429** — Слишком много запросов

- `title` — string. Заголовок ошибки
- `detail` — string. Детали ошибки
- `code` — string. Внутренний код ошибки
- `requestId` — string. Уникальный ID запроса
- `origin` — string. ID внутреннего сервиса WB
- `status` — number. HTTP статус-код
- `statusText` — string. Расшифровка HTTP статус-кода
- `timestamp` — string<date-time>. Дата и время запроса
