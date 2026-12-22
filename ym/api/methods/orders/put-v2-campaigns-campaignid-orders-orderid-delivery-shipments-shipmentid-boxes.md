---
title: Передача количества грузовых мест в заказе
api: yandex-market
method: PUT
path: /v2/campaigns/{campaignId}/orders/{orderId}/delivery/shipments/{shipmentId}/boxes
operation_id: setOrderShipmentBoxes
tags:
  - orders
  - dbs
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: true
content_sha: 6391493aedb594b1
---

# Передача количества грузовых мест в заказе

`PUT /v2/campaigns/{campaignId}/orders/{orderId}/delivery/shipments/{shipmentId}/boxes`

> ⚠️ Метод помечен как **deprecated**.

{% include notitle [access](../../_auto/method_scopes/setOrderShipmentBoxes.md) %}

Отгружаемый Маркету заказ может не влезть в одну коробку или упаковку — в этом случае получается, что он занимает несколько грузовых мест.

Количество грузовых мест нужно обязательно передавать Маркету, если оно не равно 1. Это делается перед переводом его в статус **Готов к отгрузке**.

Метод устроен немного нестандартно: количество задается длиной массива пустых объектов.

Раньше метод требовал передачи большего количества данных. Запросы, оформленные по старому образцу, работают, но лучше делать по-новому.

{% cut "Как было раньше" %}

Структура тела PUT-запроса:

```text translate=no
{
 "boxes":
 [
 {
 "fulfilmentId": "{string}",
 "weight": {int64},
 "width": {int64},
 "height": {int64},
 "depth": {int64},
 "items":
 [
 {
 "id": {int64},
 "count": {int32}
 },
 ...
 ]
 },
 ...
 ]
}
```
| **Параметр** | **Тип** | **Значение** |
| ----------- | ----------- | ----------- |
| `boxes` | | Список грузовых мест. |

**Параметры, вложенные в `boxes`**
| **Параметр** | **Тип** | **Значение** |
| ----------- | ----------- | ----------- |
| `fulfilmentId` | :no-translate[String] | Идентификатор грузового места в системе магазина. Сформируйте идентификатор по шаблону: `номер заказа на Маркете-номер грузового места`. Например, `7206821‑1, 7206821‑2` и т. д. |
| `weight` | :no-translate[Int64] | Масса брутто грузового места (суммарная масса упаковки и содержимого) в граммах. |
| `width` | :no-translate[Int64] | Ширина грузового места в сантиметрах. |
| `height` | :no-translate[Int64] | Высота грузового места в сантиметрах. |
| `depth` | :no-translate[Int64] | Глубина грузового места в сантиметрах. |
| `items` | :no-translate[Int64] | Список товаров в грузовом месте. |

**Параметры, вложенные в `items`**
| **Параметр** | **Тип** | **Значение** |
| ----------- | ----------- | ----------- |
| `id` | :no-translate[Int64] | Идентификатор товара в рамках заказа. |
| `count` | :no-translate[Int32] | Количество единиц товара в грузовом месте. |

{% endcut %}

**Пошаговые инструкции**

* [Актуальный способ передачи сведений о коробках FBS](../../step-by-step/fbs.md#order-info)

{% include notitle [limit](../../_auto/method_limits/setOrderShipmentBoxes.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `campaignId` | path | integer<int64> | да | Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями. |
| `orderId` | path | integer<int64> | да | Идентификатор заказа. |
| `shipmentId` | path | integer<int64> | да | { % note warning "Параметр больше не используется" % } Передайте любое число, чтобы получился корректный URL. { % endnote % } Идентификатор грузового места. |

## Запрос

**Тело запроса** (`application/json`):

- `boxes` — array[object] **обязательный**. Список грузовых мест. По его длине Маркет определяет количество мест.
  - `fulfilmentId` — string. {% note warning "Параметр устарел и будет отключен 19.10.2026." %} Не используйте этот параметр. {% endnote %}

## Ответы

**200** — Имеет значение только тип ответа. Если ответ `ОК`, количество грузомест записано.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. В ответе Маркет возвращает переданный вами список грузовых мест. Не обращайте на это поле внимания.
  - `boxes` — array[object] **обязательный**. Список грузовых мест. По его длине Маркет определил количество мест.
    - `id` — integer<int64>. Идентификатор коробки в составе заказа.
    - `fulfilmentId` — string. {% note warning "Параметр устарел и будет отключен 19.10.2026." %} Не используйте этот параметр. {% endnote %}

**400** — Для указанного заказа сейчас нельзя задать количество грузомест, так как у заказа неподходящий статус.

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

**404** — Запрашиваемый ресурс не найден. [Подробнее об ошибке](../../concepts/error-codes.md#404)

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
