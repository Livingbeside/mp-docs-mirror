---
title: История остатков
api: wb-analytics
tag: stocksReport
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/analytics"
content_sha: dd6a7afc31f81560
---

# История остатков

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Аналитика

 Узнать, как использовать методы в бизнес-кейсах, можно в [инструкции](/knowledge-base/articles/019ef14c-c72d-717a-9fc2-b0b2f361dc80) по работе с Историей остатков

 Узнать больше об аналитике остатков можно в [справочном центре](https://seller.wildberries.ru/instructions/ru/ru/material/stock-history-report)

Отчёт об [истории остатков](https://seller.wildberries.ru/remains-analytics/history-remains) состоит из данных детализированной таблицы товаров и данных виджета детализации по регионам.

С помощью методов этого подраздела вы можете получить [отчёт о статистике остатков](https://seller.wildberries.ru/content-analytics/history-remains):
 - текущие остатки на складах [WB](./analytics#tag/stocksReport/operation/postV1StocksReportWbWarehouses) и [продавца](./analytics#tag/stocksReport/operation/postV1StocksReportSellerWarehouses) по размерам
 - данные по таблице товаров с агрегацией по [группам](./analytics#tag/stocksReport/operation/postV2StocksReportProductsGroups), [товарам](./analytics#tag/stocksReport/operation/postV2StocksReportProductsProducts), [размерам](./analytics#tag/stocksReport/operation/postV2StocksReportProductsSizes)
 - данные виджета **География заказов** с детализацией по [складам](./analytics#tag/stocksReport/operation/postV2StocksReportOffices)

Остатки в ответах методов этого подраздела возвращаются на текущий день.

 Чтобы получать остатки по дням за период до 3 месяцев от текущей даты, используйте методы Аналитика продавца CSV — тип отчёта STOCK_HISTORY_DAILY_CSV
