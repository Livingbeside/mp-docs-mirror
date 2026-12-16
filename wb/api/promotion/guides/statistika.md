---
title: Статистика
api: wb-promotion
tag: statistics
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/promotion"
content_sha: 1b8936f94ac83217
---

# Статистика

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Продвижение

С помощью методов этого подраздела вы можете получить статистику:
 - [поисковых кластеров](./promotion#tag/statistics/operation/postV0NormqueryStats)
 - [поисковых кластеров с детализацией по дням](./promotion#tag/statistics/operation/postV1NormqueryStats)
 - [плоскую статистику кампаний WB Продвижение](./promotion#tag/statistics/operation/getV4Fullstats)
 - [позиций карточек товаров в поисковой выдаче](./promotion#tag/statistics/operation/getV0Positions)
 - [кампаний](./promotion#tag/statistics/operation/postV1MediaCampaignsStats), [групп объявлений](./promotion#tag/statistics/operation/postV1MediaGroupsStats) и [креативов](./promotion#tag/statistics/operation/postV1MediaCreativesStats) сервиса [WB Медиа](https://cmp.wildberries.ru/media)
