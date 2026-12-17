# Go

[← Главная](../README.md) · [Все темы](../TOPICS.md)

## Язык и память

| Статья | Содержание |
|---|---|
| [Основы Go](fundamentals.md) | Определение языка, packages/modules, типы, функции, pointers, defer и ошибки |
| [Массивы и slice](arrays-slices.md) | Отличия, len/cap, make, подсрезы, append, copy и shared storage |
| [ООП в Go](oop.md) | Инкапсуляция на уровне package, полиморфизм, композиция и embedding |
| [Интерфейсы](interfaces.md) | Неявная реализация, method sets, assertions и typed nil |
| [Generics](generics.md) | Type parameters, constraints, comparable, ~ и generic types |
| [Runtime](runtime.md) | G/M/P, scheduler, stack/heap, GC, escape analysis и pprof |

## Конкурентность

| Статья | Содержание |
|---|---|
| [Goroutine](goroutines.md) | Отличие от thread, WaitGroup, shared state, cancellation и leaks |
| [Channels, select, sync.Map](concurrency.md) | Буферы, close, nil channels, mutex/RWMutex и конкурентная map |
| [Worker pool](basics.md) | Ограниченное исполнение, context и запись по индексам |
| [Highload middleware](highload.md) | Semaphore, admission control и область лимита |

## Данные и транспорт

| Статья | Содержание |
|---|---|
| [SQL и pool](database.md) | database/sql, Rows, NULL, параметры и транзакция |
| [Идемпотентный consumer](idempotency.md) | Marker и бизнес-эффект в одной транзакции |
| [HTTP](http.md) | Context deadline и response body |
| [gRPC](grpc.md) | Генерация protobuf, server/client и RPC deadline |
| [RabbitMQ](rabbitmq.md) | Ручной ACK |
| [Kafka](kafka.md) | Fetch и commit offset |

## Модель, выпуск и проверки

[DDD aggregate](domain.md) · [Паттерны и ports](patterns.md) · [Тестирование](testing.md) · [Разборы кода и graceful shutdown](practice.md) · [Docker](docker.md) · [GitLab CI](gitlab-ci.md)

Общие механизмы SQL, брокеров и архитектуры собраны в [оглавлении](../TOPICS.md). Примеры отдельных статей независимы; зависимости интеграций разрешаются в соответствующем проекте.
