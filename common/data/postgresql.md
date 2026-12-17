# PostgreSQL

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

**PostgreSQL** — реляционная [СУБД](../GLOSSARY.md#term-dbms) с транзакциями, [MVCC](../GLOSSARY.md#term-mvcc) и расширяемыми типами/индексами. Локальные гарантии данных и распределённая топология рассматриваются отдельно.

[ACID и уровни изоляции](transactions.md) · [MVCC](mvcc.md) · [VACUUM](vacuum.md) · [Deadlock и locks](locks.md) · [Репликация](replication.md) · [CAP](../architecture/distributed-systems.md)

## MVCC и VACUUM

Чтение видит подходящие версии строк. UPDATE/DELETE оставляют версии, которые можно убрать после исчезновения нуждающихся в них [snapshot](../GLOSSARY.md#term-snapshot). Долгие [транзакции](../GLOSSARY.md#term-transaction) мешают очистке. Обычный VACUUM делает место доступным для повторного использования и помогает обслуживанию; не обещай, что файл на диске сразу уменьшится.

## Уровни изоляции PostgreSQL

По умолчанию — [READ COMMITTED](../GLOSSARY.md#term-read-committed): snapshot меняется между командами. [REPEATABLE READ](../GLOSSARY.md#term-repeatable-read) использует стабильный snapshot, но допускает некоторые аномалии сериализации. [SERIALIZABLE](../GLOSSARY.md#term-serializable) обнаруживает опасные зависимости и может отменить транзакцию. Приложение должно уметь повторить всю транзакцию. [Isolation, PostgreSQL 16](https://www.postgresql.org/docs/16/transaction-iso.html).

## Чтение EXPLAIN ANALYZE

Расхождение estimated/actual rows, loops, способ join, сортировки с выходом на диск и buffers. Стоимость [planner](../GLOSSARY.md#term-planner) — не миллисекунды. ANALYZE реально исполняет запрос; для изменяющего SQL это существенный побочный эффект. Измеряй на контролируемых данных.

## B-tree, GIN и BRIN

[B-tree](../GLOSSARY.md#term-btree) подходит для многих равенств, диапазонов и сортировок. [GIN](../GLOSSARY.md#term-gin) — для поддерживаемых операторов составных значений, например [JSONB](../GLOSSARY.md#term-jsonb)/массивов. [BRIN](../GLOSSARY.md#term-brin) хранит сводки блоков и полезен при корреляции значения с физическим расположением. Выбор зависит от операторов и распределения данных.

## Составные индексы и ведущие столбцы

Ограничения по первым ключам обычно сильнее уменьшают область B-tree scan. Другие условия тоже могут использоваться, но эффективность зависит от запроса, статистики и версии, включая доступные оптимизации skip scan. Не утверждай «никогда не используется»; проверяй план. [Multicolumn indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html).

## Код: резервирование без отрицательного остатка

Учебный пример для отдельной PostgreSQL-БД.

~~~sql
CREATE TABLE inventory (
    product_id bigint PRIMARY KEY,
    available integer NOT NULL CHECK (available >= 0)
);
INSERT INTO inventory VALUES (42, 1);

BEGIN;
UPDATE inventory
SET available = available - 1
WHERE product_id = 42 AND available >= 1
RETURNING product_id, available;
COMMIT;
~~~

Две конкурентные операции в READ COMMITTED не смогут обе вычесть последнюю единицу: одна получит строку, другая — ноль строк после проверки актуального условия. Приложение обязано проверить результат. Повтор одного бизнес-запроса всё ещё требует [idempotency](../GLOSSARY.md#term-idempotency) key.

## Код: частичный покрывающий индекс

Используй таблицу orders из [SQL](sql.md).

~~~sql
CREATE INDEX orders_paid_owner_idx
    ON orders (user_id, created_at DESC, id DESC)
    INCLUDE (total_cents)
    WHERE status = 'paid';

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at, total_cents
FROM orders
WHERE user_id = 1 AND status = 'paid'
ORDER BY created_at DESC, id DESC
LIMIT 20;
~~~

[Index-only scan](../GLOSSARY.md#term-index-only) зависит и от [visibility map](../GLOSSARY.md#term-visibility-map); INCLUDE не гарантирует отсутствие обращений к [heap](../GLOSSARY.md#term-heap-postgresql). Предикат запроса должен позволять planner доказать применимость [partial index](../GLOSSARY.md#term-partial-index). На четырёх строках seq scan ожидаем и нормален.

## Диагностика

~~~sql
SELECT pid, state, now() - xact_start AS transaction_age,
       wait_event_type, wait_event, pg_blocking_pids(pid) AS blockers
FROM pg_stat_activity
WHERE datname = current_database()
ORDER BY xact_start NULLS LAST;
~~~

Видимость сведений о чужих сессиях зависит от прав. `idle in transaction` может удерживать snapshot и блокировки.

## Конкурентная запись и дедлоки

Конкурентное резервирование проверяет фактическое число изменённых строк. Единый порядок захвата нескольких строк снижает риск [дедлока](../GLOSSARY.md#term-deadlock). При deadlock или serialization failure повторяется вся транзакция с ограничением попыток, без повторного незащищённого внешнего эффекта.

**Типичная ошибка:** создавать `CREATE INDEX CONCURRENTLY` внутри обычной migration-транзакции. Также учитывай неудачное построение и оставшийся invalid index.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](replication.md)**<br>Репликация и отказоустойчивость БД | [Базы данных](../../TOPICS.md#базы-данных) | **[Далее →](mysql.md)**<br>MySQL / InnoDB |

<!-- section-nav:end -->
