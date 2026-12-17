# SQL

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

**SQL — Structured Query Language** — язык описания и обработки данных реляционной БД. Таблица содержит строки и типизированные столбцы; ключи и [constraints](../GLOSSARY.md#term-constraint) задают ограничения.

[Модель данных](modeling.md) · [Индексы](indexes.md) · [EXPLAIN](query-plans.md) · [Транзакции](transactions.md)

## LEFT JOIN и расположение условий

`WHERE orders.status = 'paid'` отбрасывает строки, где справа NULL. Если нужно сохранить пользователей без оплаченных заказов, условие статуса помещают в `ON`. `COUNT(*)` считает строки результата, `COUNT(orders.id)` — только ненулевые значения.

## EXISTS, IN и JOIN

JOIN может размножать строки, если совпадений несколько. EXISTS выражает проверку наличия. При сравнении производительности нужно смотреть план. `NOT IN` с NULL внутри подзапроса способен дать неожиданный пустой результат; для проверки отсутствия часто понятнее коррелированный NOT EXISTS.

## Причины выбора полного сканирования

Возможны маленькая таблица, низкая [селективность](../GLOSSARY.md#term-selectivity), устаревшая статистика, функция над столбцом, несовпадение типов/операторов или неподходящий порядок ключей. Seq scan может быть оптимальным. Сначала сравни оценку строк с фактом и затраты на чтение, затем меняй запрос или [индекс](../GLOSSARY.md#term-index).

## GROUP BY и оконные функции

GROUP BY сворачивает группу в строку. Оконная функция вычисляет результат по набору строк, сохраняя исходные строки. Для top N в группе подойдёт row_number; при равенстве нужен дополнительный ключ для определённого порядка.

## Конкурентные изменения и транзакции

Две [транзакции](../GLOSSARY.md#term-transaction) могут обе прочитать старое значение и принять несовместимые решения. Нужны атомарный UPDATE с условием, блокировка, constraint или подходящая изоляция. Успешный [commit](../GLOSSARY.md#term-commit) сам по себе не доказывает соблюдения бизнес-[инварианта](../GLOSSARY.md#term-invariant).

## Код: учебные данные

Самостоятельный SQL для **PostgreSQL 16+**, запуск в пустой учебной БД через `psql`. Для MySQL требуется адаптация типов и синтаксиса значений даты с часовым поясом.

~~~sql
CREATE TABLE users (
    id bigint PRIMARY KEY,
    name text NOT NULL
);
CREATE TABLE orders (
    id bigint PRIMARY KEY,
    user_id bigint NOT NULL REFERENCES users(id),
    status text NOT NULL,
    total_cents bigint NOT NULL CHECK (total_cents >= 0),
    created_at timestamptz NOT NULL
);

INSERT INTO users VALUES (1, 'Anna'), (2, 'Oleg'), (3, 'Ivan');
INSERT INTO orders VALUES
    (101, 1, 'paid',    1000, '2026-01-01 10:00:00+00'),
    (102, 1, 'paid',    2000, '2026-01-02 10:00:00+00'),
    (103, 1, 'pending', 5000, '2026-01-03 10:00:00+00'),
    (104, 2, 'paid',     700, '2026-01-02 10:00:00+00');
~~~

### Все пользователи и сумма оплаченных заказов

~~~sql
SELECT u.id, u.name,
       COUNT(o.id) AS paid_count,
       COALESCE(SUM(o.total_cents), 0) AS paid_total
FROM users AS u
LEFT JOIN orders AS o
    ON o.user_id = u.id AND o.status = 'paid'
GROUP BY u.id, u.name
ORDER BY u.id;
~~~

Ожидается: Anna — 2/3000, Oleg — 1/700, Ivan — 0/0.

### Два последних заказа каждого пользователя

~~~sql
WITH ranked AS (
    SELECT o.*,
           ROW_NUMBER() OVER (
               PARTITION BY user_id ORDER BY created_at DESC, id DESC
           ) AS position
    FROM orders AS o
)
SELECT id, user_id, status
FROM ranked
WHERE position <= 2
ORDER BY user_id, position;
~~~

Ожидаются id `103, 102, 104`. `RANK` даст другое поведение при равных значениях сортировки.

### Keyset pagination

~~~sql
CREATE INDEX orders_owner_cursor_idx
    ON orders (user_id, created_at DESC, id DESC);

SELECT id, created_at, total_cents
FROM orders
WHERE user_id = 1
  AND (created_at, id) < (TIMESTAMPTZ '2026-01-03 10:00:00+00', 103)
ORDER BY created_at DESC, id DESC
LIMIT 20;
~~~

Курсор содержит оба значения. Сортируемые поля NOT NULL; изменение даты между страницами требует отдельной договорённости о согласованности. [Keyset](../GLOSSARY.md#term-keyset) удобен для последовательного обхода, но не даёт дешёвого перехода к произвольной странице.

## Корректность запросов

NOT EXISTS сохраняет понятную семантику отсутствия строки при NULL. Для накопительной оконной суммы рамка задаётся явно: `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. Эффект индекса измеряется на представительном объёме данных с теми же фильтрами и распределением значений.

**Типичная ошибка:** измерять индекс на четырёх строках и переносить вывод на production.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| — | [Базы данных](../../TOPICS.md#базы-данных) | **[Далее →](modeling.md)**<br>Модель данных, constraints, partitioning и sharding |

<!-- section-nav:end -->
