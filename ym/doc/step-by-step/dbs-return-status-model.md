---
title: Статусы DBS-возвратов
marketplace: yandex-market
source: "https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/dbs-return-status-model.md"
fetched_at: "2026-12-25T02:41:17Z"
content_sha: f519ebcbae442653
---

---
metadata:
  - name: generator
    content: Diplodoc Platform v5.74.1
alternate:
  - https://yandex.ru/dev/market/partner-api/doc/en/step-by-step/dbs-return-status-model.md
  - https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/dbs-return-status-model.md
  - https://yandex.ru/dev/market/partner-api/doc/zh/step-by-step/dbs-return-status-model.md
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/step-by-step/dbs-return-status-model.md
    type: text/markdown
    title: Markdown version
  - href: https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22860552
    rel: describedby
---
> **Documentation capabilities:** Search, read sources, and browse this documentation: [agent guide](https://yandex.ru/dev/market/partner-api/doc/docs-api/public/v1/overview?project=common%2Fdev-market-partner-api&lang=ru&installation=external).

> **MCP server:** Connect to <https://yandex.ru/docs/mcp> (Streamable HTTP) and pass the documentation URL to `search_docs`, `read_doc` or `read_toc`.

> **Documentation Index:** Fetch the complete configuration index at https://yandex.ru/dev/market/partner-api/doc/ru/llms.txt?revision=r22860552

## Как изменяются статусы возвратов для модели DBS

<!-- source: ru/_includes/mermaid/dbs-return-status-graph.md -->
```mermaid
%%{
  init: {
    'theme': 'base',
    'themeVariables': {
      'primaryColor': '#FDF3E8',
      'primaryTextColor': '#000000',
      'primaryBorderColor': '#BA9C80',
      'lineColor': '#BA9C80',
      'secondaryColor': '#FDF3E8',
      'tertiaryColor': '#FDF3E8',
      'noteBkgColor': '#FED58D'
    }
  }
}%%

flowchart TB
    UserCreation(Покупатель создал возврат) --> StartedByUser[STARTED_BY_USER]
    StartedByUser[STARTED_BY_USER] -->|Ожидается решения по возврату| WaitingForDecision[WAITING_FOR_DECISION]
    WaitingForDecision[WAITING_FOR_DECISION] -->|Решение принято| DecisionMade[DECISION_MADE]
    WaitingForDecision[WAITING_FOR_DECISION] -->|Время на принятие решения вышло, возврат подтвержден| RefundInProgress[REFUND_IN_PROGRESS]
    DecisionMade[DECISION_MADE] -->|Можно возвращать деньги| RefundInProgress[REFUND_IN_PROGRESS]
    DecisionMade[DECISION_MADE] -->|Покупатель не согласился с решением, но арбитр отклонил возврат| Rejected[REJECTED]
    RefundInProgress[REFUND_IN_PROGRESS] -->|Деньги возвращены| Refunded[REFUNDED]
    StartedByUser[STARTED_BY_USER] -->|Возврат отклонен арбитром или в ПВЗ| Rejected[REJECTED]
```
<!-- endsource: ru/_includes/mermaid/dbs-return-status-graph.md -->
