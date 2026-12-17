# RabbitMQ

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

**RabbitMQ** — [брокер](../GLOSSARY.md#term-broker) сообщений. [Producer](../GLOSSARY.md#term-producer) публикует данные, [exchange](../GLOSSARY.md#term-exchange) маршрутизирует их в queues, [consumers](../GLOSSARY.md#term-consumer) получают [delivery](../GLOSSARY.md#term-delivery). Очередь отделяет [lifecycle](../GLOSSARY.md#term-lifecycle) отправителя от обработки и позволяет распределить задания.

[Гарантии, ACK/NACK, Retry и DLQ](delivery-guarantees.md) · [Дедупликация и порядок](deduplication-ordering.md) · [Outbox/Inbox](outbox-inbox.md)

## Exchange, queue и binding

Publisher отправляет сообщение в exchange; [bindings](../GLOSSARY.md#term-binding) определяют очереди назначения. Direct сопоставляет [routing key](../GLOSSARY.md#term-routing-key), [topic](../GLOSSARY.md#term-topic) поддерживает шаблоны, fanout рассылает во все связанные очереди. Несколько consumers одной очереди разделяют работу; отдельная очередь на подписчика даёт независимую доставку.

## Publisher confirms и consumer acknowledgements

[Publisher confirm](../GLOSSARY.md#term-publisher-confirm) подтверждает ответственность брокера за публикацию по правилам выбранного типа очереди; [ack](../GLOSSARY.md#term-ack-nack) сообщает об обработке delivery consumer. Confirm не доказывает выполнение бизнес-действия. Unroutable-публикация тоже может получить confirm: для контроля маршрутизации нужны mandatory/returns. [Confirms](https://www.rabbitmq.com/docs/confirms).

## Durability и quorum queues

Это части настройки сохранности. Нужны подтверждения публикации, корректная маршрутизация и подходящая репликация. [Quorum queue](../GLOSSARY.md#term-quorum-queue) использует [Raft](../GLOSSARY.md#term-raft) и требует большинства; потеря большинства влияет на доступность. Не обещай абсолютной сохранности при любой потере узлов. [Quorum queues](https://www.rabbitmq.com/docs/quorum-queues).

## Повтор после commit до ack

Возможна повторная доставка. Бизнес-эффект и запись event_id в [inbox](../GLOSSARY.md#term-inbox) фиксируются одной транзакцией. Повторный event_id пропускает эффект; затем delivery подтверждается. Для внешнего платежа дополнительно нужен ключ [идемпотентности](../GLOSSARY.md#term-idempotency) провайдера.

## Prefetch и политика повторов

[Prefetch](../GLOSSARY.md#term-prefetch) ограничивает неподтверждённые delivery, а не поток всей системы. Сравни [throughput](../GLOSSARY.md#term-throughput), память и справедливость распределения. Немедленный [requeue](../GLOSSARY.md#term-requeue) при постоянной ошибке создаёт горячий цикл. Разделяй временные/постоянные ошибки, ограничивай попытки и используй задержку с [jitter](../GLOSSARY.md#term-jitter) и контролируемую [DLQ](../GLOSSARY.md#term-dlq).

## Пример кода

[RabbitMQ: consumer на Go](../../go/rabbitmq.md).

## Код: inbox в PostgreSQL

~~~sql
CREATE TABLE processed_events (
    consumer_name text NOT NULL,
    event_id uuid NOT NULL,
    processed_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (consumer_name, event_id)
);
~~~

Внутри одной [транзакции](../GLOSSARY.md#term-transaction) сделай `INSERT ... ON CONFLICT DO NOTHING RETURNING event_id`. Только если строка возвращена — меняй бизнес-данные. Если эффект падает, [rollback](../GLOSSARY.md#term-rollback) должен убрать и event_id. При пустом RETURNING сообщение уже обработано этим consumer.

## Сценарии отказа

Падение после [commit](../GLOSSARY.md#term-commit) БД до ack приводит к повторной доставке. Unroutable publish проверяется через returns, [poison message](../GLOSSARY.md#term-poison-message) — через ограничение повторов и DLQ. Недоступный [DLX](../GLOSSARY.md#term-dlx) требует отдельной проверки гарантий dead-lettering выбранного типа очереди и конфигурации.

**Типичная ошибка:** считать, что durable + ack обеспечивают exactly-once для внешнего [API](../GLOSSARY.md#term-api).

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| — | [Брокеры и события](../../TOPICS.md#брокеры-и-события) | **[Далее →](kafka.md)**<br>Kafka: журнал, partitions и brokers |

<!-- section-nav:end -->
