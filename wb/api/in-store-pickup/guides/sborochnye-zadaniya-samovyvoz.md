---
title: Сборочные задания Самовывоз
api: wb-in-store-pickup
tag: inStorePickupAssemblyOrders
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/in-store-pickup"
content_sha: 8e3dd6b9164d28cb
---

# Сборочные задания Самовывоз

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Маркетплейс

 Узнать, как использовать методы в бизнес-кейсах, можно в [инструкции](/knowledge-base/articles/019d49a4-16d3-7b8c-b42a-026b566a8e29/samovyvoz) по работе с заказами Самовывоз

Порядок работы со сборочными заданиями Самовывоз:
1. Получите [новое](./in-store-pickup#tag/inStorePickupAssemblyOrders/operation/getV3ClickCollectOrdersNew) сборочное задание.
1. Переведите его [на сборку](./in-store-pickup#tag/inStorePickupAssemblyOrders/operation/postV3ClickCollectOrdersStatusConfirm).
1. Получите [информацию о покупателе](./in-store-pickup#tag/inStorePickupAssemblyOrders/operation/postV3ClickCollectOrdersClient).
1. Сообщите, что сборочное задание [готово к выдаче](./in-store-pickup#tag/inStorePickupAssemblyOrders/operation/postV3ClickCollectOrdersStatusPrepare).
1. После того как сборочное задание получит статус `Готово к выдаче`, вы можете проверить, [принадлежит ли это сборочное задание покупателю](./in-store-pickup#tag/inStorePickupAssemblyOrders/operation/postV3ClickCollectOrdersClientIdentity).
1. Сообщите, что покупатель [принял](./in-store-pickup#tag/inStorePickupAssemblyOrders/operation/postV3ClickCollectOrdersStatusReceive) заказ или [отказался](./in-store-pickup#tag/inStorePickupAssemblyOrders/operation/postV3ClickCollectOrdersStatusReject) от него.
