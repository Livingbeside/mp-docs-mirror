---
title: Список магазинов пользователя
api: yandex-market
method: GET
path: /v2/campaigns
operation_id: getCampaigns
tags:
  - campaigns
  - dbs
  - express
  - fbs
  - fby
  - laas
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: 78621aa45f334ffe
---

# Список магазинов пользователя

`GET /v2/campaigns`

{% include notitle [access](../../_auto/method_scopes/getCampaigns.md) %}

**Для Api-Key-токена:** возвращает список магазинов в кабинете, для которого выдан токен. Нельзя получить список только подагентских магазинов.

**Для OAuth-токена:** возвращает список магазинов, к которым имеет доступ пользователь — владелец токена авторизации, использованного в запросе. Для агентских пользователей список состоит из подагентских магазинов.

{% note warning "Ограничение для параметра `pageSize`" %}

Не передавайте значение больше 100.

{% endnote %}

{% include notitle [limit](../../_auto/method_limits/getCampaigns.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `pageToken` | query | string | нет | Идентификатор страницы c результатами. Если параметр не указан, возвращается первая страница. Передавайте значение выходного параметра `nextPageToken`, полученное при последнем запросе. |
| `limit` | query | integer<int32> | нет | {% note warning %} У данного лимита нет значения по умолчанию. {% endnote %} |
| `page` | query | integer<int32> | нет | {% note warning "Параметр устарел и будет отключен 05.10.2026." %} Вместо `page` и `pageSize` используйте пагинацию по `pageToken` и `limit`. [Подробнее о типах пагинации и их использовании](../../concepts/pagination.md) {% endnote %} Номер страницы результатов. Используется вместе с параметром `pageSize`. |
| `pageSize` | query | integer<int32> | нет | {% note warning "Параметр устарел и будет отключен 05.10.2026." %} Вместо `page` и `pageSize` используйте пагинацию по `pageToken` и `limit`. [Подробнее о типах пагинации и их использовании](../../concepts/pagination.md) {% endnote %} Размер страницы. Используется вместе с параметром `page`. |

## Ответы

**200** — Магазины пользователя.

- `campaigns` — array[object] **обязательный**. Список с информацией по каждому магазину.
  - `domain` — string. Название магазина.
  - `id` — integer<int64>. Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями.
  - `clientId` — integer<int64>. {% note warning "Параметр устарел и будет отключен 05.10.2026." %}   {% endnote %} Идентификатор плательщика в Яндекс Балансе.
  - `business` — object. Информация о кабинете.
    - `id` — integer<int64>. Идентификатор кабинета. {% if audience == "partner" %}Чтобы его узнать, воспользуйтесь запросом [GET v2/campaigns](../../reference/campaigns/getCampaigns.md). ℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html) {% endif %}
    - `name` — string. Название бизнеса.
  - `placementType` — string (FBS, FBY, DBS, LAAS). Модель, по которой работает магазин: * `FBS` — FBS или Экспресс. * `FBY` — FBY. * `DBS` — DBS. * `LAAS` — LaaS.
  - `apiAvailability` — string (AVAILABLE, DISABLED_BY_INACTIVITY, DISABLED_BY_NO_ACTIVE_CONTRACT, MANUALLY_DISABLED, DISABLED_BY_NO_PLACEMENT_TYPE). Возможность использовать API: * `AVAILABLE` — методы API доступны для выполнения запросов. * `DISABLED_BY_INACTIVITY` — методы API недоступны, так как магазин не размещал товары на витрине больше 90 дней. * `DISABLED_BY_NO_ACTIVE_CONTRACT` — методы API недоступны из-за отсутствия активного договора с Маркетом. * `MANUALLY_DISABLED` — методы API недоступны, так как интеграция выключена вручную. * `DISABLED_BY_NO_PLACEMENT_TYPE` — методы API недоступны, так как магазин не подключен к программе размещения. [Подробная инструкция по восстановлению доступа](../../concepts/api-access.md)
- `pager` — object. Модель для пагинации.
  - `total` — integer<int32>. Сколько всего найдено элементов.
  - `from` — integer<int32>. Начальный номер найденного элемента на странице.
  - `to` — integer<int32>. Конечный номер найденного элемента на странице.
  - `currentPage` — integer<int32>. Текущая страница.
  - `pagesCount` — integer<int32>. Общее количество страниц.
  - `pageSize` — integer<int32>. Размер страницы.
- `paging` — object. Идентификатор следующей страницы.
  - `nextPageToken` — string. Идентификатор следующей страницы результатов.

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
