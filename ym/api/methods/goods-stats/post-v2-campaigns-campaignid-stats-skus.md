---
title: Отчет по товарам
api: yandex-market
method: POST
path: /v2/campaigns/{campaignId}/stats/skus
operation_id: getGoodsStats
tags:
  - goods-stats
  - fby
  - fbs
  - express
  - dbs
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: 8ba2cfbdc4ad12ee
---

# Отчет по товарам

`POST /v2/campaigns/{campaignId}/stats/skus`

{% include notitle [access](../../_auto/method_scopes/getGoodsStats.md) %}

Возвращает подробный отчет по товарам, которые вы разместили на Маркете. С помощью отчета вы можете узнать, например, об остатках на складе, об условиях хранения ваших товаров и т. д.

{% include notitle [limit](../../_auto/method_limits/getGoodsStats.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `campaignId` | path | integer<int64> | да | Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями. |

## Запрос

**Тело запроса** (`application/json`):

- `shopSkus` — array[string] **обязательный**. Список ваших идентификаторов SKU.

## Ответы

**200** — Отчет по товарам.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Отчет по товарам.
  - `shopSkus` — array[object] **обязательный**. Список товаров.
    - `shopSku` — string. Ваш SKU — идентификатор товара в вашей системе. Правила использования SKU: * У каждого товара SKU должен быть свой. * Уже заданный SKU нельзя освободить и использовать заново для другого товара. Каждый товар должен получать новый идентификатор, до того никогда не использовавшийся в вашем каталоге. SKU товара можно изменить в кабинете продавца на Маркете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku). {% note warning %} Пробельные символы в начале и конце значения автоматически удаляются. Например, `" SKU123 "` и `"SKU123"` будут обработаны как одинаковые значения. {% endnote %} [Что такое SKU и как его назначать](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)
    - `marketSku` — integer<int64>. SKU на Маркете — идентификатор карточки товара на Маркете.
    - `name` — string. Название товара.
    - `price` — number. Цена товара в валюте, которая установлена [в кабинете продавца на Маркете](https://partner.market.yandex.ru/).
    - `categoryId` — integer<int64>. Идентификатор категории товара на Маркете.
    - `categoryName` — string. Название категории товара на Маркете.
    - `weightDimensions` — object. Информация о весе и габаритах товара. Если товар уже привязан к карточке (`marketSku`), в ответе вернутся габариты из карточки Маркета, а не размеры, которые вы передаете.
      - `length` — number. Длина товара в сантиметрах.
      - `width` — number. Ширина товара в сантиметрах.
      - `height` — number. Высота товара в сантиметрах.
      - `weight` — number. Вес товара в килограммах.
    - `warehouses` — array[object]. Информация о складах, на которых хранится товар. Параметр не приходит, если товара нет ни на одном складе.
      - `id` — integer<int64>. Идентификатор склада.
      - `name` — string. Название склада.
      - `stocks` — array[object] **обязательный**. Информация об остатках товаров на складе.
        - `type` — string (FIT, FREEZE, AVAILABLE, QUARANTINE, UTILIZATION, DEFECT, EXPIRED) **обязательный**. Тип остатков.
        - `count` — integer<int64> **обязательный**. Значение остатков.
    - `tariffs` — array[object]. Информация о тарифах, по которым нужно заплатить за услуги Маркета. По некоторым услугам могут возвращаться несколько разных стоимостей. Например, в модели FBS стоимость услуги `SORTING` (обработка заказа) зависит от способа отгрузки и количества заказов в отгрузке. Подробнее о тарифах на услуги читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/introduction/rates/models/).
      - `type` — string (AGENCY_COMMISSION, PAYMENT_TRANSFER, STORAGE, WITHDRAW, SURPLUS, FEE, DELIVERY_TO_CUSTOMER, CROSSREGIONAL_DELIVERY, CROSSREGIONAL_DELIVERY_RETURN, DISPOSAL, SORTING_CENTER_STORAGE, EXPRESS_DELIVERY…) **обязательный**. Услуга Маркета, за которую начисляется тариф.
      - `percent` — number. {% note warning "Параметр устарел и будет отключен 12.10.2026." %} Вместо него используйте `amount`. {% endnote %} Значение тарифа в процентах.
      - `amount` — number **обязательный**. Значение тарифа.
      - `currency` — string (RUR, USD, EUR, UAH, AUD, GBP, BYR, BYN, DKK, ISK, KZT, CAD…) **обязательный**. Валюта, в которой указано значение тарифа.
      - `parameters` — array[object] **обязательный**. Параметры расчета тарифа.
        - `name` — string **обязательный**. {% cut "Название параметра." %} Параметр `name` может принимать следующие значения: **Основные параметры:** - `value` — значение тарифа. - `billingUnit` — единицы измерения для товара. - `valueType` — тип значения тарифа: `absolute` (денежное значение) или `relative` (процент). - `priceDependence` — зависимость тарифа от цены товара. **Параметры диапазонов цен товара:** - `priceFrom` — минимальная цена товара, от которой применяется тариф. - `priceTo` — максимальная цена товара, до которой применяется тариф. **Параметры ограничений значения тарифа:** - `minValue` — минимальное значение тарифа. - `maxValue` — максимальное значение тарифа. **Параметры диапазонов дней:** - `dayFrom` — день, с которого начинает действовать тариф (для хранения). - `dayTo` — день, на который тариф прекращает действие (для хранения). **Параметры маршрута транзитной поставки:** - `xdocFrom` — начальная точка маршрута. - `xdocTo` — конечная точка маршрута. **Параметры частоты:** - `frequency` — частота выплат. - `paymentDelayWeeks` — отсрочка выплат при еженедельном графике — сколько недель назад были доставлены заказы, за которые приходит выплата. **Параметры складов и логистики:** - `transitWarehouseType` — тип места привоза товаров продавцом. - `orderCargoType` — тип груза заказа. **Параметры оборачиваемости:** - `turnoverFrom` — нижняя граница диапазона оборачиваемости, начиная с которой применяется тариф. - `turnoverTo` — верхняя граница диапазона оборачиваемости, исключая которую применяется тариф. **Параметры рейтинга:** - `ratingLowerBound` — нижняя граница диапазона рейтинга, по которому применяется тариф. - `ratingUpperBound` — верхняя граница диапазона рейтинга, по которому применяется тариф. **Параметры количества заказов:** - `fromOrders` — количество заказов, начиная с которого применяется тариф (включительно). - `toOrders` — количество заказов, до которого применяется тариф (не включительно). **Параметры доставки из-за рубежа:** - `shippingPrice` — стоимость отправления при доставке из-за рубежа. - `totalSurchargeForWeight` — сумма наценки за вес отправления при доставке из-за рубежа. {% note info "Не все параметры возвращаются для каждого тарифа." %} Набор параметров зависит от типа услуги и условий применения тарифа. {% endnote %} {% endcut %}
        - `value` — string **обязательный**. Значение параметра.
    - `pictures` — array[string]. Ссылки (URL) изображений товара в хорошем качестве.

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
