---
title: Отзывы
api: wb-customer-communication
tag: feedbacks
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/customer-communication"
content_sha: fdfba2551e243bb6
---

# Отзывы

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Вопросы и отзывы

 Узнать больше об отзывах можно в [справочном центре](https://seller.wildberries.ru/instructions/material/A-79?goBackOption=prevRoute&categoryId=3c971375-9939-45e8-ab82-376019be8942)

С помощью методов этого подраздела вы можете получить:
 - [непросмотренные отзывы и вопросы](./customer-communication#tag/questions/operation/getV1NewFeedbacksQuestions)
 - [необработанные отзывы](./customer-communication#tag/feedbacks/operation/getV1FeedbacksCountUnanswered)
 - [количество отзывов](./customer-communication#tag/feedbacks/operation/getV1FeedbacksCount)
 - [список отзывов](./customer-communication#tag/feedbacks/operation/getV1Feedbacks)
 - [один отзыв по его ID](./customer-communication#tag/feedbacks/operation/getV1Feedback)
 - [список архивных отзывов](./customer-communication#tag/feedbacks/operation/getV1FeedbacksArchive)

Также вы можете:
 - [ответить на отзыв](./customer-communication#tag/feedbacks/operation/postV1FeedbacksAnswer)
 - [отредактировать ответ на отзыв](./customer-communication#tag/feedbacks/operation/patchV1FeedbacksAnswer)
 - [вернуть товар по ID отзыва](./customer-communication#tag/feedbacks/operation/postV1FeedbacksOrderReturn)
