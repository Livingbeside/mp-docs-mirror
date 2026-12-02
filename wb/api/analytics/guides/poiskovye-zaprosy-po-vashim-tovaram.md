---
title: Поисковые запросы по вашим товарам
api: wb-analytics
tag: searchQueriesForYourItems
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/analytics"
content_sha: 3dadd94cc89ef6e3
---

# Поисковые запросы по вашим товарам

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Аналитика

 Узнать, как использовать методы в бизнес-кейсах, можно в [инструкции](/knowledge-base/articles/019d49a4-0f6a-70bb-a87b-c1237a1a0714) по работе с Поисковыми запросами по вашим товарам

 Узнать больше об аналитике поисковых запросов можно в [справочном центре](https://seller.wildberries.ru/instructions/ru/ru/material/search-queries-report)

С помощью методов этого подраздела вы можете получить [отчёт по поисковым запросам по вашим товарам](https://seller.wildberries.ru/search-analytics/my-search-queries):
 - [основную страницу](./analytics#tag/searchQueriesForYourItems/operation/postV2SearchReportReport)
 - дополнительные данные к основной странице с [пагинацией по группам](./analytics#tag/searchQueriesForYourItems/operation/postV2SearchReportTableGroups) или [пагинацией по товарам в группе](./analytics#tag/searchQueriesForYourItems/operation/postV2SearchReportTableDetails)
 - [поисковые запросы по товару](./analytics#tag/searchQueriesForYourItems/operation/postV2SearchReportProductSearchTexts)
 - [заказы и позиции по поисковым запросам товара](./analytics#tag/searchQueriesForYourItems/operation/postV2SearchReportProductOrders)

 Вы можете использовать эти методы только с подпиской Джем
