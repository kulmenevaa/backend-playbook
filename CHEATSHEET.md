# Шпаргалка перед собеседованием

[← Главная](README.md) · [Все темы](TOPICS.md) · [PHP](php/README.md) · [Go](go/README.md)

Не заменяет темы; помогает быстро восстановить ключевые границы.

## PHP и Laravel

| Тема | Формулировка |
|---|---|
| PHP readonly | Не даёт глубокой неизменяемости вложенных объектов |
| Laravel N+1 | Загружаем нужные отношения на коллекции; количество — через withCount |
| afterCommit | Убирает dispatch до [commit](common/GLOSSARY.md#term-commit), но оставляет окно потери до publish |

## Go

| Тема | Формулировка |
|---|---|
| Go context | Сигнал отмены, который код обязан обработать |
| Race detector | Проверяет выполненные пути, не все возможные исполнения |

## Общие темы

| Тема | Формулировка |
|---|---|
| SQL [transaction](common/GLOSSARY.md#term-transaction) | Не заменяет бизнес-[инвариант](common/GLOSSARY.md#term-invariant) и корректную изоляцию |
| PostgreSQL | [READ COMMITTED](common/GLOSSARY.md#term-read-committed) по умолчанию; stable [snapshot](common/GLOSSARY.md#term-snapshot) не равен [serializable](common/GLOSSARY.md#term-serializable) |
| MySQL InnoDB | [REPEATABLE READ](common/GLOSSARY.md#term-repeatable-read) по умолчанию; locking read отличается от plain SELECT |
| [Индекс](common/GLOSSARY.md#term-index) | Стоит записи/места; применимость и эффект проверяем планом |
| Elasticsearch | [Near real-time](common/GLOSSARY.md#term-near-real-time); [bulk](common/GLOSSARY.md#term-bulk) [HTTP](common/GLOSSARY.md#term-http) success не означает успех всех items |
| Rabbit confirm | Ответственность [брокера](common/GLOSSARY.md#term-broker) за publish, не выполнение [consumer](common/GLOSSARY.md#term-consumer) |
| Rabbit [ack](common/GLOSSARY.md#term-ack-nack) | После успешной обработки; сбой до ack допускает повтор |
| Kafka [offset](common/GLOSSARY.md#term-offset) | Позиция группы, не доказательство бизнес-эффекта |
| Exactly-once | Всегда называем границу системы и включённые side effects |
| [Outbox](common/GLOSSARY.md#term-outbox) | Локальная атомарность записи и намерения отправить |
| [Inbox](common/GLOSSARY.md#term-inbox) | Дедупликация consumer; маркер и эффект в одной транзакции |
| [Saga](common/GLOSSARY.md#term-saga) | Локальные шаги и бизнес-компенсации |
| HTTP [timeout](common/GLOSSARY.md#term-timeout) | Результат операции может быть неизвестен |
| [WebSocket](common/GLOSSARY.md#term-websocket) | Нужны history/cursor/dedup/reconnect на прикладном уровне |
| Linux load | Не процент CPU |
| Docker | [Namespaces](common/GLOSSARY.md#term-namespace)/cgroups, общий kernel host |
| Kubernetes readiness | Готовность к трафику; не перезапуск |
| Kubernetes liveness | Повторный провал инициирует restart |
| Git revert | Новый отменяющий commit |
| GitLab [cache](common/GLOSSARY.md#term-cache) | Ускорение; artifacts — результат [job](common/GLOSSARY.md#term-job) |
| Grafana [p95](common/GLOSSARY.md#term-percentile) | Сначала агрегируем [histogram](common/GLOSSARY.md#term-histogram) buckets, затем quantile |
| Sentry | Версия SDK, release, контекст, один путь reporting |
| SOLID | Причины изменений и контракты, без механического множества слоёв |

## Граница конкурентного изменения

Защищаемый инвариант выражается [constraints](common/GLOSSARY.md#term-constraint) и атомарной операцией либо подходящей изоляцией. Ноль изменённых строк обрабатывается как конфликт/отказ. Повтор бизнес-запроса имеет стабильный ключ, а внешний эффект — отдельный протокол.

[Rollback](common/GLOSSARY.md#term-rollback) действует в пределах транзакции. Неопределённый результат восстанавливается по сохранённому состоянию и идентификаторам. Проверки включают реальные конкурентные соединения и точки сбоя.

## Расширенные темы

| Понятие | Смысл |
|---|---|
| `len` / [cap](common/GLOSSARY.md#term-slice-capacity) | Текущая длина / ёмкость среза в пределах доступного участка [массива](common/GLOSSARY.md#term-backing-array) |
| [Generics](common/GLOSSARY.md#term-generics) | Параметры типов с ограничениями, которые проверяет компилятор |
| sync.Map | Специализированная конкурентная map, не транзакция над несколькими ключами |
| [ACID](common/GLOSSARY.md#term-acid) | Atomicity, Consistency, Isolation, Durability |
| [MVCC](common/GLOSSARY.md#term-mvcc) | Управление видимостью версий через snapshot |
| VACUUM | Обслуживание версий/visibility/freeze; не всегда уменьшение файла |
| [Deadlock](common/GLOSSARY.md#term-deadlock) | Цикл ожидания ресурсов |
| CAP | Ограничение сочетания consistency/availability при partition |
| [DDD](common/GLOSSARY.md#term-ddd) | Модель бизнеса и [bounded contexts](common/GLOSSARY.md#term-bounded-context) |
| Clean Architecture | Зависимости исходного кода направлены к внутренним правилам |
| KISS / DRY / YAGNI | Простота / один источник знания / отсутствие преждевременной функциональности |
| Вертикальное масштабирование | Больше ресурсов одному узлу |
| Горизонтальное масштабирование | Больше экземпляров с координацией данных/нагрузки |

## Диагностика

~~~bash
git status
git diff
git log --oneline --graph -15
uptime
free -h
df -h
ss -s
docker stats --no-stream
kubectl get pods
kubectl get events --sort-by=.metadata.creationTimestamp
~~~

Команды выполняются в правильном repo/host/cluster context и не заменяют чтение конкретных метрик.

## Структура System Design

**Требования → оценки → [API](common/GLOSSARY.md#term-api)/данные → схема → инварианты → сбои → наблюдаемость → выпуск → компромиссы.**

Неизвестные свойства фиксируются как гипотезы с способом проверки; гарантия не выводится из названия технологии.
