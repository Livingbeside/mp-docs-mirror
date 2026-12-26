---
title: Как изменить цены на товары
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/assortment-change-prices.md"
fetched_at: "2026-12-26T02:54:37Z"
content_sha: f4f04478a23f0fb3
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/assortment-change-prices.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/assortment-change-prices.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/step-by-step/assortment-change-prices.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/assortment-change-prices.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899

# Как изменить цены на товары

Метод [POST v3/businesses/{businessId}/offer-prices/update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/prices/updateOfferPrices.md) позволяет обновить общую цену товара и цены в отдельных магазинах за один запрос. Для общей цены передайте товар без `campaignId`. Для цены магазина укажите его `campaignId` в элементе `offers`.

Чтобы узнать, доступны ли цены по магазинам, вызовите [POST v2/businesses/{businessId}/settings](https://yandex.ru/dev/market/partner-api/doc/ru/reference/businesses/getBusinessSettings.md). Если `onlyDefaultPrice` равен `true`, передавайте только общие цены.

После отправки проверьте `result.rejectedOffers`. В этом списке Маркет возвращает отклоненные элементы и причины отказа. Принятые цены обновятся в течение нескольких минут.

{% note tip "Слишком резкое изменение цены приведет к тому, что товар попадет в **карантин**" %}

Карантин нужен, чтобы товар не оказался на витрине с неправильной ценой из-за технической ошибки.

Порог срабатывания карантина можно настроить в кабинете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support/marketplace/assortment/operations/prices.html#quarantine).

{% endnote %}

{% list tabs %}

- Цена для всех магазинов

    <!-- source: ru/_includes/mermaid/assortment-business-price.md -->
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
            note right of Merchant: Расчет стоимости услуг Маркета
            Merchant ->> Market: Параметры товаров<br>POST v2/tariffs/calculate
            Market -->> Merchant: OK: стоимость услуг для товаров с заданными параметрами.
        end

        rect rgb(251, 243, 232)
            note right of Merchant: Передача новых цен
            Merchant ->>+ Market: Изменившиеся цены<br>POST v3/businesses/{businessId}/offer-prices/update
            Market -->>- Merchant: Результат приема и отклоненные товары
            Market ->> Market: Обрабатывает принятые цены
        end

        opt
          rect rgb(251, 243, 232)
              note right of Merchant: Необязательный шаг
              note right of Merchant: Передача НДС
              Merchant ->>+ Market: НДС в параметре vat<br>POST v2/campaigns/{campaignId}/offers/update
              Market ->> Market: Применяет<br>переданный НДС.
              Market -->>- Merchant: OK
          end
        end

        rect rgb(251, 243, 232)
            note right of Merchant: Проверка карантина после обработки цен
            Merchant ->> Market: POST v2/businesses/{businessId}/price-quarantine
            Market -->> Merchant: OK: список товаров в карантине.
            alt Карантин не пустой, и в ценах есть ошибки
                Merchant ->>+ Market: Исправленные цены<br>POST v3/businesses/{businessId}/offer-prices/update
                Market -->>- Merchant: Результат приема и отклоненные товары
                Market ->> Market: Обрабатывает принятые цены
            else Карантин не пустой, но все цены правильные
                Merchant ->>+ Market: POST v2/businesses/{businessId}/price-quarantine/confirm
                Market ->> Market: Убирает товары<br>из карантина.
                Market -->>- Merchant: OK
            end
        end
    ```
    <!-- endsource: ru/_includes/mermaid/assortment-business-price.md -->

    1. Чтобы узнать стоимость услуг Маркета для конкретных товаров, передайте их параметры в запросе [POST v2/tariffs/calculate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/tariffs/calculateTariffs.md).
    1. Передайте новые цены для всех магазинов с помощью запроса [POST v3/businesses/{businessId}/offer-prices/update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/prices/updateOfferPrices.md)

        [Как получить установленные цены](https://yandex.ru/dev/market/partner-api/doc/ru/reference/prices/getDefaultPrices.md)
    1. При необходимости передайте НДС — параметр `vat` в запросе [POST v2/campaigns/{campaignId}/offers/update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/offers/updateCampaignOffers.md).
    1. После обработки цен проверьте карантин методом [POST v2/businesses/{businessId}/price-quarantine](https://yandex.ru/dev/market/partner-api/doc/ru/reference/price-quarantine/getBusinessQuarantineOffers.md). Если вы проверили карантин сразу после отправки цен и список пуст, повторите проверку через несколько минут
    1. Если карантин не пустой, проверьте цены на товары. Ошибочно установленные цены для всех магазинов можно исправить запросом [POST v3/businesses/{businessId}/offer-prices/update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/prices/updateOfferPrices.md)
    1. После того как в карантине останутся только правильные цены, подтвердите их запросом [POST v2/businesses/{businessId}/price-quarantine/confirm](https://yandex.ru/dev/market/partner-api/doc/ru/reference/price-quarantine/confirmBusinessPrices.md). Если ложные срабатывания карантина случаются часто, подумайте о том, чтобы изменить его порог по [инструкции](https://yandex.ru/support/marketplace/assortment/operations/prices.html#quarantine).

- Цена для отдельного магазина

    <!-- source: ru/_includes/mermaid/assortment-price.md -->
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
            note right of Merchant: Расчет стоимости услуг Маркета
            Merchant ->>+ Market: Параметры товаров<br>POST v2/tariffs/calculate
            Market -->> Merchant: OK: стоимость услуг для товаров с заданными параметрами.
          end

          rect rgb(251, 243, 232)
              note right of Merchant: Передача новых цен
              Merchant ->>+ Market: Изменившиеся цены<br>POST v3/businesses/{businessId}/offer-prices/update
              Market -->>- Merchant: Результат приема и отклоненные товары
              Market ->> Market: Обрабатывает принятые цены
          end

          rect rgb(251, 243, 232)
              note right of Merchant: Проверка карантина после обработки цен
              Merchant ->> Market: POST v2/campaigns/{campaignId}/price-quarantine
              Market -->> Merchant: OK: список товаров в карантине.
              alt Карантин не пустой, и в ценах есть ошибки
                  Merchant ->>+ Market: Исправленные цены<br>POST v3/businesses/{businessId}/offer-prices/update
                  Market -->>- Merchant: Результат приема и отклоненные товары
                  Market ->> Market: Обрабатывает принятые цены
              else Карантин не пустой, но все цены правильные
                  Merchant ->>+ Market: POST v2/campaigns/{campaignId}/price-quarantine/confirm
                  Market ->> Market: Убирает товары<br>из карантина.
                  Market -->>- Merchant: OK
              end
          end
    ```
    <!-- endsource: ru/_includes/mermaid/assortment-price.md -->

    1. Чтобы узнать стоимость услуг Маркета для конкретных товаров, передайте их параметры в запросе [POST v2/tariffs/calculate](https://yandex.ru/dev/market/partner-api/doc/ru/reference/tariffs/calculateTariffs.md).
    1. Передайте новые цены для конкретного магазина с помощью запроса [POST v3/businesses/{businessId}/offer-prices/update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/prices/updateOfferPrices.md)

        [Как получить установленные цены](https://yandex.ru/dev/market/partner-api/doc/ru/reference/prices/getPricesByOfferIds.md)
    1. После обработки цен проверьте карантин методом [POST v2/campaigns/{campaignId}/price-quarantine](https://yandex.ru/dev/market/partner-api/doc/ru/reference/price-quarantine/getCampaignQuarantineOffers.md). Если вы проверили карантин сразу после отправки цен и список пуст, повторите проверку через несколько минут
    1. Если карантин не пустой, проверьте цены на товары. Ошибочно установленные цены для конкретного магазина можно исправить запросом [POST v3/businesses/{businessId}/offer-prices/update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/prices/updateOfferPrices.md)
    1. После того как в карантине останутся только правильные цены, подтвердите их запросом [POST v2/campaigns/{campaignId}/price-quarantine/confirm](https://yandex.ru/dev/market/partner-api/doc/ru/reference/price-quarantine/confirmCampaignPrices.md). Если ложные срабатывания карантина случаются часто, подумайте о том, чтобы изменить его порог по [инструкции](https://yandex.ru/support/marketplace/assortment/operations/prices.html#quarantine).

{% endlist %}
