---
title: Настройки автовозврата
api: wb-orders-fbs
tag: autoreturnSettings
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/orders-fbs"
content_sha: 346f8ebb8aea6a7c
---

# Настройки автовозврата

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Маркетплейс

С помощью методов этого подраздела вы можете управлять [настройками автовозврата](https://seller.wildberries.ru/marketplace-settings) малогабаритных товаров:
 - [получить](./orders-fbs#tag/autoreturnSettings/operation/getV3FbsSettingsAutoreturns) и [обновить](./orders-fbs#tag/autoreturnSettings/operation/patchV3FbsSettingsAutoreturns) настройки автовозврата продавца
 - [получить](./orders-fbs#tag/autoreturnSettings/operation/postV3FbsSettingsAutoreturnsItems) и [обновить](./orders-fbs#tag/autoreturnSettings/operation/patchV3FbsSettingsAutoreturnsItems) настройки автовозврата товара
 - получить [список предметов, которые не хранятся на складах WB](./orders-fbs#tag/autoreturnSettings/operation/getV3FbsSettingsAutoreturnsSubcategoriesRestricted)
