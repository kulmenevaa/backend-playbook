# Elasticsearch

[← Поиск](../../TOPICS.md#поиск) · [Главная](../../README.md)

**Elasticsearch** — поисковая система на основе [Lucene](../GLOSSARY.md#term-lucene). [Инвертированный индекс](../GLOSSARY.md#term-inverted-index) связывает термины с документами, позволяя выполнять полнотекстовый поиск. [Document](../GLOSSARY.md#term-document), [mapping](../GLOSSARY.md#term-mapping) и search semantics отличаются от SQL-строки и транзакционного остатка.

## Text, keyword и анализ текста

[Text](../GLOSSARY.md#term-text-field) анализируется в [токены](../GLOSSARY.md#term-search-token) и подходит для полнотекстового поиска. [Keyword](../GLOSSARY.md#term-keyword) хранит точное значение и подходит для фильтрации, сортировки и агрегаций. [Analyzer](../GLOSSARY.md#term-analyzer), [normalizer](../GLOSSARY.md#term-normalizer) и язык влияют на совпадения. Term по text не заменяет полнотекстовый match.

## Near real-time и refresh

Поиск [near real-time](../GLOSSARY.md#term-near-real-time): обновление становится видимым после [refresh](../GLOSSARY.md#term-refresh). Успешная запись документа не равна мгновенной видимости в search. Если [API](../GLOSSARY.md#term-api) требует дождаться видимости, обсуди refresh=wait_for и его цену. Для актуального состояния заказа источником истины остаётся основная БД.

## Primary shards и replicas

[Primary shards](../GLOSSARY.md#term-primary-shard) разделяют данные, [replicas](../GLOSSARY.md#term-replica) дают копии и дополнительную возможность обслуживать чтение. Реплики не заменяют [snapshots](../GLOSSARY.md#term-snapshot). Много маленьких [shards](../GLOSSARY.md#term-shard) создают накладные расходы; увеличение их количества не гарантирует ускорения запроса.

## Пагинация: search_after и PIT

Глубокий [offset](../GLOSSARY.md#term-offset) заставляет shards собирать много предыдущих результатов. Для последовательного обхода используй search_after; [PIT](../GLOSSARY.md#term-pit) помогает сохранить состояние [поискового индекса](../GLOSSARY.md#term-search-index) между страницами. Передавай полный sort последнего hit и актуальный PIT id. [Pagination](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/paginate-search-results).

## Переиндексация и переключение alias

Создай новый индекс с mapping, перенеси данные, догони изменения и проверь полноту/контрольные выборки. Затем атомарно переключи [alias](../GLOSSARY.md#term-alias). Один [reindex](../GLOSSARY.md#term-reindex) плюс alias не решает гонку с записями во время переноса; нужен согласованный snapshot и [replay](../GLOSSARY.md#term-replay)/CDC или другой протокол синхронизации.

## Код: mapping и фильтры

Формат Elasticsearch Dev Tools. Нужен учебный кластер с доступом на создание индекса.

~~~http
PUT /orders-v1
{
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "order_id": { "type": "keyword" },
      "user_id": { "type": "keyword" },
      "status": { "type": "keyword" },
      "description": { "type": "text" },
      "total_cents": { "type": "long" },
      "created_at": { "type": "date" }
    }
  }
}

POST /orders-v1/_doc/101?refresh=wait_for
{
  "order_id": "101",
  "user_id": "7",
  "status": "paid",
  "description": "Mechanical keyboard",
  "total_cents": 12000,
  "created_at": "2026-01-01T10:00:00Z"
}

GET /orders-v1/_search
{
  "query": {
    "bool": {
      "must": [{ "match": { "description": "keyboard" } }],
      "filter": [
        { "term": { "user_id": "7" } },
        { "term": { "status": "paid" } }
      ]
    }
  },
  "sort": [{ "created_at": "desc" }, { "order_id": "desc" }]
}
~~~

Владелец в фильтре берётся из серверного контекста доступа. Не доверяй произвольному user_id клиента.

## Код: PIT

~~~http
POST /orders-v1/_pit?keep_alive=1m
~~~

Подставь возвращённый id; для первой страницы search_after отсутствует:

~~~http
POST /_search
{
  "pit": { "id": "PIT_ID_FROM_RESPONSE", "keep_alive": "1m" },
  "size": 20,
  "query": { "term": { "user_id": "7" } },
  "sort": [{ "created_at": "desc" }, { "order_id": "desc" }]
}
~~~

Для следующей страницы добавь `"search_after": [...]` с полным массивом sort последнего hit, включая добавленный PIT [tie-breaker](../GLOSSARY.md#term-tie-breaker). После обхода закрой PIT через `DELETE /_pit` с JSON `{"id":"..."}`.

## Устаревшие события и восстановление

Версия сущности позволяет обнаружить событие, пришедшее после более нового изменения. Обработчик применяет выбранную стратегию versioning, а ошибки отдельных [bulk items](../GLOSSARY.md#term-bulk) отправляет на контролируемый повтор. Восстановление индекса использует БД как источник истины и догон изменений, накопленных за время переноса.

**Типичная ошибка:** считать Elasticsearch транзакционным источником истины для остатка товара.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| — | [Поиск](../../TOPICS.md#поиск) | Конец раздела |

<!-- section-nav:end -->
