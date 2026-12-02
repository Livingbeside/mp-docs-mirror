---
title: Отчёты об удержаниях
api: wb-reports
tag: retentionReports
group: ""
kind: guide
source: "https://dev.wildberries.ru/docs/openapi/reports"
content_sha: bc73be32d3ec7da6
---

# Отчёты об удержаниях

Для доступа к методам используйте [токен](./api-information#tag/authorization/Kak-sozdat-personalnyj-bazovyj-ili-testovyj-token) для категории Аналитика

 Узнать больше об отчётах об удержаниях можно в [справочном центре](https://seller.wildberries.ru/instructions/material/A-247?categoryId=5f2162c5-069b-416d-a4e1-48da2a76e6b0)

С помощью методов этого подраздела вы можете получить отчёты об [удержаниях](https://seller.wildberries.ru/analytics-reports/dimensions-penalties):
 - за [занижение габаритов упаковки](./reports#tag/retentionReports/operation/getV1MeasurementPenalties)
 - за [замеры склада](./reports#tag/retentionReports/operation/getV1WarehouseMeasurements)
 - за [подмены и неверные вложения](./reports#tag/retentionReports/operation/getV1Deductions)
 - за [самовыкупы](./reports#tag/retentionReports/operation/getV1AnalyticsAntifraudDetails)
 - за [маркировку товара](./reports#tag/retentionReports/operation/getV1AnalyticsGoodsLabeling)
