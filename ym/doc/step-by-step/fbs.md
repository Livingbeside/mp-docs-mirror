---
title: Обработка FBS-заказов
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/fbs.md"
fetched_at: "2026-12-26T02:54:38Z"
content_sha: 2a84ee50e0e86297
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/fbs.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/fbs.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/step-by-step/fbs.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/fbs.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899

# Обработка FBS-заказов

API Маркета позволяет выполнять все те же действия, что выполняются в кабинете: смотреть новые заказы, получать для них ярлыки, что-то менять в них при необходимости и так далее.

{% note tip "Чтобы понимать, как все происходит" %}

Прочтите [статью об обработке заказов](https://yandex.ru/support/marketplace/orders/fbs/process.html).

{% endnote %}

## Шаг 1. Получение заказов {#new-orders}

Читайте инструкцию: [Получение заказов — опрос API или уведомления](https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/orders-receive.md)

Убедитесь, что все товары есть в наличии. Если все в порядке, переходите к шагу 2. Если чего-то не хватает, сначала прочитайте инструкцию [Перенос, отмена и сокращение заказа](#cancel-by-seller).


## Шаг 2. Генерация листа сборки {#shipment-list}

Генерация занимает время, поэтому сначала нужно сделать запрос на саму генерацию, а потом на получение готового листа сборки.

<!-- source: ru/_includes/mermaid/shipment-list.md -->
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
        note right of Merchant: Получение листа сборки
        Merchant ->>+ Market: POST v2/reports/documents/shipment-list/generate
        Market ->> Market: Ставит лист сборки<br>в очередь на генерацию.
        Market -->>- Merchant: OK: идентификатор, с помощью которого<br>можно будет получить готовый лист сборки,<br>а также ожидаемая продолжительность генерации<br>(reportId + estimatedGenerationTime).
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
        note right of Merchant: Получение готового листа сборки, когда прошло время, указанное в estimatedGenerationTime
        Merchant ->> Market: POST v3/businesses/{businessId}/reports/info<br>Идентификаторы в массиве reportIds
        Market -->> Merchant: OK: найдите элемент result.reports по reportId.<br>report.status = DONE — генерация завершена.<br>Ссылка — report.file, если поле присутствует.<br>Ошибка генерации — report.status = FAILED.<br>Нет данных — report.subStatus = NO_DATA.
end
```
<!-- endsource: ru/_includes/mermaid/shipment-list.md -->

1. Запустите генерацию запросом [POST v2/reports/documents/shipment-list/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateShipmentListDocumentReport.md)
2. Выполните запрос [POST v3/businesses/{businessId}/reports/info](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/getBusinessReportInfo.md). Укажите кабинет в пути и передайте идентификатор листа сборки в массиве `reportIds`
3. Найдите элемент массива `result.reports` по `reportId`. Если `report.status` равен `PENDING` или `PROCESSING`, дождитесь окончания ожидаемого времени генерации и повторите запрос
4. Когда `report.status` станет `DONE`, скачайте лист сборки по ссылке из `report.file`, если это поле есть


## Шаг 3. Передача кодов маркировки и распределения товаров по коробкам {#order-info}

Эти сведения передаются одновременно одним запросом: [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/ru/reference/orders/setOrderBoxLayout.md).

<!-- source: ru/_includes/mermaid/fbs-order-info.md -->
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
        note right of Merchant: Передача кодов маркировки, если они предусмотрены для конкретных товаров,<br>и распределение товаров по коробкам

        Merchant ->> Market: PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes
        Market -->> Merchant: OK
    end
    opt
        rect rgb(251, 243, 232)
            note right of Merchant: Необязательный шаг
            note right of Merchant: Получение статусов проверки кодов маркировки
            Merchant ->> Market: POST v2/campaigns/{campaignId}/orders/{orderId}/identifiers/status
            Market -->> Merchant: OK: информация по проверке.
        end
    end

```
<!-- endsource: ru/_includes/mermaid/fbs-order-info.md -->

### Коды маркировки {#marking-codes}

{% note info "Маркировка товаров в системе [«Честный ЗНАК»](https://честныйзнак.рф/) необязательна для заказов от физических лиц" %}

 

{% endnote %}

Если для товара предусмотрена маркировка в «Честном знаке» или других системах маркировки, передайте Маркету код каждого проданного экземпляра.

Например, если человек заказал три пары одинаковых домашних тапочек, для этой позиции в заказе нужно передать три кода.

Если в заказе есть ювелирные изделия или товары с маркировкой в системе «Честный ЗНАК», после передачи кодов Маркет начнет их проверку. [Как получить статусы проверки](https://yandex.ru/dev/market/partner-api/doc/ru/reference/orders/getOrderIdentifiersStatus.md)


### Распределение по коробкам {#boxes}

Перед отгрузкой заказа нужно передать Маркету информацию о том, как товары распределены по коробкам. Эти сведения бывают нужны, если что-то идет не так.

{% note info "Что делать, если нужно изменить информацию о заказе?" %}

Запросом [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/ru/reference/orders/setOrderBoxLayout.md) можно воспользоваться сколько угодно раз, пока заказ не перешел в статус **Готов к отгрузке**. Каждый новый запрос заменяет данные, переданные с предыдущим запросом.

{% endnote %}

## Шаг 4. Печать ярлыков и передача статуса «Готов к отгрузке» {#fulfillment}

{% list tabs %}

- Ярлыки для одного заказа

  <!-- source: ru/_includes/mermaid/fbs-fulfillment.md -->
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

      opt
        rect rgb(251, 243, 232)
          note right of Merchant: Необязательный шаг
          note right of Merchant: Передача внешнего идентификатора заказа
          Merchant ->> Market: POST v2/campaigns/{campaignId}/orders/{orderId}/external-id
          Market -->>+ Merchant: OK
        end
      end

      rect rgb(251, 243, 232)
          note right of Merchant: Получение ярлыков

          Merchant ->> Market: GET v2/campaigns/{campaignId}/orders/{orderId}/delivery/labels
          Market -->>+ Merchant: OK: ярлыки для заказа.
          Merchant ->>- Merchant: Упаковывает заказы.
      end

      rect rgb(251, 243, 232)
          note right of Merchant: Передача статуса «Готов к отгрузке» ("status": "PROCESSING" "substatus": "READY_TO_SHIP")
          Merchant ->> Market: PUT v2/campaigns/{campaignId}/orders/{orderId}/status<br>или<br>POST v2/campaigns/{campaignId}/orders/status-update
          Market -->> Merchant: OK
      end
  ```
  <!-- endsource: ru/_includes/mermaid/fbs-fulfillment.md -->

- Ярлыки для нескольких заказов

  <!-- source: ru/_includes/mermaid/fbs-fulfillment-mass-generation.md -->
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

      opt
        rect rgb(251, 243, 232)
          note right of Merchant: Необязательный шаг
          note right of Merchant: Передача внешнего идентификатора заказа
          Merchant ->> Market: POST v2/campaigns/{campaignId}/orders/{orderId}/external-id
          Market -->>+ Merchant: OK
        end
      end

      rect rgb(251, 243, 232)
          note right of Merchant: Получение ярлыков для нескольких заказов
          Merchant ->>+ Market: POST v2/reports/documents/labels/generate
          Market ->> Market: Ставит ярлыки<br>в очередь на генерацию.
          Market -->>- Merchant: OK: идентификатор, с помощью которого можно будет получить ярлыки,<br>а также ожидаемая продолжительность генерации (reportId + estimatedGenerationTime).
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
          note right of Merchant: Получение ярлыков, когда прошло время, указанное в estimatedGenerationTime
          Merchant ->> Market: POST v3/businesses/{businessId}/reports/info<br>Идентификаторы в массиве reportIds
          Market -->>+ Merchant: OK: найдите элемент result.reports по reportId.<br>report.status = DONE — генерация завершена.<br>Ссылка — report.file, если поле присутствует.<br>Ошибка генерации — report.status = FAILED.<br>Нет данных — report.subStatus = NO_DATA.
          Merchant ->>- Merchant: Упаковывает заказы.
      end

      rect rgb(251, 243, 232)
          note right of Merchant: Передача статуса «Готов к отгрузке» ("status": "PROCESSING" "substatus": "READY_TO_SHIP")
          Merchant ->> Market: PUT v2/campaigns/{campaignId}/orders/{orderId}/status<br>или<br>POST v2/campaigns/{campaignId}/orders/status-update
          Market -->> Merchant: OK
      end
  ```
  <!-- endsource: ru/_includes/mermaid/fbs-fulfillment-mass-generation.md -->

{% endlist %}

1. Упакуйте собранный заказ согласно правилам, подробно описанным [в Справке Маркета для продавцов](https://yandex.ru/support/marketplace/orders/fbs/packaging/index.html).

1. Пока заказ находится в статусе `PROCESSING` с подстатусом `STARTED`, вы можете передать его внешний идентификатор — [POST v2/campaigns/{campaignId}/orders/{orderId}/external-id](https://yandex.ru/dev/market/partner-api/doc/ru/reference/orders/updateExternalOrderId.md).

1. Получите ярлыки с помощью запроса:

    * [GET v2/campaigns/{campaignId}/orders/{orderId}/delivery/labels](https://yandex.ru/dev/market/partner-api/doc/ru/reference/order-labels/generateOrderLabels.md) — для одного заказа;
    * [POST v2/reports/documents/labels/generate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/reports/generateMassOrderLabelsReport.md) — для нескольких заказов.

1. Наклейте ярлыки на упакованный заказ.

1. Переведите заказ в статус **Готов к отгрузке** (`"status": "PROCESSING" "substatus": "READY_TO_SHIP"`) с помощью запроса:

    * [PUT v2/campaigns/{campaignId}/orders/{orderId}/status](https://yandex.ru/dev/market/partner-api/doc/ru/reference/orders/updateOrderStatus.md) — для одного заказа;
    * [POST v2/campaigns/{campaignId}/orders/status-update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/orders/updateOrderStatuses.md) — для нескольких заказов.

    Этим вы подтверждаете, что товар есть в наличие и будет отгружен.

    Товары в статусе **Готов к отгрузке** попадают в акт приема-передачи.

## Шаг 5. Работа с отгрузкой {#shipment}

<!-- source: ru/_includes/mermaid/fbs-shipment.md -->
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
        note right of Merchant: Работа с отгрузкой

        opt
            note right of Merchant: Необязательные шаги
            note right of Merchant: Для отгрузки товаров без пересчета (доверительная приемка)

            Merchant ->> Market: Количество упаковок<br>PUT v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/pallets
            Market -->> Merchant: OK

            note right of Merchant: Получение ярлыков
            Merchant ->> Market: GET v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/pallet/labels
            Market -->> Merchant: OK: ярлыки для упаковок.
        end

        note right of Merchant: Получение акта приема-передачи и подтверждение отгрузки
        Merchant ->> Market: GET v2/campaigns/{campaignId}/shipments/reception-transfer-act
        Market -->> Merchant: OK
    end
```
<!-- endsource: ru/_includes/mermaid/fbs-shipment.md -->

Чтобы отгрузить заказы, водителю понадобится акт приема-передачи. С помощью запроса [GET v2/campaigns/{campaignId}/shipments/reception-transfer-act](https://yandex.ru/dev/market/partner-api/doc/ru/reference/shipments/downloadShipmentReceptionTransferAct.md) вы можете:

1. Получить и подписать акт приема-передачи через API. О том, как подключить работу с электронными актами приема-передачи, читайте в [Справке Маркета для продавцов](https://yandex.ru/support/marketplace/ru/start/models/fbs#manual).

1. Подтвердить отгрузку. При работе в кабинете такого шага нет, а при работе через API — есть.

{% note warning "Когда можно получить акт и подтвердить отгрузку" %}

Только после перевода всех заказов в статус **Готов к отгрузке**. Если в отгрузке есть неподтвержденные заказы, в ответ на запрос придет сообщение об ошибке со списком заказов.

{% endnote %}

{% cut "Планируется [доверительная приемка](*trust-acceptance)" %}

Передайте количество упаковок с помощью запроса [PUT v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/pallets](https://yandex.ru/dev/market/partner-api/doc/ru/reference/shipments/setShipmentPalletsCount.md).

Чтобы получить ярлыки для них, используйте запрос [GET v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/pallet/labels](https://yandex.ru/dev/market/partner-api/doc/ru/reference/shipments/downloadShipmentPalletLabels.md).

{% endcut %}

## Если товара не хватает: перенос, отмена и сокращение заказа {#cancel-by-seller}

Во время подготовки заказа на вашем складе могут обнаружить, что одного или нескольких товаров нет. Если так случится, придется перенести доставку заказа или отменить его целиком или частично.

Перенос даты доставки и полная отмена заказа делаются отдельными запросами.

Для изменения состава заказа используется [PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](https://yandex.ru/dev/market/partner-api/doc/ru/reference/orders/setOrderBoxLayout.md) — тот же запрос, что передает коды маркировки и распределение товаров по коробкам.

<!-- source: ru/_includes/mermaid/fbs-cancel.md -->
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

    opt
      note right of Merchant: Необязательные шаги

      rect rgb(251, 243, 232)
        note right of Merchant: Если на складе не оказалось много нужных товаров, вы можете отменить заказ
        Merchant ->> Market: "status": "CANCELLED", "substatus": "SHOP_FAILED"<br>PUT v2/campaigns/{campaignId}/orders/{orderId}/status
        Market -->> Merchant: OK
      end

      rect rgb(251, 243, 232)
        note right of Merchant: Если на складе не хватает отдельных позиций, вы можете удалить их из заказа
        Merchant ->> Market: PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes
        Market -->> Merchant: OK
      end

      rect rgb(251, 243, 232)
        note right of Merchant: Если товар уже едет на склад, вы можете перенести дату доставки
        Merchant ->> Market: POST v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/orders/transfer
        Market -->> Merchant: OK
      end
    end
```
<!-- endsource: ru/_includes/mermaid/fbs-cancel.md -->

|**Действие с заказом**| **Запрос**|
|-------------|-------------|
|Перенос в следующую отгрузку|[POST v2/campaigns/{campaignId}/first-mile/shipments/{shipmentId}/orders/transfer](../reference/shipments/transferOrdersFromShipment.md)|
|Полная отмена заказа|Запрос [PUT v2/campaigns/{campaignId}/orders/{orderId}/status](../reference/orders/updateOrderStatus.md). (Переведите заказ в `"status":"CANCELLED"` `"substatus": "SHOP_FAILED"`.)|
|Исключение товара из заказа|[PUT v2/campaigns/{campaignId}/orders/{orderId}/boxes](../reference/orders/setOrderBoxLayout.md)|

{% note warning "Так нельзя делать часто" %}

Любое из этих действий понизит [индекс качества](*quality-index) магазина. Когда индекс качества снижается, магазин сталкивается с ограничениями.

{% endnote %}

[*trust-acceptance]: Доверительная приемка — это передача заказов Маркету без пересчета в общей таре. [Узнать больше](https://yandex.ru/support/marketplace/orders/fbs/process.html#by-places)

[*quality-index]: Индекс качества — число от 0 до 100. Если магазин работает по модели FBY, индекс качества показывает, насколько хорошо продавец делает поставки на склады Маркета, а в моделях FBS, DBS и Экспресс индекс оценивает работу с заказами. [Узнать больше](https://yandex.ru/support/marketplace/quality/score/index.html)
