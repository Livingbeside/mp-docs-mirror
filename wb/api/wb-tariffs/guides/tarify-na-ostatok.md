---
title: Тарифы на остаток
api: wb-wb-tariffs
tag: stockRates
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/wb-tariffs"
content_sha: b9abf6b7827f761f
---

# Тарифы на остаток

Тарифы на остаток можно получить с токеном любой [категории](./api-information#tag/authorization/Kategorii-tokenov)

С помощью методов этого подраздела вы можете получить данные по текущим и архивным тарифам:
 - для [коробов](./rates#tag/stockRates/operation/getV1TariffsBox)
 - для [монопаллет](./rates#tag/stockRates/operation/getV1TariffsPallet)

Методы возвращают коэффициенты тарифов без фиксации на поставку.
