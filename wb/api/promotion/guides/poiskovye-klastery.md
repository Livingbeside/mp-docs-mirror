---
title: Поисковые кластеры
api: wb-promotion
tag: searchClusters
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/promotion"
content_sha: c11caa1e843b2380
---

# Поисковые кластеры

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Продвижение

**Поисковый кластер** — это сгруппированный список запросов, по которым покупатели ищут товары на WB. В кластер входят:
 - синонимы
 - запросы в разном роде: мужской, женский, средний
 - запросы с опечатками
 - разные формы слова
 - близкие по смыслу словосочетания

Например, в кластер `футболка мужская` войдут также запросы `футболка мужкая`, `футболки мужские с рукавом`, `футболки мужские` и другие похожие словосочетания.

С помощью методов этого подраздела вы можете:
 - получить [статистику поисковых запросов](./promotion#tag/statistics/operation/postV0NormqueryStats), по которым уже были показы
 - проверить [списки активных и неактивных поисковых кластеров](./promotion#tag/searchClusters/operation/postV0NormqueryList)
 - установить [ставки](./promotion#tag/searchClusters/operation/postV1NormqueryBids) для кампаний с ручной ставкой
 - установить [ставки в валюте профиля продавца](./promotion#tag/searchClusters/operation/postV1NormqueryBids) для кампаний с ручной ставкой
 - [удалить](./promotion#tag/searchClusters/operation/deleteV0NormqueryBids) ставки для кампаний

Чтобы проверить валюту профиля продавца и шаги ставок, используйте метод [конфигурационных значений продвижения](./promotion#tag/campaignManagement/operation/getV1Config). Для каждого поискового кластера можно установить одну ставку.

 [Установите минус-фразы](./promotion#tag/searchClusters/operation/postV0NormquerySetMinus), чтобы исключить кластеры запросов из кампаний. Товар не будет продвигаться по минус-фразам. Вы можете [проверять](./promotion#tag/searchClusters/operation/postV0NormqueryGetMinus) установленные минус-фразы.
