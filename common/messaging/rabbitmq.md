# RabbitMQ

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

**RabbitMQ** — брокер сообщений. Producer публикует данные, exchange маршрутизирует их в queues, consumers получают delivery. Очередь отделяет lifecycle отправителя от обработки и позволяет распределить задания.

[Гарантии, ACK/NACK, Retry и DLQ](delivery-guarantees.md) · [Дедупликация и порядок](deduplication-ordering.md) · [Outbox/Inbox](outbox-inbox.md)

## Exchange, queue и binding

Publisher отправляет сообщение в exchange; bindings определяют очереди назначения. Direct сопоставляет routing key, topic поддерживает шаблоны, fanout рассылает во все связанные очереди. Несколько consumers одной очереди разделяют работу; отдельная очередь на подписчика даёт независимую доставку.

## Publisher confirms и consumer acknowledgements

Publisher confirm подтверждает ответственность брокера за публикацию по правилам выбранного типа очереди; ack сообщает об обработке delivery consumer. Confirm не доказывает выполнение бизнес-действия. Unroutable-публикация тоже может получить confirm: для контроля маршрутизации нужны mandatory/returns. [Confirms](https://www.rabbitmq.com/docs/confirms).

## Durability и quorum queues

Это части настройки сохранности. Нужны подтверждения публикации, корректная маршрутизация и подходящая репликация. Quorum queue использует Raft и требует большинства; потеря большинства влияет на доступность. Не обещай абсолютной сохранности при любой потере узлов. [Quorum queues](https://www.rabbitmq.com/docs/quorum-queues).

## Повтор после commit до ack

Возможна повторная доставка. Бизнес-эффект и запись event_id в inbox фиксируются одной транзакцией. Повторный event_id пропускает эффект; затем delivery подтверждается. Для внешнего платежа дополнительно нужен ключ идемпотентности провайдера.

## Prefetch и политика повторов

Prefetch ограничивает неподтверждённые delivery, а не поток всей системы. Сравни throughput, память и справедливость распределения. Немедленный requeue при постоянной ошибке создаёт горячий цикл. Разделяй временные/постоянные ошибки, ограничивай попытки и используй задержку с jitter и контролируемую DLQ.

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

Внутри одной транзакции сделай `INSERT ... ON CONFLICT DO NOTHING RETURNING event_id`. Только если строка возвращена — меняй бизнес-данные. Если эффект падает, rollback должен убрать и event_id. При пустом RETURNING сообщение уже обработано этим consumer.

## Сценарии отказа

Падение после commit БД до ack приводит к повторной доставке. Unroutable publish проверяется через returns, poison message — через ограничение повторов и DLQ. Недоступный DLX требует отдельной проверки гарантий dead-lettering выбранного типа очереди и конфигурации.

**Типичная ошибка:** считать, что durable + ack обеспечивают exactly-once для внешнего API.
