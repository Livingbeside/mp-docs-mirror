---
title: Добавить грузоместа к поставке{{ /api/v3/supplies/{supplyId}/trbx }}
api: wb-orders-fbs
method: POST
path: /api/v3/supplies/{supplyId}/trbx
operation_id: postV3SuppliesSupplyIdTrbx
tags:
  - fbsSupplies
spec_version: order
source: "https://dev.wildberries.ru/docs/openapi/orders-fbs"
deprecated: false
content_sha: fad048db1eee1ffb
---

# Добавить грузоместа к поставке{{ /api/v3/supplies/{supplyId}/trbx }}

`POST /api/v3/supplies/{supplyId}/trbx`

Описание метода

Метод добавляет требуемое количество [грузомест](./orders-fbs#tag/fbsSupplies/operation/getV3SuppliesSupplyIdTrbx) в [поставку](./orders-fbs#tag/fbsSupplies/operation/getV3SuppliesSupplyId).

Грузоместа необходимо добавлять только в поставки, отгружаемые на ПВЗ.

Грузоместа можно добавить только в открытую поставку. В одном грузоместе может быть несколько заказов. Количество грузомест в поставке зависит от количества заказов в ней — максимальное количество грузомест должно быть вдвое меньше, чем количество заказов. Например, если в поставке 10 заказов, распределите их по коробам: система позволит создать не больше 5 грузомест. Для 20 заказов — не больше 10 грузомест, для 21 — не больше 11.

Лимит запросов на один профиль продавца для методов сборочных заданий, поставок, пропусков и настроек автовозврата FBS:

| Период | Лимит | Интервал | Всплеск |
| --- | --- | --- | --- |
| 1 мин | 300 запросов | 200 мс | 20 запросов |

Один запрос с кодами ответов 4XX учитывается как 10 запросов.

В песочнице — максимум 1 запрос в секунду суммарно для всех методов Маркетплейса.

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `supplyId` | path | string | да | ID поставки |

## Запрос

**Тело запроса** (`application/json`):

- `amount` — integer **обязательный**. Количество грузомест, которые необходимо добавить к поставке

## Ответы

**201** — Создано

- `trbxIds` — array[string] **обязательный**. Список ID грузомест, которые были созданы

**400** — Неправильный запрос

- `code` — string. Код ошибки
- `message` — string. Описание ошибки
- `data` — object. Дополнительные данные ошибки

**401** — Не авторизован

- `title` — string. Заголовок ошибки
- `detail` — string. Детали ошибки
- `code` — string. Внутренний код ошибки
- `requestId` — string. Уникальный ID запроса
- `origin` — string. ID внутреннего сервиса WB
- `status` — number. HTTP статус-код
- `statusText` — string. Расшифровка HTTP статус-кода
- `timestamp` — string<date-time>. Дата и время запроса

**402** — Требуется платёж

- `title` — string. Заголовок ошибки
- `detail` — string. Детали ошибки. Ошибка возвращается только сервисам из [Каталога решений для бизнеса](/business-solutions)

**403** — Доступ запрещён

- `code` — string. Код ошибки
- `message` — string. Описание ошибки
- `data` — object. Дополнительные данные ошибки

**404** — Не найдено

- `code` — string. Код ошибки
- `message` — string. Описание ошибки
- `data` — object. Дополнительные данные ошибки

**409** — Ошибка добавления грузомест

- `code` — string. Код ошибки
- `message` — string. Описание ошибки
- `data` — object. Дополнительные данные ошибки
  - `orders` — array[object]. Сборочные задания, идентификаторы маркировки которых не прошли или ещё не завершили проверку
    - `id` — integer. ID сборочного задания
    - `metaDetails` — array[object]. Информация об ошибках
      - `key` — string. Идентификатор маркировки
      - `value` — string. Значение идентификатора маркировки
      - `decision` — string. [Статус проверки](/knowledge-base/articles/019e9273-118b-7b69-a25a-ea1d756f05d9/rabota-s-markirovkoi-po-modeli-fbs): - `imei` - `pending` — Проверка маркировки продолжается. Дождитесь изменения статуса проверки - `required` — Маркировка обязательна и не закреплена за сборочным заданием - `imeiInvalidFormat` — Неверный формат маркировки - `imeiAlreadySold` — Товар с этим IMEI уже продан - `uin` - `required` — Маркировка обязательна и не закреплена за сборочным заданием - `pending` — Проверка маркировки продолжается. Дождитесь изменения статуса проверки - `uinInvalidFormat` — Неверный формат маркировки - `uinBadStatus` — Некорректный статус партии - `uinBadProcess` — Некорректная стадия обработки - `uinBadStatusAndBadProcess` — Некорректный статус партии. Некорректная стадия обработки - `uinNotFound` — Не найден в [ГИИС](https://minfin.gov.ru/ru/perfomance/jewels/dmdk). При получении этой ошибки убедитесь, что УИН: - указан в загруженной спецификации с договором на доставку. Если спецификация загружена более 30 минут назад, [удалите УИН](./orders-fbs#tag/fbsLabelIdentifiers/operation/deleteV3OrdersOrderIdMeta) из сборочного задания и [добавьте его](./orders-fbs#tag/fbsLabelIdentifiers/operation/putV3OrdersOrderIdMetaUin) заново - зарегистрирован в ГИИС ДМДК - указан корректно и считывается с бирки без ошибок - находится в обороте - `sgtin` - `required` — Маркировка обязательна и не закреплена за сборочным заданием - `pending` — Проверка маркировки продолжается. Дождитесь изменения статуса проверки - `sgtinInvalidFormat` — Неверный формат маркировки - `sgtinNoGS` — Маркировка не содержит GS-разделитель `\u001d` - `sgtinHasInvalidSymbols` — Маркировка содержит некорректные символы или пробелы - `sgtinHasNonLatinSymbols` — Маркировка содержит символы, не относящиеся к специальным или латинице - `sgtinInvalidPattern` — Структура маркировки некорректна - `sgtinNotFound` — Маркировка не найдена в [Честном знаке](https://chestnyznak.ru) - `sgtinEmitted` — Маркировка эмитирована - `sgtinApplied` — Не пройдена процедура Ввод в оборот - `sgtinWrittenOff` — Списан - `sgtinRetired` — Выбыл - `sgtinWithdrawn` — Выбыл - `sgtinDisaggregation` — Расформирован - `sgtinDisaggregated` — Расформирован - `sgtinAppliedNotPaid` — Не оплачен - `gtin` - `required` — Маркировка обязательна и не закреплена за сборочным заданием - `expiration` - `required` — Маркировка обязательна и не закреплена за сборочным заданием - `customsDeclaration` - `required` — Маркировка обязательна и не закреплена за сборочным заданием

**429** — Слишком много запросов

- `title` — string. Заголовок ошибки
- `detail` — string. Детали ошибки
- `code` — string. Внутренний код ошибки
- `requestId` — string. Уникальный ID запроса
- `origin` — string. ID внутреннего сервиса WB
- `status` — number. HTTP статус-код
- `statusText` — string. Расшифровка HTTP статус-кода
- `timestamp` — string<date-time>. Дата и время запроса
