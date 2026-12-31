---
title: Журнал изменений WB API
api: wildberries
kind: changelog
source: "https://dev.wildberries.ru/release-notes"
window: последние записи, страница отдаёт не всю историю
fetched_at: "2026-12-31T02:45:48Z"
content_sha: 28a6421c7a051e22
---

# Журнал изменений WB API

> Страница WB отдаёт в DOM только последние записи (прокрутка остальные не подгружает), поэтому здесь скользящее окно, а не вся история. Полная история накапливается в git: `mpdocs changes`.

# Журнал изменений

2026

Дек

Пн

28

Вт

29

Ср

30

Чт

31

Пт

1

Сб

2

Вс

3

Пн

4

Поиск

Все обновления

Выберите теги

Все обновления

Новое

Изменения

Устарело

Декабрь
2026

Изменения

## 29.12.2026

Работа с товарами

Цены и скидки

Временное изменение лимитов на запросы

По техническим причинам временно изменили [лимит запросов](/docs/openapi/api-information#tag/introduction/Limity-zaprosov) в методах [Цен и скидок](/docs/openapi/item-management#tag/pricesAndDiscounts). Новый лимит — **5 запросов в 6 секунд** на один профиль продавца суммарно для всех методов категории `Цены и скидки`.

Также обращаем ваше внимание, что при необходимости лимиты могут меняться. При получении ответа `429` ориентируйтесь на значение в заголовке `X-Ratelimit-Retry`.

О возвращении к стандартному лимиту 10 запросов в 6 секунд сообщим дополнительно.

Новое

## 28.12.2026

Документы и бухгалтерия

Финансовые отчёты

Удержание Агентского НДС в отчётах реализации

В ежедневных отчётах реализации за **1 января** и еженедельных отчётах реализации за **1-3 января** и далее:

- продавцам из Китая, ОАЭ, Таджикистана и Узбекистана будет возвращаться поле `agencyVatSum` в ответах метода получения списка отчётов реализации — [POST /api/finance/v1/sales-reports/list](/docs/openapi/documents-and-accounting#tag/financialReports/operation/postV1SalesReportsList)
- продавцам из [Китая](https://seller.wildberries.ru/news-v2/news-details?id=16026), Кыргызстана, [ОАЭ](https://seller.wildberries.ru/news-v2/news-details?id=16024), [Таджикистана](https://seller.wildberries.ru/news-v2/news-details?id=16028), Турции и [Узбекистана](https://seller.wildberries.ru/news-v2/news-details?id=16027) будет возвращаться поле `agencyVatAmount` в ответах методов получения детализаций к отчётам реализации:   по ID отчётов — [POST /api/finance/v1/sales-reports/detailed/ {reportId}](/docs/openapi/documents-and-accounting#tag/financialReports/operation/postV1SalesReportsDetailedReportId) за период — [POST /api/finance/v1/sales-reports/detailed](/docs/openapi/documents-and-accounting#tag/financialReports/operation/postV1SalesReportsDetailed)

Поле `agencyVat`, которое возвращается в ответах методов [POST /api/finance/v1/sales-reports/detailed/ {reportId}](/docs/openapi/documents-and-accounting#tag/financialReports/operation/postV1SalesReportsDetailedReportId) и [POST /api/finance/v1/sales-reports/detailed](/docs/openapi/documents-and-accounting#tag/financialReports/operation/postV1SalesReportsDetailed) продавцам из Кыргызстана, будет отключено **2 февраля**. Используйте вместо него поле `agencyVatAmount`.

Новое

## 21.12.2026

Аналитика и данные

Аналитика продавца CSV

История остатков

Изменения в отображении складов в WB API с 21 декабря

Добавили поля `countryName` — страна отгрузки — и `cargoType` — тип товара — в ответы методов:

- Остатки на складах WB — [POST /api/analytics/v1/stocks-report/wb-warehouses](/docs/openapi/analytics#tag/stocksReport/operation/postV1StocksReportWbWarehouses)
- Остатки на складах продавца — [POST /api/analytics/v1/stocks-report/seller-warehouses](/docs/openapi/analytics#tag/stocksReport/operation/postV1StocksReportSellerWarehouses)
- Данные по размерам — [POST /api/v2/stocks-report/products/sizes](/docs/openapi/analytics#tag/stocksReport/operation/postV2StocksReportProductsSizes)
- Данные по складам — [POST /api/v2/stocks-report/offices](/docs/openapi/analytics#tag/stocksReport/operation/postV2StocksReportOffices)

Склады WB теперь [отображаются](https://seller.wildberries.ru/news-v2/news-details?id=15884) таким образом:

- в строках отчёта [Остатки на складах WB](/docs/openapi/analytics#tag/stocksReport/operation/postV1StocksReportWbWarehouses):

Список значений

- в строках отчёта [Данные по размерам](/docs/openapi/analytics#tag/stocksReport/operation/postV2StocksReportProductsSizes):

Список значений

- в строках отчёта [Данные по складам](/docs/openapi/analytics#tag/stocksReport/operation/postV2StocksReportOffices):

Список значений

- в строках отчётов по остаткам [Аналитики продавца CSV](/docs/openapi/analytics#tag/sellerAnalyticsCsv/operation/getV2NmReportDownloadsFileDownloadId):

Список значений

Новое

## 21.12.2026

Работа с товарами

Медиафайлы

Проверка статуса загрузки медиафайлов

Добавили метод проверки статуса загрузки медиафайлов в карточку товара — [GET /api/content/v3/media/ {taskId} /status](/docs/openapi/item-management#tag/mediaFiles/operation/getV3MediaTaskIdStatus).

ID задания на загрузку `taskId` возвращается в объекте `data` ответов методов загрузки:

- медиафайла — [POST /content/v3/media/file](/docs/openapi/item-management#tag/mediaFiles/operation/postV3MediaFile)
- медиафайлов по ссылкам — [POST /content/v3/media/save](/docs/openapi/item-management#tag/mediaFiles/operation/postV3MediaSave)

Изменения

## 18.12.2026

Заказы FBS

Поставки FBS

Изменения в Поставках FBS

Изменили количество грузомест в поставках на ПВЗ. В одном грузоместе может быть несколько заказов. Количество грузомест в поставке зависит от количества заказов в ней — максимальное количество грузомест должно быть вдвое меньше, чем количество заказов. Например, если в поставке 10 заказов, в неё можно добавить не больше 5 грузомест. Для 20 заказов — не больше 10 грузомест, для 21 — не больше 11.

Сначала добавьте заказы в поставку, потом создайте грузоместа с помощью метода [POST /api/v3/supplies/{supplyId}/trbx](/docs/openapi/orders-fbs#tag/fbsSupplies/operation/postV3SuppliesSupplyIdTrbx). При превышении количества грузомест в поставке вы получите ошибку `409` `FailedToAddSupplyTrbx`.

[Прежнее условие](/release-notes?id=595), по которому количество грузомест должно было совпадать с количеством заказов, больше не действует.

Изменения

## 16.12.2026

Заказы FBS

Поставки FBS

Изменения в Поставках FBS

С **15 декабря** поставки FBS нельзя перевести в доставку с помощью метода [PATCH /api/v3/supplies/{supplyId}/deliver](/docs/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3SuppliesSupplyIdDeliver), если:

- поставка отгружается на ПВЗ и в ней нет ни одного грузоместа — в ответе метода вы получите ошибку `409` `SupplyNeedBoxes`
- поставка доставляется транспортной компанией, обязательный ID ЭТрН не добавлен или не прошёл проверку — в ответе метода вы получите ошибку `409` `WaybillRequired`

С помощью метода [POST /api/v3/supplies/{supplyId}/trbx](/docs/openapi/orders-fbs#tag/fbsSupplies/operation/postV3SuppliesSupplyIdTrbx) теперь можно добавить в поставку только равное количество грузомест и заказов. Например, 10 грузомест для 10 заказов. **Обновлено 18.12**: [условие больше не действует](/release-notes?id=627).

Установить параметры отгрузки поставок с помощью метода [PATCH /api/marketplace/v3/fbs/supplies/shipping-method](/docs/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3FbsSuppliesShippingMethod) теперь можно только для поставок, в которых есть хотя бы один заказ. Если к поставке не добавлен ни один заказ, для этой поставки вы получите код `409` в объекте `error` массива `results` в ответе `200`.

Планируемую дату отгрузки в запросе метода [PATCH /api/marketplace/v3/fbs/supplies/shipping-method](/docs/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3FbsSuppliesShippingMethod) теперь обязательно передавать только для для заказов МГТ (`"cargoType":1`) и КГТ+ (`"cargoType":3`).

Новое

## 15.12.2026

Маркетинг и продвижение

Управление кампаниями

Автобиддер в API Продвижения

Добавили методы работы с автобиддером для кампаний CPC:

- Получить настройки автобиддера — [GET /api/advert/v0/autobid](https://dev.wildberries.ru/docs/openapi/promotion#tag/campaignManagement/operation/getV0Autobid)
- Управление автобиддером — [PUT /api/advert/v0/autobid](/docs/openapi/promotion#tag/campaignManagement/operation/putV0Autobid)

Методы доступны по **Персональному**, **Сервисному** и **Базовому** с секретом токену категории **Продвижение** продавцам, для которых автобиддер уже подключили на [портале продавцов](https://cmp.wildberries.ru/campaigns/list).

За сообщениями о подключении автобиддера следите в [новостях](https://seller.wildberries.ru/news-v2/news-list?types=4).

Добавили поля в ответ метода [GET /api/advert/v1/config](https://dev.wildberries.ru/docs/openapi/promotion/#tag/campaignManagement/operation/getV1Config):

- `cpcMaxBid` — максимальная ставка для кампаний CPC
- `cpmMaxBid` — максимальная ставка для кампаний CPM

Устарело

## 15.12.2026

Критичное изменение

Маркетинг и продвижение

Статистика

Отключение метода Статистика кампаний

С **8 февраля** отключим метод получения статистики кампаний — [GET /adv/v3/fullstats](/docs/openapi/promotion#tag/statistics/operation/getV3Fullstats). Вместо него используйте актуальную версию метода — [GET /api/advert/v4/fullstats](/docs/openapi/promotion#tag/statistics/operation/getV4Fullstats).

Новое

## 15.12.2026

Отчёты

Отчёт о возвратах и перемещении товаров

Локализация и трансграничные возвраты в Отчёте о возвратах и перемещении товаров

В ответ метода [GET /api/analytics/v1/item-returns](/docs/openapi/reports#tag/returnsAndItemMovementReport) добавили поля с информацией о трансграничных возвратах для продавцов из Китая, Турции и ОАЭ:

- `repaymentMethod` — способ возврата
- `trackingNumber` — трек-номер

Также в запрос метода добавили параметр `locale`. Используйте его, чтобы указать язык ответа для полей:

- `returnType` — тип возврата
- `returnStatus` — статус возврата
- `subjectName` — предмет
- `repaymentMethod` — способ возврата

При этом адреса ПВЗ для выдачи возврата продавцу в поле `dstOfficeAddress` возвращаются:

- на английском языке для всех `locale`, кроме `ru`, для ПВЗ за пределами РФ
- всегда на русском языке для ПВЗ в РФ

Новое

## 14.12.2026

Заказы DBW

Сборочные задания DBW

Новые методы DBW

Добавили методы для работы со списками сборочных заданий [DBW](/docs/openapi/orders-dbw#tag/dbwAssemblyOrders):

- Перевести сборочные задания на сборку — [POST /api/marketplace/v3/dbw/orders/status/confirm](/docs/openapi/orders-dbw#tag/dbwAssemblyOrders/operation/postV3DbwOrdersStatusConfirm)
- Отменить сборочные задания — [POST /api/marketplace/v3/dbw/orders/status/cancel](/docs/openapi/orders-dbw#tag/dbwAssemblyOrders/operation/postV3DbwOrdersStatusCancel)

Новые методы заменят устаревшие методы [PATCH /api/v3/dbw/orders/{orderId}/confirm](/docs/openapi/orders-dbw#tag/dbwAssemblyOrders/operation/patchV3DbwOrdersOrderIdConfirm) и [PATCH /api/v3/dbw/orders/{orderId}/cancel](/docs/openapi/orders-dbw#tag/dbwAssemblyOrders/operation/patchV3DbwOrdersOrderIdCancel). С **8 февраля** устаревшие методы будут отключены.

Новое

## 14.12.2026

Маркетинг и продвижение

Статистика

Новая версия API статистики WB Медиа

Теперь с помощью WB API вы можете получить статистику сервиса [WB Медиа](https://cmp.wildberries.ru/):

- по кампаниям — [POST /advert/v1/media/campaigns/stats](/docs/openapi/promotion#tag/statistics/operation/postV1MediaCampaignsStats)
- по группам объявлений — [POST /advert/v1/media/groups/stats](/docs/openapi/promotion#tag/statistics/operation/postV1MediaGroupsStats)
- по креативам — [POST /advert/v1/media/creatives/stats](/docs/openapi/promotion#tag/statistics/operation/postV1MediaCreativesStats)

Текущий метод получения статистики по медиакампаниям [POST /adv/v1/stats](/docs/openapi/promotion#tag/statistics/operation/postV1Stats) будет отключен **15 февраля**.

Новое

## 03.12.2026

Критичное изменение

Заказы FBS

Поставки FBS

Изменения в Поставках FBS

Теперь в WB API доступен метод [PATCH /api/marketplace/v3/fbs/supplies/waybill](/docs/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3FbsSuppliesWaybill). Используйте его, чтобы добавить в поставку ID электронной транспортной накладной — ЭТрН.

Указывать ЭТрН в поставке обязательно, если она [доставляется транспортной компанией](https://seller.wildberries.ru/instructions/ru/ru/material/documents-for-processing-the-delivery), `"shippingType":"transportCompany"`. Добавлять или менять ЭТрН можно только до сканирования поставки или её грузомест в пункте отгрузки.

Чтобы проверить статус обработки ЭТрН, используйте новый метод [POST /api/marketplace/v3/fbs/supplies/waybill/status](/docs/openapi/orders-fbs#tag/fbsSupplies/operation/postV3FbsSuppliesWaybillStatus).

Указать способ доставки транспортной компанией `"shippingType":"transportCompany"` можно с помощью метода [PATCH /api/marketplace/v3/fbs/supplies/shipping-method](/docs/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3FbsSuppliesShippingMethod).

Устарело

## 02.12.2026

Критичное изменение

Общее

Управление пользователями продавца

Изменения в Управлении пользователями продавца

С **21 декабря** в методе получения списка активных или приглашённых пользователей продавца [GET /api/v1/users](/docs/openapi/api-information#tag/sellerUserManagement/operation/getV1Users) отключим поля:

- `firstName` — имя пользователя
- `secondName` — фамилия пользователя
- `patronymic` — отчество пользователя

Обновления связаны с [подключением сервиса WB ID на портале продавцов](https://seller.wildberries.ru/news-v2/news-details?id=15445).

Ноябрь
2026

Новое

## 25.11.2026

Поставки FBW

Информация о поставках

Изменения в Информации о поставках

Добавили поле `correctedQuantity` с информацией о количестве товаров по Акту корректировки в ответы методов:

- [GET /api/v1/supplies/{ID}/goods](/docs/openapi/orders-fbw#tag/suppliesInformation/operation/getV1SuppliesIdGoods) — поле возвращается, если есть расхождения по товару, зафиксированные при приёмке
- [GET /api/v1/supplies/{ID}](/docs/openapi/orders-fbw#tag/suppliesInformation/operation/getV1SuppliesId) — поле возвращается, если есть расхождения, зафиксированные при приёмке поставки

Изменения

## 24.11.2026

Аналитика и данные

Лента заказов

Изменения в отображении складов WB в Ленте заказов

C **24 ноября** по-новому отображаем склады WB в строках [Ленты заказов](/docs/openapi/analytics#tag/orderFeed):

Список значений

Изменения

## 19.11.2026

Заказы FBS

Сборочные задания FBS

Новый статус сборочных заданий для трансграничных поставок

В ответ метода [POST /api/v3/orders/status](/docs/openapi/orders-fbs#tag/fbsAssemblyOrders/operation/postV3OrdersStatus) добавили новый статус для трансграничных поставок — `delivering_by_carrier`. Статус означает, что заказ передан перевозчику и находится в пути на склад WB.

Новый статус будет возвращаться в поле `wbStatus` вместо устаревших статусов `accepted_by_carrier` и `sent_to_carrier`. Устаревшие статусы останутся в ответе для сборочных заданий, созданных до **12 ноября**.

Новое

## 18.11.2026

Маркетинг и продвижение

Статистика

Изменения в API Продвижения

Добавили методы в API Продвижения:

- [GET /api/advert/v4/fullstats](/en/docs/openapi/promotion#tag/statistics/operation/getV4Fullstats) — новая версия статистики по кампаниям. Используйте, чтобы получать статистику кампаний в плоском формате с разделением по зонам показов и типам конверсии.
- [GET /api/advert/v0/positions](/en/docs/openapi/promotion#tag/statistics/operation/getV0Positions) — метод получения позиций карточек товаров в поисковой выдаче. Используйте, чтобы получать медианные позиции карточек товаров в поисковой выдаче и распределение показов по фиксированным диапазонам позиций.

Об отключении текущего метода [GET /adv/v3/fullstats](/en/docs/openapi/promotion#tag/statistics/operation/getV3Fullstats) сообщим дополнительно.

Устарело

## 16.11.2026

Критичное изменение

Маркетинг и продвижение

Финансы

Изменения в API Продвижения

Напоминаем, что сегодня мы начинаем [отключать](https://dev.wildberries.ru/release-notes?id=582) устаревший метод получения бюджета кампаний [GET /adv/v1/budget](/docs/openapi/promotion/#tag/finances/operation/getV1Budget).

Изменения

## 16.11.2026

Общее

Управление пользователями продавца

Изменения в Управлении пользователями продавца

Теперь с помощью WB API вы можете настроить доступ к получению отчёта [Оценка товара](https://seller.wildberries.ru/content-ratings) для пользователей профиля продавца.

Чтобы добавить пользователю право получать отчёт на Портале продавцов, укажите для этого пользователя `"code":"reportRating"` в массиве `access` в запросах методов:

- [POST /api/v1/invite](/docs/openapi/api-information#tag/sellerUserManagement/operation/postV1Invite)
- [PUT /api/v1/users/access](/docs/openapi/api-information#tag/sellerUserManagement/operation/putV1UsersAccess)

Новое

## 12.11.2026

Поставки FBW

Информация о поставках

Изменения в поставках FBW

В метод [GET /api/v1/supplies/{ID}/package](/docs/openapi/orders-fbw#tag/suppliesInformation/operation/getV1SuppliesIdPackage) добавили поле `packageId` — ID QR-стикера упаковки.

В поле `packageCode` теперь возвращается только закодированное значение QR-стикера упаковки.

$

/$

Мы используем [cookies](https://legal.wildberries.ru/global-confidentiality-policy/country/ru/lang/ru/#anchor-4.4), чтобы анализировать, как вы пользуетесь сайтом, и улучшать его
