---
title: Как пользоваться консолью
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/console.md"
fetched_at: "2026-12-26T02:54:33Z"
content_sha: 27f6433b97c4d9a4
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/console.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/console.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/console.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/console.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22888899

# Как пользоваться консолью

На странице описания каждого запроса есть кнопка **Протестировать API**.

Консоль позволяет вам вручную составлять запросы и смотреть, что ответит Маркет.

{% note info "В консоли вы не можете передавать названия интеграций" %}

Поэтому у таких запросов на странице логов отображается тип интеграции **Консоль документации**, а не ее название.

[Подробнее о работе с логами](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/debug.md)

{% endnote %}

## Как авторизоваться в консоли {#authorization}

1. Нажмите кнопку **Протестировать API** и перейдите к разделу **Авторизация** на боковой панели.
1. Выберите токен, который вы используете, — **apiKey** или **oauth2**.
1. Введите токен в формате:

    * `ACMA:I4c4CxCSYaI41RSC2uYWP2qj3Rhhm4knMiBEga5K:151c0664` — для Api-Key;

    * `y0_BfRRRRRV2L8sWWvNkSNNNNSrLHaNXg4cCMswFbL6MWab9lktL2KPsMw` — для OAuth. Префикс `Bearer` консоль добавит автоматически.

Подробнее о получении и использовании токена:

*  [API-Key](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/api-key.md)
*  [OAuth 2.0](https://yandex.ru/dev/market/partner-api/doc/ru/concepts/oauth-2.0.md)

## Чтобы отправить запрос {#send-request}

{% note warning "Все запросы, отправляемые в консоль, и ее ответы — настоящие" %}

Если вы, например, попытаетесь отменить существующий заказ — он в самом деле отменится.

{% endnote %}

1. Откройте страницу с описанием нужного метода и нажмите **Протестировать API**.
1. В разделе **Параметры запроса** заполните доступные для метода поля **Path parameters**, **Query parameters** и **Body**. Если вам понадобится описание параметра, посмотрите его на странице метода — закрывать боковую панель не нужно.
1. Нажмите **Выполнить**.
