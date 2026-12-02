---
title: Документы
api: wb-documents-and-accounting
tag: documents
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/documents-and-accounting"
content_sha: dee43d5e102b8f84
---

# Документы

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Документы

С помощью методов этого подраздела вы можете получить [документы продавца](https://seller.wildberries.ru/supplementary-agreements) различных категорий: акты, бухгалтерские отчёты, оферты, письма, списки товаров, УКД, УПД, уведомления.

С помощью методов этого подраздела вы можете:
 - получить [категории документов](./documents-and-accounting#tag/documents/operation/getV1DocumentsCategories)
 - получить [список документов продавца](./documents-and-accounting#tag/documents/operation/getV1DocumentsList), доступных для загрузки
 - загрузить [один](./documents-and-accounting#tag/documents/operation/getV1DocumentsDownload) или [несколько](./documents-and-accounting#tag/documents/operation/postV1DocumentsDownloadAll) документов из полученного списка
