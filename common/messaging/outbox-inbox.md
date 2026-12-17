# Transactional Outbox и Inbox

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

**Outbox** сохраняет намерение отправить событие в одной локальной транзакции с бизнес-изменением. **Inbox** связывает регистрацию входного события и эффект consumer.

Между ними доставка может повторяться.

## Dual write

~~~text
UPDATE order -> COMMIT
publish order.paid
~~~

Падение между шагами теряет событие. Обратный порядок может отправить факт, изменение которого затем откатится.

## Локальная атомарность

~~~text
BEGIN
    изменить заказ
    вставить событие в outbox
COMMIT

publisher:
    получить незавершённую запись
    отправить с подтверждением
    отметить результат
~~~

[Laravel-пример](../../php/laravel.md) показывает локальную часть. Схемы статей независимы и могут иметь разные учебные имена колонок.

## Схема PostgreSQL

~~~sql
CREATE TABLE outbox_events (
    event_id uuid PRIMARY KEY,
    aggregate_id bigint NOT NULL,
    aggregate_version bigint NOT NULL,
    event_type text NOT NULL,
    payload jsonb NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now(),
    published_at timestamptz NULL,
    lease_token uuid NULL,
    lease_until timestamptz NULL,
    attempts integer NOT NULL DEFAULT 0
);

CREATE INDEX outbox_pending_idx
    ON outbox_events (created_at, event_id)
    WHERE published_at IS NULL;
~~~

Business scenario вставляет стабильный event_id до commit. Publisher не изобретает новый ID при каждой отправке.

## Claim с арендой

~~~sql
BEGIN;
WITH batch AS (
    SELECT event_id
    FROM outbox_events
    WHERE published_at IS NULL
      AND (lease_until IS NULL OR lease_until < now())
    ORDER BY created_at, event_id
    LIMIT 100
    FOR UPDATE SKIP LOCKED
)
UPDATE outbox_events AS e
SET lease_token = gen_random_uuid(),
    lease_until = now() + interval '30 seconds',
    attempts = attempts + 1
FROM batch
WHERE e.event_id = batch.event_id
RETURNING e.*;
COMMIT;
~~~

Publisher сохраняет возвращённые tokens. Сеть выполняется после commit, чтобы не удерживать row locks. Batch и аренда выбираются по времени отправки и capacity.

## Завершение

После подтверждённой отправки:

~~~sql
UPDATE outbox_events
SET published_at = now(), lease_until = NULL, lease_token = NULL
WHERE event_id = '0998a801-fc59-44ab-b824-8a11cc17a48f'
  AND lease_token = 'f7f39a92-e8a9-49e1-ab0c-6566fd031f67'
  AND published_at IS NULL;
~~~

UUID иллюстративные; приложение передаёт фактические параметры. Ноль изменённых строк означает отсутствие подтверждённого права завершить этот claim.

Lease token не запрещает старому publisher отправить после истечения аренды. Дубли всё равно возможны.

## Сбой после отправки

Падение после confirm до published_at повторит отправку. Consumer узнаёт повтор по event_id. Отметка до publish создала бы окно потери.

## Inbox

Consumer фиксирует уникальный ключ и эффект одной транзакцией. Ошибка откатывает оба изменения. ACK выполняется после commit.

Падение до ACK повторит delivery, но marker не даст второй раз изменить данные. [Go-пример](../../go/idempotency.md).

## Порядок публикации

ORDER BY при claim не гарантирует порядок publish нескольких workers. Два события одного aggregate могут уйти в обратной последовательности.

Нужны координация по aggregate, последовательная публикация группы или версия и восстановление на consumer. SKIP LOCKED сам этого не решает.

## Polling и CDC

Polling читает и координирует outbox в приложении. CDC получает подтверждённые изменения через журнал СУБД и добавляет connector, позиции чтения и политику удержания журнала.

Оба варианта требуют наблюдаемости, replay и совместимости контрактов.

## Контроль эксплуатации

Измеряются возраст старейшей записи, скорость отправки, ошибки и просроченные leases. Очистка учитывает аудит и восстановление. Большое число попыток не является разрешением молча удалить финансовый факт.

Outbox обеспечивает доставку намерения, а [Saga](../architecture/saga.md) координирует несколько бизнес-шагов.
