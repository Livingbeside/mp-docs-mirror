---
title: Передача остатков через API
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/stocks.md"
fetched_at: "2026-12-26T02:54:37Z"
content_sha: 39aee1344ea7cdf9
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/stocks.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/stocks.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/step-by-step/stocks.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/stocks.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899

# Передача остатков через API

Передавайте остатки методом [POST v4/businesses/{businessId}/offers/stocks/update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/stocks/updateOfferStocks.md). В одном запросе можно обновить остатки на самостоятельных складах и в группах складов.

[Что такое группы складов и зачем они нужны](https://yandex.ru/support/marketplace/assortment/operations/stocks.html#unified-stocks).

## Что должно быть готово, прежде чем вы приступите {#before-you-start}

Прежде чем настраивать обработку заказов через API, вам нужно добавить товары на Маркет и настроить обновление ассортимента. Это необязательно делать через API — выберите любой удобный для вас способ. Все нужные инструкции есть в [Справке Маркета для продавцов](https://yandex.ru/support/marketplace/assortment/index.html).

## Как устроена передача остатков {#details}

Маркету важно знать, сколько товаров осталось на складе магазина — иначе может получиться, что покупатель оформит заказ, а товара не окажется. Исключение — модели FBY и LaaS, потому что товары хранятся на складе Маркета и он сам может их пересчитать.

Чтобы передавать остатки правильно, обязательно прочтите [статью в Справке Маркета для продавцов](https://yandex.ru/support/marketplace/assortment/operations/stocks.html). Все общие правила передачи остатков распространяются и на API тоже.

{% note info "Можно ли использовать одновременно API и другие способы передачи остатков?" %}

Да, вы можете передавать остатки по этой инструкции с помощью API и в кабинете через YML или через Excel-файлы.

{% endnote %}

## Разработка интеграции {#getting-it-done}

### Для самостоятельного склада {#no-warehouse-groups}

1. Получите идентификаторы складов — [POST v3/businesses/{businessId}/warehouses](https://yandex.ru/dev/market/partner-api/doc/ru/reference/warehouses/getPartnerWarehouses.md).
2. Передайте остатки методом [POST v4/businesses/{businessId}/offers/stocks/update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/stocks/updateOfferStocks.md). Укажите `offerId`, `partnerWarehouseId` и `count`
3. При необходимости проверьте актуальные остатки — [POST v3/businesses/{businessId}/offers/stocks](https://yandex.ru/dev/market/partner-api/doc/ru/reference/stocks/getStocksOnPartnerWarehouses.md).

### Для группы складов {#with-warehouse-groups}

Передайте остатки методом [POST v4/businesses/{businessId}/offers/stocks/update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/stocks/updateOfferStocks.md). Укажите `offerId`, `campaignId` одного из магазинов группы и `count`. Если передаете остаток на определенный момент, добавьте `updatedAt`.

Для проверки остатков группы используйте [POST v2/campaigns/{campaignId}/offers/stocks](https://yandex.ru/dev/market/partner-api/doc/ru/reference/stocks/getStocks.md).

### Как проверить работоспособность интеграции {#check}

1. Скройте товары с помощью [POST v2/campaigns/{campaignId}/hidden-offers](https://yandex.ru/dev/market/partner-api/doc/ru/reference/hidden-offers/addHiddenOffers.md).
2. Передайте остатки методом [POST v4/businesses/{businessId}/offers/stocks/update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/stocks/updateOfferStocks.md). Проверьте `result.rejectedOffers`. Если есть отклоненные позиции, исправьте ошибки и отправьте эти позиции повторно
3. Проверьте остатки на том же складе или в той же группе. Для самостоятельного склада используйте [POST v3/businesses/{businessId}/offers/stocks](https://yandex.ru/dev/market/partner-api/doc/ru/reference/stocks/getStocksOnPartnerWarehouses.md), для группы — [POST v2/campaigns/{campaignId}/offers/stocks](https://yandex.ru/dev/market/partner-api/doc/ru/reference/stocks/getStocks.md). В `offerIds` передайте SKU проверяемых товаров. Если видите прежние остатки, повторите проверку через несколько минут
4. Возобновите показ только тех товаров, для которых проверка подтвердила ожидаемый остаток, — [POST v2/campaigns/{campaignId}/hidden-offers/delete](https://yandex.ru/dev/market/partner-api/doc/ru/reference/hidden-offers/deleteHiddenOffers.md)

### Какое число передавать {#count}

Остаток товара — это число единиц, **доступных для заказа на Маркете**.

Когда покупатель делает заказ, число доступных товаров уменьшается, — поэтому и остатки тоже. Например, если было 20 и кто-то заказал 2 единицы, остаток составит 18.

{% note info "Учитываются продажи и на Маркете, и вне Маркета" %}

Неважно, где куплен товар: на Маркете или, например, прямо в офлайн-магазине. В любом случае сразу уменьшайте остаток товара.

{% endnote %}

Например:

#|
||**Событие**|**Изменение остатков**||
||На склад привезли 10 единиц нового товара|0 → 10||
||Покупатель заказал 2 единицы на Маркете|10 → 8||
||Поставщик привез еще 10 штук|8 → 18||
||Посетитель [офлайн-магазина](*warehouse) купил 3 штуки|18 → 15||
|#


## Как передавать остатки для группы складов {#warehouse-group}

Для каждого товара укажите `campaignId` одного магазина группы. Информация для остальных складов в этой группе обновится автоматически.

[*warehouse]: Подразумевается, что офлайн-магазин продает с **того же склада**, что и магазин на Маркете.
