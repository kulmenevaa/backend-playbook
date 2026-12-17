# Все темы

[← Главная](README.md) · [Словарь](common/GLOSSARY.md) · [Шпаргалка](CHEATSHEET.md) · [Источники](SOURCES.md)

Статьи содержат прямые объяснения и примеры. Разделы PHP и Go читаются независимо; общие механизмы собраны по предметной области.

## Быстрый переход к ключевым понятиям

| Понятие | Статья |
|---|---|
| PHP, типы, функции, классы и интерфейсы | [PHP](php/fundamentals.md), [объекты и контракты](php/interfaces.md) |
| Go, типы, функции и интерфейсы | [Go](go/fundamentals.md), [interfaces](go/interfaces.md) |
| ООП, инкапсуляция, полиморфизм и наследование | [PHP](php/oop.md), [Go и embedding](go/oop.md) |
| Абстрактный класс, trait, copy-on-write | [Abstract class](php/abstract-classes.md), [traits](php/traits.md), [COW и clone](php/copy-on-write.md) |
| Движок PHP, компиляция, OPcache и JIT | [Zend Engine и выполнение PHP](php/runtime.md#zend-engine) |
| Array, slice, length, capacity | [Массивы и slice](go/arrays-slices.md) |
| Generics, comparable и ~ | [Generics](go/generics.md) |
| Goroutine, channels, select, sync.Map | [Goroutine](go/goroutines.md), [синхронизация](go/concurrency.md) |
| ACID, транзакции и уровни изоляции | [Транзакции](common/data/transactions.md) |
| MVCC, snapshot и VACUUM | [MVCC](common/data/mvcc.md), [VACUUM](common/data/vacuum.md) |
| Deadlock, optimistic/pessimistic locks | [Блокировки](common/data/locks.md) |
| Индексы и их типы | [Индексы](common/data/indexes.md) |
| EXPLAIN / EXPLAIN ANALYZE | [Планы](common/data/query-plans.md) |
| Репликация, failover и RPO/RTO | [Репликация](common/data/replication.md) |
| CAP и согласованность | [Распределённые системы](common/architecture/distributed-systems.md) |
| Highload и вертикальное/горизонтальное масштабирование | [Highload](common/architecture/highload.md) |
| REST и gRPC | [REST API](common/api/rest.md), [gRPC](common/api/grpc.md) |
| SOLID с расшифровкой всех букв | [SOLID](common/architecture/oop-solid.md), [PHP-пример](php/oop-solid.md) |
| KISS, DRY, YAGNI | [Принципы](common/architecture/principles.md) |
| Основные паттерны с примерами | [Паттерны](common/architecture/design-patterns.md), [PHP](php/patterns.md), [Go](go/patterns.md) |
| DDD и Clean Architecture | [DDD](common/architecture/ddd.md), [Clean Architecture](common/architecture/clean-architecture.md) |
| Монолит и микросервисы | [Границы системы](common/architecture/monolith-microservices.md) |
| Kafka, partitions, brokers и leader | [Kafka](common/messaging/kafka.md) |
| At-most-once, at-least-once, exactly-once | [Гарантии](common/messaging/delivery-guarantees.md) |
| ACK, NACK, Retry, DLQ | [Подтверждения и повторы](common/messaging/delivery-guarantees.md) |
| Дедупликация и порядок | [Обработка событий](common/messaging/deduplication-ordering.md) |
| Outbox, Inbox и Saga | [Outbox/Inbox](common/messaging/outbox-inbox.md), [Saga](common/architecture/saga.md) |

## Основы backend

**[Начать раздел →](common/fundamentals/operating-system.md)**

- [Процессы, потоки и память](common/fundamentals/operating-system.md) — Программа и процесс; Thread; Concurrency и parallelism; CPU-bound и I/O-bound; Виртуальная память.
- [Сети и путь backend-запроса](common/fundamentals/network.md) — Клиент и сервер; IP и порт; DNS; TCP; UDP и QUIC.
- [Алгоритмы, сложность и структуры данных](common/fundamentals/data-structures.md) — Алгоритм; Сложность; Массив и список; Hash table; Stack и queue.

## PHP и Laravel

[Главная раздела](php/README.md) · **[Начать раздел →](php/fundamentals.md)**

- [PHP: язык, типы и функции](php/fundamentals.md) — PHP; Минимальная программа; Типы значений; Объявления типов; Строгая типизация: strict_types.
- [ООП в PHP: инкапсуляция, полиморфизм и наследование](php/oop.md) — Класс и объект; Инкапсуляция; Видимость: public, protected и private; Абстракция; Полиморфизм через интерфейс.
- [Интерфейсы, enum и модификаторы PHP](php/interfaces.md) — Интерфейс; Связанные конструкции; Final и readonly; Enum; Совместимость типов: ковариантность и контравариантность.
- [Абстрактный класс в PHP](php/abstract-classes.md) — Отличие от обычного класса; Abstract method; Общий алгоритм с обязательным шагом; Роль final; Конструктор.
- [Trait в PHP](php/traits.md) — Отличие от интерфейса и наследования; Trait с явным требованием; Доступ к this; Конфликты имён; Приоритет методов.
- [Copy-on-write, ссылки и clone в PHP](php/copy-on-write.md) — Массив по значению; Вложенные массивы; Строки; Передача массива в функцию; Reference через &.
- [Выполнение PHP и память](php/runtime.md) — Zend Engine; Компиляция и интерпретация; Этапы выполнения; OPcache; JIT; Память и обработчики запросов.
- [Деньги и неизменяемые значения в PHP](php/basics.md) — Модель Money; минимальные денежные единицы; валюта; переполнение.
- [Компоненты Laravel](php/laravel-components.md) — Router; Middleware; Request и FormRequest; Controller; Service Container.
- [Eloquent и доступ к данным](php/eloquent.md) — Model; Mass assignment; Casts и DTO; Relations; N+1.
- [Laravel](php/laravel.md) — Жизненный цикл HTTP-запроса; Время жизни зависимостей: bind, singleton, scoped; Eager loading и проблема N+1; Dispatch после commit и окно потери события; Timeout, повторная выдача и число попыток.
- [REST endpoint на Laravel](php/rest-api.md) — Маршрут; DTO представления; Чтение данных; Controller; Поведение.
- [Авторизация и безопасные запросы в Laravel](php/security.md) — Код: выборка в границе владельца; Код: allowlist сортировки.
- [Тестирование Laravel](php/testing.md) — Код: тест доступа к чужому заказу.
- [Sentry для PHP и Laravel](php/sentry.md) — Версии и Laravel; Код: локальный контекст события.
- [ООП и SOLID: примеры на PHP](php/oop-solid.md) — Код: цена доставки через контракт; Контракт тарифа; S — Single Responsibility Principle; O — Open/Closed Principle; L — Liskov Substitution Principle.
- [KISS, DRY и YAGNI на PHP](php/principles.md) — Единое правило email; Применение принципов.
- [Паттерны на PHP](php/patterns.md) — Контракт отправки; Adapter; Decorator; Factory Method; Observer.
- [Разборы PHP и Laravel](php/practice.md) — Риски незащищённого сценария оплаты; Границы денежной модели; Атомарная смена состояния.

## Go

[Главная раздела](go/README.md) · **[Начать раздел →](go/fundamentals.md)**

- [Go: язык, типы и функции](go/fundamentals.md) — Go / Golang; Минимальная программа; Модуль и пакет; Переменные и константы; Основные типы.
- [Массивы и срезы (slice) в Go](go/arrays-slices.md) — Массив; Срез; Сравнение; Длина и ёмкость: len и cap; Пример изменения длины.
- [ООП в Go: инкапсуляция, полиморфизм и композиция](go/oop.md) — Структура и метод; Инкапсуляция на уровне пакета; Инкапсуляция бизнес-правила; Не открывать прямой доступ к внутренним данным; Полиморфизм через интерфейс.
- [Интерфейсы в Go](go/interfaces.md) — Пример; Набор методов; Узкие интерфейсы; Динамический тип и значение; Типизированный nil: значение nil внутри интерфейса.
- [Дженерики (generics) в Go](go/generics.md) — Параметр типа; Ограничение типа; Объединение типов и базовый тип; Тип с параметром типа; Дженерики и интерфейсы.
- [Выполнение Go: память и планировщик](go/runtime.md) — Среда выполнения; Горутина; Модель G, M и P; Ожидание ввода-вывода; Стек и куча.
- [Горутины и конкурентное выполнение](go/goroutines.md) — Горутина и поток ОС; Завершение main; Общие данные; Гонка данных и гонка действий; Отмена работы.
- [Каналы, select, mutex и sync.Map](go/concurrency.md) — Канал; Состояния канала; Закрытие; Select; Передача с возможностью отмены.
- [Go / Golang](go/basics.md) — Goroutine и потоки ОС; Channels и mutex; Context и кооперативная отмена; Интерфейсы и typed nil; Slice, map и сборщик мусора.
- [Ограничение конкурентности HTTP на Go](go/highload.md) — Middleware; Область ограничения; Concurrency limit и rate limit; Повтор клиента.
- [База данных и connection pool в Go](go/database.md) — Open и Ping; Pool; Чтение списка; Nullable значения; QueryRow.
- [Идемпотентный consumer и Inbox на Go](go/idempotency.md) — Marker и бизнес-эффект в одной транзакции; Связь с брокером.
- [HTTP-клиент на Go](go/http.md) — Код: таймаут исходящего HTTP в Go.
- [gRPC на Go](go/grpc.md) — Генерация; Сервер; Клиент; Запуск.
- [RabbitMQ: consumer на Go](go/rabbitmq.md) — Код: ручной ack в Go.
- [Kafka: consumer на Go](go/kafka.md) — Код: commit после обработки в Go.
- [DDD-модель заказа на Go](go/domain.md) — Order aggregate; Граница модели; Факт оплаты; Проверки модели.
- [Паттерны на Go](go/patterns.md) — Strategy и simple factory; Adapter; Decorator; Input port use case; Chain of Responsibility.
- [Тестирование Go](go/testing.md) — Table-driven test; HTTP handler; Race detector; Fuzzing; Benchmarks.
- [Разборы кода на Go](go/practice.md) — 1. Go: удалить дубли, сохранив порядок; 2. Go: штатно остановить HTTP-сервер.
- [Docker для Go](go/docker.md) — Код: Go image.
- [GitLab CI для Go](go/gitlab-ci.md) — Код: test и build для Go.

## Базы данных

**[Начать раздел →](common/data/sql.md)**

- [SQL](common/data/sql.md) — LEFT JOIN и расположение условий; EXISTS, IN и JOIN; Причины выбора полного сканирования; GROUP BY и оконные функции; Конкурентные изменения и транзакции.
- [Модель данных, constraints, partitioning и sharding](common/data/modeling.md) — Ключи; Constraints; Нормализация; Денормализация; Индекс, partition и shard.
- [Индексы](common/data/indexes.md) — Стоимость индекса; Структуры индексов; Назначение и структура — разные признаки; Составной индекс; Частичный и покрывающий индекс.
- [EXPLAIN и EXPLAIN ANALYZE](common/data/query-plans.md) — Разница команд; Пример PostgreSQL; Поля PostgreSQL-плана; Основные операции чтения; Алгоритмы JOIN.
- [Транзакции, ACID и изоляция](common/data/transactions.md) — ACID; Перевод между счетами; Аномалии конкурентного выполнения; Уровни изоляции; Защита от lost update.
- [MVCC и версии строк](common/data/mvcc.md) — Видимость данных; Пример с двумя соединениями; PostgreSQL: heap и VACUUM; InnoDB: undo и purge; Snapshot не заменяет бизнес-инвариант.
- [Блокировки и конкурентные изменения](common/data/locks.md) — Основные виды; Pessimistic locking; Optimistic locking; NOWAIT и SKIP LOCKED; Deadlock.
- [VACUUM и autovacuum PostgreSQL](common/data/vacuum.md) — Основные задачи; VACUUM и VACUUM FULL; Команда; Долгий snapshot; Диагностика.
- [Репликация и отказоустойчивость БД](common/data/replication.md) — Primary и replicas; Асинхронная и синхронная репликация; Physical и logical replication; Replication lag; Read-your-writes.
- [PostgreSQL](common/data/postgresql.md) — MVCC и VACUUM; Уровни изоляции PostgreSQL; Чтение EXPLAIN ANALYZE; B-tree, GIN и BRIN; Составные индексы и ведущие столбцы.
- [MySQL / InnoDB](common/data/mysql.md) — Clustered index в InnoDB; Уровень изоляции InnoDB; Gap locks и next-key locks; Redo log и binlog; Online DDL и metadata locks.

## Поиск

**[Начать раздел →](common/search/elasticsearch.md)**

- [Elasticsearch](common/search/elasticsearch.md) — Анализ текста; Видимость обновлений в поиске; Части индекса и реплики; Пагинация; Переиндексация.

## API

**[Начать раздел →](common/api/rest.md)**

- [REST API](common/api/rest.md) — Ограничения REST; Ресурсы и операции; Методы, безопасность и идемпотентность; Коды ответа; Создание ресурса.
- [gRPC и Protocol Buffers](common/api/grpc.md) — RPC и контракт; Четыре вида вызова; Protobuf-схема; Совместимость protobuf; Deadline и cancellation.

## Архитектура

**[Начать раздел →](common/architecture/oop-solid.md)**

- [ООП и SOLID](common/architecture/oop-solid.md) — Инкапсуляция; Абстракция; Полиморфизм и композиция; S — Single Responsibility Principle; O — Open/Closed Principle.
- [KISS, DRY, YAGNI и другие принципы](common/architecture/principles.md) — KISS — Keep It Simple, Stupid; DRY — Don't Repeat Yourself; YAGNI — You Aren't Gonna Need It; Separation of Concerns; Composition over Inheritance.
- [Паттерны проектирования](common/architecture/design-patterns.md) — Порождающие паттерны; Структурные паттерны; Поведенческие паттерны; Backend-паттерны; Примеры кода.
- [DDD — Domain-Driven Design](common/architecture/ddd.md) — Ubiquitous Language; Bounded Context; Entity; Value Object; Aggregate и Aggregate Root.
- [Clean Architecture](common/architecture/clean-architecture.md) — Слои; Поток управления и зависимости; Input и output; Composition Root; Транзакционная граница.
- [Монолит, микросервисы и распределённые системы](common/architecture/monolith-microservices.md) — Модульность и deployment; Владение данными; Модульный монолит; Границы микросервисов; CAP и eventual consistency.
- [CAP и согласованность распределённых систем](common/architecture/distributed-systems.md) — CAP; Пример остатка; PostgreSQL и CAP; Linearizability; Eventual consistency.
- [Saga](common/architecture/saga.md) — Пример заказа; Orchestration; Choreography; Машина состояний; Сохранение состояния.
- [Highload](common/architecture/highload.md) — Throughput, latency и concurrency; Узкое место; Вертикальное и горизонтальное масштабирование; Connection pool; Балансировка.
- [Кеширование](common/architecture/caching.md) — Cache-aside; Стратегии записи; Invalidation race; TTL; Stampede.
- [System Design](common/architecture/system-design.md) — Этапы проектирования; Пример: заказы и поиск; Идемпотентность POST; Согласованность кеша; SLI, SLO и error budget.
- [HTTP, сеть и WebSocket](common/architecture/http-websocket.md) — Путь сетевого запроса; Идемпотентность HTTP-операций; Timeout и неопределённый результат; Доставка WebSocket-событий; WebSocket и Server-Sent Events.
- [Безопасность backend](common/architecture/security.md) — Аутентификация и авторизация; Проверка JWT; CORS и CSRF; Параметризация SQL и allowlist; Server-Side Request Forgery.
- [Тестирование](common/architecture/testing.md) — Unit, integration и feature tests; Ограничения test doubles и SQLite; Проверки обработчика сообщений; Покрытие и качество assertions.

## Брокеры и события

**[Начать раздел →](common/messaging/rabbitmq.md)**

- [RabbitMQ](common/messaging/rabbitmq.md) — Exchange, queue и binding; Publisher confirms и consumer acknowledgements; Durability и quorum queues; Повтор после commit до ack; Prefetch и политика повторов.
- [Kafka: журнал, partitions и brokers](common/messaging/kafka.md) — Topic, partition, offset; Broker; Выбор broker клиентом; Key и выбор partition; Leader, ISR и controller.
- [Гарантии доставки и обработки](common/messaging/delivery-guarantees.md) — At-most-once; At-least-once; Exactly-once; ACK; NACK и reject.
- [Дедупликация и порядок сообщений](common/messaging/deduplication-ordering.md) — Идентификаторы; Inbox; Порядок записи, выдачи и завершения; Kafka partitions; RabbitMQ consumers.
- [Transactional Outbox и Inbox](common/messaging/outbox-inbox.md) — Dual write; Локальная атомарность; Схема PostgreSQL; Claim с арендой; Завершение.

## Инфраструктура и выпуск

**[Начать раздел →](common/infrastructure/linux.md)**

- [Linux](common/infrastructure/linux.md) — Load average и загрузка CPU; Доступная память и cgroup limits; SIGTERM и SIGKILL; Диски, inode и открытые файлы; File descriptors и лимиты процесса.
- [Docker](common/infrastructure/docker.md) — Контейнеры и изоляция; Multi-stage build; Секреты при сборке; Bind mount и volume; PID 1 и обработка сигналов.
- [Kubernetes](common/infrastructure/kubernetes.md) — Pod, Deployment, Service и Ingress; Readiness, liveness и startup probes; Requests, limits и HPA; Завершение Pod; Secrets и доступ к конфигурации.
- [Git](common/infrastructure/git.md) — Merge и rebase; Revert и reset; Восстановление commit через reflog; Cherry-pick и bisect; Ограничения force-with-lease.
- [GitLab CI](common/infrastructure/gitlab-ci.md) — Stage, job, runner и needs; Cache и artifacts; Повторяемая сборка и выпуск; Миграции и expand/contract; Сериализация deployment.

## Наблюдаемость

**[Начать раздел →](common/observability/grafana.md)**

- [Grafana, метрики и observability](common/observability/grafana.md) — Grafana и источники данных; Metrics, logs и traces; Агрегация histogram и p95; Cardinality и labels; Alerting по влиянию на пользователя.
- [Sentry](common/observability/sentry.md) — Контекст ошибки и группировка событий; Дублирование reporting; Ожидаемые ошибки и окончательный failure; Изоляция контекста workers; Sampling и очистка данных.

## Разборы

**[Начать раздел →](common/practice/coding.md)**

- [SQL и идемпотентность: разборы кода](common/practice/coding.md) — 1. PostgreSQL: обработать событие один раз для счётчика; 2. SQL: клиенты с тремя оплаченными заказами.
- [Инциденты для senior-интервью](common/practice/incidents.md) — 1. После релиза выросла задержка API; 2. RabbitMQ очередь растёт, consumers живы; 3. Деньги списались дважды; 4. Pod постоянно перезапускается; 5. WebSocket событие «пришло через десять секунд».

## Служебные материалы

[Словарь терминов](common/GLOSSARY.md) · [Шпаргалка](CHEATSHEET.md) · [Источники](SOURCES.md) · [Оформление GitHub](GITHUB.md) · [Дополнение статей](CONTRIBUTING.md)
