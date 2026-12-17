# Kafka: журнал, partitions и brokers

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

**Kafka** — распределённый журнал событий. [Producer](../GLOSSARY.md#term-producer) записывает records в [topic](../GLOSSARY.md#term-topic); [consumer](../GLOSSARY.md#term-consumer) читает их с позиции. История хранится по [retention](../GLOSSARY.md#term-retention)/compaction policy, а группы могут читать её независимо.

## Topic, partition, offset

Topic — логический поток. [Partition](../GLOSSARY.md#term-partition) — упорядоченная часть журнала. [Offset](../GLOSSARY.md#term-offset) — позиция record внутри partition.

Offset не является глобальным номером события для всех partitions. После [compaction](../GLOSSARY.md#term-compaction) возможны пропуски позиций; разница offsets не всегда равна точному количеству полезных бизнес-задач.

## Broker

[Broker](../GLOSSARY.md#term-broker) — сервер Kafka, хранящий [replicas](../GLOSSARY.md#term-replica) partitions и обслуживающий запросы клиентов. На одном broker могут размещаться replicas многих topics.

Для partition выбирается лидер; followers воспроизводят журнал. Replication factor считает копии, а не partitions.

## Выбор broker клиентом

Producer получает [metadata](../GLOSSARY.md#term-metadata) через bootstrap servers. Bootstrap address — вход для обнаружения кластера, а не обязательный посредник для каждого сообщения.

После выбора partition клиент знает её leader broker и направляет туда запись. При смене лидера обновляет metadata. Advertised addresses должны быть доступны клиенту из его сети.

Поэтому случайный [TCP](../GLOSSARY.md#term-tcp) load balancer перед одним адресом не заменяет корректную Kafka metadata/network configuration.

## Key и выбор partition

Стабильный key часто направляет события одного [aggregate](../GLOSSARY.md#term-aggregate) в одну partition при выбранном partitioner. Конкретный алгоритм зависит от клиента и настроек.

Добавление partitions может изменить распределение ключей. Порядок связанных изменений при миграции требует отдельного анализа.

## Leader, ISR и controller

[ISR](../GLOSSARY.md#term-isr) — набор достаточно синхронизированных replicas по правилам Kafka. Лидерство и допустимые кандидаты управляются controller и механизмами конкретной версии/настроек.

В [KRaft](../GLOSSARY.md#term-kraft) metadata управляется отдельным consensus-контуром. Его [quorum](../GLOSSARY.md#term-quorum) и репликация данных каждой partition — разные задачи.

Выбор устаревшей replica может повысить доступность ценой потери данных. [Kafka design и replication](https://kafka.apache.org/44/design/design/).

## acks и min.insync.replicas

| Настройка | Смысл |
|---|---|
| acks=0 | Producer не ждёт такого подтверждения записи |
| acks=1 | Подтверждение лидера по соответствующему режиму |
| acks=all | Подтверждение с соблюдением правил ISR |
| min.insync.replicas | Минимальное требуемое число ISR для соответствующих подтверждённых записей |
| replication.factor | Количество replicas partition |
| enable.idempotence | Защита producer от определённых дублей повторной отправки |

RF=3, min ISR=2 и acks=all не означают «всегда любые два из трёх достаточно» независимо от состояния и версии. Анализируется фактический ISR и протокол подтверждения.

Имена полей конкретного Go-клиента могут отличаться от Java properties.

## Consumer group и rebalance

В обычной [consumer group](../GLOSSARY.md#term-consumer-group) partition назначена одному активному участнику в каждый момент. Если consumers больше partitions, часть участников не получает работу.

[Rebalance](../GLOSSARY.md#term-rebalance) меняет назначения при изменении группы. Незавершённая работа и [commit](../GLOSSARY.md#term-commit) offsets должны учитывать отзыв partition.

Отдельные группы читают один topic независимо и имеют собственные позиции.

## Commit offset

Committed offset обозначает следующую позицию чтения группы. Если обработаны 100 и 101, следующая позиция может быть 102.

Commit до эффекта допускает потерю обработки, после эффекта — повтор. Для БД используются [inbox](../GLOSSARY.md#term-inbox) и атомарность marker + effect.

Параллельное завершение 102 не позволяет забыть ещё не завершённый 101. [Ручной commit на Go](../../go/kafka.md).

## Гарантии доставки

At-most-once допускает потерю, at-least-once допускает повторы, exactly-once имеет конкретную границу.

Transactions Kafka могут объединить records и offsets внутри Kafka. Внешняя БД и [HTTP](../GLOSSARY.md#term-http) не входят в них автоматически. [Подробный разбор](delivery-guarantees.md).

## Retention и compaction

Retention удаляет историю по политике времени/размера. Consumers должны успевать читать до её истечения.

Compaction сохраняет актуальные значения по ключам с собственными правилами очистки и [tombstones](../GLOSSARY.md#term-tombstone). Она не мгновенная дедупликация всех одинаковых бизнес-сообщений.

## Выбор брокера сообщений

| Требование | Часто подходящий вариант |
|---|---|
| Durable [replay](../GLOSSARY.md#term-replay), независимые группы, потоковая обработка | Kafka |
| Work queue, routing по [exchanges](../GLOSSARY.md#term-exchange), [delivery](../GLOSSARY.md#term-delivery) [ACK](../GLOSSARY.md#term-ack-nack) и задачи | RabbitMQ queues |
| Повторное чтение с иными требованиями | Сравнить Kafka и RabbitMQ Streams в конкретной конфигурации |

Решение определяется retention, порядком, routing, [latency](../GLOSSARY.md#term-latency), [throughput](../GLOSSARY.md#term-throughput) и опытом эксплуатации. Ни один продукт не выигрывает по всем критериям автоматически.

## Эксплуатация

Контролируются lag и возраст обработки, under-replicated partitions, ISR changes, ошибки producer, storage и перекос ключей. Большое число partitions увеличивает parallelism, но также metadata, recovery и coordination overhead.

[Дедупликация и порядок](deduplication-ordering.md) · [Outbox](outbox-inbox.md) · [Retry и DLQ](delivery-guarantees.md)

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](rabbitmq.md)**<br>RabbitMQ | [Брокеры и события](../../TOPICS.md#брокеры-и-события) | **[Далее →](delivery-guarantees.md)**<br>Гарантии доставки и обработки |

<!-- section-nav:end -->
