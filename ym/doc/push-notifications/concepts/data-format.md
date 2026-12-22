---
title: Формат данных запроса и ответа
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/push-notifications/concepts/data-format.md"
fetched_at: "2026-12-22T02:56:05Z"
content_sha: 01030f119f635cb6
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.73.3
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/push-notifications/concepts/data-format.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/push-notifications/concepts/data-format.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/push-notifications/concepts/data-format.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/push-notifications/concepts/data-format.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22779938
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru).

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22779938

# Формат данных запроса и ответа

В запросах Маркета к магазину используются только данные в формате JSON. Ответные данные от магазина должны быть представлены в том же формате.

Формат данных указывается в HTTP-заголовке `Content-Type: application/json`.

Требуемая кодировка запроса и ответа: UTF-8.


{% cut "Пример тела запроса" %}

```json translate=no
{
  "notificationType": "PING",
  "time": "2025-01-16T10:09:49.759084017Z"
}
```
{% endcut %}


{% cut "Пример тела ответа" %}

```json translate=no
{
  "version": "1.0.0",
  "name": "name",
  "time": "2025-01-16T10:09:49.759084017Z"
}
```
{% endcut %}

## Узнайте больше {#read-more}

[Описание формата JSON](http://json.org)
