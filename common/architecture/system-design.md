# System Design

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

## Этапы проектирования

1. Уточнить функции и границы: что делаем, кто пользователь, какой SLA/SLO.
2. Оценить нагрузку: средний/пиковый RPS, размер записи, [retention](../GLOSSARY.md#term-retention), подключения.
3. Определить [API](../GLOSSARY.md#term-api), модель данных и [инварианты](../GLOSSARY.md#term-invariant).
4. Нарисовать основную запись и чтение.
5. Разобрать гонки, повторы и частичные отказы.
6. Добавить мониторинг, выпуск и восстановление.
7. Назвать узкое место и условие следующего усложнения.

## Пример: заказы и поиск

Учебные допущения: 1 млн заказов в день, пик в 10 раз выше среднего, строка заказа с метаданными около 2 КБ без вложений.

~~~text
Средний поток: 1 000 000 / 86 400 ≈ 11.6 заказов/с
Пиковый поток: ≈ 116 заказов/с
Сырые данные: ≈ 2 ГБ/день
За 90 дней: ≈ 180 ГБ без индексов, реплик, WAL и backups
~~~

Создание заказа не равно всем [HTTP](../GLOSSARY.md#term-http)-запросам; отдельно оцени чтение, поиск и realtime. По этим числам нельзя автоматически заключить, что нужны Kafka или [sharding](../GLOSSARY.md#term-sharding).

~~~mermaid
flowchart LR
    Client[Клиент] --> API[Backend API]
    API --> DB[(PostgreSQL: заказы и outbox)]
    DB --> Publisher[Outbox publisher]
    Publisher --> Broker[Брокер событий]
    Broker --> Indexer[Идемпотентный indexer]
    Indexer --> ES[(Elasticsearch)]
    Broker --> Realtime[WebSocket gateway]
    API --> ES
~~~

## Идемпотентность POST

Клиент передаёт ключ. Сервер связывает его с [principal](../GLOSSARY.md#term-principal), операцией и [hash](../GLOSSARY.md#term-hash) запроса, фиксирует результат вместе с бизнес-изменением. Повтор с другим телом — конфликт. Параллельные повторы координируются уникальным ограничением/блокировкой. Срок хранения ключа и поведение после истечения входят в контракт.

## Согласованность кеша

[Cache-aside](../GLOSSARY.md#term-cache-aside) для допускающих устаревание данных включает чтение [кеша](../GLOSSARY.md#term-cache), загрузку из источника и [TTL](../GLOSSARY.md#term-ttl). [Stampede](../GLOSSARY.md#term-stampede), invalidation и гонка между заполнением и записью требуют отдельной защиты. Авторизацию и денежный инвариант нельзя основывать на произвольно устаревшем кеше.

## SLI, SLO и error budget

[SLI](../GLOSSARY.md#term-sli) определяется вместе с окном и множеством учитываемых событий. Для request-based SLI 99.9% означает максимум 0.1% плохих учитываемых запросов. Пересчёт в минуты имеет смысл для time-based определения и явно заданного окна. Error budget связывает цель с темпом релизов и восстановлением.

## Read-your-writes

После записи результат может возвращаться из основной БД. Чтение недавних изменений направляется на primary или ждёт нужную позицию репликации. Поиск может показать прежнее состояние, поэтому UI/API должны иметь договорённость о задержке. «[Реплика](../GLOSSARY.md#term-replica) быстрая» — не гарантия.

## Код: запись idempotency key

Фрагмент схемы PostgreSQL:

~~~sql
CREATE TABLE idempotency_requests (
    principal_id bigint NOT NULL,
    operation text NOT NULL,
    request_key text NOT NULL,
    request_hash text NOT NULL,
    response_status integer NULL,
    response_body jsonb NULL,
    created_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (principal_id, operation, request_key)
);
~~~

Вариант для одной локальной [транзакции](../GLOSSARY.md#term-transaction): вставь ключ с пустыми полями ответа, выполни бизнес-изменение и заполни ответ до [commit](../GLOSSARY.md#term-commit). Конкурентный запрос ждёт уникальный ключ; после успешного commit читает результат и сравнивает hash. Протокол приложения запрещает commit с незаполненным ответом; сама эта упрощённая схема такое правило не обеспечивает. Если транзакция откатилась — ключ тоже откатывается.

Для внешнего платежа этого недостаточно: нужен отдельный протокол с provider [idempotency](../GLOSSARY.md#term-idempotency) key и сверкой неопределённого результата.

## Пример проектирования чата

Условия: 100 тысяч одновременных соединений, 5 тысяч сообщений/с в пике, история 180 дней. Это учебные входные данные, а не измерения готовой системы.

Приём сообщения проверяет доступ к диалогу, client message id и размер. Сообщение сохраняется до подтверждения отправителю. Порядок задаётся внутри диалога по согласованному [sequence](../GLOSSARY.md#term-sequence); повтор возвращает прежний результат.

[Outbox](../GLOSSARY.md#term-outbox) передаёт факт в realtime [gateway](../GLOSSARY.md#term-proxy). Несколько gateway обслуживают подключения, а offline-клиент восстанавливает историю по курсору из durable storage. Буфер медленного клиента ограничен; при отставании выполняется resync.

Распределение по conversation id сохраняет локальность потока, но популярный диалог может стать [hot key](../GLOSSARY.md#term-hot-key). [Partitioning](../GLOSSARY.md#term-partitioning) истории, retention и архив выбираются по распределению размеров и запросов. [Rolling deploy](../GLOSSARY.md#term-rollout) дренирует соединения и предусматривает reconnect.

[Highload](highload.md) · [WebSocket](http-websocket.md) · [Дедупликация и порядок](../messaging/deduplication-ordering.md)

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](caching.md)**<br>Кеширование | [Архитектура](../../TOPICS.md#архитектура) | **[Далее →](http-websocket.md)**<br>HTTP, сеть и WebSocket |

<!-- section-nav:end -->
