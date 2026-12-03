---
title: Склады продавца
api: wb-work-with-products
tag: sellerWarehouses
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/work-with-products"
content_sha: 70155b14af4fc614
---

# Склады продавца

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Маркетплейс

 Узнать, как использовать методы в бизнес-кейсах, можно в [инструкции](/knowledge-base/articles/019d49a4-1320-71bb-9dac-8ba07e7177ce/rabota-s-tovarami) по работе с товарами

 Узнать больше о складах продавца можно в [справочном центре](https://seller.wildberries.ru/instructions/material/A-6?categoryId=2a88d2ed-45c4-4205-a540-7d0e87f0193d)

На складах продавца доступно управление [остатками товаров](./item-management#tag/sellerWarehousesInventory).

С помощью методов этого подраздела вы можете:
 - получать [список складов WB](./item-management#tag/sellerWarehouses/operation/getV3Offices), чтобы связывать склады WB и склады продавца при [создании](./item-management#tag/sellerWarehouses/operation/postV3Warehouses) и [редактировании](./item-management#tag/sellerWarehouses/operation/putV3WarehousesWarehouseId) склада
 - получать [список складов продавца](./item-management#tag/sellerWarehouses/operation/getV3Warehouses)
 - [получать](./item-management#tag/sellerWarehouses/operation/getV3DbwWarehousesWarehouseIdContacts) и [обновлять](./item-management#tag/sellerWarehouses/operation/putV3DbwWarehousesWarehouseIdContacts) список контактов складов модели DBW
 - [создавать](./item-management#tag/sellerWarehouses/operation/postV3Warehouses) склады модели FBS
 - [обновлять](./item-management#tag/sellerWarehouses/operation/putV3WarehousesWarehouseId) склады продавца
 - [удалять](./item-management#tag/sellerWarehouses/operation/deleteV3WarehousesWarehouseId) склады продавца
