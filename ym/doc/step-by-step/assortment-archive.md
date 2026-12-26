---
title: Управление товарами в архиве
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/assortment-archive.md"
fetched_at: "2026-12-26T02:54:37Z"
content_sha: a66f8a6a11a61c7c
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/assortment-archive.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/assortment-archive.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/step-by-step/assortment-archive.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/assortment-archive.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899

# Управление товарами в архиве

Вы можете помещать товары в архив, чтобы они скрылись с витрин во всех магазинах.

{% note warning "В архив нельзя отправить товар, который хранится на складе Маркета" %}

Вначале такой товар нужно распродать или вывезти.

{% endnote %}

1. Для архивации товаров используйте запрос [POST v2/businesses/{businessId}/offer-mappings/archive](https://yandex.ru/dev/market/partner-api/doc/ru/reference/business-offer-mappings/addOffersToArchive.md). Если товары не удалось архивировать, они вернутся в ответе запроса.

1. Для просмотра товаров в архиве используйте фильтр `archived` в запросе [POST v2/businesses/{businessId}/offer-mappings](https://yandex.ru/dev/market/partner-api/doc/ru/reference/business-offer-mappings/getOfferMappings.md).

1. Чтобы восстановить товар из архива, используйте запрос [POST v2/businesses/{businessId}/offer-mappings/unarchive](https://yandex.ru/dev/market/partner-api/doc/ru/reference/business-offer-mappings/deleteOffersFromArchive.md).

{% note tip "Также прочитайте инструкции" %}

* [Добавление и редактирование товаров](https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/assortment-add-goods.md)
* [Изменение категорийных характеристик](https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/content-change.md)
* [Рекомендации Маркета по карточкам](https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/recommendations.md)

{% endnote %}
