# Saga

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

**[Saga](../GLOSSARY.md#term-saga)** координирует бизнес-процесс из нескольких локальных транзакций. Успешные шаги фиксируются отдельно; при отказе выполняются определённые компенсации.

Saga не даёт общей [ACID](../GLOSSARY.md#term-acid)-изоляции всех сервисов. Промежуточные состояния могут быть видимы. [Saga pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga).

## Пример заказа

| Шаг | Локальный эффект | Компенсация |
|---|---|---|
| Создать заказ | Order=pending | Отменить заказ |
| Зарезервировать товар | Reserve=active | Освободить резерв |
| Выполнить оплату | Payment=captured | Возврат по правилам провайдера |
| Создать доставку | Shipment=created | Отмена, если ещё разрешена |

Компенсация — отдельная бизнес-операция. Возврат платежа оставляет историю и может иметь ограничения; он не стирает факт списания как SQL [rollback](../GLOSSARY.md#term-rollback).

## Orchestration

Orchestrator хранит состояние процесса и решает следующий шаг. Команды и ответы связаны saga_id, step и стабильным command_id.

Плюсы: явный flow и место диагностики. Цена: поддержка coordinator, его хранения и восстановления.

## Choreography

Участники реагируют на события друг друга: OrderCreated → StockReserved → PaymentCaptured.

Меньше единого координатора, но цепочка может стать скрытой и циклической. Для диагностики всё равно нужны correlation, состояние участников и понимание переходов.

## Машина состояний

~~~mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Reserved: stock reserved
    Reserved --> Paid: payment confirmed
    Paid --> Completed: shipment accepted
    Reserved --> Cancelling: payment rejected
    Paid --> Compensating: shipment rejected
    Compensating --> Cancelling: refund confirmed
    Cancelling --> Cancelled: reservation released
~~~

Диаграмма учебная. Неопределённый ответ платёжного провайдера не должен ошибочно превращаться в payment rejected: сначала выполняется сверка.

## Сохранение состояния

Пример схемы PostgreSQL:

~~~sql
CREATE TABLE order_sagas (
    saga_id uuid PRIMARY KEY,
    order_id bigint NOT NULL,
    state text NOT NULL,
    version bigint NOT NULL,
    next_action_at timestamptz NULL,
    updated_at timestamptz NOT NULL DEFAULT now()
);

UPDATE order_sagas
SET state = 'reserved', version = version + 1, updated_at = now()
WHERE saga_id = '0998a801-fc59-44ab-b824-8a11cc17a48f'
  AND state = 'pending'
  AND version = 1
RETURNING version;
~~~

Ноль строк означает конфликт или уже выполненный переход. Нельзя повторно запустить следующий шаг только потому, что пришёл повтор ответа.

Регистрация входного события, смена состояния и исходящая команда через [outbox](../GLOSSARY.md#term-outbox) фиксируются одной локальной транзакцией.

## Идемпотентность и retries

Каждый шаг и компенсация допускают повтор. [Timeout](../GLOSSARY.md#term-timeout) может быть временной ошибкой или неопределённым результатом; эти состояния различаются.

Orchestrator после рестарта читает сохранённое состояние и продолжает процесс, а не создаёт новый платёж с новым ключом.

## Конкурентные saga

Пока одна saga держит резерв, другая не должна использовать тот же остаток. Это обеспечивается локальным инвариантом inventory, а не надеждой на правильный порядок событий.

Для промежуточного состояния полезны semantic [locks](../GLOSSARY.md#term-lock), например pending/cancelling, и ограничения допустимых команд.

## Необратимые операции

Отправленный товар или уже оказанная услуга не всегда имеют точную компенсацию. Тогда процесс включает ручное разрешение и отдельную бизнес-политику.

Количество [retries](../GLOSSARY.md#term-retry) и переход в manual_review должны быть наблюдаемы.

## Outbox и Saga

Outbox обеспечивает надёжную передачу намерения после локального [commit](../GLOSSARY.md#term-commit). Saga определяет, какое действие нужно передать и как продолжить/компенсировать процесс.

Обычно они используются вместе, а не заменяют друг друга.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](distributed-systems.md)**<br>CAP и согласованность распределённых систем | [Архитектура](../../TOPICS.md#архитектура) | **[Далее →](highload.md)**<br>Highload |

<!-- section-nav:end -->
