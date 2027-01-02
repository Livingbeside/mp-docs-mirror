---
title: Журнал изменений WB API
api: wildberries
kind: changelog
source: "https://dev.wildberries.ru/release-notes"
window: последние записи, страница отдаёт не всю историю
fetched_at: "2027-01-02T02:49:52Z"
content_sha: 7762eb6b74f9abec
---

# Журнал изменений WB API

> Страница WB отдаёт в DOM только последние записи (прокрутка остальные не подгружает), поэтому здесь скользящее окно, а не вся история. Полная история накапливается в git: `mpdocs changes`.

# Журнал изменений

2027

Янв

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

Устарело

## 15.12.2026

Критичное изменение

Маркетинг и продвижение

Статистика

Отключение метода Статистика кампаний

С **8 февраля** отключим метод получения статистики кампаний — [GET /adv/v3/fullstats](/docs/openapi/promotion#tag/statistics/operation/getV3Fullstats). Вместо него используйте актуальную версию метода — [GET /api/advert/v4/fullstats](/docs/openapi/promotion#tag/statistics/operation/getV4Fullstats).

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

Изменения

## 16.11.2026

Общее

Управление пользователями продавца

Изменения в Управлении пользователями продавца

Теперь с помощью WB API вы можете настроить доступ к получению отчёта [Оценка товара](https://seller.wildberries.ru/content-ratings) для пользователей профиля продавца.

Чтобы добавить пользователю право получать отчёт на Портале продавцов, укажите для этого пользователя `"code":"reportRating"` в массиве `access` в запросах методов:

- [POST /api/v1/invite](/docs/openapi/api-information#tag/sellerUserManagement/operation/postV1Invite)
- [PUT /api/v1/users/access](/docs/openapi/api-information#tag/sellerUserManagement/operation/putV1UsersAccess)

Устарело

## 16.11.2026

Критичное изменение

Маркетинг и продвижение

Финансы

Изменения в API Продвижения

Напоминаем, что сегодня мы начинаем [отключать](https://dev.wildberries.ru/release-notes?id=582) устаревший метод получения бюджета кампаний [GET /adv/v1/budget](/docs/openapi/promotion/#tag/finances/operation/getV1Budget).

Новое

## 12.11.2026

Поставки FBW

Информация о поставках

Изменения в поставках FBW

В метод [GET /api/v1/supplies/{ID}/package](/docs/openapi/orders-fbw#tag/suppliesInformation/operation/getV1SuppliesIdPackage) добавили поле `packageId` — ID QR-стикера упаковки.

В поле `packageCode` теперь возвращается только закодированное значение QR-стикера упаковки.

Новое

## 09.11.2026

Критичное изменение

Маркетинг и продвижение

Кампании

Новая версия Информации о кампаниях

Добавили новую версию метода получения информации о кампаниях — [GET /api/advert/v3/adverts](/docs/openapi/promotion#tag/campaigns/operation/getV3Adverts).

Теперь с помощью WB API вы можете получить информацию не только по списку ID кампаний, но и по всем рекламным кампаниям — для этого используйте параметры пагинации limit и next.

Текущий метод [GET /api/advert/v2/adverts](/docs/openapi/promotion#tag/campaigns/operation/getV2Adverts) будет отключен **10 января**.

Изменения

## 03.11.2026

Аналитика и данные

Аналитика продавца CSV

История остатков

Отчёты

Основные отчёты

Изменения в отображении складов в WB API с 9 ноября

C **9 ноября** будем по-новому отображать склады:

- в строках отчёта [Остатки на складах WB](/docs/openapi/analytics#tag/stocksReport/operation/postV1StocksReportWbWarehouses):

Список значений

- в строках отчёта [Данные по размерам](/docs/openapi/analytics#tag/stocksReport/operation/postV2StocksReportProductsSizes):

Список значений

- в строках отчёта [Данные по складам](/docs/openapi/analytics#tag/stocksReport/operation/postV2StocksReportOffices):

Список значений

- в строках отчётов по остаткам [Аналитики продавца CSV](/docs/openapi/analytics#tag/sellerAnalyticsCsv/operation/getV2NmReportDownloadsFileDownloadId):

Список значений

- в строках отчётов [Заказы](/docs/openapi/reports#tag/mainReports/operation/getV1SupplierOrders) и [Продажи](/docs/openapi/reports#tag/mainReports/operation/getV1SupplierSales): выделим СГТ-склады отгрузки в РФ с помощью значения поля `warehouseName` — `Склад WB СГТ РФ`. Будет доступно для заказов и продаж со значением `date` от 9 ноября

Октябрь
2026

Новое

## 27.10.2026

Общее

API коммуникаций

Новый метод API коммуникаций

Добавили метод [GET /api/communications/v1/notifications](/docs/openapi/api-information#tag/newsApi/operation/getV1Notifications). С его помощью вы можете получать уведомления [WB Partners](https://seller.wildberries.ru/) на русском языке.

Метод доступен только для продавцов из РФ.

Устарело

## 21.10.2026

Поставки FBW

Маркетинг и продвижение

Отчёты

Отключение песочниц Статистика, Поставки FBW, Продвижение

C **5 ноября** отключим [песочницы](https://dev.wildberries.ru/sandbox) на следующих адресах:

- https://statistics-api-sandbox.wildberries.ru
- https://supplies-api-sandbox.wildberries.ru
- https://advert-api-sandbox.wildberries.ru

Новое

## 20.10.2026

Заказы FBS

Поставки FBS

Новый метод получения пунктов отгрузки

Добавили новую версию метода получения списка пунктов отгрузки — [GET /api/marketplace/v3/fbs/supplies/{supplyId}/shipping-points](/docs/openapi/orders-fbs#tag/fbsSupplies/operation/getV3FbsSuppliesSupplyIdShippingPoints). Теперь с помощью WB API вы можете получить список пунктов, доступных для отгрузки указанной в запросе поставки. Используйте эту информацию, чтобы устанавливать параметры отгрузки поставок методом [PATCH /api/marketplace/v3/fbs/supplies/shipping-method](/docs/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3FbsSuppliesShippingMethod).

Текущую версию метода — [GET /api/marketplace/v3/fbs/shipping-points](/docs/openapi/orders-fbs#tag/fbsSupplies/operation/getV3FbsShippingPoints) — отключим **20** **ноября**.

Новое

## 15.10.2026

Заказы FBS

Поставки FBS

Трек-номер для трансграничных поставок

В ответ метода [GET /api/v3/orders](/docs/openapi/orders-fbs#tag/fbsAssemblyOrders/operation/getV3Orders) добавили поле `trackNumber` с информацией о трек-номере для трансграничных поставок.

Изменения

## 14.10.2026

Общее

Информация о продавце

Изменения в методе Получить информацию о продавце

В метод [GET /api/v1/seller-info](/docs/openapi/api-information#tag/sellerInformation/operation/getV1SellerInfo) добавили поле `country` — информацию о стране регистрации профиля продавца.

Новое

## 14.10.2026

Заказы FBS

Поставки FBS

Перевод сборочных заданий с доставки на сборку

Добавили метод перевода сборочного задания с доставки на сборку — [PATCH /api/marketplace/v3/fbs/supplies/{supplyId}/orders/transfer](https://dev.wildberries.ru/docs/openapi/orders-fbs/#tag/fbsSupplies/operation/patchV3FbsSuppliesSupplyIdOrdersTransfer). Используйте метод, чтобы переместить сборочное задание из закрытой поставки в открытую.

Сборочное задание можно перевести из доставки на сборку, если выполняются все условия:

- сборочное задание находится в статусе `complete` — в доставке
- поставка, в которую нужно перенести сборочное задание, [не передана в доставку](/docs/openapi/orders-fbs#tag/fbsSupplies/operation/patchV3SuppliesSupplyIdDeliver)
- сборочное задание ранее не переносили из закрытой поставки в открытую

Чтобы проверить, можно ли перевести сборочное задание из доставки на сборку, используйте метод [получения статусов сборочных заданий](/docs/openapi/orders-fbs#tag/fbsAssemblyOrders/operation/postV3OrdersStatus), поле `isTransferable`.

Новое

## 08.10.2026

DBS

Сборочные задания DBS

Изменения в песочнице Маркетплейс

Добавили параметр `deliveryType` — тип доставки — в запрос метода [POST /api/v3/test/dbs/orders/make](/docs/openapi-other/sandbox-environment#tag/marketplaceDbs/operation/postV3TestDbsOrdersMake).

Теперь вы можете создавать тестовые сборочные задания моделей DBS в ПВЗ и EDBS.

Изменения

## 07.10.2026

Аналитика и данные

Поисковые запросы по вашим товарам

Изменение времени обновления данных в Поисковых запросах по вашим товарам

С **12 октября** данные по поисковым запросам по вашим товарам будут обновляться 1 раз в 2 часа в отчётах:

- [Основная страница](/docs/openapi/analytics#tag/searchQueriesForYourItems/operation/postV2SearchReportReport)
- [Пагинация по группам](/docs/openapi/analytics#tag/searchQueriesForYourItems/operation/postV2SearchReportTableGroups)
- [Пагинация по товарам в группе](/docs/openapi/analytics#tag/searchQueriesForYourItems/operation/postV2SearchReportTableDetails)
- [Поисковые запросы по товару](/docs/openapi/analytics#tag/searchQueriesForYourItems/operation/postV2SearchReportProductSearchTexts)
- [Заказы и позиции по поисковым запросам товара](/docs/openapi/analytics#tag/searchQueriesForYourItems/operation/postV2SearchReportProductOrders)
- `SEARCH_QUERIES_PREMIUM_REPORT_GROUP` — отчёт по параметрам поиска по предметам, брендам и ярлыкам в методе [POST /api/v2/nm-report/downloads](/docs/openapi/analytics#tag/sellerAnalyticsCsv/operation/postV2NmReportDownloads)
- `SEARCH_QUERIES_PREMIUM_REPORT_PRODUCT` — отчёт по параметрам поиска по артикулам WB в методе [POST /api/v2/nm-report/downloads](/docs/openapi/analytics#tag/sellerAnalyticsCsv/operation/postV2NmReportDownloads)
- `SEARCH_QUERIES_PREMIUM_REPORT_TEXT` — отчёт по текстам поисковых запросов в методе [POST /api/v2/nm-report/downloads](/docs/openapi/analytics#tag/sellerAnalyticsCsv/operation/postV2NmReportDownloads)

Новое

## 06.10.2026

DBS

Сборочные задания DBS

Изменения в сборочных заданиях DBS

В метод [POST /api/v3/dbs/orders/client](/docs/openapi/dbs#tag/dbsAssemblyOrders/operation/postV3DbsOrdersClient) добавили поля с дополнительными номерами телефонов для связи с покупателем:

- `additionalPhones` — дополнительные номера
- `replacementAdditionalPhones` — дополнительные подменные номера

Устарело

## 05.10.2026

Отчёты

Продажи по регионам

Отключение отчёта Продажи по регионам

С **3 ноября** [отключим](https://seller.wildberries.ru/news-v2/news-details?id=14313) метод [GET /api/v1/analytics/region-sale](/docs/openapi/reports#tag/salesByRegions/operation/getV1AnalyticsRegionSale). Чтобы получить статистику продаж по регионам, используйте данные отчёта [Лента заказов](/docs/openapi/analytics#tag/orderFeed/operation/postV1OrderFeed) — подробнее в [инструкции](/knowledge-base/articles/01a09d9e-4f79-7016-b641-0718252e6572/lenta-zakazov#prodazhi-po-regionam).

Новое

## 02.10.2026

Работа с товарами

Создание карточек товаров

Карточки товаров

Дополнительный GTIN в карточках товаров

Добавили параметр `gtin` в методы:

- [POST content/v2/cards/upload](/docs/openapi/item-management#tag/listingItems/operation/postV2CardsUpload)
- [POST content/v2/cards/update](/docs/openapi/item-management#tag/listings/operation/postV2CardsUpdate)
- [POST content/v2/cards/upload/add](/docs/openapi/item-management#tag/listingItems/operation/postV2CardsUploadAdd)

Указывайте дополнительный GTIN в новом параметре только если такое же значение GTIN вы ранее указывали в одной из карточек товара в параметре `skus`. Нельзя указывать один и тот же GTIN в `skus` для разных карточек или размеров товаров

Дополнительный `gtin` теперь также возвращается в ответе метода [POST content/v2/get/cards/list](/docs/openapi/item-management#tag/listings/operation/postV2GetCardsList) — поле `gtin`.

Новое

## 01.10.2026

Критичное изменение

Аналитика и данные

Поисковые запросы по вашим товарам

Изменения в Аналитике продавца CSV

С **12 октября** в отчёте по текстам поисковых запросов по вашим товарам —`SEARCH_QUERIES_PREMIUM_REPORT_TEXT` — метода [GET /api/v2/nm-report/downloads/file/{downloadId}](/docs/openapi/analytics/#tag/sellerAnalyticsCsv/operation/getV2NmReportDownloadsFileDownloadId) отключим поля:

- `OpenCardPercentile` — процент, на который показатель количества открытий карточки товара выше, чем у карточек других продавцов по поисковому запросу
- `AddToCartPercentile` — процент, на который показатель добавлений в корзину выше, чем у карточек других продавцов по поисковому запросу
- `OpenToCartPercentile` — процент, на который показатель конверсии в корзину выше, чем у карточек других продавцов по поисковому запросу
- `OrdersPercentile` — процент, на который показатель заказов выше, чем у карточек других продавцов по поисковому запросу
- `CartToOrderPercentile` — процент, на который показатель конверсии в заказ выше, чем у карточек других продавцов по поисковому запросу

Сентябрь
2026

Новое

## 30.09.2026

Работа с товарами

Категории, предметы и характеристики

Новые методы для работы с товарами

Добавили методы для работы с карточками товаров. Теперь с помощью WB API вы можете получить:

- Список кодов ТН ВЭД — [GET /api/content/v2/directory/tnved/all](/docs/openapi/item-management#tag/categoriesSubcategoriesAndCharacteristics/operation/getV2DirectoryTnvedAll)
- Код ОКПД2 предмета — [GET /api/content/v2/directory/okpd](/docs/openapi/item-management#tag/categoriesSubcategoriesAndCharacteristics/operation/getV2DirectoryOkpd)
- Список кодов ОКПД2 — [GET /api/content/v2/directory/okpd/all](/docs/openapi/item-management#tag/categoriesSubcategoriesAndCharacteristics/operation/getV2DirectoryOkpdAll)

Новое

## 28.09.2026

Документы и бухгалтерия

Финансовые отчёты

Новые поля в детализациях к отчётам реализации

Добавили [новые поля](https://seller.wildberries.ru/news-v2/news-details?id=14226) в детализации к отчётам реализации [POST /api/finance/v1/sales-reports/detailed/{reportId}](/docs/openapi/financial-reports-and-accounting#tag/financialReports/operation/postV1SalesReportsDetailedReportId) и [POST api/finance/v1/sales-reports/detailed](/docs/openapi/financial-reports-and-accounting#tag/financialReports/operation/postV1SalesReportsDetailed):

- `buyerTaxRegistrationReasonCode` — КПП B2B-покупателя
- `utdUcdNumber` — номер УПД или УКД
- `utdUcdDate` — дата УПД или УКД

Изменения

## 28.09.2026

Аналитика и данные

Воронка продаж

Аналитика продавца CSV

Изменение времени обновления данных в Воронке продаж и Аналитике продавца CSV

С **24 сентября** данные обновляются 1 раз в 2 часа в следующих отчётах:

- [Статистика карточек товаров за период](/docs/openapi/analytics/#tag/salesFunnel/operation/postV3SalesFunnelProducts)
- [Статистика карточек товаров по дням](/docs/openapi/analytics/#tag/salesFunnel/operation/postV3SalesFunnelProductsHistory)
- [Статистика групп карточек товаров по дням](/docs/openapi/analytics/#tag/salesFunnel/operation/postV3SalesFunnelGroupedHistory)
- DETAIL_HISTORY_REPORT — отчёт воронки продаж по артикулам WB в методе [POST /api/v2/nm-report/downloads](/docs/openapi/analytics#tag/sellerAnalyticsCsv/operation/postV2NmReportDownloads)
- GROUPED_HISTORY_REPORT — отчёт воронки продаж по предметам, брендам и ярлыкам в методе [POST /api/v2/nm-report/downloads](/docs/openapi/analytics#tag/sellerAnalyticsCsv/operation/postV2NmReportDownloads)

Чтобы получить текущие данные без задержки обновления, используйте метод [POST /api/analytics/v1/order-feed](/docs/openapi/analytics/#tag/orderFeed/operation/postV1OrderFeed).

Новое

## 24.09.2026

Критичное изменение

Отчёты

Отчёт о возвратах и перемещении товаров

Новая версия отчёта по возвратам и перемещению товаров

Добавили новую версию метода получения отчёта **Возврат и перемещение товаров** — [GET /api/analytics/v1/item-returns](/docs/openapi/reports#tag/returnsAndItemMovementReport). C её помощью вы можете получать данные как по активным, так и по архивным возвратам за любой период времени.

В новом методе:

- добавили параметр `status`:  укажите `active`, чтобы получить в отчёте только активные возвраты укажите `archive`, чтобы получить в отчёте только архивные возвраты
- добавили пагинацию — параметры `limit` и `offset`

Метод доступен по [токену](/docs/openapi/api-information#tag/authorization) любого типа для категории **Аналитика**.

Текущий метод [GET /api/v1/analytics/goods-return](/docs/openapi/reports/#tag/returnsAndItemMovementReport/operation/getV1GoodsReturn) будет отключен **26 октября**.

Новое

## 23.09.2026

Маркетинг и продвижение

Управление кампаниями

Дневные лимиты кампаний в API Продвижения

Добавили методы для работы с дневными лимитами кампаний CPC. Теперь с помощью WB API вы можете:

- Получить настройки дневных лимитов кампаний — [GET /api/advert/v0/daily-limits](/docs/openapi/promotion/#tag/campaignManagement/operation/getV0DailyLimits)
- Управлять дневными лимитами — [PUT /api/advert/v0/daily-limits](/docs/openapi/promotion/#tag/campaignManagement/operation/putV0DailyLimits)

Методы доступны по **Персональному** и **Сервисному** токену категории **Продвижение**.

В ответ метода [GET /api/advert/v1/config](/docs/openapi/promotion/#tag/campaignManagement/operation/getV1Config) добавили поле `minDailyLimit` — минимально допустимый размер дневного лимита, вне зависимости от ставок кампании.

Новое

## 22.09.2026

Поставки FBW

Информация о поставках

Расхождения в поставках FBW

Добавили метод [GET /api/supplies/v1/discrepancies/{supplyId}](./docs/openapi/orders-fbw#tag/suppliesInformation/operation/getV1SuppliesSupplyIdDiscrepanciesQuantity). С его помощь вы можете получить расхождения между заявленным и фактическим количеством товара, выявленные при приёмке поставки.

В ответ метода получения деталей поставки — [GET /api/v1/supplies/{ID}](/docs/openapi/orders-fbw#tag/suppliesInformation/operation/getV1SuppliesId) добавили поле `discrepancies` — расхождения между заявленным и фактическим количеством товара в поставке.

$

/$

Мы используем [cookies](https://legal.wildberries.ru/global-confidentiality-policy/country/ru/lang/ru/#anchor-4.4), чтобы анализировать, как вы пользуетесь сайтом, и улучшать его
