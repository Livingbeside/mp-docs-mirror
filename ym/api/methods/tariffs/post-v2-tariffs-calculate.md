---
title: Калькулятор стоимости услуг
api: yandex-market
method: POST
path: /v2/tariffs/calculate
operation_id: calculateTariffs
tags:
  - tariffs
  - fbs
  - fby
  - dbs
  - express
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: e209164641a3abed
---

# Калькулятор стоимости услуг

`POST /v2/tariffs/calculate`

{% include notitle [access](../../_auto/method_scopes/calculateTariffs.md) %}

Рассчитывает примерную стоимость услуг Маркета для каждого товара. В ответе товары идут в том же порядке, что и в запросе.

Итоговая стоимость зависит от того, какие услуги Маркет оказал по заказу.

**Как выбрать параметры расчета**

Для своего магазина укажите идентификатор кампании в `campaignId`. Параметры `sellingProgram` и `currency` не передавайте. [Как узнать идентификатор кампании](../../reference/campaigns/getCampaigns.md).

Используйте `campaignId`, если продаете товары из-за рубежа в Россию или хотите учесть сниженный тариф по подписке. [Как работает подписка для продавцов](https://yandex.ru/support/marketplace/ru/marketing/subscription).

Для расчета без привязки к магазину укажите модель работы в `sellingProgram` вместо `campaignId`. Для Market Yandex Go дополнительно передайте `UZS` в параметре `currency`.

**Как указать график выплат**

Стоимость перевода платежа покупателя (`PAYMENT_TRANSFER`) зависит от частоты выплат и отсрочки. Чтобы рассчитать стоимость для заданного графика, выберите его из таблицы и передайте значения в `parameters`. При расчете по `campaignId` пропустите `frequency` и `paymentDelayWeeks`, чтобы использовать график выплат по договору магазина.

| Продажи | Частота выплат (`frequency`) | Отсрочка в неделях (`paymentDelayWeeks`) |
| --- | --- | --- |
| В России | `DAILY` | `0` или пропустите параметр |
| В России | `WEEKLY` | `1`, `2` или `4` |
| Из-за рубежа в Россию по модели `FBS` или `FBY` | `WEEKLY` | `1`, `2` или `4` |
| В Узбекистане на Market Yandex Go | `DAILY`, `WEEKLY`, `BIWEEKLY` или `MONTHLY` | `0` или пропустите параметр |

Например, для еженедельных выплат с отсрочкой в 4 недели укажите `WEEKLY` в параметре `frequency` и `4` в `paymentDelayWeeks`.

Если запрос выполнен успешно (`200 OK`), но в списке `tariffs` нет `PAYMENT_TRANSFER`, проверьте, подходит ли график выплат для вашего магазина.

{% include notitle [limit](../../_auto/method_limits/calculateTariffs.md) %}

## Запрос

**Тело запроса** (`application/json`):

- `parameters` — object **обязательный**. Параметры для расчета стоимости услуг.
  - `campaignId` — integer<int64>. Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями.
  - `sellingProgram` — string (FBY, FBS, DBS, EXPRESS, LAAS). Модель работы. **Для продавцов Market Yandex Go** недоступны модели DBS и Экспресс. Обязательный параметр, если не указан параметр `campaignId`. Совместное использование параметров приведет к ошибке.
  - `frequency` — string (DAILY, WEEKLY, BIWEEKLY, MONTHLY). Частота выплат.
  - `paymentDelayWeeks` — integer<int32>. Отсрочка выплат в неделях. Если передаете `paymentDelayWeeks`, обязательно укажите `frequency`. Для ежедневных выплат (`DAILY`) в России и для любого графика выплат на Market Yandex Go в Узбекистане передайте `0` или пропустите параметр. Для еженедельных выплат (`WEEKLY`) в России укажите `1`, `2` или `4`. Это правило действует и при продажах из-за рубежа в Россию по модели `FBS` или `FBY`.
  - `currency` — string (RUR, USD, EUR, UAH, AUD, GBP, BYR, BYN, DKK, ISK, KZT, CAD…). Валюта расчета. Указывайте только вместе с `sellingProgram`. По умолчанию стоимость услуг рассчитывается в российских рублях (`RUR`). Для расчета в узбекских сумах укажите `UZS`.
- `offers` — array[object] **обязательный**. Товары, для которых нужно рассчитать стоимость услуг.
  - `categoryId` — integer<int64> **обязательный**. Идентификатор категории товара на Маркете. Для расчета стоимости услуг необходимо указать идентификатор [листовой категории](*list-category) товара. Чтобы узнать идентификатор категории, к которой относится товар, воспользуйтесь запросом [POST v2/categories/tree](../../reference/categories/getCategoriesTree.md).
  - `price` — number **обязательный**. Цена товара в валюте расчета.
  - `length` — number **обязательный**. Длина товара в сантиметрах.
  - `width` — number **обязательный**. Ширина товара в сантиметрах.
  - `height` — number **обязательный**. Высота товара в сантиметрах.
  - `weight` — number **обязательный**. Вес товара в килограммах.
  - `quantity` — integer<int32>. Квант продажи — количество единиц товара в одном товарном предложении. По умолчанию: `1`.

## Ответы

**200** — Стоимость услуг.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Стоимость услуг.
  - `offers` — array[object] **обязательный**. Стоимость услуг.
    - `offer` — object **обязательный**. Информация о товаре, которую вы передали в запросе для расчета стоимости услуг.
      - `categoryId` — integer<int64> **обязательный**. Идентификатор категории товара на Маркете. Для расчета стоимости услуг необходимо указать идентификатор [листовой категории](*list-category) товара. Чтобы узнать идентификатор категории, к которой относится товар, воспользуйтесь запросом [POST v2/categories/tree](../../reference/categories/getCategoriesTree.md).
      - `price` — number **обязательный**. Цена товара в валюте расчета.
      - `length` — number **обязательный**. Длина товара в сантиметрах.
      - `width` — number **обязательный**. Ширина товара в сантиметрах.
      - `height` — number **обязательный**. Высота товара в сантиметрах.
      - `weight` — number **обязательный**. Вес товара в килограммах.
      - `quantity` — integer<int32>. Квант продажи — количество единиц товара в одном товарном предложении. По умолчанию: `1`.
    - `tariffs` — array[object] **обязательный**. Список услуг и их стоимость. По некоторым услугам могут возвращаться несколько разных стоимостей. Например, в модели FBS стоимость услуги `SORTING` (обработка заказа) зависит от способа отгрузки и количества заказов в отгрузке. Подробнее о тарифах на услуги читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/introduction/rates/models/).
      - `type` — string (AGENCY_COMMISSION, PAYMENT_TRANSFER, FEE, DELIVERY_TO_CUSTOMER, CROSSREGIONAL_DELIVERY, EXPRESS_DELIVERY, SORTING, ORDER_ASSEMBLY, MIDDLE_MILE, ITEM_BOOKING) **обязательный**. Услуга Маркета.
      - `amount` — number. Стоимость услуги. Валюта указана в `currency`.
      - `currency` — string (RUR, USD, EUR, UAH, AUD, GBP, BYR, BYN, DKK, ISK, KZT, CAD…). Валюта, в которой рассчитывается услуга.
      - `parameters` — array[object] **обязательный**. Параметры расчета тарифа.
        - `name` — string **обязательный**. {% cut "Название параметра." %} Параметр `name` может принимать следующие значения: **Основные параметры:** - `value` — значение тарифа. - `billingUnit` — единицы измерения для товара. - `valueType` — тип значения тарифа: `absolute` (денежное значение) или `relative` (процент). - `priceDependence` — зависимость тарифа от цены товара. **Параметры диапазонов цен товара:** - `priceFrom` — минимальная цена товара, от которой применяется тариф. - `priceTo` — максимальная цена товара, до которой применяется тариф. **Параметры ограничений значения тарифа:** - `minValue` — минимальное значение тарифа. - `maxValue` — максимальное значение тарифа. **Параметры диапазонов дней:** - `dayFrom` — день, с которого начинает действовать тариф (для хранения). - `dayTo` — день, на который тариф прекращает действие (для хранения). **Параметры маршрута транзитной поставки:** - `xdocFrom` — начальная точка маршрута. - `xdocTo` — конечная точка маршрута. **Параметры частоты:** - `frequency` — частота выплат. - `paymentDelayWeeks` — отсрочка выплат при еженедельном графике — сколько недель назад были доставлены заказы, за которые приходит выплата. **Параметры складов и логистики:** - `transitWarehouseType` — тип места привоза товаров продавцом. - `orderCargoType` — тип груза заказа. **Параметры оборачиваемости:** - `turnoverFrom` — нижняя граница диапазона оборачиваемости, начиная с которой применяется тариф. - `turnoverTo` — верхняя граница диапазона оборачиваемости, исключая которую применяется тариф. **Параметры рейтинга:** - `ratingLowerBound` — нижняя граница диапазона рейтинга, по которому применяется тариф. - `ratingUpperBound` — верхняя граница диапазона рейтинга, по которому применяется тариф. **Параметры количества заказов:** - `fromOrders` — количество заказов, начиная с которого применяется тариф (включительно). - `toOrders` — количество заказов, до которого применяется тариф (не включительно). **Параметры доставки из-за рубежа:** - `shippingPrice` — стоимость отправления при доставке из-за рубежа. - `totalSurchargeForWeight` — сумма наценки за вес отправления при доставке из-за рубежа. {% note info "Не все параметры возвращаются для каждого тарифа." %} Набор параметров зависит от типа услуги и условий применения тарифа. {% endnote %} {% endcut %}
        - `value` — string **обязательный**. Значение параметра.

**400** — Запрос содержит неправильные данные. [Подробнее об ошибках при работе с тарифами](../../concepts/error-codes#tariffs)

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
