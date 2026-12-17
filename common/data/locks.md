# Блокировки и конкурентные изменения

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

**Блокировка** координирует доступ к ресурсу. Конфликтующая операция ждёт освобождения, получает ошибку сразу или пропускает занятый ресурс — в зависимости от выбранного механизма.

Блокировки защищают данные только при правильно выбранных границах. [Lock](../GLOSSARY.md#term-lock) существующей строки не защищает автоматически условие отсутствия другой строки.

## Основные виды

| Вид | Назначение |
|---|---|
| [Row lock](../GLOSSARY.md#term-row-lock) | Координация изменений конкретных строк |
| Table / [metadata](../GLOSSARY.md#term-metadata) lock | Защита структуры и совместимости операций над таблицей |
| Gap / [next-key lock](../GLOSSARY.md#term-gap-lock) | В InnoDB — координация диапазонов ключей и промежутков |
| [Advisory lock](../GLOSSARY.md#term-advisory-lock) | Прикладная договорённость об общем ключе ресурса |
| Внутренние locks/latches | Кратковременная защита структур [СУБД](../GLOSSARY.md#term-dbms) |

Обычный SELECT при [MVCC](../GLOSSARY.md#term-mvcc) часто не ждёт row lock от UPDATE, но может ждать несовместимый [DDL](../GLOSSARY.md#term-ddl). SELECT FOR UPDATE намеренно участвует в блокировке строк. [PostgreSQL locking](https://www.postgresql.org/docs/16/explicit-locking.html).

## Pessimistic locking

Ресурс блокируется до принятия решения. Внутри [транзакции](../GLOSSARY.md#term-transaction) читается актуальное состояние, выполняется проверка и изменение.

Пример PostgreSQL по [таблице inventory](postgresql.md):

~~~sql
BEGIN;
SET LOCAL lock_timeout = '500ms';

SELECT product_id, available
FROM inventory
WHERE product_id = 42
FOR UPDATE;

UPDATE inventory
SET available = available - 1
WHERE product_id = 42 AND available >= 1
RETURNING available;

COMMIT;
~~~

Приложение проверяет результат UPDATE и при отказе не выполняет зависимые действия. Для единственного такого UPDATE отдельный SELECT FOR UPDATE часто избыточен: сама атомарная команда уже координирует запись.

[Pessimistic locking](../GLOSSARY.md#term-pessimistic-lock) подходит, когда решение зависит от нескольких значений под защищённой границей. Длительное удержание lock снижает конкурентность.

## Optimistic locking

Приложение читает данные с версией. При записи указывает ожидаемую версию; отсутствие изменённой строки означает конфликт.

Самостоятельная схема PostgreSQL:

~~~sql
CREATE TABLE documents (
    id bigint PRIMARY KEY,
    body text NOT NULL,
    version bigint NOT NULL DEFAULT 1
);
INSERT INTO documents VALUES (1, 'initial', 1);

UPDATE documents
SET body = 'updated', version = version + 1
WHERE id = 1 AND version = 1
RETURNING version;
~~~

Первый запрос возвращает 2, повтор с version=1 — ноль строк. Клиент перечитывает данные или получает конфликт. Такой подход не означает отсутствие внутренних row locks у UPDATE.

Он полезен при редких конфликтах и когда долгое редактирование не должно удерживать транзакцию.

## NOWAIT и SKIP LOCKED

NOWAIT возвращает ошибку, если требуемый row lock недоступен. SKIP LOCKED пропускает занятые строки:

~~~sql
BEGIN;
SELECT product_id
FROM inventory
ORDER BY product_id
LIMIT 1
FOR UPDATE SKIP LOCKED;
ROLLBACK;
~~~

SKIP LOCKED подходит для выдачи независимых заданий нескольким [workers](../GLOSSARY.md#term-worker). Он не даёт полного согласованного снимка доступной работы и не обеспечивает строгую справедливость/FIFO.

После [commit](../GLOSSARY.md#term-commit) нужен отдельный протокол аренды задания. Row lock закончился — он уже не доказывает владение долгой внешней обработкой.

## Deadlock

**[Deadlock](../GLOSSARY.md#term-deadlock)** — цикл ожидания: A удерживает ресурс 1 и ждёт 2, B удерживает 2 и ждёт 1. СУБД обнаруживает цикл и отменяет одну из транзакций.

Предотвращению помогают единый порядок захвата ресурсов, короткие транзакции и подходящие [индексы](../GLOSSARY.md#term-index). Ограниченный повтор всей отменённой транзакции всё равно нужен для ожидаемых конкурентных отказов.

[Timeout](../GLOSSARY.md#term-timeout) ожидания не доказывает deadlock: возможна просто долгая транзакция без цикла.

## Отсутствующая строка

SELECT FOR UPDATE по несуществующему заказу в PostgreSQL не создаёт row lock на «будущую строку». Для [инварианта](../GLOSSARY.md#term-invariant) уникальности нужен UNIQUE; для общей бизнес-границы может понадобиться lock родительской строки или advisory lock.

Проверка SELECT, затем INSERT без [constraint](../GLOSSARY.md#term-constraint) допускает гонку двух клиентов.

## Gap и next-key locks InnoDB

Next-key сочетает блокировку записи индекса и промежутка рядом с ней. Это позволяет координировать диапазоны и может задерживать INSERT значений, которых ещё нет в таблице.

Набор locks зависит от isolation level, индекса, равенства по уникальному ключу и диапазона поиска. Широкое чтение из-за неподходящего индекса может расширить конкуренцию. [InnoDB locking](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html).

## Advisory lock

Транзакционный advisory lock PostgreSQL:

~~~sql
BEGIN;
SELECT pg_advisory_xact_lock(42);
-- Operations coordinated by the application key 42.
COMMIT;
~~~

Другие операции защищены только если соблюдают ту же договорённость. Advisory lock не заменяет UNIQUE/CHECK и не ограничивает произвольный SQL автоматически.

Transaction-level lock освобождается с транзакцией. Session-level lock живёт по другим правилам и требует особой осторожности при connection pooling.

## Диагностика

~~~sql
SELECT pid, state, wait_event_type, wait_event,
       pg_blocking_pids(pid) AS blocked_by,
       now() - xact_start AS transaction_age
FROM pg_stat_activity
WHERE datname = current_database();
~~~

Сначала находится блокирующая сессия и её незавершённая работа. Безусловное завершение ожидающих запросов может скрыть причину и создать повторную нагрузку.

Смежные темы: [ACID и изоляция](transactions.md), [MVCC](mvcc.md), [очередь задач MySQL](mysql.md).

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](mvcc.md)**<br>MVCC и версии строк | [Базы данных](../../TOPICS.md#базы-данных) | **[Далее →](vacuum.md)**<br>VACUUM и autovacuum PostgreSQL |

<!-- section-nav:end -->
