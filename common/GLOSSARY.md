# Термины backend

[← Все темы](../TOPICS.md) · [Главная](../README.md)

| Термин | Значение | Подробнее |
|---|---|---|
| Backend | Серверная обработка, данные и интеграции приложения | [Сети](fundamentals/network.md) |
| API | Договорённый интерфейс взаимодействия | [REST](api/rest.md) |
| Framework | Готовая организация и компоненты приложения | [Laravel](../php/laravel-components.md) |
| Runtime | Механизмы выполнения программы | [PHP](../php/runtime.md), [Go](../go/runtime.md) |
| Interface | Контракт требуемого поведения | [PHP](../php/interfaces.md), [Go](../go/interfaces.md) |
| Инкапсуляция | Защита состояния через допустимые операции и границы доступа | [PHP](../php/oop.md), [Go](../go/oop.md) |
| Полиморфизм | Один контракт с разными реализациями | [Go](../go/oop.md), [PHP](../php/oop.md) |
| Embedding | Встроенное поле и promotion методов в Go | [Go ООП](../go/oop.md) |
| Abstract class | Базовая реализация без прямого создания экземпляра | [PHP](../php/abstract-classes.md) |
| Trait | Переиспользование реализации без общего родителя | [PHP traits](../php/traits.md) |
| COW | Отложенное копирование разделяемых значений при изменении | [PHP copy-on-write](../php/copy-on-write.md) |
| DTO | Явная структура передачи данных | [Clean Architecture](architecture/clean-architecture.md) |
| ORM | Связь объектов с реляционным хранением | [Eloquent](../php/eloquent.md) |
| DI | Передача зависимости снаружи | [SOLID](architecture/oop-solid.md) |
| Entity | Объект с идентичностью и lifecycle | [DDD](architecture/ddd.md) |
| Value Object | Объект, определяемый значением | [DDD](architecture/ddd.md) |
| Aggregate | Граница инвариантов модели | [Go-пример](../go/domain.md) |
| Transaction | Единица фиксации связанных операций | [ACID](data/transactions.md) |
| Snapshot | Правила видимости данных для чтения | [MVCC](data/mvcc.md) |
| Index | Дополнительный путь поиска/порядка | [Индексы](data/indexes.md) |
| Query plan | Дерево операций исполнения SQL | [EXPLAIN](data/query-plans.md) |
| Deadlock | Цикл ожидания ресурсов без прогресса | [Locks](data/locks.md) |
| Replica | Копия, получающая изменения | [Репликация](data/replication.md) |
| Shard | Размещённая отдельно часть набора данных | [Модель данных](data/modeling.md) |
| Broker | Посредник хранения/передачи сообщений | [Kafka](messaging/kafka.md) |
| Partition | Упорядоченная часть журнала Kafka | [Kafka](messaging/kafka.md) |
| Consumer group | Совместное чтение с позицией группы | [Kafka](messaging/kafka.md) |
| ACK/NACK | Подтверждение/отказ обработки в протоколе | [Доставка](messaging/delivery-guarantees.md) |
| Retry | Ограниченный повтор операции | [Доставка](messaging/delivery-guarantees.md) |
| DLQ | Поток/очередь для окончательно проблемных сообщений | [Доставка](messaging/delivery-guarantees.md) |
| Idempotency | Сохранение ожидаемого эффекта при повторе | [Дедупликация](messaging/deduplication-ordering.md) |
| Outbox | Атомарное сохранение изменения и намерения publish | [Outbox](messaging/outbox-inbox.md) |
| Inbox | Атомарное сохранение marker и эффекта consumer | [Inbox](messaging/outbox-inbox.md) |
| Saga | Процесс локальных шагов и компенсаций | [Saga](architecture/saga.md) |
| Cache | Переиспользуемое представление данных | [Кеширование](architecture/caching.md) |
| Latency | Время операции | [Highload](architecture/highload.md) |
| Throughput | Завершённые операции за время | [Highload](architecture/highload.md) |
| Backpressure | Сдерживание поступления работы | [Highload](architecture/highload.md) |
| SLI | Измеряемый показатель качества сервиса | [System Design](architecture/system-design.md) |
| SLO | Целевое значение SLI в заданном окне | [System Design](architecture/system-design.md) |
| RPO/RTO | Допустимая потеря данных/время восстановления | [Репликация](data/replication.md) |
| Container | Изолированное окружение процессов | [Docker](infrastructure/docker.md) |
| Pod | Единица запуска Kubernetes | [Kubernetes](infrastructure/kubernetes.md) |
| CI/CD | Автоматизация проверки и доставки изменений | [GitLab CI](infrastructure/gitlab-ci.md) |
