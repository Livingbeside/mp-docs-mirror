---
title: Рекомендации Маркета по карточкам
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/recommendations.md"
fetched_at: "2026-12-26T02:54:36Z"
content_sha: 491b0c244a2d5b56
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/recommendations.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/recommendations.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/step-by-step/recommendations.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/recommendations.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899

# Рекомендации Маркета по карточкам

Иногда в ответ на [POST v2/businesses/{businessId}/offer-cards](https://yandex.ru/dev/market/partner-api/doc/ru/reference/content/getOfferCardsContentStatus.md) вы будете получать **рекомендации** по заполнению карточек в поле `recommendations`.

Посмотрите тип полученной рекомендации в поле `recommendations` → `type`. Найдите этот тип в документации и посмотрите, какие поля товара относятся к рекомендации такого типа:

{% list tabs %}

- Основные параметры товара

  1. Посмотрите в документации, в чем заключается смысл рекомендации и какой параметр нужно изменить или заполнить.
  2. Отредактируйте параметр с помощью запроса [POST v2/businesses/{businessId}/offer-mappings/update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/business-offer-mappings/updateOfferMappings.md).

- Категорийные характеристики товара

  1. Посмотрите в документации, в чем заключается смысл рекомендации.
  2. Сделайте запрос [POST v2/category/{categoryId}/parameters](https://yandex.ru/dev/market/partner-api/doc/ru/reference/content/getCategoryContentParameters.md).
  3. Из ответа отберите характеристики, у которых в массиве `recommendationTypes` есть нужный тип. Например, если вы получили рекомендацию типа `MAIN`, вам нужны характеристики, имеющие пометку `MAIN` в `recommendationTypes`.
  4. Передайте значения характеристик с помощью запроса [POST v2/businesses/{businessId}/offer-cards/update](https://yandex.ru/dev/market/partner-api/doc/ru/reference/content/updateOfferContent.md).

{% endlist %}

{% note tip "Также прочитайте инструкции" %}

* [Добавление и редактирование товаров](https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/assortment-add-goods.md)
* [Изменение категорийных характеристик](https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/content-change.md)
* [Управление товарами в архиве](https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/assortment-archive.md)

{% endnote %}
