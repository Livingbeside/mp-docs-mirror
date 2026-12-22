---
title: Информация о товарах, которые размещены в заданном магазине
api: yandex-market
method: POST
path: /v2/campaigns/{campaignId}/offers
operation_id: getCampaignOffers
tags:
  - offers
  - dbs
  - fby
  - fbs
  - express
  - laas
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: fec1ff9bc7142662
---

# Информация о товарах, которые размещены в заданном магазине

`POST /v2/campaigns/{campaignId}/offers`

{% include notitle [access](../../_auto/method_scopes/getCampaignOffers.md) %}

Возвращает список товаров, которые размещены в заданном магазине. Для каждого товара указываются параметры размещения.

{% include notitle [limit](../../_auto/method_limits/getCampaignOffers.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `campaignId` | path | integer<int64> | да | Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями. |
| `pageToken` | query | string | нет | Идентификатор страницы c результатами. Если параметр не указан, возвращается первая страница. Передавайте значение выходного параметра `nextPageToken`, полученное при последнем запросе. |
| `limit` | query | integer<int32> | нет | — |

## Запрос

**Тело запроса** (`application/json`):

- `offerIds` — array[string]. Идентификаторы товаров, информация о которых нужна. {% note warning "Такой список возвращается только целиком" %} Не используйте это поле одновременно с фильтрами по статусам карточек, категориям, брендам или тегам. Если вы хотите воспользоваться фильтрами, оставьте поле пустым. Если вы запрашиваете информацию по конкретным SKU, не заполняйте: * `pageToken` * `limit` {% endnote %}
- `statuses` — array[string (PUBLISHED, CHECKING, DISABLED_BY_PARTNER, DISABLED_AUTOMATICALLY, REJECTED_BY_MARKET, CREATING_CARD, NO_CARD, NO_STOCKS, ARCHIVED, READY_FOR_PUBLICATION)]. Фильтр по статусам товаров.
- `categoryIds` — array[integer<int32>]. Фильтр по категориям на Маркете.
- `vendorNames` — array[string]. Фильтр по брендам.
- `tags` — array[string]. Фильтр по тегам.

## Ответы

**200** — Список товаров, размещенных в заданном магазине.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Список товаров в заданном магазине.
  - `paging` — object. Идентификатор следующей страницы.
    - `nextPageToken` — string. Идентификатор следующей страницы результатов.
  - `offers` — array[object] **обязательный**. Страница списка товаров.
    - `offerId` — string **обязательный**. Ваш SKU — идентификатор товара в вашей системе. Правила использования SKU: * У каждого товара SKU должен быть свой. * Уже заданный SKU нельзя освободить и использовать заново для другого товара. Каждый товар должен получать новый идентификатор, до того никогда не использовавшийся в вашем каталоге. SKU товара можно изменить в кабинете продавца на Маркете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku). {% note warning %} Пробельные символы в начале и конце значения автоматически удаляются. Например, `" SKU123 "` и `"SKU123"` будут обработаны как одинаковые значения. {% endnote %} [Что такое SKU и как его назначать](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)
    - `available` — boolean. {% note warning "Параметр устарел и будет отключен 19.10.2026." %} Вместо него используйте методы скрытия товаров с витрины * [GET v2/campaigns/{campaignId}/hidden-offers](../../reference/hidden-offers/getHiddenOffers.md) — просмотр скрытых товаров; * [POST v2/campaigns/{campaignId}/hidden-offers](../../reference/hidden-offers/addHiddenOffers.md) — скрытие товаров; * [POST v2/campaigns/{campaignId}/hidden-offers/delete](../../reference/hidden-offers/deleteHiddenOffers.md) — возобновление показа. {% endnote %} Есть ли товар в продаже.
    - `basicPrice` — object. Цена товара для всех магазинов.
      - `value` — number **обязательный**. Цена товара.
      - `currencyId` — string (RUR, USD, EUR, UAH, AUD, GBP, BYR, BYN, DKK, ISK, KZT, CAD…) **обязательный**. Валюта.
      - `discountBase` — number. Зачеркнутая цена. Число должно быть целым. Вы можете указать цену со скидкой от 5 до 99%. Передавайте этот параметр при каждом обновлении цены, если предоставляете скидку на товар.
      - `updatedAt` — string<date-time> **обязательный**. Время последнего обновления.
    - `campaignPrice` — object. Цена, установленная в отдельном магазине.
      - `value` — number. Цена товара.
      - `discountBase` — number. Зачеркнутая цена. Число должно быть целым. Вы можете указать цену со скидкой от 5 до 99%. Передавайте этот параметр при каждом обновлении цены, если предоставляете скидку на товар.
      - `currencyId` — string (RUR, USD, EUR, UAH, AUD, GBP, BYR, BYN, DKK, ISK, KZT, CAD…). Валюта, в которой указана цена товара.
      - `vat` — integer<int32>. Идентификатор НДС, применяемый для товара: * `2` — НДС 10%. Например, используется при реализации отдельных продовольственных и медицинских товаров. * `5` — НДС 0%. Например, используется при продаже товаров, вывезенных в таможенной процедуре экспорта, или при оказании услуг по международной перевозке товаров. * `6` — НДС не облагается, используется только для отдельных видов услуг. * `7` — НДС 20%. Основной НДС с 2019 года до 1 января 2026 года. При передаче автоматически заменяется на НДС 22% (14). С 1 июля 2026 года значение будет больше недоступно для передачи. * `10` — НДС 5%. НДС для упрощенной системы налогообложения (УСН). * `11` — НДС 7%. НДС для упрощенной системы налогообложения (УСН). * `14` — НДС 22%. Основной НДС с 1 января 2026 года. Если параметр не указан, используется НДС, установленный в кабинете. **Для продавцов :no-translate[Market Yandex Go]** недоступна передача и получение НДС.
      - `updatedAt` — string<date-time> **обязательный**. Время последнего обновления.
    - `status` — string (PUBLISHED, CHECKING, DISABLED_BY_PARTNER, DISABLED_AUTOMATICALLY, REJECTED_BY_MARKET, CREATING_CARD, NO_CARD, NO_STOCKS, ARCHIVED, READY_FOR_PUBLICATION). Статус товара.
    - `errors` — array[object]. Ошибки, препятствующие размещению товара на витрине.
      - `message` — string. Тип ошибки.
      - `comment` — string. Пояснение.
    - `warnings` — array[object]. Предупреждения, не препятствующие размещению товара на витрине.
      - `message` — string. Тип ошибки.
      - `comment` — string. Пояснение.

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
