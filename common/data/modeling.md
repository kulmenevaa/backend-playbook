# Модель данных, constraints, partitioning и sharding

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

Реляционная БД хранит данные в таблицах со строками и столбцами, типами и ограничениями. SQL описывает нужный результат; [optimizer](../GLOSSARY.md#term-planner) выбирает способ получения.

## Ключи

**[Primary key](../GLOSSARY.md#term-primary-key)** однозначно идентифицирует строку и не допускает NULL.

**[Foreign key](../GLOSSARY.md#term-foreign-key)** проверяет ссылку на допустимую строку. Он не означает автоматическую загрузку отношения [ORM](../GLOSSARY.md#term-orm).

**Unique** защищает уникальность по правилам [СУБД](../GLOSSARY.md#term-dbms). Обработка NULL и [collation](../GLOSSARY.md#term-collation) влияет на смысл.

Natural key имеет бизнес-смысл; surrogate key вводится как техническая идентичность. Изменяемый email не всегда подходит на роль идентификатора человека.

## Constraints

NOT NULL защищает наличие значения, CHECK — допустимое выражение, UNIQUE — уникальность, FOREIGN KEY — ссылочную целостность.

Пример PostgreSQL:

~~~sql
CREATE TABLE products (
    id bigint PRIMARY KEY,
    sku text NOT NULL UNIQUE,
    price_cents bigint NOT NULL CHECK (price_cents >= 0)
);

CREATE TABLE product_reservations (
    id uuid PRIMARY KEY,
    product_id bigint NOT NULL REFERENCES products(id),
    quantity integer NOT NULL CHECK (quantity > 0),
    request_key text NOT NULL UNIQUE
);
~~~

CHECK одной строки не защищает автоматически сумму резервов разных строк. Общий остаток требует атомарного счётчика, координации или другой модели.

## Нормализация

Нормализация уменьшает аномалии обновления и дублирование фактов.

В первой нормальной форме модель избегает повторяющихся групп и неоднозначных составных значений в выбранных атрибутах. Дальнейшие формы анализируют функциональные зависимости и зависимость от ключей.

Пример: имя клиента хранится у клиента, а не копируется в каждый заказ как единственный актуальный источник. Но [snapshot](../GLOSSARY.md#term-snapshot) имени/цены на момент документа может быть отдельным историческим фактом.

## Денормализация

Проекция добавляет заранее вычисленные значения для чтения: счётчик заказов, search [document](../GLOSSARY.md#term-document), итог отчёта.

Нужны источник истины, протокол обновления и восстановление. Дублированное значение без владельца и правил синхронизации создаёт рассогласование.

## Индекс, partition и shard

[Индекс](../GLOSSARY.md#term-index) даёт дополнительный путь доступа к данным.

[Partitioning](../GLOSSARY.md#term-partitioning) делит таблицу на части по правилу, обычно внутри одной выбранной организации БД. [Sharding](../GLOSSARY.md#term-sharding) размещает подмножества данных на независимых узлах/БД и добавляет routing.

Репликация копирует данные между узлами. Она не делит write load по независимым ключам сама по себе.

## Range partitioning PostgreSQL

Независимый учебный пример:

~~~sql
CREATE TABLE event_log (
    occurred_at timestamptz NOT NULL,
    id bigint NOT NULL,
    payload jsonb NOT NULL,
    PRIMARY KEY (occurred_at, id)
) PARTITION BY RANGE (occurred_at);

CREATE TABLE event_log_2026_01 PARTITION OF event_log
FOR VALUES FROM ('2026-01-01 00:00:00+00')
             TO ('2026-02-01 00:00:00+00');
~~~

Запись за пределами созданных [partitions](../GLOSSARY.md#term-table-partition) требует подходящей partition или default policy. Unique/primary ограничения partitioned table PostgreSQL имеют требования к включению partition key.

Partition pruning помогает исключить ненужные части, если условие запроса позволяет это сделать. Тысячи partitions и отсутствие подходящего фильтра могут добавить overhead.

## Shard key

Хороший ключ учитывает распределение нагрузки, локальность связанных данных, размер [tenant](../GLOSSARY.md#term-tenant) и операции изменения ключа.

Tenant_id позволяет локальные запросы организации, но один крупный tenant может перегрузить [shard](../GLOSSARY.md#term-shard). Случайный ключ лучше распределяет записи, но осложняет связанные запросы.

## Межшардовые операции

JOIN, глобальная уникальность и [транзакция](../GLOSSARY.md#term-transaction) между shards требуют отдельного решения. Иногда данные агрегируются в [read model](../GLOSSARY.md#term-cqrs-read-model); иногда используется глобальный registry или распределённый протокол.

Изменение числа shards требует переноса и согласованной маршрутизации. Формула [hash](../GLOSSARY.md#term-hash)(key) % N при изменении N перераспределяет множество ключей; consistent hashing уменьшает определённые перемещения, но не делает migration бесплатной.

## Миграции

[Expand/contract](../GLOSSARY.md#term-expand-contract) сохраняет совместимость старых и новых процессов. Большой [backfill](../GLOSSARY.md#term-backfill) разбивается на управляемые batches с измерением задержек и [locks](../GLOSSARY.md#term-lock).

Удаление старого столбца выполняется после исчезновения всех его читателей/writers, включая queue [workers](../GLOSSARY.md#term-worker) и старые версии фоновых задач.

[Индексы](indexes.md) · [Транзакции](transactions.md) · [Репликация](replication.md)

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](sql.md)**<br>SQL | [Базы данных](../../TOPICS.md#базы-данных) | **[Далее →](indexes.md)**<br>Индексы |

<!-- section-nav:end -->
