# MySQL / InnoDB

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

**MySQL** — реляционная [СУБД](../GLOSSARY.md#term-dbms). **InnoDB** — её транзакционный storage engine; его устройство [индексов](../GLOSSARY.md#term-index), [undo](../GLOSSARY.md#term-undo) и блокировок важно отличать от других engines и PostgreSQL.

[Индексы](indexes.md) · [EXPLAIN](query-plans.md) · [ACID](transactions.md) · [MVCC](mvcc.md) · [Блокировки](locks.md)

## Clustered index в InnoDB

В InnoDB данные строки организованы по clustered index, обычно [PRIMARY KEY](../GLOSSARY.md#term-primary-key). Вторичные индексы содержат значение PK для поиска строки. Широкий PK увеличивает и вторичные индексы; случайные вставки влияют на локальность. Выбор [UUID](../GLOSSARY.md#term-uuid)/числа зависит также от распределённой генерации и требований безопасности.

## Уровень изоляции InnoDB

Для InnoDB — [REPEATABLE READ](../GLOSSARY.md#term-repeatable-read). Обычные consistent SELECT используют [snapshot](../GLOSSARY.md#term-snapshot); locking read и изменения работают иначе. Диапазонные блокировки могут включать gaps/next-key [locks](../GLOSSARY.md#term-lock). Поэтому одинаковое название isolation level не делает MySQL и PostgreSQL одинаковыми. [InnoDB isolation](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html).

## Gap locks и next-key locks

Причиной могут быть gap/next-key locks конкурентного locking read или изменения. Набор блокировок зависит от isolation level, индекса, условий и уникальности поиска. Воспроизведи точный запрос в двух сеансах; не объясняй все ожидания одной фразой «заблокирована таблица».

## Redo log и binlog

[Redo](../GLOSSARY.md#term-redo) нужен InnoDB для восстановления изменений после сбоя. [Binlog](../GLOSSARY.md#term-binlog) фиксирует события изменений на уровне сервера и используется, например, репликацией и восстановлением до момента времени. Реальные гарантии сохранности зависят от [flush](../GLOSSARY.md#term-fsync)/sync-настроек, storage и репликации.

## Online DDL и metadata locks

Даже поддерживаемая online/instant операция имеет ограничения и может ждать [metadata](../GLOSSARY.md#term-metadata) lock. Проверь конкретную версию, тип операции, длительные [транзакции](../GLOSSARY.md#term-transaction) и размер таблицы. «[DDL](../GLOSSARY.md#term-ddl) всегда можно откатить [rollback](../GLOSSARY.md#term-rollback)» тоже неверно для MySQL.

## Код: очередь задач с SKIP LOCKED

Самостоятельный пример, **MySQL 8.0+**, отдельная учебная БД.

~~~sql
CREATE TABLE tasks (
    id bigint unsigned NOT NULL AUTO_INCREMENT PRIMARY KEY,
    status varchar(20) NOT NULL,
    payload json NOT NULL,
    claimed_at datetime(6) NULL,
    INDEX tasks_claim_idx (status, id)
) ENGINE=InnoDB;

INSERT INTO tasks(status, payload) VALUES
    ('pending', '{"order_id": 42}'),
    ('pending', '{"order_id": 43}');

START TRANSACTION;
SELECT id, payload
FROM tasks
WHERE status = 'pending'
ORDER BY id
LIMIT 1
FOR UPDATE SKIP LOCKED;
~~~

Приложение сохраняет выбранный id; в этом наборе первый id равен 1:

~~~sql
UPDATE tasks
SET status = 'processing', claimed_at = UTC_TIMESTAMP(6)
WHERE id = 1 AND status = 'pending';
COMMIT;
~~~

SELECT и UPDATE должны идти в одной транзакции и на одном соединении. Если SELECT пустой, UPDATE не выполняется. Долгую обработку делай после [commit](../GLOSSARY.md#term-commit). Для восстановления зависших задач нужны [lease](../GLOSSARY.md#term-lease)/owner token, срок аренды и защита от завершения старым [worker](../GLOSSARY.md#term-worker) после повторной выдачи.

SKIP LOCKED помогает разделить задания между workers, но не даёт строгого FIFO.

## Код: проверка плана

~~~sql
EXPLAIN ANALYZE
SELECT id
FROM tasks
WHERE status = 'pending'
ORDER BY id
LIMIT 20;
~~~

EXPLAIN ANALYZE доступен начиная с MySQL 8.0.18 и реально исполняет поддерживаемый запрос. На учебных строках вывод не отражает production-нагрузку.

## Сбой worker и восстановление задания

Два workers с SKIP LOCKED могут забрать разные задания. Потеря соединения до commit освобождает блокировки и откатывает [claim](../GLOSSARY.md#term-claim). После commit задание уже processing: для повторной выдачи нужен срок аренды. Owner token или [fencing version](../GLOSSARY.md#term-fencing) мешает старому worker завершить задание после передачи новому.

**Типичная ошибка:** утверждать, что REPEATABLE READ одинаково работает для обычного SELECT и SELECT FOR UPDATE.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](postgresql.md)**<br>PostgreSQL | [Базы данных](../../TOPICS.md#базы-данных) | Конец раздела |

<!-- section-nav:end -->
