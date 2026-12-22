---
title: Получение файла со штрихкодами
api: yandex-market
method: POST
path: /v1/reports/documents/barcodes/generate
operation_id: generateBarcodesReport
tags:
  - reports
  - fby
  - laas
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: dbe0abe5906bf81a
---

# Получение файла со штрихкодами

`POST /v1/reports/documents/barcodes/generate`

{% include notitle [access](../../_auto/method_scopes/generateBarcodesReport.md) %}

Запускает генерацию PDF-файла со штрихкодами переданных товаров или товаров в указанной заявке на поставку.

Файл не получится сгенерировать, если в нем будет более 1 500 штрихкодов.

Узнать статус генерации и получить ссылку на готовый файл можно с помощью запроса [POST v3/businesses/{businessId}/reports/info](../../reference/reports/getBusinessReportInfo.md).

**Пошаговые инструкции**

* [Получить файл со штрихкодами товаров в заявке](../../step-by-step/supplies.md)
* [Заказать отчёт или документ](../../step-by-step/reports.md#generate)

{% include notitle [limit](../../_auto/method_limits/generateBarcodesReport.md) %}

## Запрос

**Тело запроса** (`application/json`):

- `campaignId` — integer<int64> **обязательный**. Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями.
- `barcodeFormat` — string (F_30_20, F_43_25, F_58_40, F_43_25_SINGLE) **обязательный**. Формат страницы и размер штрихкодов: * `F_30_20` — А4, штрихкоды размера 30 × 20 мм. * `F_43_25` — А4, штрихкоды размера 43 × 25 мм. * `F_58_40` — А4, штрихкоды размера 58 × 40 мм. * `F_43_25_SINGLE` — для печати этикеток.
- `barcodeOfferInfos` — array[object]. Список товаров. Передайте этот параметр и уникальные `offerId`, чтобы вернуть файл со штрихкодами конкретных товаров. В запросе обязательно должен быть либо `barcodeOfferInfos`, либо `supplyRequestId`, но не оба сразу. Если передается информация о товаре, у которого несколько штрихкодов, все штрихкоды будут добавлены в файл, их количество будет задано параметром `barcodeCount`.
  - `offerId` — string **обязательный**. Ваш SKU — идентификатор товара в вашей системе. Правила использования SKU: * У каждого товара SKU должен быть свой. * Уже заданный SKU нельзя освободить и использовать заново для другого товара. Каждый товар должен получать новый идентификатор, до того никогда не использовавшийся в вашем каталоге. SKU товара можно изменить в кабинете продавца на Маркете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku). {% note warning %} Пробельные символы в начале и конце значения автоматически удаляются. Например, `" SKU123 "` и `"SKU123"` будут обработаны как одинаковые значения. {% endnote %} [Что такое SKU и как его назначать](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)
  - `barcodeCount` — integer<int64> **обязательный**. Количество штрихкодов для печати.
- `supplyRequestId` — integer<int64>. Идентификатор заявки на поставку. Передайте этот параметр, чтобы вернуть файл со штрихкодами товаров в указанной заявке на поставку. Вернутся штрихкоды каждого товара в заявке. В запросе обязательно должен быть либо `barcodeOfferInfos`, либо `supplyRequestId`, но не оба сразу.

## Ответы

**200** — В ответ приходит идентификатор, который позволяет узнавать статус генерации и скачать готовый файл.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Идентификатор, который понадобится для отслеживания статуса генерации и получения готового отчета или документа.
  - `reportId` — string **обязательный**. Идентификатор отчета или документа, полученный после запуска генерации.
  - `estimatedGenerationTime` — integer<int64> **обязательный**. Ожидаемая продолжительность генерации в миллисекундах.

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
