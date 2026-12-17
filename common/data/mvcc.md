# MVCC и версии строк

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

**[MVCC](../GLOSSARY.md#term-mvcc) — Multi-Version Concurrency Control**, управление конкурентным доступом через версии данных. Читающая [транзакция](../GLOSSARY.md#term-transaction) получает подходящее представление данных, а не обязательно последнее физическое содержимое страницы.

[Snapshot](../GLOSSARY.md#term-snapshot) определяет, изменения каких транзакций доступны чтению. Он не означает полную копию БД в памяти.

## Видимость данных

Один клиент может продолжать видеть старое значение, пока другой уже зафиксировал новое. Это позволяет многим обычным чтениям работать параллельно с изменениями без ожидания [row lock](../GLOSSARY.md#term-row-lock).

Операции записи, [DDL](../GLOSSARY.md#term-ddl), проверки ограничений и locking reads всё равно могут блокировать друг друга. MVCC не является режимом «без блокировок». [PostgreSQL concurrency control](https://www.postgresql.org/docs/16/mvcc.html).

## Пример с двумя соединениями

Самостоятельная схема PostgreSQL:

~~~sql
CREATE TABLE mvcc_demo (
    id integer PRIMARY KEY,
    value integer NOT NULL
);
INSERT INTO mvcc_demo VALUES (1, 100);
~~~

Соединение A устанавливает [REPEATABLE READ](../GLOSSARY.md#term-repeatable-read) и выполняет первое чтение:

~~~sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT value FROM mvcc_demo WHERE id = 1;
~~~

Результат — 100. Транзакция остаётся открытой.

Соединение B изменяет значение и фиксирует транзакцию:

~~~sql
BEGIN;
UPDATE mvcc_demo SET value = 200 WHERE id = 1;
COMMIT;
~~~

После этого в соединении A:

~~~sql
SELECT value FROM mvcc_demo WHERE id = 1;
COMMIT;
SELECT value FROM mvcc_demo WHERE id = 1;
~~~

До [COMMIT](../GLOSSARY.md#term-commit) A продолжает видеть 100, после — видит 200. При [READ COMMITTED](../GLOSSARY.md#term-read-committed) повторный SELECT после commit B уже использовал бы новый snapshot и увидел 200.

## PostgreSQL: heap и VACUUM

UPDATE в PostgreSQL создаёт новую версию [tuple](../GLOSSARY.md#term-tuple); старую версию нельзя убрать, пока она нужна какому-либо допустимому читателю. После исчезновения такой необходимости VACUUM делает освободившееся место пригодным для повторного использования.

Обычный VACUUM обычно не возвращает весь освобождённый объём операционной системе. VACUUM FULL переписывает таблицу, требует сильной блокировки и дополнительных ресурсов. Это разные операции.

Autovacuum обслуживает таблицы автоматически. Долгий snapshot может мешать очистке даже при регулярно работающем autovacuum.

## InnoDB: undo и purge

InnoDB использует [undo information](../GLOSSARY.md#term-undo) для восстановления более старого представления строки. Read view определяет видимость для consistent read. [Purge](../GLOSSARY.md#term-purge) очищает историю, когда она больше не нужна.

Длительная транзакция может удерживать историю и увеличивать расходы на хранение и чтение. Внутреннее устройство отличается от PostgreSQL, поэтому термин MVCC не делает обслуживание [СУБД](../GLOSSARY.md#term-dbms) одинаковым.

## Snapshot не заменяет бизнес-инвариант

Две транзакции могут читать согласованные snapshots и затем изменить разные строки так, что общее бизнес-правило нарушится. Это [write skew](../GLOSSARY.md#term-write-skew).

Для защиты используются [constraints](../GLOSSARY.md#term-constraint), явная координация через [locks](../GLOSSARY.md#term-lock) или [SERIALIZABLE](../GLOSSARY.md#term-serializable) с обработкой отмены транзакции. Выбор зависит от того, какую именно зависимость между данными нужно защитить.

## Долгие транзакции

Типичные причины: незавершённый запрос в административной консоли, сетевой вызов внутри транзакции, длительный export и забытый COMMIT.

Диагностика PostgreSQL:

~~~sql
SELECT pid, state,
       now() - xact_start AS transaction_age,
       backend_xmin,
       wait_event_type, wait_event
FROM pg_stat_activity
WHERE datname = current_database()
  AND xact_start IS NOT NULL
ORDER BY xact_start;
~~~

Права определяют доступность информации о других сессиях. Возраст транзакции и наличие snapshot рассматриваются вместе: один BEGIN без чтения не равен удержанию старого snapshot.

## Связь с индексами

PostgreSQL [index-only scan](../GLOSSARY.md#term-index-only) должен подтвердить видимость строк. [Visibility map](../GLOSSARY.md#term-visibility-map) помогает избежать чтения [heap](../GLOSSARY.md#term-heap-postgresql), но наличие INCLUDE само по себе этого не гарантирует.

[Раздувание](../GLOSSARY.md#term-bloat) таблиц и [индексов](../GLOSSARY.md#term-index) увеличивает количество чтений. Поэтому медленный запрос может быть связан не только с отсутствием индекса, но и с накопленной историей и обслуживанием данных.

Смежные темы: [транзакции](transactions.md), [блокировки](locks.md), [планы выполнения](query-plans.md).

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](transactions.md)**<br>Транзакции, ACID и изоляция | [Базы данных](../../TOPICS.md#базы-данных) | **[Далее →](locks.md)**<br>Блокировки и конкурентные изменения |

<!-- section-nav:end -->
