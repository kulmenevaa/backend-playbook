# Senior Backend Playbook

Справочник backend-разработчика на русском: от устройства языка и интерфейсов до Highload, распределённых транзакций и эксплуатации.

Каждая статья раскрывает **тему, механизм, пример и ограничения**. PHP/Laravel и Go находятся в отдельных каталогах; общие знания — в common.

**[Полное оглавление](TOPICS.md)** · **[Словарь терминов](common/GLOSSARY.md)** · [Шпаргалка](CHEATSHEET.md)

Специальные термины в статьях кликабельны: например, [Lucene](common/GLOSSARY.md#term-lucene) ведёт к определению в словаре.

Для последовательного чтения выбери раздел в [оглавлении](TOPICS.md) и нажми «Начать раздел». Внизу статей находятся переходы «Назад» и «Далее»; они ведут по темам выбранного раздела.

## PHP и Go

| Направление | Содержание |
|---|---|
| **[PHP и Laravel](php/README.md)** | Язык, ООП, abstract class, traits, copy-on-write, Laravel, Eloquent, REST и паттерны |
| **[Go](go/README.md)** | Язык, ООП и embedding, array/slice, len/cap, interfaces, generics, goroutine, channels/select и gRPC |

## Базы данных

| Тема | Объяснение |
|---|---|
| [SQL](common/data/sql.md) | Таблицы, выборки, JOIN, оконные функции и пагинация |
| [Модель данных](common/data/modeling.md) | Ключи, constraints, нормализация, partitioning и sharding |
| [Индексы](common/data/indexes.md) | B-tree, Hash, GIN, GiST, SP-GiST, BRIN; составные и покрывающие |
| [EXPLAIN и EXPLAIN ANALYZE](common/data/query-plans.md) | Оценки, фактическое исполнение, scans, JOIN и buffers |
| [Транзакции и ACID](common/data/transactions.md) | Атомарность, изоляция, аномалии и retries |
| [MVCC](common/data/mvcc.md) | Snapshot и версии строк |
| [Блокировки и Deadlock](common/data/locks.md) | Pessimistic/optimistic, NOWAIT, SKIP LOCKED |
| [VACUUM](common/data/vacuum.md) | Очистка версий, autovacuum, ANALYZE и freeze |
| [Репликация](common/data/replication.md) | Async/sync, lag, failover, backup, RPO/RTO |
| СУБД | [PostgreSQL](common/data/postgresql.md) · [MySQL/InnoDB](common/data/mysql.md) |

## Поиск

[Elasticsearch](common/search/elasticsearch.md) — полнотекстовый поиск, анализ текста, описание полей, части индекса и реплики, пагинация и переиндексация.

## API, архитектура и Highload

| Тема | Объяснение |
|---|---|
| [REST API](common/api/rest.md) | Ресурсы, методы, статусы, ETag, idempotency и совместимость |
| [gRPC](common/api/grpc.md) | Protobuf, RPC, streaming, deadlines и status codes |
| [HTTP и WebSocket](common/architecture/http-websocket.md) | Сеть, доставка realtime и восстановление истории |
| [ООП и SOLID](common/architecture/oop-solid.md) | Инкапсуляция, полиморфизм и каждая буква SOLID |
| [KISS, DRY, YAGNI](common/architecture/principles.md) | Принципы простоты и изменения кода |
| [Паттерны](common/architecture/design-patterns.md) | Создание, композиция и поведение с примерами PHP/Go |
| [DDD](common/architecture/ddd.md) | Bounded Context, Entity, Value Object, Aggregate |
| [Clean Architecture](common/architecture/clean-architecture.md) | Слои, ports/adapters и направление зависимостей |
| [Монолит и микросервисы](common/architecture/monolith-microservices.md) | Модульность, данные, выпуск и частичные отказы |
| [CAP и согласованность](common/architecture/distributed-systems.md) | Linearizability, eventual consistency, CQRS и event sourcing |
| [Highload](common/architecture/highload.md) | Вертикальное/горизонтальное масштабирование, pools, backpressure и нагрузка |
| [Кеширование](common/architecture/caching.md) | Стратегии, TTL, invalidation, stampede и hot key |
| [System Design](common/architecture/system-design.md) | Оценки, данные, схема и пример чата |
| Качество | [Безопасность](common/architecture/security.md) · [Тестирование](common/architecture/testing.md) |

## Очереди и события

[RabbitMQ](common/messaging/rabbitmq.md) · [Kafka](common/messaging/kafka.md) · [Гарантии доставки, ACK/NACK, Retry, DLQ](common/messaging/delivery-guarantees.md) · [Дедупликация и порядок](common/messaging/deduplication-ordering.md) · [Outbox/Inbox](common/messaging/outbox-inbox.md) · [Saga](common/architecture/saga.md)

## Основы и эксплуатация

| Раздел | Материалы |
|---|---|
| Основы | [Процессы и потоки](common/fundamentals/operating-system.md) · [Сети](common/fundamentals/network.md) · [Структуры данных](common/fundamentals/data-structures.md) |
| Инфраструктура | [Linux](common/infrastructure/linux.md) · [Docker](common/infrastructure/docker.md) · [Kubernetes](common/infrastructure/kubernetes.md) |
| Изменения | [Git](common/infrastructure/git.md) · [GitLab CI](common/infrastructure/gitlab-ci.md) |
| Наблюдаемость | [Grafana](common/observability/grafana.md) · [Sentry](common/observability/sentry.md) |
| Разборы | [SQL и идемпотентность](common/practice/coding.md) · [Инциденты](common/practice/incidents.md) |

## Примеры кода

Код находится внутри Markdown-файлов. Самостоятельные примеры содержат команды запуска и ожидаемый результат. Фрагменты приложений указывают зависимости и схему. Примеры независимы.

Базовый синтаксис: PHP 8.2+, Laravel 12.x, Go 1.22+, PostgreSQL 16+, MySQL 8.0/8.4. Минимальная версия конкретной библиотеки может быть выше; для gRPC и других интеграций учитывается их go.mod/Composer contract.

Диалект SQL, внешние сервисы и заглушки конфигурации обозначены рядом с примером.

## Для GitHub

**Название:** `backend-playbook`

**Description:**

> Подготовка к Senior Backend на PHP/Laravel и Go: от основ языка и ООП до SQL, Kafka, RabbitMQ, Highload, REST/gRPC, DDD и Clean Architecture. Теория, примеры кода и разборы сбоев.

[Публикация](GITHUB.md) · [Источники](SOURCES.md) · [Дополнение материалов](CONTRIBUTING.md)
