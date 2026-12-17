# Kafka: журнал, partitions и brokers

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

**Kafka** — распределённый журнал событий. Producer записывает records в topic; consumer читает их с позиции. История хранится по retention/compaction policy, а группы могут читать её независимо.

## Topic, partition, offset

Topic — логический поток. Partition — упорядоченная часть журнала. Offset — позиция record внутри partition.

Offset не является глобальным номером события для всех partitions. После compaction возможны пропуски позиций; разница offsets не всегда равна точному количеству полезных бизнес-задач.

## Broker

Broker — сервер Kafka, хранящий replicas partitions и обслуживающий запросы клиентов. На одном broker могут размещаться replicas многих topics.

Для partition выбирается лидер; followers воспроизводят журнал. Replication factor считает копии, а не partitions.

## Выбор broker клиентом

Producer получает metadata через bootstrap servers. Bootstrap address — вход для обнаружения кластера, а не обязательный посредник для каждого сообщения.

После выбора partition клиент знает её leader broker и направляет туда запись. При смене лидера обновляет metadata. Advertised addresses должны быть доступны клиенту из его сети.

Поэтому случайный TCP load balancer перед одним адресом не заменяет корректную Kafka metadata/network configuration.

## Key и выбор partition

Стабильный key часто направляет события одного aggregate в одну partition при выбранном partitioner. Конкретный алгоритм зависит от клиента и настроек.

Добавление partitions может изменить распределение ключей. Порядок связанных изменений при миграции требует отдельного анализа.

## Leader, ISR и controller

ISR — набор достаточно синхронизированных replicas по правилам Kafka. Лидерство и допустимые кандидаты управляются controller и механизмами конкретной версии/настроек.

В KRaft metadata управляется отдельным consensus-контуром. Его quorum и репликация данных каждой partition — разные задачи.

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

В обычной consumer group partition назначена одному активному участнику в каждый момент. Если consumers больше partitions, часть участников не получает работу.

Rebalance меняет назначения при изменении группы. Незавершённая работа и commit offsets должны учитывать отзыв partition.

Отдельные группы читают один topic независимо и имеют собственные позиции.

## Commit offset

Committed offset обозначает следующую позицию чтения группы. Если обработаны 100 и 101, следующая позиция может быть 102.

Commit до эффекта допускает потерю обработки, после эффекта — повтор. Для БД используются inbox и атомарность marker + effect.

Параллельное завершение 102 не позволяет забыть ещё не завершённый 101. [Ручной commit на Go](../../go/kafka.md).

## Гарантии доставки

At-most-once допускает потерю, at-least-once допускает повторы, exactly-once имеет конкретную границу.

Transactions Kafka могут объединить records и offsets внутри Kafka. Внешняя БД и HTTP не входят в них автоматически. [Подробный разбор](delivery-guarantees.md).

## Retention и compaction

Retention удаляет историю по политике времени/размера. Consumers должны успевать читать до её истечения.

Compaction сохраняет актуальные значения по ключам с собственными правилами очистки и tombstones. Она не мгновенная дедупликация всех одинаковых бизнес-сообщений.

## Выбор брокера сообщений

| Требование | Часто подходящий вариант |
|---|---|
| Durable replay, независимые группы, потоковая обработка | Kafka |
| Work queue, routing по exchanges, delivery ACK и задачи | RabbitMQ queues |
| Повторное чтение с иными требованиями | Сравнить Kafka и RabbitMQ Streams в конкретной конфигурации |

Решение определяется retention, порядком, routing, latency, throughput и опытом эксплуатации. Ни один продукт не выигрывает по всем критериям автоматически.

## Эксплуатация

Контролируются lag и возраст обработки, under-replicated partitions, ISR changes, ошибки producer, storage и перекос ключей. Большое число partitions увеличивает parallelism, но также metadata, recovery и coordination overhead.

[Дедупликация и порядок](deduplication-ordering.md) · [Outbox](outbox-inbox.md) · [Retry и DLQ](delivery-guarantees.md)
