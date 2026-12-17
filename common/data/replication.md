# Репликация и отказоустойчивость БД

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

**Репликация** переносит изменения между узлами БД. Она используется для доступности, резервного узла, чтения с копий и географического размещения.

Репликация, [backup](../GLOSSARY.md#term-backup), [partitioning](../GLOSSARY.md#term-partitioning) и [sharding](../GLOSSARY.md#term-sharding) решают разные задачи.

## Primary и replicas

Primary принимает запись. [Replica](../GLOSSARY.md#term-replica) получает изменения и воспроизводит их. Асинхронное применение означает, что после успешной записи на primary replica некоторое время может отвечать старыми данными.

Read replicas могут разгрузить чтение. Они не устраняют автоматически узкое место записи на одном primary.

~~~mermaid
flowchart LR
    API[Backend] -->|write| P[(Primary)]
    API -->|read with stale-data contract| R[(Replica)]
    P -->|log / changes| R
    P --> B[Backup and WAL archive]
~~~

## Асинхронная и синхронная репликация

| Режим | Подтверждение записи | Компромисс |
|---|---|---|
| Async | Может быть получено до доставки на replica | Меньше задержка, возможна потеря подтверждённых записей при [failover](../GLOSSARY.md#term-failover) |
| Sync | Ждёт заданного подтверждения от выбранных replicas | Сильнее гарантия для соответствующего класса отказа, больше задержка и зависимость от сети |
| [Quorum](../GLOSSARY.md#term-quorum) / consensus | Координирует [commit](../GLOSSARY.md#term-commit) по правилам конкретного протокола | Требует достаточного числа доступных участников |

Синхронное подтверждение может означать получение, запись на устойчивый носитель или применение изменения — это разные этапы. В PostgreSQL поведение зависит, в частности, от synchronous_commit и настройки синхронных standbys. [Streaming и synchronous replication](https://www.postgresql.org/docs/16/warm-standby.html).

Слово sync само по себе не доказывает, что любой читающий запрос на любой replica уже видит новую строку.

## Physical и logical replication

Physical replication передаёт изменения низкого уровня, например [WAL](../GLOSSARY.md#term-wal) PostgreSQL, и поддерживает копию кластера с требованиями совместимости версий/окружения.

Logical replication передаёт изменения логических объектов. Она полезна для отдельных таблиц, интеграций и миграций, но имеет собственные ограничения.

В PostgreSQL 16 logical replication не переносит [DDL](../GLOSSARY.md#term-ddl) и состояние [sequences](../GLOSSARY.md#term-sequence) автоматически. Поэтому переключение записи на logical subscriber требует отдельной подготовки схемы и генерации ключей. [Ограничения logical replication](https://www.postgresql.org/docs/16/logical-replication-restrictions.html).

MySQL использует [binlog](../GLOSSARY.md#term-binlog) и свои механизмы получения/применения событий; [GTID](../GLOSSARY.md#term-gtid) помогает идентифицировать [транзакции](../GLOSSARY.md#term-transaction), но не делает любой failover автоматически безопасным.

## Replication lag

Lag бывает между отправкой, получением, [flush](../GLOSSARY.md#term-fsync) и [replay](../GLOSSARY.md#term-replay). Разница в байтах журнала и возраст последней применённой транзакции описывают разные стороны отставания.

Диагностика на primary PostgreSQL:

~~~sql
SELECT application_name, state, sync_state,
       sent_lsn, write_lsn, flush_lsn, replay_lsn,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replay_gap_bytes
FROM pg_stat_replication;
~~~

Часть полей может быть NULL; права влияют на видимость. Отсутствие свежих транзакций не означает автоматически отставание, даже если timestamp последнего replay старый.

## Read-your-writes

Пользователь создал заказ и сразу открыл карточку. Если чтение ушло на отстающую replica, [API](../GLOSSARY.md#term-api) может вернуть старое состояние или 404.

Варианты: читать результат с primary, временно направлять зависимые чтения на primary или ждать применения конкретной позиции репликации. Выбор закрепляется в контракте приложения.

Случайная задержка «подождать 100 мс» не является гарантией сходимости.

## Failover и split-brain

Failover включает обнаружение отказа, выбор подходящего узла, повышение роли и переключение клиентов. Старый primary должен потерять право записи — [fencing](../GLOSSARY.md#term-fencing).

Без этого две стороны сетевого разделения могут принимать несовместимые изменения. Один [DNS](../GLOSSARY.md#term-dns) switch не обеспечивает запрета записи старому узлу.

После переключения клиенты пересоздают connections, а приложение разбирает неопределённые результаты транзакций. Потеря ответа COMMIT не всегда означает [rollback](../GLOSSARY.md#term-rollback).

## RPO и RTO

**[RPO](../GLOSSARY.md#term-rpo-rto) — Recovery Point Objective:** допустимая потеря данных относительно момента отказа.

**RTO — Recovery Time Objective:** допустимое время восстановления сервиса.

Асинхронный standby, регулярный backup и архив журнала дают разные возможности достижения целей. Цели подтверждаются восстановлением и испытанием переключения, а не только наличием второго узла.

## Backup и point-in-time recovery

Replica быстро воспроизводит ошибочный DELETE, логическую порчу и нежелательную миграцию. Backup сохраняет независимую историю; base backup вместе с журналом может позволить восстановление к выбранному моменту.

Replication slots удерживают необходимый журнал, но отставший потребитель способен увеличить его объём. Мониторинг свободного места и политики удержания — часть эксплуатации.

## Репликация и масштабирование

Partitioning делит таблицу внутри выбранной организации хранения. Sharding делит данные между независимыми узлами. Репликация копирует изменения.

Для большой системы эти механизмы могут сочетаться: каждый [shard](../GLOSSARY.md#term-shard) имеет собственные replicas. Тогда добавляются маршрутизация, перекос ключей и сложность межшардовых запросов.

Смежные темы: [Highload](../architecture/highload.md), [модель данных и разделение](modeling.md), [транзакции](transactions.md).

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](vacuum.md)**<br>VACUUM и autovacuum PostgreSQL | [Базы данных](../../TOPICS.md#базы-данных) | **[Далее →](postgresql.md)**<br>PostgreSQL |

<!-- section-nav:end -->
