---
title: Настройки магазина
api: yandex-market
method: GET
path: /v2/campaigns/{campaignId}/settings
operation_id: getCampaignSettings
tags:
  - campaigns
  - dbs
  - fbs
  - express
  - fby
  - laas
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: 9f1a6bebef4e1e11
---

# Настройки магазина

`GET /v2/campaigns/{campaignId}/settings`

{% include notitle [access](../../_auto/method_scopes/getCampaignSettings.md) %}

Возвращает информацию о настройках магазина, идентификатор которого указан в запросе.

{% include notitle [limit](../../_auto/method_limits/getCampaignSettings.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `campaignId` | path | integer<int64> | да | Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями. |

## Ответы

**200** — Настройки магазина.

- `settings` — object. Настройки магазина.
  - `countryRegion` — integer<int64>. Идентификатор региона, в котором находится магазин.
  - `shopName` — string. Наименование магазина на Яндекс Маркете. Если наименование отсутствует, значение параметра выводится — `null`.
  - `showInContext` — boolean. {% note warning "Параметр устарел и будет отключен 12.10.2026." %}   {% endnote %} Признак размещения магазина на сайтах партнеров Яндекс Дистрибуции. Возможные значения: * `false` — магазин не размещен на сайтах партнеров Яндекс Дистрибуции. * `true` — магазин размещен на сайтах партнеров Яндекс Дистрибуции.
  - `showInPremium` — boolean. {% note warning "Параметр устарел и будет отключен 12.10.2026." %}   {% endnote %} Признак показа предложений магазина в блоке над результатами поиска (cпецразмещение). Возможные значения: * `false` — предложения не показываются в блоке cпецразмещения. * `true` — предложения показываются в блоке cпецразмещения.
  - `useOpenStat` — boolean. {% note warning "Параметр устарел и будет отключен 12.10.2026." %}   {% endnote %} Признак использования внешней интернет-статистики. Возможные значения: * `false` — внешняя интернет-статистика не используется. * `true` — внешняя интернет-статистика используется.
  - `localRegion` — object. Информация о своем регионе магазина.
    - `id` — integer<int64>. Идентификатор региона.
    - `name` — string. Название региона.
    - `type` — string (OTHER, CONTINENT, REGION, COUNTRY, COUNTRY_DISTRICT, REPUBLIC, CITY, VILLAGE, CITY_DISTRICT, SUBWAY_STATION, REPUBLIC_AREA). Тип региона. Возможные значения: * `CITY_DISTRICT` — район города. * `CITY` — крупный город. * `CONTINENT` — континент. * `COUNTRY_DISTRICT` — область. * `COUNTRY` — страна. * `REGION` — регион. * `REPUBLIC_AREA` — район субъекта федерации. * `REPUBLIC` — субъект федерации. * `SUBWAY_STATION` — станция метро. * `VILLAGE` — город. * `OTHER` — неизвестный регион.
    - `deliveryOptionsSource` — string (WEB, YML). Источник информации о расписании работы службы доставки. Возможные значения: * `WEB` — информация получена из настроек кабинета продавца на Маркете. * `YML` — информация получена из прайс-листа магазина.
    - `delivery` — object. Информация о доставке в своем регионе магазина.
      - `schedule` — object. Расписание работы службы доставки в своем регионе.
        - `availableOnHolidays` — boolean. Признак работы службы доставки в государственные праздники. Возможные значения. * `false` — служба доставки не работает в праздничные дни. * `true` — служба доставки работает в праздничные дни.
        - `customHolidays` — array[string<date-dd-MM-yyyy>] **обязательный**. Список дней, в которые служба доставки не работает. Дни магазин указал в кабинете продавца на Маркете.
        - `customWorkingDays` — array[string<date-dd-MM-yyyy>] **обязательный**. Список выходных и праздничных дней, в которые служба доставки работает. Дни магазин указал в кабинете продавца на Маркете.
        - `period` — object. Период, за который рассчитывается итоговый список нерабочих дней службы доставки.
          - `fromDate` — string<date-dd-MM-yyyy>. Дата (включительно) начала периода, по которому рассчитан итоговый список нерабочих дней службы доставки. Формат даты: `ДД-ММ-ГГГГ`.
          - `toDate` — string<date-dd-MM-yyyy>. Дата (включительно) окончания периода, по которому рассчитан итоговый список нерабочих дней службы доставки. Формат даты: `ДД-ММ-ГГГГ`.
        - `totalHolidays` — array[string<date-dd-MM-yyyy>] **обязательный**. Итоговый список нерабочих дней службы доставки. Список рассчитывается с учетом выходных, нерабочих дней и государственных праздников. Информацию по ним магазин указывает в кабинете продавца на Маркете.
        - `weeklyHolidays` — array[integer<int32>] **обязательный**. Список выходных дней недели и государственных праздников.
  - `taxation` — object **обязательный**. Информация о налогообложении.
    - `vat` — string (VAT_22, NO_VAT, VAT_12, VAT_10, VAT_05, VAT_07). Ставка НДС. Возможные значения: * `VAT_22` — НДС 22%. * `NO_VAT` — НДС не облагается. * `VAT_12` — НДС 12%. * `VAT_10` — НДС 10%. * `VAT_05` — НДС 5%. * `VAT_07` — НДС 7%. Если у партнёра в кабинете установлена ставка, не входящая в список, — значение не возвращается.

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
