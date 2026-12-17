# Транзакции, ACID и изоляция

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

**[Транзакция](../GLOSSARY.md#term-transaction)** объединяет операции с данными в одну единицу фиксации. [COMMIT](../GLOSSARY.md#term-commit) подтверждает результат, [ROLLBACK](../GLOSSARY.md#term-rollback) отменяет незавершённые изменения в пределах транзакционных возможностей [СУБД](../GLOSSARY.md#term-dbms).

Autocommit обычно делает отдельную SQL-команду отдельной транзакцией. Для нескольких связанных изменений нужна явная граница.

## ACID

| Буква | Название | Объяснение | Пример |
|---|---|---|---|
| A | Atomicity — атомарность | Связанные изменения фиксируются вместе или откатываются | Списание и зачисление перевода |
| C | Consistency — согласованность | Успешная транзакция сохраняет заданные ограничения и [инварианты](../GLOSSARY.md#term-invariant) | Неотрицательный баланс, существующий получатель |
| I | Isolation — изоляция | Определяет допустимое влияние конкурентных транзакций | Два запроса не должны использовать один остаток |
| D | Durability — долговечность | Зафиксированный результат сохраняется в рамках гарантий хранения и конфигурации | Commit переживает предусмотренный класс сбоя |

Consistency не означает, что БД сама знает все бизнес-правила. Их задают [constraints](../GLOSSARY.md#term-constraint) и корректная логика приложения. Isolation не означает, что любые параллельные сценарии автоматически безопасны.

Durability зависит от журналирования, [fsync](../GLOSSARY.md#term-fsync)/flush, storage и правил подтверждения репликации. Отключение нужных гарантий ради скорости меняет возможную потерю данных.

## Перевод между счетами

Самостоятельный пример PostgreSQL для отдельной учебной БД:

~~~sql
CREATE TABLE accounts (
    id bigint PRIMARY KEY,
    balance_cents bigint NOT NULL CHECK (balance_cents >= 0)
);

INSERT INTO accounts VALUES (1, 1000), (2, 500);

CREATE FUNCTION transfer_money(
    p_from bigint,
    p_to bigint,
    p_amount bigint
) RETURNS void
LANGUAGE plpgsql
AS $$
BEGIN
    IF p_amount <= 0 OR p_from = p_to THEN
        RAISE EXCEPTION 'Invalid transfer';
    END IF;

    PERFORM id
    FROM accounts
    WHERE id IN (p_from, p_to)
    ORDER BY id
    FOR UPDATE;

    UPDATE accounts
    SET balance_cents = balance_cents - p_amount
    WHERE id = p_from AND balance_cents >= p_amount;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Source missing or insufficient funds';
    END IF;

    UPDATE accounts
    SET balance_cents = balance_cents + p_amount
    WHERE id = p_to;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Destination missing';
    END IF;
END;
$$;

BEGIN;
SELECT transfer_money(1, 2, 100);
COMMIT;

SELECT * FROM accounts ORDER BY id;
~~~

Ожидаемый результат: 900 и 600. Если получатель отсутствует или денег недостаточно, исключение не позволяет зафиксировать частичный перевод.

Одинаковый порядок блокировки счетов уменьшает риск [deadlock](../GLOSSARY.md#term-deadlock). Повтор одного запроса всё ещё способен выполнить ещё один перевод: [идемпотентность](../GLOSSARY.md#term-idempotency) бизнес-операции требует отдельного ключа.

## Аномалии конкурентного выполнения

| Аномалия | Механизм |
|---|---|
| Dirty read | Чтение незакоммиченных изменений другой транзакции |
| Non-[repeatable read](../GLOSSARY.md#term-repeatable-read) | Повторное чтение той же строки даёт другое значение |
| Phantom read | Повторный запрос по условию получает другой набор строк |
| [Lost update](../GLOSSARY.md#term-lost-update) | Запись вычисленного по старому значению результата затирает чужое изменение |
| [Write skew](../GLOSSARY.md#term-write-skew) | Транзакции меняют разные строки, совместно нарушая общий инвариант |

Пример write skew: два врача видят двух дежурных и каждый снимает своё дежурство. Они обновляют разные строки, но в итоге не остаётся ни одного дежурного.

## Уровни изоляции

| Уровень | Общая идея |
|---|---|
| READ UNCOMMITTED | Может допускать чтение незавершённых изменений по стандартной модели |
| [READ COMMITTED](../GLOSSARY.md#term-read-committed) | Чтение подтверждённых данных; последовательные команды могут видеть разные [snapshots](../GLOSSARY.md#term-snapshot) |
| REPEATABLE READ | Стабильность повторных чтений в рамках реализации СУБД |
| [SERIALIZABLE](../GLOSSARY.md#term-serializable) | Успешные транзакции дают результат, эквивалентный некоторому последовательному выполнению |

Реализации различаются. PostgreSQL выполняет READ UNCOMMITTED как READ COMMITTED; PostgreSQL REPEATABLE READ предотвращает phantom reads, но не все serialization anomalies. InnoDB сочетает snapshot reads и locking reads с другими правилами. [PostgreSQL isolation](https://www.postgresql.org/docs/16/transaction-iso.html), [InnoDB isolation](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html).

SERIALIZABLE может отменить конфликтующую транзакцию. Приложение повторяет всю транзакцию с нового snapshot и ограничивает число попыток. Побочные эффекты, выполненные во время неудачной попытки вне БД, сами не отменяются.

## Защита от lost update

Опасный сценарий: прочитать остаток 10, вычислить 9 в приложении и записать 9. Два запроса могут оба записать 9 вместо ожидаемого 8.

Атомарная команда:

~~~sql
UPDATE inventory
SET available = available - 1
WHERE product_id = 42 AND available >= 1
RETURNING available;
~~~

Используется [таблица inventory](postgresql.md). Приложение проверяет наличие возвращённой строки. Для нескольких зависимых строк могут потребоваться дополнительные [locks](../GLOSSARY.md#term-lock) или другая изоляция.

## Savepoint

~~~sql
BEGIN;
SAVEPOINT before_optional_step;
-- Optional database operations.
ROLLBACK TO SAVEPOINT before_optional_step;
COMMIT;
~~~

Savepoint откатывает часть работы, а не создаёт независимо зафиксированную вложенную транзакцию. Внешний ROLLBACK отменит и успешно завершённые внутренние участки.

## Граница внешнего эффекта

SQL-транзакция не включает произвольный [HTTP](../GLOSSARY.md#term-http)-запрос, email и публикацию в [брокер](../GLOSSARY.md#term-broker). Сбой между commit и publish решает [outbox](../messaging/outbox-inbox.md), а внешний платёж требует ключа идемпотентности и сверки состояния с провайдером.

Долгий сетевой вызов внутри открытой транзакции удерживает соединение и потенциальные locks, увеличивая конкуренцию и время восстановления.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](query-plans.md)**<br>EXPLAIN и EXPLAIN ANALYZE | [Базы данных](../../TOPICS.md#базы-данных) | **[Далее →](mvcc.md)**<br>MVCC и версии строк |

<!-- section-nav:end -->
