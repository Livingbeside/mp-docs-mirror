---
title: Карточки товаров
api: wb-work-with-products
tag: listings
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/work-with-products"
content_sha: 89646abac9a002a4
---

# Карточки товаров

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Контент

 Узнать, как использовать методы в бизнес-кейсах, можно в [инструкции](/knowledge-base/articles/019d49a4-1320-71bb-9dac-8ba07e7177ce/rabota-s-tovarami) по работе с товарами

 Узнать больше о карточках товаров можно в [справочном центре](https://seller.wildberries.ru/instructions/material/A-165?categoryId=3a795fe1-d5cb-4120-be1a-387eed6494e5)

С помощью методов этого подраздела вы можете:
 - получать [списки с подробной информацией](./item-management#tag/listings/operation/postV2GetCardsList) об уже созданных карточках
 - получать карточки, при создании или редактировании которых [произошли ошибки](./item-management#tag/listings/operation/postV2CardsErrorList)
 - [объединять и разъединять созданные карточки](./item-management#tag/listings/operation/postV2CardsMoveNm)
 - [редактировать данные карточки товара](./item-management#tag/listings/operation/postV2CardsUpdate)
 - работать с корзиной: можно [переносить карточки товаров](./item-management#tag/listings/operation/postV2CardsDeleteTrash) в корзину и [восстанавливать их](./item-management#tag/listings/operation/postV2CardsRecover) оттуда
 - получать [списки карточек товаров в корзине](./item-management#tag/listings/operation/postV2GetCardsTrash)
