---
title: Вопросы
api: wb-customer-communication
tag: questions
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/customer-communication"
content_sha: 64b774c06bf9677c
---

# Вопросы

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Вопросы и отзывы

 Узнать больше о вопросах можно в [справочном центре](https://seller.wildberries.ru/instructions/material/A-81?goBackOption=prevRoute&categoryId=30817062-14cc-4a82-bc78-3600c2b0685b)

С помощью методов этого подраздела вы можете получить:
 - [непросмотренные отзывы и вопросы](./customer-communication#tag/questions/operation/getV1NewFeedbacksQuestions)
 - [неотвеченные вопросы](./customer-communication#tag/questions/operation/getV1QuestionsCountUnanswered)
 - [количество вопросов](./customer-communication#tag/questions/operation/getV1QuestionsCount)
 - [список вопросов](./customer-communication#tag/questions/operation/getV1Questions)
 - [один вопрос по его ID](./customer-communication#tag/questions/operation/getV1Question)

Также вы можете [обрабатывать](./customer-communication#tag/questions/operation/patchV1Questions) полученные вопросы.
