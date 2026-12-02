---
title: Получить информацию о маркировке товаров
api: ozon-seller
method: POST
path: /v1/product/marking/info/list
operation_id: ProductMarketingInfoList
tags:
  - ProductMarking
spec_version: 2.1
source: "https://docs.ozon.ru/api/seller/"
deprecated: false
content_sha: 765ede6ab94a91b0
---

# Получить информацию о маркировке товаров

`POST /v1/product/marking/info/list`

Вы можете оставить обратную связь о работе метода в [комментариях](https://dev.ozon.ru/community/2442-Novye-metody-po-rabote-s-GTIN/) в сообществе разработчиков Ozon for dev.

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `Client-Id` | header | string | да | Идентификатор клиента. |
| `Api-Key` | header | string | да | API-ключ. |

## Запрос

**Тело запроса** (`application/json`):

- `cursor` — string. Указатель для выборки следующих данных.
- `filter` — object. Фильтр.
  - `block_status` — array[string (ON_MARKET, HIDE_SOON, HIDDEN)]. Статус товара: - `ON_MARKET` — прошёл проверку; - `HIDE_SOON` — скоро скроем; - `HIDDEN` — скрыт.
  - `marking_filter` — string (IS_MARKING, IS_MARKING_CAN_EDIT, NOT_MARKING_CAN_EDIT, NOT_MARKING). Признак, что для товара нужен код маркировки: - `IS_MARKING` — нужен, нельзя изменить; - `IS_MARKING_CAN_EDIT` — нужен, можно изменить; - `NOT_MARKING_CAN_EDIT` — не нужен, можно изменить; - `NOT_MARKING` — не нужен.
  - `tracking_systems` — array[string (MERCURY, RNPT)]. Система отслеживания: - `MERCURY` — «Меркурий»; - `RNPT` — регистрационный номер партии товара (РНПТ).
- `limit` — integer<int32>. Максимальное количество элементов в ответе. По умолчанию: `100`.
- `skus` — array[string<int64>]. Список идентификаторов товаров в системе Ozon — SKU.

## Ответы

**200** — Информация о маркировке товаров

- `cursor` — string. Указатель для выборки следующих данных.
- `response` — array[object]. Информация о маркировке товаров.
  - `blocked_status` — string (UNSPECIFIED, ALL, ON_MARKET, HIDE_SOON, HIDDEN). Статус товара: - `UNSPECIFIED` — не определён; - `ALL` — нет статуса; - `ON_MARKET` — прошёл проверку; - `HIDE_SOON` — скоро скроем; - `HIDDEN` — скрыт. По умолчанию: `UNSPECIFIED`.
  - `cis_count` — integer<int32>. Количество контрольных идентификационных знаков (КИЗ).
  - `gtins` — array[object]. Информация о GTIN.
    - `gtin` — string. Штрихкод GTIN товара.
    - `marking_code_type` — string (UNSPECIFIED, INDIVIDUAL, SET, COMPLEX, GROUP). Тип кода маркировки в системе «Честный знак»: - `UNSPECIFIED` — не определён; - `INDIVIDUAL` — индивидуальный код; - `SET` — код набора; - `COMPLEX` — код комплекта; - `GROUP` — групповой код. По умолчанию: `UNSPECIFIED`.
    - `recommendation` — string (UNSPECIFIED, GTIN_NOT_REGISTERED, MULTIPLE_REGISTERED_GTINS). Рекомендация по GTIN: - `UNSPECIFIED` — не определена; - `GTIN_NOT_REGISTERED` — нет зарегистрированного GTIN, добавьте GTIN; - `MULTIPLE_REGISTERED_GTINS` — несколько конфликтующих зарегистрированных GTIN, проверьте значение. По умолчанию: `UNSPECIFIED`.
    - `validation_status` — string (UNSPECIFIED, VALID, INVALID, IN_PROGRESS). Статус валидации GTIN: - `UNSPECIFIED` — не определён; - `VALID` — валидация пройдена; - `INVALID` — валидация не пройдена; - `IN_PROGRESS` — валидация в процессе. По умолчанию: `UNSPECIFIED`.
  - `is_editable` — boolean. `true`, если маркировку можно редактировать.
  - `is_item_expiring` — boolean. `true`, если у товара есть срок годности.
  - `is_marking` — boolean. `true`, если для товара нужен код маркировки.
  - `is_mercury` — boolean. `true`, если товар с сертификацией в системе «Меркурий».
  - `is_rnpt` — boolean. `true`, если товар прослеживается по регистрационному номеру партии товара (РНПТ).
  - `marking_code_type` — string (UNSPECIFIED, INDIVIDUAL, SET, COMPLEX, GROUP). Тип кода маркировки в системе «Честный знак»: - `UNSPECIFIED` — не определён; - `INDIVIDUAL` — индивидуальный код; - `SET` — код набора; - `COMPLEX` — код комплекта; - `GROUP` — групповой код. По умолчанию: `UNSPECIFIED`.
  - `marking_data_type` — string (UNSPECIFIED, EXEMPLAR, OSU_OR_EXEMPLAR, NONE_OSU_OR_EXEMPLAR). Тип передачи данных в системе «Честный знак»: - `UNSPECIFIED` — не определён; - `EXEMPLAR` — экземплярный; - `OSU_OR_EXEMPLAR` — объёмно-сортовой или экземплярный; - `NONE_OSU_OR_EXEMPLAR` — объёмно-сортовой или экземплярный отсутствует. По умолчанию: `UNSPECIFIED`.
  - `okpd2` — string. Код ОКПД 2.
  - `restriction_date` — string<date-time>. Дата и время ограничительных мер. После этой даты продажа без маркировки запрещена.
  - `sku` — integer<int64>. Идентификатор товара в системе Ozon — SKU.
  - `tnved` — string. Код ТН ВЭД.
  - `validation_statuses` — array[string (UNSPECIFIED, INN_NOT_REGISTERED, GTIN_NOT_REGISTERED, TNVED_IS_EMPTY, MULTIPLE_REGISTERED_GTINS, INN_PENDING, GTIN_PENDING)]. Статус проверки в системе маркировки: - `UNSPECIFIED` — не определён; - `INN_NOT_REGISTERED` — ИНН не зарегистрирован; - `GTIN_NOT_REGISTERED` — нет зарегистрированного GTIN; - `TNVED_IS_EMPTY` — отсутствует ТН ВЭД; - `MULTIPLE_REGISTERED_GTINS` — несколько конфликтующих зарегистрированных GTIN; - `INN_PENDING` — ожидаем завершения проверки регистрации ИНН; - `GTIN_PENDING` — ожидаем завершения проверки регистрации GTIN.

**400** — Неверный параметр

- `code` — integer<int32>. Код ошибки.
- `details` — array[object]. Дополнительная информация об ошибке.
  - `typeUrl` — string. Тип протокола передачи данных.
  - `value` — string<byte>. Значение ошибки.
- `message` — string. Описание ошибки.

**403** — Доступ запрещён

- `code` — integer<int32>. Код ошибки.
- `details` — array[object]. Дополнительная информация об ошибке.
  - `typeUrl` — string. Тип протокола передачи данных.
  - `value` — string<byte>. Значение ошибки.
- `message` — string. Описание ошибки.

**404** — Ответ не найден

- `code` — integer<int32>. Код ошибки.
- `details` — array[object]. Дополнительная информация об ошибке.
  - `typeUrl` — string. Тип протокола передачи данных.
  - `value` — string<byte>. Значение ошибки.
- `message` — string. Описание ошибки.

**409** — Конфликт запроса

- `code` — integer<int32>. Код ошибки.
- `details` — array[object]. Дополнительная информация об ошибке.
  - `typeUrl` — string. Тип протокола передачи данных.
  - `value` — string<byte>. Значение ошибки.
- `message` — string. Описание ошибки.

**500** — Внутренняя ошибка сервера

- `code` — integer<int32>. Код ошибки.
- `details` — array[object]. Дополнительная информация об ошибке.
  - `typeUrl` — string. Тип протокола передачи данных.
  - `value` — string<byte>. Значение ошибки.
- `message` — string. Описание ошибки.
