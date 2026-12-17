# Инциденты для senior-интервью

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

Каждый разбор связывает влияние на пользователей, гипотезы и диагностические проверки. Восстановление работы и исправление первопричины — разные этапы.

## 1. После релиза выросла задержка API

CPU приложения свободен, [p95](../GLOSSARY.md#term-percentile) вырос в пять раз, среднее изменилось мало.

Сравни release, route и время. Проверь [traces](../GLOSSARY.md#term-trace), количество SQL, DB [pool](../GLOSSARY.md#term-pool) wait, [lock](../GLOSSARY.md#term-lock) wait и внешние вызовы. Возможны N+1, новый неиндексируемый фильтр, длинная [транзакция](../GLOSSARY.md#term-transaction) или ограничение пула.

Для конкретного PostgreSQL-запроса получи план на контролируемых данных:

~~~sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id
FROM orders
WHERE user_id = 1 AND status = 'paid'
ORDER BY created_at DESC, id DESC
LIMIT 20;
~~~

Используется [учебная схема](../data/sql.md). Оценка затронутых клиентов и ошибки важнее одного CPU. Для восстановления рассмотрите откат совместимого релиза или отключение проблемного пути; гипотезу подтвердите сравнением до/после.

## 2. RabbitMQ очередь растёт, consumers живы

Сравни publish rate и [ack](../GLOSSARY.md#term-ack-nack) rate, ready/unacked, длительность обработки, [prefetch](../GLOSSARY.md#term-prefetch) и доступность БД. Большой unacked может означать медленный обработчик; большой ready при низком потреблении — проблему подписки/производительности. «Поднять [workers](../GLOSSARY.md#term-worker)» может добить перегруженную БД.

Проверь [poison message](../GLOSSARY.md#term-poison-message), горячий [requeue](../GLOSSARY.md#term-requeue), возраст старейшего события и балансировку работы. Сохрани id проблемного события без чувствительного [payload](../GLOSSARY.md#term-payload). Изменяй concurrency по измерениям.

## 3. Деньги списались дважды

Проверь связь client request key, order id, provider payment id и [retry](../GLOSSARY.md#term-retry) attempts. Уточни, было два разных запроса или повтор одного с потерянным ответом. Не повторяй charge вслепую.

Нужны provider [idempotency](../GLOSSARY.md#term-idempotency) key, локальная машина состояний, проверка уведомлений и [reconciliation](../GLOSSARY.md#term-reconciliation). Компенсация/возврат выполняется как отдельная подтверждённая операция по процессу команды.

## 4. Pod постоянно перезапускается

~~~bash
kubectl describe pod POD_NAME
kubectl logs POD_NAME --previous
kubectl get events --sort-by=.metadata.creationTimestamp
~~~

Проверь exit reason, OOMKilled, liveness failure, конфигурацию и доступность образа. Exit code 137 согласуется с SIGKILL, но сам по себе не доказывает OOM: смотри reason/events и метрики. Если liveness проверяет общую БД, её отказ может создавать restart storm.

## 5. WebSocket событие «пришло через десять секунд»

Разложи путь: создание записи → [outbox](../GLOSSARY.md#term-outbox) → [broker](../GLOSSARY.md#term-broker) → [gateway](../GLOSSARY.md#term-proxy) → получение браузером → обновление state → рендер. [Correlation id](../GLOSSARY.md#term-correlation-id) и timestamps связывают этапы; разница часов узлов учитывается отдельно.

Если frame пришёл быстро, ищи проблему в клиентской очереди/рендере. Если задержка до gateway — смотри [consumer](../GLOSSARY.md#term-consumer) lag, batching и внешний I/O. Не объясняй всё «медленным [WebSocket](../GLOSSARY.md#term-websocket)» без времени на каждом этапе.

## 6. Elasticsearch показывает старый статус

Сравни primary DB, outbox event version, позицию consumer и документ. Возможны задержка обработки, [refresh](../GLOSSARY.md#term-refresh), неуспешная [bulk](../GLOSSARY.md#term-bulk) item или старое событие, записанное позже нового.

У bulk может быть частичный отказ при успешном [HTTP](../GLOSSARY.md#term-http)-ответе: проверь каждый item. Для защиты от устаревших событий нужна стратегия versioning, а для восстановления — [replay](../GLOSSARY.md#term-replay)/reindex с контролем полноты.

## Шаблон postmortem

~~~markdown
### Влияние
Кто пострадал, как долго, какие операции нарушены.

### Временная шкала
Сигнал → диагностика → восстановление.

### Причина и условия
Механизм сбоя, почему защита не сработала.

### Подтверждение
Метрики, логи, воспроизводимый сценарий.

### Действия
Изменение, ответственный, критерий готовности и срок.
~~~

**Типичная ошибка:** обвинять человека и заканчивать действием «быть внимательнее» вместо изменения системы и проверок.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](coding.md)**<br>SQL и идемпотентность: разборы кода | [Разборы](../../TOPICS.md#разборы) | Конец раздела |

<!-- section-nav:end -->
