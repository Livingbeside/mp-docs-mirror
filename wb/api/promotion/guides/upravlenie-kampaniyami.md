---
title: Управление кампаниями
api: wb-promotion
tag: campaignManagement
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/promotion"
content_sha: 4b03e90d74ef50f7
---

# Управление кампаниями

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Продвижение

С помощью методов управления кампаниями вы можете:
 - [удалять](./promotion#tag/campaignManagement/operation/getV0Delete) кампанию
 - [изменять название](./promotion#tag/campaignManagement/operation/getV0Delete) кампании
 - [запускать](./promotion#tag/campaignManagement/operation/getV0Start) кампанию
 - [ставить кампанию на паузу](./promotion#tag/campaignManagement/operation/getV0Pause)
 - [завершать](./promotion#tag/campaignManagement/operation/getV0Stop) кампанию
 - изменять [список карточек товаров в кампаниях](./promotion#tag/campaignManagement/operation/patchV0AuctionNms)
 - получать [конфигурационные значения продвижения](./promotion#tag/campaignManagement/operation/getV1Config)
 - получать [список рекомендуемых ставок](./promotion#tag/campaignManagement/operation/getV0BidsRecommendations)
 - менять [ставки в кампаниях](./promotion#tag/campaignManagement/operation/patchV1Bids)
 - настраивать [места размещения в кампаниях с ручной ставкой](./promotion#tag/campaignManagement/operation/putV0AuctionPlacements)
 - получать [настройки дневных лимитов](./promotion#tag/campaignManagement/operation/getV0DailyLimits) кампаний
 - настраивать [дневные лимиты](./promotion#tag/campaignManagement/operation/putV0DailyLimits) кампаний
 - получать [настройки автобиддера](./promotion#tag/campaignManagement/operation/getV0Autobid)
 - настраивать [автобиддер](./promotion#tag/campaignManagement/operation/putV0Autobid)
