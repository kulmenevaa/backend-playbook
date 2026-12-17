# Дедупликация и порядок сообщений

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

**Дедупликация** распознаёт повтор логической операции. **Упорядочивание** определяет допустимую последовательность обработки. Они решают разные части корректности.

## Идентификаторы

| Значение | Назначение |
|---|---|
| event_id | Стабильная идентичность события при повторах |
| aggregate_id | Сущность, изменения которой связаны |
| aggregate_version | Порядок изменений сущности |
| [correlation_id](../GLOSSARY.md#term-correlation-id) | Связь действий сценария |
| [causation_id](../GLOSSARY.md#term-causation-id) | Причина следующего события |
| [idempotency](../GLOSSARY.md#term-idempotency) key | Идентичность операции в выбранной границе |

Новый event_id при каждой повторной отправке уничтожает возможность узнавать повтор. [Hash](../GLOSSARY.md#term-hash) [payload](../GLOSSARY.md#term-payload) не всегда подходит: разные операции могут содержать одинаковые данные. Одинаковый ID с другим payload — нарушение контракта.

## Inbox

~~~sql
CREATE TABLE processed_events (
    consumer_name text NOT NULL,
    event_id uuid NOT NULL,
    processed_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (consumer_name, event_id)
);
~~~

Разные [consumers](../GLOSSARY.md#term-consumer) независимо обрабатывают одно событие. Повтор одного consumer встречает существующий ключ.

SELECT перед INSERT допускает гонку. Защиту обеспечивает [constraint](../GLOSSARY.md#term-constraint) и [транзакция](../GLOSSARY.md#term-transaction) marker + effect. Удаление marker по [TTL](../GLOSSARY.md#term-ttl) снимает защиту от старого [replay](../GLOSSARY.md#term-replay); срок хранения согласуется с [retention](../GLOSSARY.md#term-retention) и восстановлением.

## Порядок записи, выдачи и завершения

Порядок записи в [брокер](../GLOSSARY.md#term-broker), получения consumer и [commit](../GLOSSARY.md#term-commit) бизнес-эффекта может различаться. Последовательная выдача с параллельным выполнением не сохраняет порядок завершения.

## Kafka partitions

Порядок задаётся внутри [partition](../GLOSSARY.md#term-partition). Key часто выбирается по aggregate_id при стабильной стратегии partitioner. Изменение количества partitions способно поменять размещение ключей.

Несколько [producers](../GLOSSARY.md#term-producer) и [outbox](../GLOSSARY.md#term-outbox) [workers](../GLOSSARY.md#term-worker) также требуют координации публикации связанных изменений.

~~~text
Получены offsets: 100, 101, 102
Завершены:        100,      102
Ещё работает:         101

Продвижение позиции за 101 может пропустить его после рестарта.
~~~

Committed [offset](../GLOSSARY.md#term-offset) Kafka обозначает следующую позицию чтения; [API](../GLOSSARY.md#term-api) клиента может принимать уже обработанное сообщение и вычислять позицию самостоятельно.

## RabbitMQ consumers

Несколько consumers очереди делят работу. Разные длительности обработки и [redelivery](../GLOSSARY.md#term-redelivery) меняют порядок завершения.

Последовательная обработка нужной группы или разделение ключей по очередям/потокам помогает сохранить требуемый порядок. Single active consumer не запрещает самому приложению запустить связанные эффекты параллельно.

## Версия агрегата

~~~text
incoming_version <= last_version:
    повтор или устаревшее изменение

incoming_version == last_version + 1:
    следующее изменение

incoming_version > last_version + 1:
    обнаружен пропуск
~~~

Для delta events пропуск нельзя молча игнорировать: нужны буферизация, недостающая история или восстановление.

Для полного [snapshot](../GLOSSARY.md#term-snapshot) допустим скачок к более новой версии, если контракт не требует выполнить промежуточные эффекты.

## Set и delta

Повтор status=paid может сохранить итоговое состояние, а повтор balance += 100 повторит начисление.

Даже set может заново запустить observer, уведомление и внешнее действие. Идемпотентность проверяется по всем существенным эффектам.

## Retry и порядок

Перенос проблемного сообщения в [retry](../GLOSSARY.md#term-retry) [topic](../GLOSSARY.md#term-topic) позволяет последующим событиям обогнать его. Остановка partition сохраняет последовательность ценой задержки потока.

Варианты: блокировать только [aggregate](../GLOSSARY.md#term-aggregate), восстанавливать по версии либо принять обработку вне порядка по бизнес-контракту. Совместить пропуск любого события и строгую последовательность всех эффектов без дополнительного протокола нельзя.

[Гарантии доставки](delivery-guarantees.md) · [Outbox](outbox-inbox.md) · [Consumer на Go](../../go/idempotency.md)

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](delivery-guarantees.md)**<br>Гарантии доставки и обработки | [Брокеры и события](../../TOPICS.md#брокеры-и-события) | **[Далее →](outbox-inbox.md)**<br>Transactional Outbox и Inbox |

<!-- section-nav:end -->
