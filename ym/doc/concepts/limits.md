---
title: Ограничения для запросов
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/concepts/limits.md"
fetched_at: "2026-12-25T02:41:09Z"
content_sha: 9a4f98044a324ae0
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/concepts/limits.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/concepts/limits.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/concepts/limits.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/concepts/limits.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22860552
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22860552

# Ограничения для запросов

Ограничения для запросов к API Яндекс Маркета делятся на следующие типы:

- глобальные ограничения (ограничения на количество одновременных запросов);

- ресурсные ограничения (ограничения на количество запросов к одному и тому же ресурсу за продолжительный период времени, например, за сутки);

- функциональные ограничения (ограничения на количество передаваемых или возвращаемых данных в одном запросе);
- ограничения на генерацию отчетов (ограничения на периоды выгрузки данных и количество одновременно генерируемых отчетов).

## Глобальные ограничения {#global}

Действуют на количество одновременных (параллельных) запросов. Разрешается выполнять не более четырёх одновременных запросов.

Лимит применяется к конкретной сущности в зависимости от URL запроса:

- для запросов вида `/campaigns/{campaignId}/...` — к магазину (campaignId);
- для запросов вида `/businesses/{businessId}/...` — к кабинету (businessId);
- для остальных запросов:
    - при авторизации по [Api-Key-токену](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/api-key.md) — к кабинету (businessId), в котором был создан токен;
    - при авторизации по [OAuth-токену](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/oauth-2.0.md) — к сотруднику (userId), на имя которого был выпущен токен.

При превышении ограничения сервер возвращает специальный HTTP-код `420 Enhance Your Calm` с поясняющим сообщением:

```no-highlight translate=no
Hit rate limit of 4 parallel requests for campaignId 12345
```

## Ресурсные ограничения {#resource}

Действуют на объем запросов к одному и тому же ресурсу API за продолжительный период времени с одного логина.

Для разных методов ограничения действуют либо на количество запросов, либо на суммарный объем передаваемых или возвращаемых данных. Конкретный тип ограничения и его значение указаны на страницах соответствующих методов.

Для пользователей с подпиской [«Медиум»](https://yandex.ru/support/marketplace/ru/marketing/subscription) доступны расширенные лимиты. Конкретные значения указаны на странице каждого метода.

В каждом ответе на запрос сервер возвращает специальные HTTP-заголовки, в которых указывается состояние ресурсного ограничения для сущности:

- заголовок `X-RateLimit-Resource-Limit` содержит числовое значение ограничения;

- заголовок `X-RateLimit-Resource-Until` содержит дату, до которой действует ограничение, в формате `RFC822` (например, `Thu, 10 Jul 2018 00:42:42 GMT`);

- заголовок `X-RateLimit-Resource-Remaining` содержит числовое значение объема запросов к данному ресурсу, оставшихся до превышения ограничения.

### Уменьшение ресурсного лимита

Ресурсный лимит уменьшается на стоимость запроса. Стоимость зависит от типа ограничения:
- если ограничение по количеству запросов — стоимость равна 1 (каждый запрос уменьшает лимит на единицу);
- если ограничение по объему данных — стоимость равна размеру коллекции в запросе или ответе.

Правила уменьшения:

- при успешных ответах (2xx) ресурсный лимит уменьшается;
- при ошибках клиента (4xx, например `400 Bad Request` или `404 Not Found`) ресурсный лимит также уменьшается;
- при ошибках со стороны Маркета (5xx, включая 500) ресурсный лимит не уменьшается.

При превышении ограничения сервер отдает специальный HTTP-код `420 Enhance Your Calm` с поясняющим сообщением, например:

```no-highlight translate=no
Hit rate limit of 10000 points per 1 day for resource /regions/{regionId}.json for userId 67890
```

## Функциональные ограничения {#functional}

Действуют на количество передаваемых или возвращаемых данных для ресурса за один запрос. Ограничения на количество возвращаемых данных указаны в описании параметров `pageToken` и `limit`. Подробнее — в разделе [Пагинация в запросах к API Яндекс Маркета для продавцов](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/pagination.md).

Кроме того, действует общее для всех запросов ограничение: максимальный объем тела запроса составляет 512 КБ. Если объем получается больше, разбейте запрос на несколько.

При превышении ограничения сервер отдает специальный HTTP-код `400 Bad Request` с поясняющим сообщением.

## Ограничения на генерацию отчетов {#reports}

Количество одновременно генерируемых отчетов зависит от вашего тарифного плана и действует только для тех отчетов, для которых это явно указано на странице соответствующего метода. Если такое ограничение указано для нескольких разных отчетов, они совместно учитываются в этом лимите. Для пользователей с подпиской [«Медиум»](https://yandex.ru/support/marketplace/ru/marketing/subscription) доступны расширенные периоды выгрузки данных, а также большее число одновременно генерируемых отчетов. Подробная информация указана на странице каждого метода.
