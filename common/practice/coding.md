# SQL и идемпотентность: разборы кода

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

[Примеры PHP](../../php/practice.md) · [Примеры Go](../../go/practice.md)

## 1. PostgreSQL: обработать событие один раз для счётчика

**Сценарий:** повтор одного event_id не увеличивает счётчик. Маркер обработки и эффект должны фиксироваться атомарно.

Самостоятельный пример в отдельной PostgreSQL-БД:

~~~sql
CREATE TABLE counters (
    id bigint PRIMARY KEY,
    value bigint NOT NULL
);
CREATE TABLE inbox (
    consumer text NOT NULL,
    event_id uuid NOT NULL,
    PRIMARY KEY (consumer, event_id)
);
INSERT INTO counters VALUES (42, 0);

BEGIN;
WITH claimed AS (
    INSERT INTO inbox (consumer, event_id)
    VALUES ('counter-v1', '0998a801-fc59-44ab-b824-8a11cc17a48f')
    ON CONFLICT DO NOTHING
    RETURNING event_id
)
UPDATE counters
SET value = value + 1
WHERE id = 42 AND EXISTS (SELECT 1 FROM claimed);
COMMIT;

SELECT value FROM counters WHERE id = 42;
~~~

Первый запуск блока BEGIN…[COMMIT](../GLOSSARY.md#term-commit) даёт 1, повтор этого же блока оставляет 1. Схему и INSERT исходного counter повторно не запускай.

Предпосылка примера: counter 42 существует. В общем обработчике нужно проверить бизнес-объект и ожидаемый результат UPDATE; при неожиданном отсутствии объекта откатить маркер вместе с эффектом. Иначе получится «обработанное» событие без изменения.

После commit отправляется [ack](../GLOSSARY.md#term-ack-nack)/commit [offset](../GLOSSARY.md#term-offset). Дедупликация действует для этой [consumer](../GLOSSARY.md#term-consumer) identity и пока хранится [inbox](../GLOSSARY.md#term-inbox). Удаление старых маркеров допускает повторный эффект при [replay](../GLOSSARY.md#term-replay) старой истории.

## 2. SQL: клиенты с тремя оплаченными заказами

**Сценарий:** по [схеме SQL](../data/sql.md) выбираются пользователи с минимум тремя paid-заказами за январь 2026 в UTC и общей суммой.

~~~sql
SELECT user_id, COUNT(*) AS order_count, SUM(total_cents) AS total_cents
FROM orders
WHERE status = 'paid'
  AND created_at >= TIMESTAMPTZ '2026-01-01 00:00:00+00'
  AND created_at <  TIMESTAMPTZ '2026-02-01 00:00:00+00'
GROUP BY user_id
HAVING COUNT(*) >= 3;
~~~

На исходных четырёх строках результат пуст: ни у кого нет трёх paid-заказов за период. Третий paid-заказ Anna за январь включил бы её в результат. Полуоткрытый интервал не теряет дробные секунды последнего дня и лучше выражает границы периода, чем BETWEEN с «23:59:59».

[Индекс](../GLOSSARY.md#term-index) выбирается по распределению: отдельному пользователю и отчёту по всем пользователям могут требоваться разные ключи. Для локального календарного месяца сначала вычисли UTC-границы нужной timezone.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| — | [Разборы](../../TOPICS.md#разборы) | **[Далее →](incidents.md)**<br>Инциденты для senior-интервью |

<!-- section-nav:end -->
