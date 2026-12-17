# Гарантии доставки и обработки

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

Сообщение проходит несколько границ: изменение БД, публикация, принятие брокером, выдача [consumer](../GLOSSARY.md#term-consumer), фиксация результата и подтверждение обработки. Гарантия одной границы не переносится автоматически на остальные.

## At-most-once

**Не более одного раза** в выбранной границе: система избегает повторной попытки, допуская потерю обработки.

Consumer подтверждает получение до изменения БД. Падение после [ACK](../GLOSSARY.md#term-ack-nack) оставит сообщение подтверждённым, хотя бизнес-эффект не выполнен. Такая модель может подходить допускающей потери телеметрии.

## At-least-once

**Как минимум один раз при оговорённых условиях доставки:** неподтверждённая работа повторяется, поэтому consumer допускает дубли.

Последовательность: обработка → [commit](../GLOSSARY.md#term-commit) результата → ACK/commit [offset](../GLOSSARY.md#term-offset). Сбой после commit до подтверждения повторит [delivery](../GLOSSARY.md#term-delivery).

Сохранность источника, [retention](../GLOSSARY.md#term-retention), доступность [брокера](../GLOSSARY.md#term-broker) и политика окончательного удаления ограничивают гарантию. Бесконечное хранение и доставка при любом отказе из этого названия не следуют.

## Exactly-once

**Один наблюдаемый эффект внутри указанной границы.**

Kafka transactions могут объединить output records и offsets в Kafka. [Транзакция](../GLOSSARY.md#term-transaction) БД может объединить [inbox](../GLOSSARY.md#term-inbox) и бизнес-изменение. Произвольный внешний [HTTP](../GLOSSARY.md#term-http)-платёж не включается в эти границы автоматически.

Повтор доставки и повтор бизнес-эффекта различаются. Повторяемая доставка часто сочетается с дедупликацией эффекта.

## ACK

**Acknowledgement** — положительное подтверждение. В RabbitMQ consumer ACK относится к delivery в определённом channel. [Publisher confirm](../GLOSSARY.md#term-publisher-confirm) относится к принятию публикации брокером. Эти подтверждения независимы. [RabbitMQ confirms](https://www.rabbitmq.com/docs/confirms).

В Kafka [producer](../GLOSSARY.md#term-producer) acks описывает подтверждение записи, а consumer commit offset — сохранённую позицию группы. Это не один механизм.

## NACK и reject

**Negative acknowledgement** сообщает, что delivery не обработан. В RabbitMQ NACK/reject могут привести к [requeue](../GLOSSARY.md#term-requeue), dead-lettering или удалению — по методу, флагам и настройкам очереди.

Requeue=true не означает задержанный [retry](../GLOSSARY.md#term-retry). Сообщение может быть немедленно выдано снова и создать горячий цикл. Поведение delivery limits зависит от типа очереди и версии.

## Retry

Повтор применяется к подходящей временной ошибке, например недоступности БД. Используются лимит попыток, общий [deadline](../GLOSSARY.md#term-timeout), [backoff](../GLOSSARY.md#term-backoff) и [jitter](../GLOSSARY.md#term-jitter).

Постоянная ошибка схемы не исправляется бесконечным повтором. После неопределённого внешнего charge повтор выполняется с тем же provider [idempotency](../GLOSSARY.md#term-idempotency) key и сверкой результата.

## DLQ — Dead Letter Queue

[DLQ](../GLOSSARY.md#term-dlq) хранит сообщения, которые не прошли обычную обработку по заданной политике. Нужны причина, число попыток, возраст и процесс восстановления.

Попадание в DLQ не означает успешного бизнес-эффекта. Ручной [replay](../GLOSSARY.md#term-replay) сохраняет event_id и учитывает совместимость схемы. Сохранность dead-lettering тоже зависит от выбранного механизма брокера.

## Kafka и offset

Commit до эффекта допускает пропуск обработки; commit после — повтор. Consume-transform-produce может использовать Kafka transactions для атомарности records/offsets внутри Kafka. [Kafka design](https://kafka.apache.org/44/design/design/).

Idempotent producer защищает от определённых дублей отправки. Два самостоятельных бизнес-запроса всё ещё могут создать два record.

## Окна сбоя

| Момент | Риск | Механизм |
|---|---|---|
| БД изменилась, publish ещё не выполнен | Потеря события | [Outbox](../GLOSSARY.md#term-outbox) |
| Publish выполнен, confirm потерян | Повторная отправка | Стабильный event_id |
| Consumer ещё не зафиксировал БД | Потеря эффекта при раннем ACK | ACK после commit |
| БД зафиксирована, ACK потерян | Второй эффект | Inbox в той же транзакции |
| Charge выполнен, ответ потерян | Неизвестный результат | Provider key и [reconciliation](../GLOSSARY.md#term-reconciliation) |
| Истёк retention | Истории больше нет | Контроль lag и восстановление |

## Алгоритм consumer

~~~text
получить событие
проверить контракт
BEGIN
    вставить consumer_name + event_id в inbox
    для нового события выполнить бизнес-изменение
COMMIT
ACK / commit обработанной позиции
~~~

Алгоритм иллюстрирует границу. Запись marker отдельно от эффекта допускает потерю обработки. [Go-пример](../../go/idempotency.md).

Смежные темы: [дедупликация и порядок](deduplication-ordering.md), [Outbox и Inbox](outbox-inbox.md), [Kafka](kafka.md), [RabbitMQ](rabbitmq.md).

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](kafka.md)**<br>Kafka: журнал, partitions и brokers | [Брокеры и события](../../TOPICS.md#брокеры-и-события) | **[Далее →](deduplication-ordering.md)**<br>Дедупликация и порядок сообщений |

<!-- section-nav:end -->
