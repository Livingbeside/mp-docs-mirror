---
title: Информация о товарах в каталоге
api: yandex-market
method: POST
path: /v2/businesses/{businessId}/offer-mappings
operation_id: getOfferMappings
tags:
  - business-offer-mappings
  - dbs
  - fby
  - fbs
  - express
  - laas
spec_version: LATEST
source: "https://yandex.ru/dev/market/partner-api/"
deprecated: false
content_sha: 79ed8ad4c924372b
---

# Информация о товарах в каталоге

`POST /v2/businesses/{businessId}/offer-mappings`

{% include notitle [access](../../_auto/method_scopes/getOfferMappings.md) %}

Возвращает список товаров в каталоге, их категории на Маркете и характеристики каждого товара.

Можно использовать тремя способами:
* задать список интересующих SKU;
* задать фильтр — в этом случае результаты возвращаются постранично;
* не передавать тело запроса, чтобы получить список всех товаров в каталоге.

Чтобы получить категорийные характеристики товаров, воспользуйтесь методом [POST v2/businesses/{businessId}/offer-cards](../../reference/content/getOfferCardsContentStatus.md).

**Пошаговые инструкции**

* [Посмотреть товары в архиве](../../step-by-step/assortment-archive.md)

{% include notitle [limit](../../_auto/method_limits/getOfferMappings.md) %}

## Параметры

| Имя | Где | Тип | Обяз. | Описание |
|---|---|---|---|---|
| `businessId` | path | integer<int64> | да | Идентификатор кабинета. {% if audience == "partner" %} Чтобы его узнать, воспользуйтесь запросом [GET v2/campaigns](../../reference/campaigns/getCampaigns.md). ℹ️ [Что такое кабинет и магазин на Маркете](https://yandex.ru/support/marketplace/account/introduction.html) {% endif %} |
| `pageToken` | query | string | нет | Идентификатор страницы c результатами. Если параметр не указан, возвращается первая страница. Передавайте значение выходного параметра `nextPageToken`, полученное при последнем запросе. |
| `limit` | query | integer<int32> | нет | — |
| `language` | query | string (RU, UZ) | нет | Язык, на котором принимаются и возвращаются значения в параметрах `name` и `description`. Значение по умолчанию: `RU`. |

## Запрос

**Тело запроса** (`application/json`):

- `offerIds` — array[string]. Идентификаторы товаров, информация о которых нужна. {% note warning "Такой список возвращается только целиком" %} Если вы запрашиваете информацию по конкретным SKU, не заполняйте: * `pageToken`; * `limit`; * `cardStatuses`; * `categoryIds`; * `vendorNames`; * `tags`; * `archived`. {% endnote %}
- `cardStatuses` — array[string (HAS_CARD_CAN_NOT_UPDATE, HAS_CARD_CAN_UPDATE, HAS_CARD_CAN_UPDATE_ERRORS, HAS_CARD_CAN_UPDATE_PROCESSING, NO_CARD_NEED_CONTENT, NO_CARD_MARKET_WILL_CREATE, NO_CARD_ERRORS, NO_CARD_PROCESSING, NO_CARD_ADD_TO_CAMPAIGN)]. Фильтр по статусам карточек. [Что такое карточка товара](https://yandex.ru/support/marketplace/assortment/content/index.html)
- `categoryIds` — array[integer<int32>]. Фильтр по категориям на Маркете.
- `vendorNames` — array[string]. Фильтр по брендам.
- `tags` — array[string]. Фильтр по тегам.
- `archived` — boolean. Фильтр по нахождению в архиве. Передайте `true`, чтобы получить товары, находящиеся в архиве. Если фильтр не заполнен или передано `false`, в ответе возвращаются товары, не находящиеся в архиве.

## Ответы

**200** — Информация о товарах в каталоге.

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `result` — object. Информация о товарах.
  - `paging` — object. Идентификатор следующей страницы.
    - `nextPageToken` — string. Идентификатор следующей страницы результатов.
  - `offerMappings` — array[object] **обязательный**. Информация о товарах.
    - `offer` — object. Основные параметры товара.
      - `offerId` — string **обязательный**. Ваш SKU — идентификатор товара в вашей системе. Правила использования SKU: * У каждого товара SKU должен быть свой. * Уже заданный SKU нельзя освободить и использовать заново для другого товара. Каждый товар должен получать новый идентификатор, до того никогда не использовавшийся в вашем каталоге. SKU товара можно изменить в кабинете продавца на Маркете. О том, как это сделать, читайте [в Справке Маркета для продавцов](https://yandex.ru/support2/marketplace/ru/assortment/operations/edit-sku). {% note warning %} Пробельные символы в начале и конце значения автоматически удаляются. Например, `" SKU123 "` и `"SKU123"` будут обработаны как одинаковые значения. {% endnote %} [Что такое SKU и как его назначать](https://yandex.ru/support/marketplace/assortment/add/index.html#fields)
      - `name` — string. Составляйте название по схеме: тип + бренд или производитель + модель + особенности, если есть (например, цвет, размер или вес) и количество в упаковке. Не включайте в название условия продажи (например, «скидка», «бесплатная доставка» и т. д.), эмоциональные характеристики («хит», «супер» и т. д.). Не пишите слова большими буквами — кроме устоявшихся названий брендов и моделей. Оптимальная длина — 50–60 символов. [Рекомендации и правила](https://yandex.ru/support/marketplace/assortment/fields/title.html)
      - `marketCategoryId` — integer<int64>. Идентификатор категории на Маркете, к которой вы относите свой товар. {% note warning "Всегда указывайте, когда передаете `parameterValues`" %} Если при изменении характеристик передать `parameterValues` и не указать `marketCategoryId`, характеристики обновятся, но в ответе придет предупреждение (параметр `warnings`). Если не передать их оба, будет использована информация из устаревших параметров `params` и `category`, а `marketCategoryId` будет определен автоматически. {% endnote %} При изменении категории убедитесь, что характеристики товара и их значения в параметре `parameterValues` вы передаете для новой категории. Список категорий Маркета можно получить с помощью запроса [POST v2/categories/tree](../../reference/categories/getCategoriesTree.md).
      - `category` — string. {% note warning "Параметр устарел и будет отключен 12.10.2026." %} Вместо него используйте `marketCategoryId`. {% endnote %} Категория товара в вашем магазине.
      - `pictures` — array[string]. Ссылки на изображения товара. Изображение по первой ссылке считается основным, остальные дополнительными. **Требования к ссылкам** * Ссылок может быть до 30. * Указывайте ссылку целиком, включая протокол http или https. * Максимальная длина — 512 символов. * Русские буквы в URL можно. * Можно использовать прямые ссылки на изображения и на Яндекс Диск. Ссылки на Яндекс Диске нужно копировать с помощью функции **Поделиться**. Относительные ссылки и ссылки на другие облачные хранилища — не работают. ✅ `https://example-shop.ru/images/sku12345.jpg` ✅ `https://yadi.sk/i/NaBoRsimVOLov` ❌ `/images/sku12345.jpg` ❌ `https://www.dropbox.com/s/818f/tovar.jpg` Ссылки на изображение должны быть постоянными. Нельзя использовать динамические ссылки, меняющиеся от выгрузки к выгрузке. Если нужно заменить изображение, выложите новое изображение по новой ссылке, а ссылку на старое удалите. Если просто заменить изображение по старой ссылке, оно не обновится. [Требования к изображениям](https://yandex.ru/support/marketplace/assortment/fields/images.html)
      - `videos` — array[string]. Ссылки (URL) на видео товара. **Требования к ссылке** * Указывайте ссылку целиком, включая протокол http или https. * Максимальная длина — 512 символов. * Русские буквы в URL можно. * Можно использовать прямые ссылки на видео и на Яндекс Диск. Ссылки на Яндекс Диске нужно копировать с помощью функции **Поделиться**. Относительные ссылки и ссылки на другие облачные хранилища — не работают. ✅ `https://example-shop.ru/video/sku12345.avi` ✅ `https://yadi.sk/i/NaBoRsimVOLov` ❌ `/video/sku12345.avi` ❌ `https://www.dropbox.com/s/818f/super-tovar.avi` Ссылки на видео должны быть постоянными. Нельзя использовать динамические ссылки, меняющиеся от выгрузки к выгрузке. Если нужно заменить видео, выложите новое видео по новой ссылке, а ссылку на старое удалите. Если просто заменить видео по старой ссылке, оно не обновится. [Требования к видео](https://yandex.ru/support/marketplace/assortment/fields/video.html)
      - `manuals` — array[object]. Список инструкций по использованию товара.
        - `url` — string **обязательный**. Ссылка на инструкцию.
        - `title` — string. Название инструкции, которое будет отображаться на карточке товара.
      - `vendor` — string. Название бренда или производителя. Должно быть записано так, как его пишет сам бренд.
      - `barcodes` — array[string]. Штрихкод. Указывайте в виде последовательности цифр. Подойдут коды :no-translate[EAN-13, EAN-8, UPC-A, UPC-E] или :no-translate[Code 128]. Для книг — :no-translate[ISBN]. Для товаров [определенных категорий и торговых марок](https://yastatic.net/s3/doc-binary/src/support/market/ru/yandex-market-list-for-gtin.xlsx) штрихкод должен быть действительным кодом :no-translate[GTIN]. Обратите внимание: внутренние штрихкоды, начинающиеся на 2 или 02, и коды формата :no-translate[Code 128] не являются :no-translate[GTIN]. [Что такое :no-translate[GTIN]](*gtin)
      - `description` — string. Подробное описание товара: например, его преимущества и особенности. Не давайте в описании инструкций по установке и сборке. Не используйте слова «скидка», «распродажа», «дешевый», «подарок» (кроме подарочных категорий), «бесплатно», «акция», «специальная цена», «новинка», «new», «аналог», «заказ», «хит». Не указывайте никакой контактной информации и не давайте ссылок. Для форматирования текста можно использовать теги HTML: * \ , \ , \ и так далее — для заголовков; * \ и \ — для переноса строки; * \ — для нумерованного списка; * \ — для маркированного списка; * \ — для создания элементов списка (должен находиться внутри \ или \ ); * \ — поддерживается, но не влияет на отображение текста. Оптимальная длина — 400–600 символов. [Рекомендации и правила](https://yandex.ru/support/marketplace/assortment/fields/description.html)
      - `manufacturerCountries` — array[string]. Страна, где был произведен товар. Записывайте названия стран так, как они записаны в [списке](https://yastatic.net/s3/doc-binary/src/support/market/ru/countries.xlsx).
      - `weightDimensions` — object. Габариты упаковки и вес товара.
        - `length` — number **обязательный**. Длина упаковки в см.
        - `width` — number **обязательный**. Ширина упаковки в см.
        - `height` — number **обязательный**. Высота упаковки в см.
        - `weight` — number **обязательный**. Вес товара в кг с учетом упаковки (брутто).
      - `vendorCode` — string. Артикул товара от производителя.
      - `tags` — array[string]. Метки товара, которые использует магазин. Покупателям теги не видны. По тегам можно группировать и фильтровать разные товары в каталоге — например, товары одной серии, коллекции или линейки. Максимальная длина тега — 20 символов. У одного товара может быть максимум 10 тегов.
      - `shelfLife` — object. Срок годности — период, по прошествии которого товар становится непригоден. Указывайте срок, указанный на банке или упаковке. Текущая дата, дата поставки или дата отгрузки значения не имеет. Обязательно указывайте срок, если он есть. В комментарии укажите условия хранения. Например, `Хранить в сухом помещении`.
        - `timePeriod` — integer **обязательный**. Продолжительность в указанных единицах.
        - `timeUnit` — string (HOUR, DAY, WEEK, MONTH, YEAR) **обязательный**. Единица измерения.
        - `comment` — string. Комментарий.
      - `lifeTime` — object. Срок службы — период, в течение которого товар должен исправно выполнять свою функцию. Обязательно указывайте срок, если он есть. В комментарии укажите условия хранения. Например, `Использовать при температуре не ниже −10 градусов`.
        - `timePeriod` — integer **обязательный**. Продолжительность в указанных единицах.
        - `timeUnit` — string (HOUR, DAY, WEEK, MONTH, YEAR) **обязательный**. Единица измерения.
        - `comment` — string. Комментарий.
      - `guaranteePeriod` — object. Гарантийный срок — период, в течение которого можно заменить или починить товар без дополнительной платы. Обязательно указывайте срок, если он есть. В комментарии опишите особенности гарантийного обслуживания. Например, `Гарантия на аккумулятор — 6 месяцев`.
        - `timePeriod` — integer **обязательный**. Продолжительность в указанных единицах.
        - `timeUnit` — string (HOUR, DAY, WEEK, MONTH, YEAR) **обязательный**. Единица измерения.
        - `comment` — string. Комментарий.
      - `customsCommodityCode` — string. {% note warning "Параметр устарел и будет отключен 12.10.2026." %} Вместо него используйте `commodityCodes` с типом `CUSTOMS_COMMODITY_CODE`. {% endnote %} Код товара в единой Товарной номенклатуре внешнеэкономической деятельности (ТН ВЭД) — 10 или 14 цифр без пробелов. Обязательно укажите, если он есть.
      - `commodityCodes` — array[object]. Товарные коды.
        - `code` — string **обязательный**. Товарный код.
        - `type` — string (CUSTOMS_COMMODITY_CODE, IKPU_CODE, OKPD2_CODE) **обязательный**. Тип товарного кода.
      - `certificates` — array[string]. Номера документов на товар: сертификата, декларации соответствия и т. п. Документы можно создать с помощью [POST v1/businesses/{businessId}/offers/documents/create](../../reference/documents/createDocuments.md).
      - `boxCount` — integer<int32>. Количество грузовых мест. Параметр используется, если товар представляет собой несколько коробок, упаковок и так далее. Например, кондиционер занимает два места — внешний и внутренний блоки в двух коробках. Для товаров, занимающих одно место, не передавайте этот параметр.
      - `condition` — object. Состояние уцененного товара. Используется только для товаров, продаваемых с уценкой. [Правила продажи уцененных товаров](https://yandex.ru/support/marketplace/assortment/restrictions/used-goods.html)
        - `type` — string (PREOWNED, SHOWCASESAMPLE, REFURBISHED, REDUCTION, RENOVATED, NOT_SPECIFIED). Тип уценки.
        - `quality` — string (PERFECT, EXCELLENT, GOOD, NOT_SPECIFIED). Внешний вид товара.
        - `reason` — string. Описание товара. Подробно опишите дефекты, насколько они заметны и где их искать.
      - `type` — string (DEFAULT, MEDICINE, BOOK, AUDIOBOOK, ARTIST_TITLE, ON_DEMAND, ALCOHOL). Особый тип товара. Указывается, если товар: * имеет особый тип, который хотите убрать; * лекарство; * бумажная или электронная книга; * аудиокнига; * музыка или видео; * изготовляется на заказ; * алкоголь.
      - `downloadable` — boolean. Признак цифрового товара. Укажите `true`, если товар доставляется по электронной почте. [Как работать с цифровыми товарами](../../step-by-step/digital.md)
      - `adult` — boolean. Параметр включает для товара пометку 18+. Устанавливайте ее только для товаров, которые относятся к удовлетворению сексуальных потребностей.
      - `markingDeclared` — boolean. Продавец будет маркировать товар в системе [«Честный ЗНАК»](https://честныйзнак.рф/). Аналог параметра «Буду маркировать» в кабинете продавца, фиде и Excel-шаблоне. * `true` — продавец будет маркировать товар. * `false` — продавец не заявляет маркировку. Если маркировка для товара обязательна, значение `false` ее не отменит. В ответе параметр показывает только заявление продавца. Если продавец не заявлял маркировку, параметр в ответе может отсутствовать. Если параметр не передан, текущее значение не меняется. Удалить его через `deleteParameters` нельзя — чтобы отозвать заявление, передайте `false`. Если признак меняется в нескольких местах (в кабинете, фиде, Excel-шаблоне или через API), сохраняется значение, переданное последним. Для маркируемого товара передайте в `barcodes` хотя бы один штрихкод производителя в формате GTIN.
      - `age` — object. Если товар не предназначен для детей младше определенного возраста, укажите это. Возрастное ограничение можно задавать в годах (с нуля, с 6, 12, 16 или 18) или в месяцах (любое число от 0 до 12).
        - `value` — number **обязательный**. Значение.
        - `ageUnit` — string (YEAR, MONTH) **обязательный**. Единица измерения.
      - `params` — array[object]. {% note warning "Параметр устарел и будет отключен 12.10.2026." %} При передаче характеристик используйте `parameterValues`. {% endnote %} Характеристики, которые есть только у товаров конкретной категории — например, диаметр колес велосипеда или материал подошвы обуви.
        - `name` — string **обязательный**. Название характеристики. Должно совпадать с названием характеристики на Маркете. Узнать его можно из Excel-шаблона категории или через запрос [POST v2/category/{categoryId}/parameters](../../reference/content/getCategoryContentParameters.md).
        - `value` — string **обязательный**. Значение.
      - `basicPrice` — object. Цена.
        - `value` — number **обязательный**. Цена товара.
        - `currencyId` — string (RUR, USD, EUR, UAH, AUD, GBP, BYR, BYN, DKK, ISK, KZT, CAD…) **обязательный**. Валюта.
        - `discountBase` — number. Зачеркнутая цена. Число должно быть целым. Вы можете указать цену со скидкой от 5 до 99%. Передавайте этот параметр при каждом обновлении цены, если предоставляете скидку на товар.
        - `updatedAt` — string<date-time> **обязательный**. Время последнего обновления.
      - `purchasePrice` — object. Себестоимость — затраты на самостоятельное производство товара или закупку у производителя или поставщиков.
        - `value` — number **обязательный**. Цена товара.
        - `currencyId` — string (RUR, USD, EUR, UAH, AUD, GBP, BYR, BYN, DKK, ISK, KZT, CAD…) **обязательный**. Валюта.
        - `updatedAt` — string<date-time> **обязательный**. Время последнего обновления.
      - `additionalExpenses` — object. Дополнительные расходы на товар. Например, на доставку или упаковку.
        - `value` — number **обязательный**. Цена товара.
        - `currencyId` — string (RUR, USD, EUR, UAH, AUD, GBP, BYR, BYN, DKK, ISK, KZT, CAD…) **обязательный**. Валюта.
        - `updatedAt` — string<date-time> **обязательный**. Время последнего обновления.
      - `cardStatus` — string (HAS_CARD_CAN_NOT_UPDATE, HAS_CARD_CAN_UPDATE, HAS_CARD_CAN_UPDATE_ERRORS, HAS_CARD_CAN_UPDATE_PROCESSING, NO_CARD_NEED_CONTENT, NO_CARD_MARKET_WILL_CREATE, NO_CARD_ERRORS, NO_CARD_PROCESSING, NO_CARD_ADD_TO_CAMPAIGN). Статус карточки товара.
      - `campaigns` — array[object]. Список магазинов, в которых размещен товар.
        - `campaignId` — integer<int64> **обязательный**. Идентификатор кампании (магазина) — технический идентификатор, который представляет ваш магазин в системе Яндекс Маркета при работе через API. Он однозначно связывается с вашим магазином, но предназначен только для автоматизированного взаимодействия. Его можно узнать с помощью запроса [GET v2/campaigns](../../reference/campaigns/getCampaigns.md) или найти в кабинете продавца на Маркете. Нажмите на иконку вашего аккаунта → **Настройки** и в меню слева выберите **API и модули**: * блок **Идентификатор кампании**; * вкладка **Лог запросов** → выпадающий список в блоке **Показывать логи**. ⚠️ Не путайте его с: - идентификатором магазина, который отображается в личном кабинете продавца; - рекламными кампаниями.
        - `status` — string (PUBLISHED, CHECKING, DISABLED_BY_PARTNER, DISABLED_AUTOMATICALLY, REJECTED_BY_MARKET, CREATING_CARD, NO_CARD, NO_STOCKS, ARCHIVED, READY_FOR_PUBLICATION) **обязательный**. Статус товара.
      - `sellingPrograms` — array[object]. Информация о том, какие для товара доступны модели размещения.
        - `sellingProgram` — string (FBY, FBS, DBS, EXPRESS, LAAS) **обязательный**. Модель работы.
        - `status` — string (FINE, REJECT) **обязательный**. Информация о том, можно ли по этой модели продавать товар.
      - `mediaFiles` — object. Информация о медиафайлах товара.
        - `firstVideoAsCover` — boolean. {% note warning "Параметр устарел и будет отключен 12.10.2026." %}   {% endnote %} Использовать первое видео в карточке как видеообложку. Передайте `true`, чтобы первое видео использовалось как видеообложка, или `false`, чтобы видеообложка не отображалась в карточке товара.
        - `videos` — array[object]. Видеофайлы товара.
          - `url` — string. Ссылка на медиафайл.
          - `marketUrl` — string. Ссылка на копию изображения в хранилище Маркета. Параметр может отсутствовать, например если изображение еще загружается или загрузка завершилась ошибкой. Если вы передали изображение по ссылке, в `url` возвращается исходная ссылка. Если вы загрузили файл в кабинете, значения `url` и `marketUrl` могут совпадать.
          - `title` — string. Название медиафайла.
          - `uploadState` — string (UPLOADING, UPLOADED, FAILED). Состояние загрузки медиафайла.
        - `pictures` — array[object]. Изображения товара.
          - `url` — string. Ссылка на медиафайл.
          - `marketUrl` — string. Ссылка на копию изображения в хранилище Маркета. Параметр может отсутствовать, например если изображение еще загружается или загрузка завершилась ошибкой. Если вы передали изображение по ссылке, в `url` возвращается исходная ссылка. Если вы загрузили файл в кабинете, значения `url` и `marketUrl` могут совпадать.
          - `title` — string. Название медиафайла.
          - `uploadState` — string (UPLOADING, UPLOADED, FAILED). Состояние загрузки медиафайла.
        - `manuals` — array[object]. Руководства по использованию товара.
          - `url` — string. Ссылка на медиафайл.
          - `marketUrl` — string. Ссылка на копию изображения в хранилище Маркета. Параметр может отсутствовать, например если изображение еще загружается или загрузка завершилась ошибкой. Если вы передали изображение по ссылке, в `url` возвращается исходная ссылка. Если вы загрузили файл в кабинете, значения `url` и `marketUrl` могут совпадать.
          - `title` — string. Название медиафайла.
          - `uploadState` — string (UPLOADING, UPLOADED, FAILED). Состояние загрузки медиафайла.
      - `archived` — boolean. Товар помещен в архив.
      - `groupId` — string. Идентификатор группы товаров. У товаров, которые объединены в одну группу, будет одинаковый идентификатор. [Как объединить товары на карточке](../../step-by-step/assortment-add-goods.md#combine-variants)
    - `mapping` — object. Информация о карточке товара на Маркете.
      - `marketSku` — integer<int64>. Идентификатор карточки на Маркете.
      - `marketSkuName` — string. Название карточки товара. Может отсутствовать в ответе, если товар еще не привязан к карточке.
      - `marketModelName` — string. {% note warning "Параметр устарел и будет отключен 12.10.2026." %}   {% endnote %} Название модели на Маркете. Может отсутствовать в ответе, если товар еще не привязан к карточке.
      - `marketCategoryId` — integer<int64>. Идентификатор категории на Маркете, в которую попал товар. Может отсутствовать в ответе, если Маркет еще не определил категорию товара.
      - `marketCategoryName` — string. Название категории карточки на Маркете. Может отсутствовать в ответе, если Маркет еще не определил категорию товара.
    - `showcaseUrls` — array[object]. Ссылки на один и тот же товар на разных витринах Маркета.
      - `showcaseType` — string (B2B, B2C) **обязательный**. Тип витрины.
      - `showcaseUrl` — string **обязательный**. Ссылка на товар.

**400** — Запрос содержит неправильные данные. [Подробнее об ошибке](../../concepts/error-codes.md#400)

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `errors` — array[object]. Список ошибок.
  - `code` — string (INVALID_FEED_ID, INVALID_WAREHOUSE_ID, GROUPED_WAREHOUSE, DUPLICATE_OFFER, DUPLICATE_OFFER_ID, INVALID_TTL, INVALID_COMMENT, LIMIT_EXCEEDED, METHOD_FAILURE, NON_POSITIVE_LIMIT, REQUEST_LIMIT_EXCEEDED, INVALID_OFFER_ID…) **обязательный**. Код ошибки.
  - `message` — string. Описание ошибки.

**401** — В запросе не указаны данные для авторизации. [Подробнее об ошибке](../../concepts/error-codes.md#401)

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `errors` — array[object]. Список ошибок.
  - `code` — string (INVALID_FEED_ID, INVALID_WAREHOUSE_ID, GROUPED_WAREHOUSE, DUPLICATE_OFFER, DUPLICATE_OFFER_ID, INVALID_TTL, INVALID_COMMENT, LIMIT_EXCEEDED, METHOD_FAILURE, NON_POSITIVE_LIMIT, REQUEST_LIMIT_EXCEEDED, INVALID_OFFER_ID…) **обязательный**. Код ошибки.
  - `message` — string. Описание ошибки.

**403** — Данные для авторизации неверны или доступ к ресурсу запрещен. [Подробнее об ошибке](../../concepts/error-codes.md#403)

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `errors` — array[object]. Список ошибок.
  - `code` — string (INVALID_FEED_ID, INVALID_WAREHOUSE_ID, GROUPED_WAREHOUSE, DUPLICATE_OFFER, DUPLICATE_OFFER_ID, INVALID_TTL, INVALID_COMMENT, LIMIT_EXCEEDED, METHOD_FAILURE, NON_POSITIVE_LIMIT, REQUEST_LIMIT_EXCEEDED, INVALID_OFFER_ID…) **обязательный**. Код ошибки.
  - `message` — string. Описание ошибки.

**404** — Запрашиваемый ресурс не найден. [Подробнее об ошибке](../../concepts/error-codes.md#404)

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `errors` — array[object]. Список ошибок.
  - `code` — string (INVALID_FEED_ID, INVALID_WAREHOUSE_ID, GROUPED_WAREHOUSE, DUPLICATE_OFFER, DUPLICATE_OFFER_ID, INVALID_TTL, INVALID_COMMENT, LIMIT_EXCEEDED, METHOD_FAILURE, NON_POSITIVE_LIMIT, REQUEST_LIMIT_EXCEEDED, INVALID_OFFER_ID…) **обязательный**. Код ошибки.
  - `message` — string. Описание ошибки.

**420** — Превышено ограничение на доступ к ресурсу. [Подробнее об ошибке](../../concepts/error-codes.md#420)

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `errors` — array[object]. Список ошибок.
  - `code` — string (INVALID_FEED_ID, INVALID_WAREHOUSE_ID, GROUPED_WAREHOUSE, DUPLICATE_OFFER, DUPLICATE_OFFER_ID, INVALID_TTL, INVALID_COMMENT, LIMIT_EXCEEDED, METHOD_FAILURE, NON_POSITIVE_LIMIT, REQUEST_LIMIT_EXCEEDED, INVALID_OFFER_ID…) **обязательный**. Код ошибки.
  - `message` — string. Описание ошибки.

**500** — Внутренняя ошибка Маркета. [Подробнее об ошибке](../../concepts/error-codes.md#500)

- `status` — string (OK, ERROR) **обязательный**. Тип ответа. Возможные значения: * `OK` — ошибок нет. * `ERROR` — при обработке запроса произошла ошибка.
- `errors` — array[object]. Список ошибок.
  - `code` — string (INVALID_FEED_ID, INVALID_WAREHOUSE_ID, GROUPED_WAREHOUSE, DUPLICATE_OFFER, DUPLICATE_OFFER_ID, INVALID_TTL, INVALID_COMMENT, LIMIT_EXCEEDED, METHOD_FAILURE, NON_POSITIVE_LIMIT, REQUEST_LIMIT_EXCEEDED, INVALID_OFFER_ID…) **обязательный**. Код ошибки.
  - `message` — string. Описание ошибки.
