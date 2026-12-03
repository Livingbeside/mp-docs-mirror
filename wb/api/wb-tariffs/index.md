---
title: Тарифы — все методы
api: wb-wb-tariffs
spec_version: rates
operations: 5
source: "https://dev.wildberries.ru/docs/openapi/wb-tariffs"
content_sha: 42c8f5b630e14580
---

# Тарифы

Узнать больше о тарифах можно в [справочном центре](https://seller.wildberries.ru/instructions/ru/ru/material/fees-site-section)

С помощью методов этого раздела вы можете получить:
 - [комиссии](./rates#tag/fees)
 - [тарифы на поставку](./rates#tag/supplyRates)
 - [тарифы на остаток](./rates#tag/stockRates)
 - [тарифы на возврат товаров продавцу](./rates#tag/returnCostToSeller)

Версия спеки: `rates` · методов: **5** · разделов справки: **5**

Источник: https://dev.wildberries.ru/docs/openapi/wb-tariffs

| Метод | Путь | Раздел | Описание |
|---|---|---|---|
| `GET` | `/api/tariffs/v1/acceptance/coefficients` | supplyRates | [Тарифы на поставку](supplyrates/get-api-tariffs-v1-acceptance-coefficients.md) |
| `GET` | `/api/v1/tariffs/box` | stockRates | [Тарифы для коробов](stockrates/get-api-v1-tariffs-box.md) |
| `GET` | `/api/v1/tariffs/commission` | fees | [Комиссия по категориям товаров](fees/get-api-v1-tariffs-commission.md) |
| `GET` | `/api/v1/tariffs/pallet` | stockRates | [Тарифы для монопаллет](stockrates/get-api-v1-tariffs-pallet.md) |
| `GET` | `/api/v1/tariffs/return` | returnCostToSeller | [Тарифы на возврат](returncosttoseller/get-api-v1-tariffs-return.md) |
