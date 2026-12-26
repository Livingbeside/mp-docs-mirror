---
title: Доступы к методам по Api-Key
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/concepts/access.md"
fetched_at: "2026-12-26T02:54:26Z"
content_sha: 0e248a2eef61318f
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/concepts/access.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/concepts/access.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/concepts/access.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/concepts/access.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899

# Доступы к методам по Api-Key

Чтобы сотрудники могли выполнять только те методы, которые нужны им для работы, создайте токен с доступами к определенным группам методов.

[Как это сделать](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/api-key.md#new-token)

## Какие бывают доступы {#method-groups}

Список доступов по переданному Api-Key-токену можно получить с помощью метода [POST v2/auth/token](https://yandex.ru/dev/market/partner-api/doc/ru/reference/auth/getAuthTokenInfo.md).

<!-- source: ru/_auto/scopes_summary/summary.md -->
#|
|| **Доступ** | **Название доступа в OpenAPI-спецификации** ||
|| [Полное управление кабинетом](*all-methods) | all-methods ||
|| [Просмотр всех данных](*all-methods_read-only) | all-methods:read-only ||
||
[Обработка заказов и учёт товаров](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/inventory-and-order-processing.md)
|
inventory-and-order-processing
||
||
[Просмотр информации о заказах](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/inventory-and-order-processing_read-only.md)
|
inventory-and-order-processing:read-only
||
|| [Управление ценами](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/pricing.md) | pricing ||
|| [Просмотр цен](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/pricing_read-only.md) | pricing:read-only ||
|| [Управление товарами и карточками](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/offers-and-cards-management.md) | offers-and-cards-management ||
||
[Просмотр товаров и карточек](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/offers-and-cards-management_read-only.md)
|
offers-and-cards-management:read-only
||
|| [Продвижение товаров](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/promotion.md) | promotion ||
|| [Просмотр информации о продвижении товаров](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/promotion_read-only.md) | promotion:read-only ||
||
[Просмотр финансовой информации и отчётности](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/finance-and-accounting.md)
|
finance-and-accounting
||
|| [Общение с покупателями](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/communication.md) | communication ||
|| [Настройка магазинов](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/settings-management.md) | settings-management ||
||
[Получение информации по FBY-заявкам](https://yandex.ru/dev/market/partner-api/doc/ru/_auto/scopes_summary/pages/supplies-management_read-only.md)
|
supplies-management:read-only
||
|#
<!-- endsource: ru/_auto/scopes_summary/summary.md -->


[*all-methods]: Все запросы к Маркету

[*all-methods_read-only]: Все запросы получения и просмотра данных
