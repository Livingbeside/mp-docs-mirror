---
title: Как получать отчеты и документы
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/reports.md"
fetched_at: "2026-12-23T02:46:33Z"
content_sha: 8e46aff3e7943a88
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/reports.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/reports.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/step-by-step/reports.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/reports.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22814705
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru).

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22814705

# Как получать отчеты и документы

API Маркета позволяет получать отчеты и документы. [Их типы](#generate)

Генерация занимает время, поэтому сначала нужно сделать запрос на саму генерацию, а потом на получение готового отчета или документа.


<!-- source: ru/_includes/mermaid/reports.md -->
```mermaid
%%{
  init: {
    'theme': 'base',
    'themeVariables': {
      'primaryColor': '#FDF3E8',
      'primaryTextColor': '#000000',
      'primaryBorderColor': '#BA9C80',
      'lineColor': '#BA9C80',
      'secondaryColor': '#94E1C4',
      'tertiaryColor': '#F84E57',
      'noteBkgColor': '#FED58D'
    }
  }
}%%

sequenceDiagram
    participant Merchant as Ваш магазин
    participant Market as Яндекс Маркет

    rect rgb(251, 243, 232)
        note right of Merchant: Получение отчета или документа
        Merchant ->>+ Market: POST v2/reports/<report_name>/generate
        Market ->> Market: Ставит отчет или документ<br>в очередь на генерацию.
        Market -->>- Merchant: OK: идентификатор, с помощью которого<br>можно будет получить готовый отчет или документ,<br>а также ожидаемая продолжительность генерации<br>(reportId + estimatedGenerationTime).
    end

    opt
      rect rgb(251, 243, 232)
        note right of Merchant: Необязательный шаг
        note right of Merchant: Проверка статуса генерации
        Merchant ->> Market: POST v3/businesses/{businessId}/reports/info<br>Идентификаторы в массиве reportIds
        Market -->> Merchant: OK: найдите элемент result.reports по reportId.<br>Статус — report.status, время — report.estimatedGenerationTime.
      end
    end

    rect rgb(251, 243, 232)
        note right of Merchant: Получение готового отчета или документа, когда прошло время, указанное в estimatedGenerationTime
        Merchant ->> Market: POST v3/businesses/{businessId}/reports/info<br>Идентификаторы в массиве reportIds
        Market -->> Merchant: OK: найдите элемент result.reports по reportId.<br>report.status = DONE — генерация завершена.<br>Ссылка — report.file, если поле присутствует.<br>Ошибка генерации — report.status = FAILED.<br>Нет данных — report.subStatus = NO_DATA.
    end
```
<!-- endsource: ru/_includes/mermaid/reports.md -->

## Как заказать отчет или документ {#generate}

Сделайте запрос, соответствующий типу нужного отчета или документа. В запросе задайте настройки и фильтры, а также укажите формат, в котором вы хотите получить результат. Доступные форматы указаны в описании каждого метода.


#|
|| **Тип отчета или документа**                  | **Как запустить генерацию**                                                                                                 ||
|| Отчет по схождению с закрывающими документами |[POST v2/reports/closure-documents/detalization/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateClosureDocumentsDetalizationReport.md)||
|| Отчет по счету маркетинга                     |[POST v1/businesses/{businessId}/reports/marketing-detalization/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateMarketingDetalizationReport.md)||
|| Отчет по охватному продвижению                |[POST v2/reports/banners-statistics/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateBannersStatisticsReport.md)                       ||
|| Отчет по бусту показов                        |[POST v2/reports/shows-boost/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateShowsBoostReport.md)                                     ||
|| Отчет по бусту продаж                         |[POST v2/reports/boost-consolidated/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateBoostConsolidatedReport.md)                       ||
|| Отчет по полкам                               |[POST v2/reports/shelf-statistics/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateShelfsStatisticsReport.md)                          ||
|| Закрывающие документы                         |[POST v2/reports/closure-documents/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateClosureDocumentsReport.md)                         ||
|| Лист сборки                                   |[POST v2/reports/documents/shipment-list/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateShipmentListDocumentReport.md)             ||
|| Файл со штрихкодами товаров                   |[POST v1/reports/documents/barcodes/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateBarcodesReport.md)                                ||
|| Отчет «Аналитика продаж»                      |[POST v2/reports/shows-sales/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateShowsSalesReport.md)                                     ||
|| Отчет по географии продаж                     |[POST v2/reports/sales-geography/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateSalesGeographyReport.md)                                ||
|| Отчет по движению товаров                     |[POST v2/reports/goods-movement/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateGoodsMovementReport.md)                               ||
|| Отчет по заказам                              |[POST v2/reports/united-orders/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateUnitedOrdersReport.md)                                 ||
|| Отчет по заказам с ювелирными изделиями       |[POST v2/reports/jewelry-fiscal/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateJewelryFiscalReport.md)                               ||
|| Отчет по ключевым показателям                 |[POST v2/reports/key-indicators/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateKeyIndicatorsReport.md)                               ||
|| Отчет «Конкурентная позиция»                  |[POST v2/reports/competitors-position/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateCompetitorsPositionReport.md)                   ||
|| Отчет по невыкупам и возвратам                |[POST v2/reports/united-returns/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateUnitedReturnsReport.md)                               ||
|| Отчет по оборачиваемости                      |[POST v2/reports/goods-turnover/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateGoodsTurnoverReport.md)                               ||
|| Отчет по остаткам на складах                  |[POST v2/reports/stocks-on-warehouses/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateStocksOnWarehousesReport.md)                    ||
|| Отчет по отзывам о товарах                    |[POST v2/reports/goods-feedback/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateGoodsFeedbackReport.md)                               ||
|| Отчет по платежам:

  * о платежах за период;
  * о платежном поручении;
  * о баллах Маркета.                            |[POST v2/reports/united-netting/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateUnitedNettingReport.md)                               ||
|| Отчет по реализации                           |[POST v2/reports/goods-realization/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateGoodsRealizationReport.md)                         ||
|| Отчет по стоимости услуг:

  * по дате начисления услуги;
  * по дате формирования акта.                   |[POST v2/reports/united-marketplace-services/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateUnitedMarketplaceServicesReport.md)      ||

|| Отчет «Цены»                                  |[POST v2/reports/goods-prices/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateGoodsPricesReport.md)                                   ||
|| Ярлыки на все коробки в нескольких заказах    |[POST v2/reports/documents/labels/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateMassOrderLabelsReport.md)                            ||
|#

## Как узнать, что отчет или документ готов {#status}

Сделайте запрос [POST v3/businesses/{businessId}/reports/info](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/getBusinessReportInfo.md).

Передайте полученные при запуске генерации идентификаторы в массиве `reportIds` в теле запроса. Для отчетов рекламодателя добавьте query-параметр `sourceType=ADVERTISER`.

В ответе вы получите статус генерации и ее ожидаемую продолжительность, если она известна.

## Как получить готовый отчет или документ {#get}

Повторите запрос [POST v3/businesses/{businessId}/reports/info](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/getBusinessReportInfo.md), когда пройдет ожидаемое время генерации.

Найдите нужный элемент в `result.reports` по полю `reportId`. Если `report.status` равен `DONE` и поле `report.file` присутствует, скачайте отчет или документ по этой ссылке.

{% note warning "Срок действия ссылки" %}

Ссылка актуальна **60 минут** с момента получения ответа, в котором она передана. При повторном получении ссылки Маркет выдает новую подписанную ссылку.

**Рекомендация для интеграций:** сразу после получения ссылки скачайте отчет и сохраните его у себя. Не сохраняйте ссылку для последующего использования — она станет недействительной после истечения срока действия.

{% endnote %}
