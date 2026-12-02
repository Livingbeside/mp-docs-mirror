---
title: Закреплённые отзывы
api: wb-customer-communication
tag: pinnedFeedbacks
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/customer-communication"
content_sha: 1cfe600a3ef96509
---

# Закреплённые отзывы

Для доступа к методам используйте [токен](./api-information#tag/authorization) для категории Вопросы и отзывы

 Узнать больше о закреплённых отзывах можно в [справочном центре](https://seller.wildberries.ru/instructions/ru/ru/material/pinned-reviews?categoryId=3c971375-9939-45e8-ab82-376019be8942&goBackOption=prevRoute)

С помощью методов этого подраздела вы можете:
 - [получить список закреплённых и откреплённых отзывов](./customer-communication#tag/pinnedFeedbacks/operation/getV1Pins)
 - [закрепить отзывы](./customer-communication#tag/pinnedFeedbacks/operation/postV1Pins). Метод доступен по [подписке Джем](https://seller.wildberries.ru/monetization/jam) или c [тарифной опцией](https://seller.wildberries.ru/tariff-constructor) **Закрепление отзыва**
 - [открепить отзывы](./customer-communication#tag/pinnedFeedbacks/operation/deleteV1Pins)
 - [получить количество закреплённых и откреплённых отзывов](./customer-communication#tag/pinnedFeedbacks/operation/getV1PinsCount)
 - [получить лимиты закреплённых отзывов по подписке и тарифной опции](./customer-communication#tag/pinnedFeedbacks/operation/getV1PinsLimits)
