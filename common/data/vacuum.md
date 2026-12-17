# VACUUM и autovacuum PostgreSQL

[← Все темы](../../TOPICS.md) · [MVCC](mvcc.md)

VACUUM обслуживает версии строк и служебную информацию PostgreSQL. Его необходимость связана с [MVCC](../GLOSSARY.md#term-mvcc), а не только с физическим удалением строк.

## Основные задачи

VACUUM освобождает для повторного использования место от версий, которые уже не нужны [snapshots](../GLOSSARY.md#term-snapshot), обслуживает [visibility map](../GLOSSARY.md#term-visibility-map) и помогает предотвращать проблемы [transaction](../GLOSSARY.md#term-transaction) ID [wraparound](../GLOSSARY.md#term-wraparound).

ANALYZE собирает статистику [planner](../GLOSSARY.md#term-planner). VACUUM ANALYZE объединяет два вида обслуживания. [Routine vacuuming](https://www.postgresql.org/docs/16/routine-vacuuming.html).

## VACUUM и VACUUM FULL

| Операция | Поведение |
|---|---|
| VACUUM | Обслуживает таблицу с возможностью обычной конкурентной работы; место в основном переиспользуется |
| VACUUM FULL | Переписывает таблицу, требует сильной блокировки и дополнительных ресурсов |
| ANALYZE | Обновляет статистику для планов |
| Autovacuum | Автоматически запускает обслуживание по правилам конфигурации |

Обычный VACUUM не обещает уменьшения файла до размера только живых строк. VACUUM FULL не является безопасной универсальной командой «ускорить production».

## Команда

Для [учебной таблицы orders](sql.md), вне явной транзакции:

~~~sql
VACUUM (ANALYZE) orders;
~~~

Нужны соответствующие права. Запуск VACUUM внутри обычной migration-транзакции недопустим.

## Долгий snapshot

Если читатель удерживает старый snapshot, часть dead versions остаётся необходимой. Autovacuum может работать, но не сможет удалить именно эту нужную историю.

Завершение блокирующей транзакции и настройка обслуживания решают разные части проблемы.

## Диагностика

~~~sql
SELECT relname, n_live_tup, n_dead_tup,
       last_vacuum, last_autovacuum,
       last_analyze, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
~~~

Счётчики являются статистическими оценками. Они рассматриваются вместе с возрастом транзакций, ростом таблиц/индексов и настройками.

## Freeze и wraparound

Transaction IDs имеют ограниченное пространство. [Freeze](../GLOSSARY.md#term-freeze) позволяет корректно трактовать достаточно старые версии, когда идентификаторы переиспользуются.

Отключение autovacuum без понимания этого механизма может привести к серьёзным ограничениям работы БД.

## Связь с производительностью

[Раздувание](../GLOSSARY.md#term-bloat) увеличивает чтения; устаревшая статистика ухудшает выбор плана; visibility map влияет на index-only scans.

Поэтому оптимизация требует совместного анализа запроса, [индексов](indexes.md), [плана](query-plans.md) и обслуживания.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](locks.md)**<br>Блокировки и конкурентные изменения | [Базы данных](../../TOPICS.md#базы-данных) | **[Далее →](replication.md)**<br>Репликация и отказоустойчивость БД |

<!-- section-nav:end -->
