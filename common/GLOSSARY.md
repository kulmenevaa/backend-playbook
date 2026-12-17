# Словарь терминов

[← Все темы](../TOPICS.md) · [Главная](../README.md)

Каждый термин имеет постоянную ссылку на определение. В статьях первое упоминание специального термина ведёт сюда; раздел «Подробнее» помогает перейти к механизму и примерам.

Быстрые определения: [Lucene](#term-lucene) · [Класс операторов](#term-operator-class) · [Правила сравнения строк](#term-collation) · [Снимок данных](#term-snapshot) · [Heap PostgreSQL](#term-heap-postgresql) · [Куча в памяти](#term-heap-memory).

## Разделы

- [Основные понятия](#group-base)
- [Поиск и Elasticsearch](#group-search)
- [Базы данных и хранение](#group-data)
- [Брокеры и события](#group-messaging)
- [Архитектура и нагрузка](#group-architecture)
- [Языки, память и выполнение](#group-runtime)
- [Сети, API и безопасность](#group-network)
- [Наблюдаемость и диагностика](#group-observability)

<a id="group-base"></a>

## Основные понятия

<a id="term-api"></a>

### API

Договорённый интерфейс взаимодействия.

Подробнее: [REST](api/rest.md).

<a id="term-dto"></a>

### DTO

Явная структура передачи данных.

Подробнее: [Clean Architecture](architecture/clean-architecture.md).

<a id="term-orm"></a>

### ORM

Связь объектов с реляционным хранением.

Подробнее: [Eloquent](../php/eloquent.md).

<a id="term-uuid"></a>

### UUID

Идентификатор стандартизированного формата размером 128 бит. Способ генерации и свойства зависят от версии; знание UUID не заменяет авторизацию.

Подробнее: [Модель данных](data/modeling.md).

<a id="term-data-mapping"></a>

### Преобразование данных (mapping)

Сопоставление полей и значений разных представлений, например строки БД, объекта приложения и ответа API. Может включать переименование полей и преобразование типов.

Подробнее: [Границы слоёв](architecture/clean-architecture.md).

<a id="term-backend"></a>

### Серверная часть (backend)

Серверная часть приложения: обработка запросов, работа с данными, выполнение бизнес-правил и взаимодействие с другими системами.

Подробнее: [Сети](fundamentals/network.md).

<a id="term-framework"></a>

### Фреймворк (framework)

Готовая организация и компоненты приложения.

Подробнее: [Laravel](../php/laravel-components.md).

<a id="group-search"></a>

## Поиск и Elasticsearch

<a id="term-alias"></a>

### Alias — псевдоним индекса

Логическое имя поискового индекса или набора индексов. Позволяет переключить целевой индекс без замены имени во всех клиентах.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-analyzer"></a>

### Analyzer

Конвейер анализа текста: подготовка текста, разбиение на токены и преобразование токенов. Он определяет, какие элементы попадут в поиск.

Подробнее: [Text analysis](https://www.elastic.co/docs/manage-data/data-store/text-analysis).

<a id="term-bulk"></a>

### Bulk

Пакетная отправка нескольких операций в одном запросе. В Elasticsearch общий успешный HTTP-ответ может содержать ошибки отдельных элементов.

Подробнее: [Разбор инцидента](practice/incidents.md).

<a id="term-document"></a>

### Document — документ поиска

Единица данных поискового индекса с набором полей. Например, один JSON-документ может представлять один заказ.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-facets"></a>

### Facets — фасеты

Группы значений и счётчиков для навигации по результатам поиска, например количество товаров по брендам или ценовым диапазонам.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-keyword"></a>

### Keyword

Тип поля Elasticsearch для точного значения, подходящего фильтрам, сортировке и агрегациям без обычного полнотекстового разбиения.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-lucene"></a>

### Lucene

Apache Lucene — библиотека на Java для индексации и поиска. Elasticsearch использует её как основу поиска; сама Lucene не предоставляет весь распределённый сервер Elasticsearch.

Подробнее: [Apache Lucene](https://lucene.apache.org/core/), [Elasticsearch](search/elasticsearch.md).

<a id="term-near-real-time"></a>

### Near real-time

Режим почти реального времени: изменения становятся доступны поиску с небольшой задержкой, связанной с обновлением поискового представления.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-normalizer"></a>

### Normalizer

Нормализация значения keyword без превращения его в несколько поисковых токенов; например, приведение регистра.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-pit"></a>

### PIT — Point in Time

Сохранённое поисковое представление состояния индекса для серии запросов. Полезно для стабильного постраничного обхода.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-primary-shard"></a>

### Primary shard

Основной экземпляр части поискового индекса, которому соответствуют копии replica shards. Шард делит данные, а реплика дублирует их.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-refresh"></a>

### Refresh Elasticsearch

Операция, после которой новые изменения индекса становятся видимыми обычному поиску. Это не то же самое, что commit SQL-транзакции.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-reindex"></a>

### Reindex

Перенос или повторное построение поискового представления. Изменения, возникающие во время переноса, требуют отдельного протокола синхронизации.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-text-field"></a>

### Text — текстовое поле

Тип Elasticsearch, для которого анализ текста формирует поисковые токены. Точное равенство исходной строке не является его единственной семантикой.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-tie-breaker"></a>

### Tie-breaker

Дополнительный ключ сортировки для однозначного порядка элементов с одинаковыми основными значениями. Без него страницы могут содержать пропуски или дубли.

Подробнее: [Пагинация](search/elasticsearch.md).

<a id="term-inverted-index"></a>

### Инвертированный индекс

Структура «термин → документы или позиции», позволяющая искать документы по словам или другим индексируемым элементам без просмотра каждого документа.

Подробнее: [Индексы](data/indexes.md).

<a id="term-mapping"></a>

### Описание полей Elasticsearch (mapping)

Описание полей документа и правил их индексации: тип данных, анализ текста и другие параметры. Это схема поискового представления.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-search-index"></a>

### Поисковый индекс Elasticsearch

Логическое объединение документов с правилами описания полей и настройками поиска. Делится на шарды; понятие отличается от дополнительного индекса реляционной таблицы.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="term-search-token"></a>

### Поисковый токен

Элемент, полученный при анализе текста, часто слово или его нормализованная часть. Это другое значение слова token, чем токен аутентификации.

Подробнее: [Elasticsearch](search/elasticsearch.md).

<a id="group-data"></a>

## Базы данных и хранение

<a id="term-advisory-lock"></a>

### Advisory lock

Прикладная блокировка по согласованному ключу. Защищает участников, которые сами соблюдают этот протокол.

Подробнее: [Блокировки](data/locks.md).

<a id="term-btree"></a>

### B-tree / B+tree

Семейство сбалансированных деревьев с множеством потомков в узле. Упорядоченные ключи помогают искать равенства, диапазоны и получать порядок.

Подробнее: [Индексы](data/indexes.md).

<a id="term-backup"></a>

### Backup

Независимая резервная копия для восстановления. Реплика, сразу повторившая ошибочное удаление, не заменяет историю backups.

Подробнее: [Репликация](data/replication.md).

<a id="term-binlog"></a>

### Binlog

Журнал изменений MySQL на уровне сервера, используемый, в частности, репликацией и восстановлением.

Подробнее: [MySQL](data/mysql.md).

<a id="term-bloat"></a>

### Bloat — раздувание

Накопление занимающего место неэффективно используемого пространства и старых структур таблицы/индекса. Может увеличить чтения и расходы хранения.

Подробнее: [VACUUM](data/vacuum.md).

<a id="term-brin"></a>

### BRIN

Block Range Index — индекс PostgreSQL со сводками по группам блоков. Особенно полезен, когда порядок значений связан с физическим расположением строк.

Подробнее: [Индексы](data/indexes.md).

<a id="term-cdc"></a>

### CDC — Change Data Capture

Получение потока подтверждённых изменений источника, часто через журнал БД, для синхронизации других представлений.

Подробнее: [Outbox](messaging/outbox-inbox.md).

<a id="term-collation"></a>

### Collation

Правила сравнения и сортировки строк, включая влияние языка и регистра в конкретной конфигурации. Это не название кодировки.

Подробнее: [PostgreSQL collation](https://www.postgresql.org/docs/16/collation.html).

<a id="term-commit"></a>

### Commit

Успешное завершение и фиксация транзакции. В Git тот же термин обозначает сохранённый снимок истории; контекст определяет смысл.

Подробнее: [Транзакции](data/transactions.md), [Git](infrastructure/git.md).

<a id="term-constraint"></a>

### Constraint

Ограничение целостности БД: NOT NULL, CHECK, UNIQUE, FOREIGN KEY и другие правила. Защищает данные независимо от одного пути приложения.

Подробнее: [Модель данных](data/modeling.md).

<a id="term-covering-index"></a>

### Covering index

Индекс, содержащий значения, необходимые определённому запросу. Покрытие определяется относительно запроса, а не только названием индекса.

Подробнее: [Индексы](data/indexes.md).

<a id="term-ddl"></a>

### DDL — Data Definition Language

Команды изменения структуры БД, например CREATE TABLE и ALTER TABLE. Их блокировки и транзакционные свойства зависят от СУБД.

Подробнее: [Миграции](data/modeling.md).

<a id="term-deadlock"></a>

### Deadlock

Цикл ожидания ресурсов без прогресса.

Подробнее: [Locks](data/locks.md).

<a id="term-dml"></a>

### DML — Data Manipulation Language

Команды работы с данными, например INSERT, UPDATE и DELETE.

Подробнее: [SQL](data/sql.md).

<a id="term-failover"></a>

### Failover

Переключение роли или трафика на другой узел после отказа с учётом актуальности данных и запрета записи старому владельцу.

Подробнее: [Репликация](data/replication.md).

<a id="term-fencing"></a>

### Fencing

Ограничение действий устаревшего владельца ресурса: например, запрет записи старому primary или проверка возрастающего токена.

Подробнее: [Распределённые системы](architecture/distributed-systems.md).

<a id="term-foreign-key"></a>

### Foreign key / FK

Ограничение ссылочной целостности, связывающее значение с допустимой строкой другой или той же таблицы.

Подробнее: [Модель данных](data/modeling.md).

<a id="term-freeze"></a>

### Freeze

Обслуживание старых версий PostgreSQL, позволяющее корректно работать при ограниченном пространстве идентификаторов транзакций.

Подробнее: [VACUUM](data/vacuum.md).

<a id="term-fsync"></a>

### Fsync / flush

fsync запрашивает сохранение изменений файла на устройстве хранения. Слово flush в разных системах может обозначать сброс разных уровней буферов и само по себе не гарантирует ту же устойчивость. Итог зависит от ОС, устройства и конфигурации.

Подробнее: [ACID](data/transactions.md).

<a id="term-gap-lock"></a>

### Gap lock / next-key lock

Механизм InnoDB для координации диапазонов индексных ключей и промежутков между ними. Может задерживать вставку ещё не существующего значения.

Подробнее: [Блокировки](data/locks.md).

<a id="term-generic-plan"></a>

### Generic plan

Переиспользуемый план параметризованного запроса, не адаптированный к одному конкретному набору значений параметров.

Подробнее: [Индексы](data/indexes.md).

<a id="term-gin"></a>

### GIN

Generalized Inverted Index — тип индекса PostgreSQL для значений с несколькими элементами, например массивов и JSONB, при подходящих операторах.

Подробнее: [Индексы](data/indexes.md).

<a id="term-gist"></a>

### GiST

Generalized Search Tree — расширяемый механизм индекса PostgreSQL. Возможности определяются поддерживаемыми типами и операциями.

Подробнее: [Индексы](data/indexes.md).

<a id="term-gtid"></a>

### GTID — Global Transaction Identifier

Идентификатор транзакции MySQL, помогающий отслеживать выполненные изменения при репликации.

Подробнее: [Репликация](data/replication.md).

<a id="term-hash"></a>

### Hash — хеш

Результат преобразования данных хеш-функцией. Используется для ключей и проверок; само слово hash не означает автоматически криптографическую стойкость или отсутствие коллизий.

Подробнее: [Структуры данных](fundamentals/data-structures.md).

<a id="term-heap-postgresql"></a>

### Heap PostgreSQL

Основное хранение строк обычной PostgreSQL-таблицы отдельно от индекса. В плане обращение к heap означает чтение данных таблицы, а не Go heap в памяти.

Подробнее: [PostgreSQL](data/postgresql.md).

<a id="term-index-only"></a>

### Index-only scan

План доступа, получающий необходимые значения из индекса; в PostgreSQL отсутствие обращений к таблице дополнительно зависит от видимости.

Подробнее: [Планы](data/query-plans.md).

<a id="term-jsonb"></a>

### JSONB

Тип PostgreSQL для разобранного двоичного представления JSON со своими операторами и возможностями индексирования.

Подробнее: [Индексы](data/indexes.md).

<a id="term-keyset"></a>

### Keyset pagination

Постраничное чтение по последнему значению ключа/сортировки вместо пропуска всех предыдущих строк.

Подробнее: [SQL](data/sql.md).

<a id="term-lock"></a>

### Lock — блокировка

Механизм координации доступа: конфликтующая операция ждёт, пропускает ресурс или получает ошибку в зависимости от протокола.

Подробнее: [Блокировки](data/locks.md).

<a id="term-lost-update"></a>

### Lost update

Потерянное обновление: результат, вычисленный по старому значению, затирает конкурентное изменение.

Подробнее: [Транзакции](data/transactions.md).

<a id="term-nearest-neighbor"></a>

### Nearest-neighbor search

Поиск ближайших объектов по определённой мере расстояния или сходства, например похожих векторов.

Подробнее: [Lucene](https://lucene.apache.org/core/).

<a id="term-operator-class"></a>

### Operator class

Набор правил, связывающий тип данных, индексный механизм и поддерживаемые операции PostgreSQL. Определяет, какие сравнения может обслужить индекс.

Подробнее: [PostgreSQL operator classes](https://www.postgresql.org/docs/16/indexes-opclass.html).

<a id="term-optimistic-lock"></a>

### Optimistic locking

Изменение с проверкой ожидаемой версии. При несовпадении обнаруживается конфликт, вместо долгого удержания прикладной блокировки.

Подробнее: [Блокировки](data/locks.md).

<a id="term-partial-index"></a>

### Partial index

Индекс только строк, удовлетворяющих заданному предикату. Planner должен доказать применимость этого предиката запросу.

Подробнее: [Индексы](data/indexes.md).

<a id="term-table-partition"></a>

### Partition таблицы

Часть таблицы, выделенная по диапазону, списку или другому правилу. Отличается от partition журнала Kafka по назначению и механизму.

Подробнее: [Модель данных](data/modeling.md).

<a id="term-partitioning"></a>

### Partitioning

Разделение логической таблицы на части по заданному правилу. Не означает автоматически размещение на независимых серверах.

Подробнее: [Модель данных](data/modeling.md).

<a id="term-pessimistic-lock"></a>

### Pessimistic locking

Предварительный захват блокировки перед чтением/решением и изменением защищаемых данных.

Подробнее: [Блокировки](data/locks.md).

<a id="term-planner"></a>

### Planner / optimizer

Компонент СУБД, выбирающий план выполнения по форме запроса, статистике и оценкам стоимости. Оценка может отличаться от факта.

Подробнее: [EXPLAIN](data/query-plans.md).

<a id="term-primary-key"></a>

### Primary key / PK

Первичный ключ таблицы: согласованная уникальная идентичность строки, не допускающая NULL в реляционной модели СУБД.

Подробнее: [Модель данных](data/modeling.md).

<a id="term-purge"></a>

### Purge

Очистка истории InnoDB, которая больше не нужна для активных чтений и восстановления в рамках её правил.

Подробнее: [MVCC](data/mvcc.md).

<a id="term-query-plan"></a>

### Query plan

Дерево операций исполнения SQL.

Подробнее: [EXPLAIN](data/query-plans.md).

<a id="term-read-committed"></a>

### READ COMMITTED

Уровень изоляции с чтением подтверждённых данных; в PostgreSQL разные команды могут видеть разные snapshots.

Подробнее: [Изоляция](data/transactions.md).

<a id="term-redo"></a>

### Redo log

Журнал InnoDB для восстановления подтверждённых изменений после сбоя по правилам конфигурации хранения.

Подробнее: [MySQL](data/mysql.md).

<a id="term-repeatable-read"></a>

### REPEATABLE READ

Уровень изоляции со стабильностью повторных чтений по правилам конкретной СУБД. Реализации PostgreSQL и InnoDB различаются.

Подробнее: [Изоляция](data/transactions.md).

<a id="term-replay"></a>

### Replay

Повторное чтение или воспроизведение сохранённых изменений для обработки либо восстановления состояния.

Подробнее: [События](messaging/deduplication-ordering.md).

<a id="term-replica"></a>

### Replica

Копия, получающая изменения.

Подробнее: [Репликация](data/replication.md).

<a id="term-rollback"></a>

### Rollback

Откат незавершённых изменений в пределах выбранной транзакции. Не отменяет автоматически уже выполненный внешний HTTP-эффект.

Подробнее: [Транзакции](data/transactions.md).

<a id="term-row-lock"></a>

### Row lock

Блокировка конкретной строки/версии по правилам СУБД, координирующая конфликтующие изменения.

Подробнее: [Блокировки](data/locks.md).

<a id="term-rpo-rto"></a>

### RPO / RTO

Recovery Point Objective — допустимая потеря данных относительно момента отказа. Recovery Time Objective — допустимое время восстановления.

Подробнее: [Репликация](data/replication.md).

<a id="term-sequence"></a>

### Последовательность БД (sequence)

Генератор последовательных значений в БД, часто используемый для идентификаторов. Его значения не обязаны быть без пропусков или откатываться как обычные изменения строк.

Подробнее: [Транзакции](data/transactions.md).

<a id="term-serializable"></a>

### SERIALIZABLE

Уровень изоляции, при котором успешные транзакции эквивалентны некоторому последовательному выполнению. Возможны отмена конфликтующей транзакции и повтор.

Подробнее: [Изоляция](data/transactions.md).

<a id="term-shard"></a>

### Shard — шард

Часть набора данных с отдельным хранением/обработкой. В Elasticsearch это часть индекса, в шардированной БД — подмножество данных, размещённое на отдельном узле или БД.

Подробнее: [Модель данных](data/modeling.md).

<a id="term-sharding"></a>

### Sharding

Распределение подмножеств данных между отдельными узлами/БД с маршрутизацией по ключу.

Подробнее: [Модель данных](data/modeling.md).

<a id="term-snapshot"></a>

### Snapshot — снимок состояния

Зафиксированное представление состояния на выбранный момент. Snapshot транзакции задаёт видимость данных; поисковый PIT и резервный snapshot имеют собственные механизмы и гарантии.

Подробнее: [MVCC](data/mvcc.md).

<a id="term-spgist"></a>

### SP-GiST

Space-Partitioned GiST — механизм PostgreSQL для индексирования через разбиение пространства значений, например префиксные структуры.

Подробнее: [Индексы](data/indexes.md).

<a id="term-split-brain"></a>

### Split-brain

Ситуация, когда разделённые участники одновременно считают себя действующим главным владельцем и могут принимать несовместимые записи.

Подробнее: [Репликация](data/replication.md).

<a id="term-transaction"></a>

### Transaction

Единица фиксации связанных операций.

Подробнее: [ACID](data/transactions.md).

<a id="term-trie"></a>

### Trie

Префиксное дерево: путь по узлам соответствует частям ключа, например символам строки. Общие префиксы разделяют один участок дерева.

Подробнее: [Структуры данных](fundamentals/data-structures.md).

<a id="term-tuple"></a>

### Tuple — версия строки

Представление строки в хранении PostgreSQL. Несколько версий одной логической записи могут существовать из-за MVCC.

Подробнее: [MVCC](data/mvcc.md).

<a id="term-undo"></a>

### Undo

Информация о предыдущих значениях, используемая InnoDB для отката и чтения нужных версий.

Подробнее: [MVCC](data/mvcc.md).

<a id="term-visibility-map"></a>

### Visibility map

Служебная карта PostgreSQL, описывающая состояние страниц относительно видимости и обслуживания. Помогает избегать чтения heap при index-only scan.

Подробнее: [VACUUM](data/vacuum.md).

<a id="term-wal"></a>

### WAL — Write-Ahead Log

Журнал PostgreSQL, в котором изменения фиксируются перед необходимой записью соответствующих данных. Используется для восстановления и репликации.

Подробнее: [Репликация](data/replication.md).

<a id="term-wraparound"></a>

### Wraparound

Повторное использование ограниченного пространства идентификаторов транзакций. PostgreSQL выполняет защитное обслуживание, чтобы старые данные оставались корректно видимыми.

Подробнее: [VACUUM](data/vacuum.md).

<a id="term-write-amplification"></a>

### Write amplification

Дополнительная физическая запись относительно полезного изменения: обновление индексов, журналов и других структур увеличивает объём работы.

Подробнее: [Индексы](data/indexes.md).

<a id="term-write-skew"></a>

### Write skew

Аномалия, когда параллельные транзакции меняют разные строки, совместно нарушая общий инвариант.

Подробнее: [Транзакции](data/transactions.md).

<a id="term-index"></a>

### Индекс БД

Дополнительная структура данных, помогающая находить строки таблицы и получать нужный порядок без полного просмотра. Ускорение чтения требует дополнительных затрат на запись и хранение.

Подробнее: [Индексы](data/indexes.md).

<a id="term-selectivity"></a>

### Селективность

Доля строк, удовлетворяющих условию. Чем меньше совпадений, тем привлекательнее может быть точечный индексный доступ; решение всё равно зависит от стоимости чтения.

Подробнее: [Индексы](data/indexes.md).

<a id="term-selectivity-statistics"></a>

### Статистика planner

Оценки распределения данных, по которым СУБД прогнозирует число строк и выбирает операции плана.

Подробнее: [Планы](data/query-plans.md).

<a id="term-dbms"></a>

### СУБД

Система управления базами данных: программное обеспечение для хранения, запросов, изменения и управления данными.

Подробнее: [SQL](data/sql.md).

<a id="group-messaging"></a>

## Брокеры и события

<a id="term-message-sequence"></a>

### Номер сообщения (sequence number)

Последовательный номер в согласованном потоке сообщений. Помогает заметить пропуск и запросить историю после последнего полученного сообщения. Область нумерации и правила повторов задаются протоколом приложения.

Подробнее: [Восстановление WebSocket-соединения](architecture/http-websocket.md).

<a id="term-ack-nack"></a>

### ACK / NACK

Положительное или отрицательное подтверждение на определённой границе протокола. Подтверждение публикации брокером и подтверждение обработки consumer — разные этапы.

Подробнее: [Доставка](messaging/delivery-guarantees.md).

<a id="term-backoff"></a>

### Backoff

Увеличение паузы между повторными попытками для снижения повторной нагрузки на зависимость.

Подробнее: [Highload](architecture/highload.md).

<a id="term-binding"></a>

### Binding

Правило связи exchange с очередью или другим exchange в RabbitMQ, определяющее маршрут сообщений.

Подробнее: [RabbitMQ](messaging/rabbitmq.md).

<a id="term-broker"></a>

### Broker

Посредник хранения/передачи сообщений.

Подробнее: [Kafka](messaging/kafka.md).

<a id="term-causation-id"></a>

### Causation id

Идентификатор команды или события, непосредственно вызвавшего следующее событие.

Подробнее: [Порядок событий](messaging/deduplication-ordering.md).

<a id="term-claim"></a>

### Claim

Захват задания worker с фиксацией владельца или аренды. Отличается от окончательного успешного выполнения задания.

Подробнее: [Outbox](messaging/outbox-inbox.md).

<a id="term-compaction"></a>

### Compaction

В Kafka — фоновая очистка журнала с сохранением нужных актуальных значений по ключу и обработкой удалений по правилам политики.

Подробнее: [Kafka](messaging/kafka.md).

<a id="term-consumer"></a>

### Consumer

Обработчик, получающий сообщения или читающий журнал. Отвечает за бизнес-эффект, повторы и подтверждение обработки по контракту.

Подробнее: [Гарантии доставки](messaging/delivery-guarantees.md).

<a id="term-consumer-group"></a>

### Consumer group

Совместное чтение с позицией группы.

Подробнее: [Kafka](messaging/kafka.md).

<a id="term-correlation-id"></a>

### Correlation id

Идентификатор для связывания операций одного сценария между компонентами. Сам по себе не является ключом дедупликации.

Подробнее: [Порядок событий](messaging/deduplication-ordering.md).

<a id="term-delivery"></a>

### Delivery

Конкретная выдача сообщения consumer. Одно логическое событие может иметь несколько delivery из-за повторов.

Подробнее: [Доставка](messaging/delivery-guarantees.md).

<a id="term-dlq"></a>

### DLQ

Поток/очередь для окончательно проблемных сообщений.

Подробнее: [Доставка](messaging/delivery-guarantees.md).

<a id="term-dlx"></a>

### DLX — Dead Letter Exchange

Exchange RabbitMQ для перенаправления сообщений при предусмотренных событиях dead-lettering. DLX и очередь DLQ — разные компоненты.

Подробнее: [Доставка](messaging/delivery-guarantees.md).

<a id="term-exchange"></a>

### Exchange

Компонент RabbitMQ, маршрутизирующий публикацию по bindings к очередям.

Подробнее: [RabbitMQ](messaging/rabbitmq.md).

<a id="term-idempotency"></a>

### Idempotency

Сохранение ожидаемого эффекта при повторе.

Подробнее: [Дедупликация](messaging/deduplication-ordering.md).

<a id="term-inbox"></a>

### Inbox

Атомарное сохранение marker и эффекта consumer.

Подробнее: [Inbox](messaging/outbox-inbox.md).

<a id="term-isr"></a>

### ISR — In-Sync Replicas

Набор replicas Kafka, достаточно синхронизированных по правилам брокера. Состав влияет на подтверждение записи и возможный failover.

Подробнее: [Kafka](messaging/kafka.md).

<a id="term-jitter"></a>

### Jitter

Случайный разброс времени повторов или сроков хранения. Помогает не создавать одновременный всплеск работы множества клиентов.

Подробнее: [Highload](architecture/highload.md).

<a id="term-kraft"></a>

### KRaft

Режим управления метаданными Kafka через собственный Raft-based контур. Это отдельная задача от репликации данных каждой partition.

Подробнее: [Kafka](messaging/kafka.md).

<a id="term-lease"></a>

### Lease — аренда

Право выполнять работу до заданного срока. После истечения старый worker может продолжить работу, поэтому нужен контроль устаревшего владельца.

Подробнее: [Outbox](messaging/outbox-inbox.md).

<a id="term-offset"></a>

### Offset

Позиция в потоке или число пропускаемых элементов в зависимости от контекста. В Kafka это позиция record внутри partition, в SQL-пагинации — пропуск строк.

Подробнее: [Kafka](messaging/kafka.md), [SQL](data/sql.md).

<a id="term-outbox"></a>

### Outbox

Атомарное сохранение изменения и намерения publish.

Подробнее: [Outbox](messaging/outbox-inbox.md).

<a id="term-partition"></a>

### Partition Kafka

Упорядоченная часть журнала Kafka со своими offsets. Не является тем же механизмом, что partition SQL-таблицы.

Подробнее: [Kafka](messaging/kafka.md).

<a id="term-poison-message"></a>

### Poison message

Сообщение, которое стабильно не обрабатывается и способно вызывать бесконечный цикл повторов.

Подробнее: [Retry и DLQ](messaging/delivery-guarantees.md).

<a id="term-prefetch"></a>

### Prefetch

Ограничение числа выданных, но ещё неподтверждённых delivery в выбранной области RabbitMQ.

Подробнее: [RabbitMQ](messaging/rabbitmq.md).

<a id="term-producer"></a>

### Producer / publisher

Участник, который создаёт или публикует сообщения. Подтверждение брокера и завершение бизнес-эффекта потребителя — разные этапы.

Подробнее: [Гарантии доставки](messaging/delivery-guarantees.md).

<a id="term-publisher-confirm"></a>

### Publisher confirm

Подтверждение принятия публикации брокером по его правилам сохранности. Не подтверждает выполнение бизнес-действия consumer.

Подробнее: [RabbitMQ](messaging/rabbitmq.md).

<a id="term-quorum-queue"></a>

### Quorum queue

Реплицируемая очередь RabbitMQ, использующая Raft для согласования состояния. Работа зависит от доступности достаточного числа участников.

Подробнее: [RabbitMQ](messaging/rabbitmq.md).

<a id="term-quorum"></a>

### Quorum — кворум

Достаточный по выбранному протоколу набор участников для принятия решения. Во многих consensus-системах используется большинство.

Подробнее: [Репликация](data/replication.md).

<a id="term-raft"></a>

### Raft

Алгоритм согласования реплицируемого журнала с лидерством и большинством участников. Используется, например, в quorum queues RabbitMQ.

Подробнее: [RabbitMQ](messaging/rabbitmq.md).

<a id="term-rebalance"></a>

### Rebalance

Перераспределение назначений partitions между участниками consumer group. Требует корректного завершения и фиксации незавершённой работы.

Подробнее: [Kafka](messaging/kafka.md).

<a id="term-reconciliation"></a>

### Reconciliation

Сверка локального состояния с достоверным внешним состоянием, например проверка результата платежа после потерянного ответа.

Подробнее: [Saga](architecture/saga.md).

<a id="term-redelivery"></a>

### Redelivery

Повторная выдача сообщения, например после потери подтверждения или закрытия соединения consumer.

Подробнее: [Доставка](messaging/delivery-guarantees.md).

<a id="term-requeue"></a>

### Requeue

Возврат delivery в очередь для повторной выдачи. Не подразумевает автоматическую задержку перед следующей попыткой.

Подробнее: [Доставка](messaging/delivery-guarantees.md).

<a id="term-retention"></a>

### Retention

Политика срока или объёма хранения данных. После удаления истории слишком отставший consumer не сможет прочитать её из этого источника.

Подробнее: [Kafka](messaging/kafka.md).

<a id="term-retry"></a>

### Retry

Ограниченный повтор операции.

Подробнее: [Доставка](messaging/delivery-guarantees.md).

<a id="term-routing-key"></a>

### Routing key

Ключ маршрутизации публикации RabbitMQ. Значение интерпретируется по правилам выбранного exchange.

Подробнее: [RabbitMQ](messaging/rabbitmq.md).

<a id="term-tombstone"></a>

### Tombstone

Специальная запись об удалении значения. В compacted topic Kafka обычно выражается ключом с null value и обрабатывается политикой хранения.

Подробнее: [Kafka](messaging/kafka.md).

<a id="term-topic"></a>

### Topic

Логически именованный поток сообщений Kafka. Он разделяется на partitions и читается независимыми группами.

Подробнее: [Kafka](messaging/kafka.md).

<a id="group-architecture"></a>

## Архитектура и нагрузка

<a id="term-acid"></a>

### ACID

Atomicity, Consistency, Isolation, Durability — свойства транзакций: атомарность, сохранение инвариантов, изоляция и долговечность.

Подробнее: [Транзакции](data/transactions.md).

<a id="term-adapter"></a>

### Adapter

Компонент, преобразующий внешний интерфейс или модель в нужный приложению контракт.

Подробнее: [Паттерны](architecture/design-patterns.md).

<a id="term-aggregate"></a>

### Aggregate

Граница инвариантов модели.

Подробнее: [Go-пример](../go/domain.md).

<a id="term-assertion"></a>

### Assertion

Проверка ожидаемого свойства в тесте, например кода ответа или значения результата. Несовпадение означает, что проверка не пройдена.

Подробнее: [Тестирование](architecture/testing.md), [Go interfaces](../go/interfaces.md).

<a id="term-backfill"></a>

### Backfill

Заполнение новых данных или проекции по существующему набору записей, часто управляемыми пакетами.

Подробнее: [Миграции](data/modeling.md).

<a id="term-backlog"></a>

### Backlog

Накопившаяся работа, которую система ещё не обработала. Важны и объём очереди, и возраст старейшего элемента.

Подробнее: [Highload](architecture/highload.md).

<a id="term-backpressure"></a>

### Backpressure

Сдерживание поступления работы.

Подробнее: [Highload](architecture/highload.md).

<a id="term-bounded-context"></a>

### Bounded Context

Граница, внутри которой термины и модель имеют согласованный смысл. Другой контекст может иначе понимать похожие данные.

Подробнее: [DDD](architecture/ddd.md).

<a id="term-cache"></a>

### Cache

Переиспользуемое представление данных.

Подробнее: [Кеширование](architecture/caching.md).

<a id="term-stampede"></a>

### Cache stampede

Одновременный промах множества клиентов по одному популярному ключу с повторным запуском одинаковой дорогой работы.

Подробнее: [Кеширование](architecture/caching.md).

<a id="term-cache-aside"></a>

### Cache-aside

Схема, при которой приложение читает кеш, при промахе получает источник и сохраняет результат с выбранными правилами свежести.

Подробнее: [Кеширование](architecture/caching.md).

<a id="term-cap"></a>

### CAP

Ограничение возможности одновременно сохранять линейризуемую согласованность и доступность для всех запросов при сетевом разделении.

Подробнее: [CAP](architecture/distributed-systems.md).

<a id="term-ci-cd"></a>

### CI/CD

Автоматизация проверки и доставки изменений.

Подробнее: [GitLab CI](infrastructure/gitlab-ci.md).

<a id="term-circuit-breaker"></a>

### Circuit breaker

Механизм временного прекращения обращений к систематически отказывающей зависимости с управляемой проверкой восстановления.

Подробнее: [Микросервисы](architecture/monolith-microservices.md).

<a id="term-composition-root"></a>

### Composition root

Место сборки конкретных зависимостей приложения, например main Go или provider Laravel.

Подробнее: [Clean Architecture](architecture/clean-architecture.md).

<a id="term-concurrency-limit"></a>

### Concurrency limit

Ограничение числа одновременно выполняющихся операций для защиты памяти, соединений и зависимостей.

Подробнее: [Highload](architecture/highload.md).

<a id="term-contention"></a>

### Contention

Конкуренция за общий ограниченный ресурс, например mutex, соединение или строку БД, создающая ожидание.

Подробнее: [Highload](architecture/highload.md).

<a id="term-coordinated-omission"></a>

### Coordinated omission

Искажение нагрузочного замера, когда генератор в период замедления перестаёт создавать предусмотренную работу и недооценивает задержки.

Подробнее: [Highload](architecture/highload.md).

<a id="term-cqrs"></a>

### CQRS

Command Query Responsibility Segregation — разделение ответственности моделей изменения и чтения. Не требует отдельных серверов само по себе.

Подробнее: [Распределённые системы](architecture/distributed-systems.md).

<a id="term-ddd"></a>

### DDD — Domain-Driven Design

Подход к проектированию вокруг модели предметной области и согласованного языка бизнеса.

Подробнее: [DDD](architecture/ddd.md).

<a id="term-di"></a>

### DI

Передача зависимости снаружи.

Подробнее: [SOLID](architecture/oop-solid.md).

<a id="term-entity"></a>

### Entity

Объект с идентичностью и lifecycle.

Подробнее: [DDD](architecture/ddd.md).

<a id="term-event-sourcing"></a>

### Event Sourcing

Хранение последовательности доменных событий как источника истины, из которого восстанавливается состояние.

Подробнее: [Распределённые системы](architecture/distributed-systems.md).

<a id="term-eventual-consistency"></a>

### Eventual consistency

Сходимость копий к согласованному состоянию при выполнении условий доставки и прекращении изменений. Нужен конкретный протокол сходимости.

Подробнее: [Согласованность](architecture/distributed-systems.md).

<a id="term-expand-contract"></a>

### Expand/contract

Схема изменения контракта/БД: сначала совместимое расширение, затем переход и только потом удаление старого.

Подробнее: [GitLab CI](infrastructure/gitlab-ci.md).

<a id="term-fixture"></a>

### Fixture

Подготовленное состояние или данные, используемые тестовым сценарием.

Подробнее: [Go testing](../go/testing.md).

<a id="term-hot-key"></a>

### Hot key / hot partition

Ключ или часть данных с непропорционально большой нагрузкой. Средняя загрузка кластера может скрывать насыщение этого участка.

Подробнее: [Highload](architecture/highload.md).

<a id="term-latency"></a>

### Latency

Время операции.

Подробнее: [Highload](architecture/highload.md).

<a id="term-linearizability"></a>

### Linearizability

Свойство, при котором операция выглядит как выполненная в одной точке между началом и завершением с соблюдением порядка реального времени.

Подробнее: [Согласованность](architecture/distributed-systems.md).

<a id="term-mvcc"></a>

### MVCC

Multi-Version Concurrency Control — управление конкурентным доступом через версии данных и правила видимости.

Подробнее: [MVCC](data/mvcc.md).

<a id="term-network-partition"></a>

### Network partition

Сетевое разделение: части системы не могут надёжно обмениваться сообщениями, хотя сами узлы могут продолжать работать.

Подробнее: [CAP](architecture/distributed-systems.md).

<a id="term-port"></a>

### Port — архитектурный контракт

Требуемая или предоставляемая операция приложения, через которую взаимодействуют внешние adapters. Отличается от сетевого порта.

Подробнее: [Clean Architecture](architecture/clean-architecture.md).

<a id="term-principal"></a>

### Principal

Проверенная идентичность участника запроса: пользователя, сервиса или другого субъекта доступа.

Подробнее: [Безопасность](architecture/security.md).

<a id="term-rate-limit"></a>

### Rate limit

Ограничение числа поступлений за время, например запросов в секунду. Отличается от числа одновременно выполняющихся операций.

Подробнее: [Highload](architecture/highload.md).

<a id="term-cqrs-read-model"></a>

### Read model / проекция

Представление данных, подготовленное для чтения. Может строиться из основной модели или событий и иметь собственную задержку обновления.

Подробнее: [CQRS](architecture/distributed-systems.md).

<a id="term-repository"></a>

### Repository

Контракт загрузки и сохранения данных/агрегата, выражающий потребность приложения.

Подробнее: [DDD](architecture/ddd.md).

<a id="term-rollout"></a>

### Rollout

Управляемое развёртывание новой версии по экземплярам приложения.

Подробнее: [Kubernetes](infrastructure/kubernetes.md).

<a id="term-saga"></a>

### Saga

Процесс локальных шагов и компенсаций.

Подробнее: [Saga](architecture/saga.md).

<a id="term-singleflight"></a>

### Singleflight / coalescing

Объединение одновременно выполняемой одинаковой работы в выбранной области, чтобы клиенты использовали общий результат.

Подробнее: [Кеширование](architecture/caching.md).

<a id="term-smoke-test"></a>

### Smoke test

Короткая проверка базовой работоспособности после сборки или выпуска. Не заменяет все проверки корректности.

Подробнее: [GitLab CI](infrastructure/gitlab-ci.md).

<a id="term-tenant"></a>

### Tenant

Изолируемый клиент или организация в общей системе. Его данные и лимиты должны отделяться от данных других tenants.

Подробнее: [Highload](architecture/highload.md).

<a id="term-throughput"></a>

### Throughput

Завершённые операции за время.

Подробнее: [Highload](architecture/highload.md).

<a id="term-ttl"></a>

### TTL — Time To Live

Срок жизни записи или другого ресурса. Его истечение определяет возможность удаления/обновления по конкретному протоколу.

Подробнее: [Кеширование](architecture/caching.md).

<a id="term-unit-of-work"></a>

### Unit of Work

Механизм согласования набора изменений одной единицей фиксации. Несколько repositories должны участвовать в одной согласованной транзакции.

Подробнее: [Паттерны](architecture/design-patterns.md).

<a id="term-use-case"></a>

### Use case

Прикладной сценарий, координирующий бизнес-операцию, зависимости и границу фиксации.

Подробнее: [Clean Architecture](architecture/clean-architecture.md).

<a id="term-value-object"></a>

### Value Object

Объект, определяемый значением.

Подробнее: [DDD](architecture/ddd.md).

<a id="term-invariant"></a>

### Инвариант

Условие, которое должно сохраняться после допустимых операций, например неотрицательный остаток.

Подробнее: [DDD](architecture/ddd.md).

<a id="term-encapsulation"></a>

### Инкапсуляция

Защита состояния через допустимые операции и границы доступа.

Подробнее: [PHP](../php/oop.md), [Go](../go/oop.md).

<a id="term-polymorphism"></a>

### Полиморфизм

Один контракт с разными реализациями.

Подробнее: [Go](../go/oop.md), [PHP](../php/oop.md).

<a id="group-runtime"></a>

## Языки, память и выполнение

<a id="term-zend-engine"></a>

### Zend Engine — движок PHP

Основа стандартной реализации PHP: разбирает программу, компилирует её в промежуточные инструкции и выполняет их. Также управляет значениями, вызовами функций, исключениями и памятью.

Подробнее: [Движок PHP](../php/runtime.md#zend-engine).

<a id="term-compilation"></a>

### Компиляция (compilation)

Преобразование программы из одного представления в другое. Результатом могут быть промежуточные инструкции или машинный код процессора. Компиляция не требует обязательного создания отдельного исполняемого файла.

Подробнее: [Компиляция PHP](../php/runtime.md#compilation).

<a id="term-bytecode"></a>

### Промежуточный код (байткод, bytecode)

Представление программы для виртуальной машины. В PHP состоит из промежуточных инструкций — opcodes. OPcache может сохранять его для повторного выполнения.

Подробнее: [Этапы выполнения PHP](../php/runtime.md#execution-stages).

<a id="term-ast"></a>

### Синтаксическое дерево (AST)

Дерево, описывающее структуру программы: выражения, вызовы, условия, циклы и объявления. AST расшифровывается как Abstract Syntax Tree. В PHP компилятор создаёт по нему промежуточные инструкции.

Подробнее: [Этапы выполнения PHP](../php/runtime.md#execution-stages).

<a id="term-virtual-machine"></a>

### Виртуальная машина языка (VM)

Программный механизм, который выполняет инструкции определённого внутреннего формата. Zend VM выполняет промежуточный код PHP. Здесь речь о механизме языка, а не об отдельной гостевой операционной системе.

Подробнее: [Движок и выполнение PHP](../php/runtime.md#zend-engine).

<a id="term-jit"></a>

### Компиляция во время выполнения (JIT)

Just-In-Time compilation — создание машинного кода для участков программы в процессе её работы. В стандартной реализации PHP доступна начиная с версии 8.0 и требует соответствующей конфигурации.

Подробнее: [JIT в PHP](../php/runtime.md#jit).

<a id="term-cgroup"></a>

### Cgroup

Механизм Linux для группировки процессов и управления ресурсами: CPU, памятью и другими лимитами.

Подробнее: [Linux](infrastructure/linux.md).

<a id="term-cli"></a>

### CLI — Command Line Interface

Интерфейс запуска программы из командной строки. Его конфигурация может отличаться от веб-процесса.

Подробнее: [PHP runtime](../php/runtime.md).

<a id="term-closure"></a>

### Closure — замыкание

Функция, использующая значения окружающей области согласно правилам захвата языка. Изменяемые объекты при этом могут оставаться общими.

Подробнее: [PHP функции](../php/fundamentals.md), [Go](../go/fundamentals.md).

<a id="term-data-race"></a>

### Data race

Конкурентные конфликтующие обращения к памяти без требуемой синхронизации по модели языка.

Подробнее: [Goroutine](../go/goroutines.md).

<a id="term-opcache"></a>

### OPcache

Расширение PHP, которое сохраняет скомпилированные промежуточные инструкции в общей памяти для повторного использования. Кеширует код программы, а не результаты SQL или HTTP-ответы.

Подробнее: [OPcache](../php/runtime.md#opcache).

<a id="term-php-fpm"></a>

### PHP-FPM

Менеджер PHP-процессов, которые получают FastCGI-запросы от веб-сервера и выполняют код приложения.

Подробнее: [PHP runtime](../php/runtime.md).

<a id="term-pod"></a>

### Pod

Единица запуска Kubernetes.

Подробнее: [Kubernetes](infrastructure/kubernetes.md).

<a id="term-psr4"></a>

### PSR-4

Правило сопоставления пространства имён и имени PHP-класса с путём файла для автозагрузки.

Подробнее: [PHP](../php/fundamentals.md).

<a id="term-race-condition"></a>

### Race condition

Логическая ошибка, при которой результат зависит от недопустимой последовательности конкурентных действий. Шире, чем data race.

Подробнее: [Goroutine](../go/goroutines.md).

<a id="term-rss"></a>

### RSS — Resident Set Size

Размер физически находящейся в памяти части адресного пространства процесса. Отличается от объёма только живых объектов приложения.

Подробнее: [Linux](infrastructure/linux.md).

<a id="term-abstract-class"></a>

### Абстрактный класс (abstract class)

Класс с общей основой для наследников. Может содержать готовую реализацию и обязательные методы без тела; напрямую создать его экземпляр нельзя.

Подробнее: [PHP](../php/abstract-classes.md).

<a id="term-escape-analysis"></a>

### Анализ времени жизни значений (escape analysis)

Анализ компилятора, определяющий допустимое размещение значений с учётом их времени жизни и использования.

Подробнее: [Go runtime](../go/runtime.md).

<a id="term-underlying-type"></a>

### Базовый тип (underlying type)

Базовая структура типа Go, на основе которой определён именованный тип. Используется, например, в ограничении ~int, допускающем именованные типы с основой int.

Подробнее: [Generics](../go/generics.md).

<a id="term-embedding"></a>

### Встраивание в Go (embedding)

Встраивание поля без отдельного имени в структуру Go. Позволяет обращаться к его полям и методам через внешнюю структуру, но не создаёт наследование классов.

Подробнее: [Go ООП](../go/oop.md).

<a id="term-select"></a>

### Выбор операции канала (select)

Конструкция ожидания одной из доступных операций каналов. Это другое понятие, чем SQL SELECT.

Подробнее: [Select](../go/concurrency.md).

<a id="term-allocation"></a>

### Выделение памяти (allocation)

Выделение памяти для данных. Частота выделений и время жизни объектов влияют на расходы среды выполнения и сборщика мусора.

Подробнее: [Go runtime](../go/runtime.md).

<a id="term-deep-copy"></a>

### Глубокая копия (deep copy)

Копирование нужного связанного графа с созданием независимых вложенных значений по выбранной семантике. Циклы и ресурсы требуют отдельного решения.

Подробнее: [PHP clone](../php/copy-on-write.md).

<a id="term-goroutine"></a>

### Горутина (goroutine)

Задача Go, которой управляет среда выполнения. Множество горутин распределяются по потокам ОС; они используют общую память процесса.

Подробнее: [Goroutine](../go/goroutines.md).

<a id="term-descriptor"></a>

### Дескриптор (descriptor)

Небольшое описание или идентификатор ресурса. Файловый дескриптор ОС обозначает открытый файл или сокет. Описание среза Go содержит ссылку на элементы массива, длину и ёмкость.

Подробнее: [Процессы](fundamentals/operating-system.md), [Slice](../go/arrays-slices.md).

<a id="term-generics"></a>

### Дженерики — обобщённый код (generics)

Обобщённый код с параметрами типов и ограничениями на допустимые типы и операции.

Подробнее: [Go generics](../go/generics.md).

<a id="term-lifecycle"></a>

### Жизненный цикл (lifecycle)

Этапы существования объекта, запроса, задания или процесса: создание, работа, завершение и освобождение ресурсов.

Подробнее: [PHP runtime](../php/runtime.md).

<a id="term-job"></a>

### Задание (job)

Отдельное задание для выполнения, часто в фоне или очереди. Повтор запуска требует подходящей идемпотентности.

Подробнее: [Laravel](../php/laravel.md).

<a id="term-opcode"></a>

### Инструкция виртуальной машины (opcode)

Промежуточная инструкция, в которую PHP преобразует исходный код для выполнения.

Подробнее: [PHP runtime](../php/runtime.md).

<a id="term-interface"></a>

### Интерфейс (interface)

Описание поведения, которое должен поддерживать тип. Позволяет использовать разные реализации через общий набор операций.

Подробнее: [PHP](../php/interfaces.md), [Go](../go/interfaces.md).

<a id="term-channel"></a>

### Канал Go (channel)

Механизм передачи значений заданного типа и синхронизации горутин. Канал с буфером дополнительно хранит ограниченное число значений.

Подробнее: [Каналы](../go/concurrency.md).

<a id="term-service-container"></a>

### Контейнер зависимостей (service container)

Компонент, который создаёт объекты, подбирает реализации их зависимостей и управляет временем жизни экземпляров. Отличается от контейнера Docker с процессами приложения.

Подробнее: [Контейнер Laravel](../php/laravel-components.md).

<a id="term-container"></a>

### Контейнер процессов

Изолированное окружение процессов.

Подробнее: [Docker](infrastructure/docker.md).

<a id="term-cow"></a>

### Копирование при изменении (copy-on-write, COW)

Отложенное копирование разделяемых значений при изменении.

Подробнее: [PHP copy-on-write](../php/copy-on-write.md).

<a id="term-heap-memory"></a>

### Куча — область памяти (heap)

Область памяти для объектов, которые нельзя безопасно разместить только в стеке текущего вызова. В Go освобождением недостижимых объектов занимается сборщик мусора. Это другое понятие, чем heap-таблица PostgreSQL.

Подробнее: [Go runtime](../go/runtime.md).

<a id="term-backing-array"></a>

### Массив элементов среза (backing array)

Массив, в котором хранятся элементы среза Go. Несколько срезов могут использовать один массив: тогда изменение общего элемента видно через каждый из них.

Подробнее: [Slice](../go/arrays-slices.md).

<a id="term-mutex"></a>

### Мьютекс (mutex)

Средство взаимного исключения для критического участка. Защита действует, только если все обращения соблюдают согласованный протокол.

Подробнее: [Синхронизация Go](../go/concurrency.md).

<a id="term-method-set"></a>

### Набор методов (method set)

Набор методов типа Go, определяющий, какие интерфейсы он реализует. У значения T и указателя *T эти наборы могут различаться.

Подробнее: [Go interfaces](../go/interfaces.md).

<a id="term-zero-value"></a>

### Начальное значение (zero value)

Начальное значение Go-типа без явной инициализации, например 0, false или nil. Тип может специально поддерживать полезное поведение этого состояния.

Подробнее: [Основы Go](../go/fundamentals.md).

<a id="term-element-index"></a>

### Номер элемента массива (индекс)

Целое число, по которому обращаются к элементу. В Go нумерация начинается с нуля: у среза длиной 3 допустимы номера 0, 1 и 2. Отличается от поисковой структуры в БД.

Подробнее: [Массивы и срезы](../go/arrays-slices.md).

<a id="term-worker"></a>

### Обработчик заданий (worker)

Исполнитель, обрабатывающий задания. Может быть процессом, горутиной или другим компонентом. Число обработчиков и доступные им ресурсы ограничиваются.

Подробнее: [Worker pool](../go/basics.md).

<a id="term-throttling"></a>

### Ограничение использования ресурса (throttling)

Принудительное сдерживание использования ресурса, например остановка исполнения CPU после исчерпания квоты контейнера.

Подробнее: [Kubernetes](infrastructure/kubernetes.md).

<a id="term-type-constraint"></a>

### Ограничение типа (type constraint)

Ограничение допустимых типов и операций для параметра типа Go. Отличается от ограничения целостности данных в БД.

Подробнее: [Generics](../go/generics.md).

<a id="term-memory-mapping"></a>

### Отображение памяти (memory mapping)

Связь участка виртуального адресного пространства процесса с физической памятью или содержимым файла. ОС использует её, чтобы программа обращалась к данным по виртуальным адресам.

Подробнее: [Виртуальная память](fundamentals/operating-system.md).

<a id="term-panic"></a>

### Паника Go (panic)

Прерывание обычного выполнения Go с раскруткой стека и вызовом отложенных функций. Для ожидаемых отказов операции обычно возвращают error.

Подробнее: [Go](../go/fundamentals.md).

<a id="term-scheduler"></a>

### Планировщик (scheduler)

Механизм выбора задач для выполнения. Планировщик Go распределяет горутины по потокам ОС; планировщик Laravel запускает периодические задачи приложения.

Подробнее: [Go runtime](../go/runtime.md), [Laravel](../php/laravel-components.md).

<a id="term-shallow-copy"></a>

### Поверхностная копия (shallow copy)

Поверхностная копия: копируется внешний объект/контейнер, но вложенные изменяемые объекты могут оставаться общими.

Подробнее: [PHP clone](../php/copy-on-write.md).

<a id="term-refcount"></a>

### Подсчёт ссылок (reference counting)

Подсчёт ссылок на внутренние данные для управления временем жизни и разделением хранения. Показание диагностической функции зависит от самой операции наблюдения.

Подробнее: [PHP COW](../php/copy-on-write.md).

<a id="term-receiver"></a>

### Получатель метода (receiver)

Параметр Go-метода, указывающий, к какому значению или указателю применяется вызов.

Подробнее: [Go ООП](../go/oop.md).

<a id="term-type-assertion"></a>

### Проверка типа Go (type assertion)

Проверка конкретного типа значения внутри интерфейса. Запись value, ok := item.(T) сообщает об успехе через ok; без ok несовпадение типа вызывает панику.

Подробнее: [Проверка конкретного типа](../go/interfaces.md).

<a id="term-namespace"></a>

### Пространство имён (namespace)

Область имён, разделяющая идентификаторы типов и функций. В Linux namespaces — другой механизм изоляции окружения процессов.

Подробнее: [PHP](../php/fundamentals.md), [Docker](infrastructure/docker.md).

<a id="term-pool"></a>

### Пул ресурсов (pool)

Набор ресурсов для повторного использования: соединений, обработчиков или других объектов. Обычно имеет ограниченный размер.

Подробнее: [Go database/sql](../go/database.md), [Highload](architecture/highload.md).

<a id="term-gc"></a>

### Сборщик мусора (GC)

Механизм освобождения памяти объектов, к которым программа больше не может обратиться. Не завершает забытые горутины и не очищает растущий кеш, на который остаются ссылки.

Подробнее: [Go runtime](../go/runtime.md), [PHP runtime](../php/runtime.md).

<a id="term-semaphore"></a>

### Семафор (semaphore)

Ограничитель числа участников, одновременно использующих ресурс. Может задавать предел конкурентной обработки.

Подробнее: [Go Highload](../go/highload.md).

<a id="term-runtime"></a>

### Среда выполнения (runtime)

Механизмы, обеспечивающие выполнение программы: управление памятью, обработка ошибок и другие служебные действия. В Go сюда входят планировщик горутин и сборщик мусора.

Подробнее: [PHP](../php/runtime.md), [Go](../go/runtime.md).

<a id="term-stack"></a>

### Стек вызовов (stack)

Хранение состояния вызовов и локального выполнения. Слово stack также обозначает структуру данных LIFO, если речь идёт об алгоритмах.

Подробнее: [Go runtime](../go/runtime.md), [Структуры данных](fundamentals/data-structures.md).

<a id="term-trait"></a>

### Трейт (trait)

Конструкция PHP для подключения общей реализации в несколько классов без общего родителя. Сама по себе не является типом объекта.

Подробнее: [PHP traits](../php/traits.md).

<a id="term-dependency-lock-file"></a>

### Файл фиксации зависимостей (lock file)

Файл с выбранными версиями зависимостей, например composer.lock. Позволяет повторить их установку с теми же версиями; не является блокировкой данных или процесса.

Подробнее: [Composer](../php/fundamentals.md).

<a id="term-slice-capacity"></a>

### Ёмкость среза (capacity, cap)

Максимальная длина, до которой можно расширить срез в пределах доступного ему участка массива. Функция cap(s) возвращает ёмкость, len(s) — текущую длину. С теоремой CAP не связана.

Подробнее: [Длина и ёмкость среза](../go/arrays-slices.md).

<a id="group-network"></a>

## Сети, API и безопасность

<a id="term-stub"></a>

### Client stub

Сгенерированный или написанный клиентский код, представляющий удалённый метод как вызов языка приложения.

Подробнее: [gRPC](api/grpc.md).

<a id="term-codec"></a>

### Codec

Компонент кодирования и декодирования представления данных.

Подробнее: [gRPC](api/grpc.md).

<a id="term-cors"></a>

### CORS

Браузерный механизм контроля чтения cross-origin ответов скриптами. Не заменяет аутентификацию и авторизацию API.

Подробнее: [Безопасность](architecture/security.md).

<a id="term-csrf"></a>

### CSRF

Атака, заставляющая браузер выполнить нежелательную операцию с автоматически отправляемыми credentials пользователя.

Подробнее: [Безопасность](architecture/security.md).

<a id="term-dns"></a>

### DNS

Система разрешения имён в сетевые записи. Кеши и TTL влияют на скорость распространения изменений.

Подробнее: [Сети](fundamentals/network.md).

<a id="term-endpoint"></a>

### Endpoint

Доступная точка взаимодействия: маршрут HTTP, RPC-метод или сетевой адрес в зависимости от контекста.

Подробнее: [API](api/rest.md).

<a id="term-etag"></a>

### ETag

Идентификатор версии HTTP-представления для проверки свежести или предусловий изменения.

Подробнее: [REST](api/rest.md).

<a id="term-grpc"></a>

### gRPC

Framework удалённых вызовов с контрактами, generated clients и несколькими моделями streaming.

Подробнее: [gRPC](api/grpc.md).

<a id="term-http"></a>

### HTTP

Прикладной протокол запросов и ответов с методами, заголовками, статусами и телами сообщений.

Подробнее: [Сети](fundamentals/network.md), [REST](api/rest.md).

<a id="term-interceptor"></a>

### Interceptor

Промежуточный обработчик RPC, добавляющий сквозное поведение: аутентификацию, метрики или преобразование ошибок.

Подробнее: [gRPC](api/grpc.md).

<a id="term-jwt"></a>

### JWT

Формат токена с утверждениями. Подпись защищает целостность при корректной проверке, но сама по себе не шифрует payload.

Подробнее: [Безопасность](architecture/security.md).

<a id="term-metadata"></a>

### Metadata

Служебные сведения о данных или вызове: например, идентификаторы, схема, заголовки и информация маршрутизации.

Подробнее: [gRPC](api/grpc.md).

<a id="term-middleware"></a>

### Middleware

Компонент цепочки обработки запроса, выполняющий действие до/после следующего handler или завершающий запрос.

Подробнее: [Laravel](../php/laravel-components.md).

<a id="term-payload"></a>

### Payload

Полезное содержимое сообщения или запроса в отличие от служебных метаданных.

Подробнее: [События](messaging/deduplication-ordering.md).

<a id="term-protobuf"></a>

### Protocol Buffers / protobuf

Система описания и сериализации структурированных сообщений с номерами полей и правилами совместимости.

Подробнее: [gRPC](api/grpc.md).

<a id="term-proxy"></a>

### Proxy / gateway

Промежуточный компонент, передающий обращения дальше. В сети обратный прокси принимает запросы перед приложением. В паттерне Proxy объект управляет доступом к другому объекту через тот же контракт.

Подробнее: [Сети](fundamentals/network.md).

<a id="term-quic"></a>

### QUIC

Защищённый транспорт поверх UDP с потоками, используемый, в частности, HTTP/3.

Подробнее: [Сети](fundamentals/network.md).

<a id="term-rpc"></a>

### RPC — Remote Procedure Call

Модель вызова удалённой операции через согласованный контракт. Операция остаётся сетевой и подвержена частичным отказам.

Подробнее: [gRPC](api/grpc.md).

<a id="term-sse"></a>

### SSE — Server-Sent Events

Поток событий от сервера клиенту поверх HTTP. Команды клиента можно передавать отдельными запросами.

Подробнее: [HTTP](architecture/http-websocket.md).

<a id="term-ssrf"></a>

### SSRF

Атака через server-side обращение по управляемому адресу, позволяющая достучаться до нежелательных внутренних или внешних ресурсов.

Подробнее: [Безопасность](architecture/security.md).

<a id="term-tcp"></a>

### TCP

Транспортный протокол упорядоченного потока байтов с механизмами надёжной передачи. Не подтверждает commit бизнес-операции.

Подробнее: [Сети](fundamentals/network.md).

<a id="term-timeout"></a>

### Timeout / deadline

Timeout задаёт длительность ожидания, deadline — крайний срок операции. Истечение ожидания не доказывает отсутствия уже выполненного эффекта.

Подробнее: [HTTP](architecture/http-websocket.md), [gRPC](api/grpc.md).

<a id="term-tls"></a>

### TLS / mTLS

Защита канала с аутентификацией сторон по конфигурации сертификатов. MTLS предусматривает взаимную проверку; авторизация бизнес-действия остаётся отдельной.

Подробнее: [Сети](fundamentals/network.md).

<a id="term-udp"></a>

### UDP

Транспорт datagrams без встроенного TCP-подобного механизма надёжности и порядка.

Подробнее: [Сети](fundamentals/network.md).

<a id="term-websocket"></a>

### WebSocket

Протокол постоянного двустороннего обмена. Восстановление пропущенной истории и бизнес-подтверждения реализуются приложением.

Подробнее: [WebSocket](architecture/http-websocket.md).

<a id="group-observability"></a>

## Наблюдаемость и диагностика

<a id="term-breadcrumbs"></a>

### Breadcrumbs

Небольшие записи о событиях перед ошибкой, помогающие восстановить контекст сбоя.

Подробнее: [Sentry](observability/sentry.md).

<a id="term-cardinality"></a>

### Cardinality

Число различных комбинаций значений. В метриках каждая комбинация labels может создавать отдельную временную серию.

Подробнее: [Grafana](observability/grafana.md).

<a id="term-histogram"></a>

### Histogram

Представление распределения наблюдений. У classic histogram значения считаются по границам buckets.

Подробнее: [Метрики](observability/grafana.md).

<a id="term-label"></a>

### Label

Метка временной серии метрик, например service или route. Неограниченные значения увеличивают число series.

Подробнее: [Grafana](observability/grafana.md).

<a id="term-percentile"></a>

### Percentile — перцентиль

Значение, ниже которого лежит заданная доля наблюдений. P95 — граница для 95% наблюдений выбранного набора.

Подробнее: [Метрики](observability/grafana.md).

<a id="term-runbook"></a>

### Runbook

Практическая инструкция диагностики и восстановления конкретного класса сбоя.

Подробнее: [Инциденты](practice/incidents.md).

<a id="term-sampling"></a>

### Sampling

Выбор части событий или трасс для сохранения. Не является очисткой чувствительных данных в отобранных событиях.

Подробнее: [Sentry](observability/sentry.md).

<a id="term-sli"></a>

### SLI

Измеряемый показатель качества сервиса.

Подробнее: [System Design](architecture/system-design.md).

<a id="term-slo"></a>

### SLO

Целевое значение SLI в заданном окне.

Подробнее: [System Design](architecture/system-design.md).

<a id="term-span"></a>

### Span

Один измеряемый шаг trace со временем выполнения и контекстом.

Подробнее: [Наблюдаемость](observability/grafana.md).

<a id="term-trace"></a>

### Trace

Связанная последовательность шагов одной операции через компоненты системы.

Подробнее: [Наблюдаемость](observability/grafana.md).

<a id="term-profiling"></a>

### Профилирование

Измерение того, где программа расходует CPU, память или время ожидания. Помогает проверять гипотезы об узком месте.

Подробнее: [Go runtime](../go/runtime.md).
