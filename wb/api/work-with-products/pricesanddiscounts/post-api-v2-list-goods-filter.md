---
title: Получить товары с ценами по артикулам
api: wb-work-with-products
method: POST
path: /api/v2/list/goods/filter
operation_id: postV2ListGoodsFilter
tags:
  - pricesAndDiscounts
spec_version: items
source: "https://dev.wildberries.ru/docs/openapi/work-with-products"
deprecated: false
content_sha: d9d2946d7d504092
---

# Получить товары с ценами по артикулам

`POST /api/v2/list/goods/filter`

Описание метода

Метод возвращает информацию о товарах по их артикулам: цены, валюту, общие скидки, [скидки WB Клуба](./item-management#tag/pricesAndDiscounts/operation/postV2UploadTaskClubDiscount) и [оптовые скидки для B2B-продаж](./item-management#tag/pricesAndDiscounts/operation/postV1UploadTaskB2bWholesale).

В одном запросе можно указать более одного артикула.

Используйте отдельные методы, чтобы получить информацию:
 - обо [всех товарах продавца, не указывая артикулы](./item-management#tag/pricesAndDiscounts/operation/getV2ListGoodsFilter)
 - о [размерах товара](./item-management#tag/pricesAndDiscounts/operation/getV2ListGoodsSizeNm)

Лимит запросов на один профиль продавца для всех методов категории Цены и скидки:

| Тип | Период | Лимит | Интервал | Всплеск |
| --- | --- | --- | --- | --- |
| Персональный | 6 сек | 10 запросов | 600 мс | 5 запросов |
| Сервисный | 6 сек | 10 запросов | 600 мс | 5 запросов |
| Базовый с секретом | 6 сек | 10 запросов | 600 мс | 5 запросов |
| Базовый | 1 ч | 4 запроса | 15 мин | 1 запрос |

В песочнице — максимум 1 запрос в секунду суммарно для всех методов Контента.

## Запрос

**Тело запроса** (`application/json`):

- `nmList` — array[integer] **обязательный**. Артикулы WB для поиска товара

## Ответы

**200** — Успешно

- `data` — object **обязательный**. Данные ответа
  - `listGoods` — array[object] **обязательный**. Информация о товарах
    - `nmID` — integer. Артикул WB
    - `vendorCode` — string. Артикул продавца
    - `sizes` — array[object]. Размер
      - `sizeID` — integer<int64> **обязательный**. ID размера. В методах Контента это поле `chrtID`
      - `price` — integer **обязательный**. Цена
      - `discountedPrice` — number **обязательный**. Цена со скидкой
      - `clubDiscountedPrice` — number **обязательный**. Цена со скидкой, включая скидку WB Клуба
      - `techSizeName` — string **обязательный**. Размер товара
    - `currencyIsoCode4217` — string. Валюта, по стандарту ISO 4217
    - `discount` — integer. Скидка, %
    - `clubDiscount` — integer. Скидка WB Клуба, %
    - `editableSizePrice` — boolean. Можно ли устанавливать цены отдельно для разных размеров (зависит от категории товара): - `true` — можно - `false` — нельзя
    - `wholesaleDiscountThreshold` — array[object]. Оптовые скидки разных уровней для B2B
      - `minQuantity` — integer **обязательный**. Минимальное количество единиц товара для скидки
      - `wholesaleDiscount` — integer **обязательный**. Скидка, %
      - `level` — integer **обязательный**. Уровень скидки
- `error` — boolean **обязательный**. Флаг ошибки
- `errorText` — string **обязательный**. Описание ошибки

**400** — Неправильный запрос

- `data` — object. Данные ошибки
- `error` — boolean. Флаг ошибки
- `errorText` — string. Описание ошибки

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

- `data` — object. Данные ошибки
- `error` — boolean. Флаг ошибки
- `errorText` — string. Описание ошибки

**429** — Слишком много запросов

- `title` — string. Заголовок ошибки
- `detail` — string. Детали ошибки
- `code` — string. Внутренний код ошибки
- `requestId` — string. Уникальный ID запроса
- `origin` — string. ID внутреннего сервиса WB
- `status` — number. HTTP статус-код
- `statusText` — string. Расшифровка HTTP статус-кода
- `timestamp` — string<date-time>. Дата и время запроса
