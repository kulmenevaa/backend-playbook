# Clean Architecture

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

**Clean Architecture** отделяет бизнес-правила от механизмов ввода/вывода. Основное правило: зависимости исходного кода направлены к более внутренним правилам.

[HTTP](../GLOSSARY.md#term-http), [ORM](../GLOSSARY.md#term-orm), [брокер](../GLOSSARY.md#term-broker) и [framework](../GLOSSARY.md#term-framework) являются деталями внешнего слоя. [Dependency Rule](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html).

## Слои

| Слой | Ответственность |
|---|---|
| Domain / [Entities](../GLOSSARY.md#term-entity) | [Инварианты](../GLOSSARY.md#term-invariant) и общие бизнес-правила |
| Application / [Use Cases](../GLOSSARY.md#term-use-case) | Сценарии приложения и требуемые ports |
| [Interface](../GLOSSARY.md#term-interface) [Adapters](../GLOSSARY.md#term-adapter) | Преобразование HTTP, persistence и внешних контрактов |
| Frameworks / Drivers | Реальные БД, framework, network clients |

Это смысловые границы. Не каждый проект требует ровно четыре каталога и интерфейс для каждой функции.

## Поток управления и зависимости

~~~mermaid
flowchart LR
    Controller[HTTP Controller] --> UseCase[PayOrder use case]
    UseCase --> Port[OrderRepository port]
    Adapter[PostgreSQL adapter] -. implements .-> Port
    Adapter --> DB[(PostgreSQL)]
~~~

Во время исполнения use case может получить данные от adapter. На уровне исходных зависимостей adapter знает внутренний port, а use case не знает конкретный PostgreSQL-класс.

## Input и output

Use case принимает простые типы или собственный command [DTO](../GLOSSARY.md#term-dto). Laravel Request, Eloquent Builder и [gRPC](../GLOSSARY.md#term-grpc)-generated transport message не должны незаметно стать обязательной внутренней моделью, если заявлена строгая независимость этого слоя.

Ответ use case преобразуется в HTTP Resource или [protobuf](../GLOSSARY.md#term-protobuf) response во внешней границе.

## Composition Root

Сборка конкретных зависимостей выполняется снаружи: provider Laravel, main Go или другой bootstrap.

~~~text
main / provider:
    repository = PostgreSQLOrderRepository(connection)
    use_case = PayOrder(repository, unit_of_work)
    controller = OrderController(use_case)
~~~

Это схема сборки. Service locator внутри каждого бизнес-метода скрывает зависимости и затрудняет тестирование.

## Транзакционная граница

Use case должен определить атомарность сценария. Реальный connection/transaction может предоставляться adapter или [Unit of Work](../GLOSSARY.md#term-unit-of-work), но все участвующие операции обязаны использовать одну согласованную [транзакцию](../GLOSSARY.md#term-transaction).

Два [repository](../GLOSSARY.md#term-repository) с независимыми connections не становятся атомарными из-за соседства внутри одного use case.

[Outbox](../GLOSSARY.md#term-outbox) сохраняется в той же транзакции. Внешний HTTP остаётся отдельной границей отказа.

## Тестирование

Domain проверяется без HTTP/SQL. Use case проверяется на его входах, решениях и требуемых эффектах. Adapter отдельно проверяется на реальной [СУБД](../GLOSSARY.md#term-dbms) и её [constraints](../GLOSSARY.md#term-constraint)/locks.

Полная подмена adapters не доказывает корректности их реализации.

## Hexagonal Architecture

Ports and Adapters выражает сходную идею через входные/выходные ports. REST, gRPC и command line могут запускать один прикладной сценарий через разные входные adapters.

Смена способа вызова не должна копировать бизнес-правило в новый controller.

## Практические компромиссы

Строгая независимость требует [преобразований данных](../GLOSSARY.md#term-data-mapping) между слоями и дополнительного кода. Для простого CRUD тесная интеграция с фреймворком может быть осознанным выбором.

Наличие каталогов Domain/Application не доказывает Clean Architecture, если Domain напрямую выполняет SQL или читает текущий HTTP Request.

[Пример границы на Go](../../go/patterns.md) · [SOLID](oop-solid.md) · [DDD](ddd.md)

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](ddd.md)**<br>DDD — Domain-Driven Design | [Архитектура](../../TOPICS.md#архитектура) | **[Далее →](monolith-microservices.md)**<br>Монолит, микросервисы и распределённые системы |

<!-- section-nav:end -->
