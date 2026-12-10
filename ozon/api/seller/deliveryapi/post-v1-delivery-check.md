---
title: Проверить необходимость указания электронной почты покупателя
api: ozon-seller
method: POST
path: /v1/delivery/check
operation_id: DeliveryCheck
tags:
  - DeliveryAPI
spec_version: 2.1
source: "https://docs.ozon.ru/api/seller/"
deprecated: false
content_sha: f379206a03443085
---

# Проверить необходимость указания электронной почты покупателя

`POST /v1/delivery/check`

Проверяет, нужно ли указывать электронную почту покупателя для того, чтобы создать заказ.

## Запрос

**Тело запроса** (`application/json`):

- `client_phone` — string **обязательный**. Номер телефона покупателя.

## Ответы

**200** — Успешно

- `is_possible` — boolean. Необходимость указания электронной почты: - `true` — электронную почту указывать не нужно; - `false` — укажите электронную почту покупателя в запросе [/v2/order/create](#operation/OrderAPI_OrderCreate) в параметре `buyer.email`.

**default** — Ошибка

- `code` — integer<int32>. Код ошибки.
- `details` — array[object]. Дополнительная информация об ошибке.
  - `typeUrl` — string. Тип протокола передачи данных.
  - `value` — string<byte>. Значение ошибки.
- `message` — string. Описание ошибки.
