# Официальные источники

[← Главная](README.md)

**Дата сверки ключевых API и гарантий: 17 декабря 2026.**

Документы дополняют авторские объяснения и задачи. Версия ссылки важна: current/latest меняются. Основные примеры ориентированы на версии из [README](README.md); это не каталог последних релизов.

## PHP и Laravel

| Источник | Для чего |
|---|---|
| [PHP properties](https://www.php.net/manual/en/language.oop5.properties.php) | Ограничения readonly и typed properties |
| [PHP RFC: AST](https://wiki.php.net/rfc/abstract_syntax_tree) | Синтаксическое дерево как этап компиляции, введённый в PHP 7 |
| [PHP OPcache](https://www.php.net/manual/en/book.opcache.php) | Хранение скомпилированного промежуточного кода |
| [PHP OPcache configuration](https://www.php.net/manual/en/opcache.configuration.php) | JIT, кеш CLI, проверка изменений файлов и вывод инструкций |
| [PHP RFC: JIT](https://wiki.php.net/rfc/jit) | Принятый механизм компиляции в машинный код, введённый в PHP 8.0 |
| [PHP command-line options](https://www.php.net/manual/en/features.commandline.options.php) | Запуск программы, версия движка и проверка синтаксиса через php -l |
| [Laravel 12 queues](https://laravel.com/docs/12.x/queues) | Attempts, timeout, retry_after, dispatch after commit |
| [Laravel 12 relationships](https://laravel.com/docs/12.x/eloquent-relationships) | Eager loading и отношения |
| [Laravel 12 HTTP tests](https://laravel.com/docs/12.x/http-tests) | Assertions и feature testing |

## Go

| Источник | Для чего |
|---|---|
| [Go race detector](https://go.dev/doc/articles/race_detector) | Проверка гонок и её ограничения |
| [Go pipelines](https://go.dev/blog/pipelines) | Cancellation и завершение конкурентных операций |

## Данные и сообщения

| Источник | Для чего |
|---|---|
| [PostgreSQL 16 isolation](https://www.postgresql.org/docs/16/transaction-iso.html) | Snapshot, аномалии и повтор транзакций |
| [PostgreSQL multicolumn indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html) | Ключи B-tree и зависимые от версии оптимизации |
| [MySQL 8.4 isolation](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html) | Consistent/locking reads и REPEATABLE READ |
| [Elasticsearch pagination](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/paginate-search-results) | search_after, PIT и tie-breaker |
| [RabbitMQ confirms](https://www.rabbitmq.com/docs/confirms) | Publisher confirms и consumer acknowledgements |
| [RabbitMQ quorum queues](https://www.rabbitmq.com/docs/quorum-queues) | Репликация и поведение при отказах |
| [RabbitMQ Go tutorial](https://www.rabbitmq.com/tutorials/tutorial-two-go) | API amqp091-go, ручной ack и QoS |
| [Kafka design](https://kafka.apache.org/design/) | Transactions и delivery semantics |
| [kafka-go Reader](https://pkg.go.dev/github.com/segmentio/kafka-go#Reader) | FetchMessage, CommitMessages и offsets |

## Протоколы и безопасность

| Источник | Для чего |
|---|---|
| [HTTP Semantics, RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html) | Методы, статусы, идемпотентность |
| [WebSocket, RFC 6455](https://www.rfc-editor.org/rfc/rfc6455.html) | Протокол соединения и фреймы |
| [OWASP API1:2023 BOLA](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) | Объектная авторизация |

## Инфраструктура и наблюдаемость

| Источник | Для чего |
|---|---|
| [Docker multi-stage](https://docs.docker.com/build/building/multi-stage/) | Отделение сборки и runtime |
| [Docker build secrets](https://docs.docker.com/build/building/secrets/) | Передача build-time credentials |
| [Kubernetes probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) | Readiness, liveness и startup |
| [Kubernetes lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) | Termination и grace period |
| [Git revert](https://git-scm.com/docs/git-revert) | Отмена опубликованного изменения |
| [GitLab CI YAML](https://docs.gitlab.com/ci/yaml/) | Jobs, stages, needs и rules |
| [GitLab caching](https://docs.gitlab.com/ci/caching/) | Cache и artifacts |
| [Grafana fundamentals](https://grafana.com/docs/grafana/latest/fundamentals/) | Источники данных и роль Grafana |
| [Prometheus histograms](https://prometheus.io/docs/practices/histograms/) | Агрегация buckets и оценка quantiles |
| [Sentry Laravel](https://docs.sentry.io/platforms/php/guides/laravel/) | Framework integration |
| [Sentry PHP SDK 5.0 upgrade](https://github.com/getsentry/sentry-php/blob/5.0.0/UPGRADE-5.0.md) | Отличия scope API от SDK 4.x |

## Как перепроверять утверждение

1. Определи версию сервера, runtime и клиента.
2. Найди гарантию в документации именно этой версии.
3. Проверь предпосылки: isolation, настройки, тип очереди, способ commit.
4. Воспроизведи сценарий на минимальном примере.
5. Сформулируй границу: что гарантируется, при каких сбоях и что остаётся ответственностью приложения.

## Расширенные темы

| Источник | Для чего |
|---|---|
| [Go specification](https://go.dev/ref/spec) | Arrays, slices, len/cap, method sets, generics и select |
| [Организация Go-кода](https://go.dev/doc/code) | Modules, packages и сборка |
| [sync.Map](https://pkg.go.dev/sync#Map) | Семантика map и ограничения Range/атомарности |
| [database/sql](https://pkg.go.dev/database/sql) | Pool, Rows, Tx и context |
| [Laravel container](https://laravel.com/docs/12.x/container) | Bindings и lifecycle зависимостей |
| [Eloquent](https://laravel.com/docs/12.x/eloquent) | Active Record, casts и mass assignment |
| [PostgreSQL index types](https://www.postgresql.org/docs/16/indexes-types.html) | B-tree, Hash, GIN, GiST, SP-GiST и BRIN |
| [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/16/using-explain.html) | Plans, ANALYZE, loops и buffers |
| [PostgreSQL MVCC](https://www.postgresql.org/docs/16/mvcc.html) | Concurrency control и видимость |
| [PostgreSQL locks](https://www.postgresql.org/docs/16/explicit-locking.html) | Row/table locks, advisory locks и deadlock |
| [PostgreSQL VACUUM](https://www.postgresql.org/docs/16/routine-vacuuming.html) | Версии, visibility, ANALYZE и freeze |
| [PostgreSQL replication](https://www.postgresql.org/docs/16/warm-standby.html) | Streaming и sync/async |
| [Logical replication restrictions](https://www.postgresql.org/docs/16/logical-replication-restrictions.html) | DDL, sequences и ограничения PostgreSQL 16 |
| [InnoDB locks](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html) | Gap/next-key и record locks |
| [MySQL EXPLAIN](https://dev.mysql.com/doc/refman/8.4/en/explain.html) | Оценки и фактическое исполнение |
| [REST у Fielding](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) | Ограничения архитектурного стиля |
| [Problem Details, RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) | Машинный контракт ошибок HTTP |
| [gRPC core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) | RPC types и lifecycle |
| [gRPC deadlines](https://grpc.io/docs/guides/deadlines/) | Timeout, cancellation и propagation |
| [Protocol Buffers proto3](https://protobuf.dev/programming-guides/proto3/) | Field numbers, presence и совместимость |
| [gRPC Go basics](https://grpc.io/docs/languages/go/basics/) | Генерация клиента/сервера |
| [grpc-go NewClient](https://pkg.go.dev/google.golang.org/grpc#NewClient) | Channel без немедленного I/O |
| [Kafka design 4.4](https://kafka.apache.org/44/design/design/) | Partitions, leaders, ISR и delivery semantics |
| [Domain analysis](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis) | DDD и границы контекстов |
| [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) | Dependency Rule и adapters |
| [Saga](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga) | Локальные транзакции и компенсации |

## ООП и копирование значений

| Источник | Для чего |
|---|---|
| [Go FAQ: object-oriented programming](https://go.dev/doc/faq#Is_Go_an_object-oriented_language) | Методы, interfaces и отсутствие классической иерархии типов |
| [Effective Go: embedding](https://go.dev/doc/effective_go#embedding) | Promotion и receiver встроенного типа |
| [Go spec: exported identifiers](https://go.dev/ref/spec#Exported_identifiers) | Видимость на границе package |
| [PHP abstract classes](https://www.php.net/manual/en/language.oop5.abstract.php) | Abstract methods, constructor и версионные свойства |
| [PHP traits](https://www.php.net/manual/en/language.oop5.traits.php) | Приоритет методов, insteadof, as и требования |
| [PHP inheritance](https://www.php.net/manual/en/language.oop5.inheritance.php) | Отношение подтипа и совместимость |
| [Zend copy-on-write](https://www.zend.com/resources/php-extensions/copy-on-write) | COW строк/массивов и отделение хранения |
| [PHP debug_zval_dump](https://www.php.net/manual/en/function.debug-zval-dump.php) | Побочное влияние наблюдения refcount |
| [PHP foreach](https://www.php.net/manual/en/control-structures.foreach.php) | Сохраняющаяся reference-переменная цикла |
| [PHP references](https://www.php.net/manual/en/language.references.whatdo.php) | Явное связывание через & |
| [PHP objects and references](https://www.php.net/manual/en/language.oop5.references.php) | Идентификатор объекта и присваивание |
| [PHP cloning](https://www.php.net/manual/en/language.oop5.cloning.php) | Shallow copy и __clone |

Примеры копирования проверяются по наблюдаемому поведению PHP. Числа refcount, точные расходы allocator и момент физического выделения не считаются переносимым API.

## Терминология

| Источник | Для чего |
|---|---|
| [Apache Lucene](https://lucene.apache.org/core/) | Поисковая библиотека и её роль |
| [Elasticsearch text analysis](https://www.elastic.co/docs/manage-data/data-store/text-analysis) | Токенизация и нормализация |
| [PostgreSQL operator classes](https://www.postgresql.org/docs/16/indexes-opclass.html) | Связь операторов и индексных механизмов |
| [PostgreSQL collation](https://www.postgresql.org/docs/16/collation.html) | Правила сравнения и сортировки строк |
