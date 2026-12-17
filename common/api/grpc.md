# gRPC и Protocol Buffers

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

**[gRPC](../GLOSSARY.md#term-grpc)** — [RPC](../GLOSSARY.md#term-rpc) [framework](../GLOSSARY.md#term-framework): клиент вызывает описанный удалённый метод, а сгенерированный код преобразует сообщения и сетевой обмен.

Типичный контракт записывается в [Protocol Buffers](../GLOSSARY.md#term-protobuf), сообщения передаются в protobuf-формате, а транспорт использует [HTTP](../GLOSSARY.md#term-http)/2. Возможны другие [codecs](../GLOSSARY.md#term-codec) и режимы, поэтому gRPC и protobuf — связанные, но разные понятия.

## RPC и контракт

Сервис задаёт доступные методы, входные/выходные сообщения и их типы. Генератор создаёт [client stub](../GLOSSARY.md#term-stub) и server [interface](../GLOSSARY.md#term-interface) для выбранного языка.

Удалённый вызов остаётся сетевой операцией: [timeout](../GLOSSARY.md#term-timeout), недоступность и потерянный ответ нельзя считать обычным локальным исключением без побочных эффектов.

## Четыре вида вызова

| Вид | Вход | Выход | Пример |
|---|---|---|---|
| Unary | Одно сообщение | Одно сообщение | Получить заказ |
| Server streaming | Одно сообщение | Поток сообщений | Следить за статусом |
| Client streaming | Поток сообщений | Одно сообщение | Отправить пакет измерений |
| Bidirectional streaming | Поток сообщений | Поток сообщений | Двусторонний обмен |

Внутри одного RPC stream gRPC сохраняет порядок сообщений каждого направления. Между независимыми RPC нет общей гарантии бизнес-порядка. [Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/).

## Protobuf-схема

Файл `proto/orders/v1/orders.proto`:

~~~protobuf
syntax = "proto3";

package orders.v1;
option go_package = "example.com/backend/gen/orders/v1;ordersv1";

service OrdersService {
  rpc GetOrder(GetOrderRequest) returns (Order);
}

message GetOrderRequest {
  int64 id = 1;
}

message Order {
  int64 id = 1;
  string status = 2;
  int64 total_cents = 3;
  string currency = 4;
  optional string comment = 5;
}
~~~

Числа справа — field numbers, используемые wire format. Это не порядок отображения и не version number.

Total_cents задаёт явную единицу денег. Optional позволяет различать отсутствие comment и присутствующую пустую строку в [API](../GLOSSARY.md#term-api), поддерживающем presence.

## Совместимость protobuf

Новые поля получают новые номера. Удалённые номера и имена резервируются, чтобы их случайно не использовать с новым смыслом. Изменение типа требует проверки wire compatibility и прикладной семантики.

Proto3 scalar без explicit presence часто возвращает default value, например 0; это не доказывает, что пользователь явно передал ноль. Для PATCH-подобных операций полезны explicit presence и FieldMask.

JSON-представление protobuf имеет собственные правила, поэтому бинарная совместимость не равна совместимости произвольного JSON API. [Proto3 guide](https://protobuf.dev/programming-guides/proto3/).

## Deadline и cancellation

Deadline ограничивает общее время RPC. По умолчанию deadline может отсутствовать, поэтому клиент задаёт явный реалистичный бюджет.

Истечение deadline прекращает ожидание клиента, но не доказывает отсутствие бизнес-эффекта. Серверная работа должна обрабатывать отмену, а изменение данных — иметь подходящую [идемпотентность](../GLOSSARY.md#term-idempotency). [gRPC deadlines](https://grpc.io/docs/guides/deadlines/).

Вложенные вызовы используют оставшийся бюджет, а не каждый начинают новый полный timeout.

## Status codes

| Код | Смысл |
|---|---|
| OK | Успех |
| INVALID_ARGUMENT | Некорректный аргумент независимо от текущего состояния |
| NOT_FOUND | Ресурс отсутствует |
| ALREADY_EXISTS | Создаваемый ресурс уже существует |
| FAILED_PRECONDITION | Текущее состояние не допускает операцию |
| ABORTED | Операция отменена из-за конфликта/координации |
| UNAUTHENTICATED | Нет подходящей аутентификации |
| PERMISSION_DENIED | Нет разрешения |
| RESOURCE_EXHAUSTED | Превышен ресурсный лимит |
| DEADLINE_EXCEEDED | Истёк deadline |
| UNAVAILABLE | Временная недоступность по контракту |
| INTERNAL | Неожиданная внутренняя ошибка |

Нужный [retry](../GLOSSARY.md#term-retry) определяется операцией, причиной и оставшимся бюджетом. Любой UNAVAILABLE не разрешает безусловно повторить charge.

## Metadata и interceptors

[Metadata](../GLOSSARY.md#term-metadata) передаёт контекст аутентификации, [correlation id](../GLOSSARY.md#term-correlation-id) и tracing. Оно не шифруется само по себе; защищённый транспорт настраивается отдельно.

[Interceptors](../GLOSSARY.md#term-interceptor) решают сквозные задачи: аутентификацию, метрики, логирование и преобразование ошибок. Авторизация конкретного заказа всё равно проверяется в прикладном сценарии.

## Балансировка и соединения

gRPC channel переиспользует соединения и может выполнять много RPC streams. Балансировка только [TCP](../GLOSSARY.md#term-tcp)-соединений способна распределить реальную работу неравномерно.

Нужны подходящие resolver/load-balancing policy или [proxy](../GLOSSARY.md#term-proxy) с пониманием gRPC. Keepalive и health checks имеют собственные настройки; они не являются подтверждением выполнения бизнес-операции.

## Streaming и flow control

Flow control ограничивает скорость передачи, но не заменяет bounded buffers приложения. Медленный [consumer](../GLOSSARY.md#term-consumer), большие сообщения и бесконтрольное накопление результатов способны исчерпать память.

Повтор после разрыва stream требует прикладной позиции, идентификаторов и восстановления. Поток сам по себе не является durable журналом.

## REST и gRPC

| Критерий | HTTP JSON API в REST-стиле | gRPC |
|---|---|---|
| Контракт | Часто OpenAPI | Обычно protobuf service |
| Представление | Часто JSON | Обычно protobuf binary |
| Клиенты | Широкая поддержка HTTP/browser tooling | Generated clients и соответствующий transport |
| Streaming | [SSE](../GLOSSARY.md#term-sse)/WebSocket/другие способы | Встроенные модели streaming RPC |
| Отладка | Доступны обычные HTTP-инструменты | Нужен контракт или reflection и подходящий инструмент |
| Совместимость | Семантика HTTP и schema контракта | Wire contract protobuf и семантика методов |

Выбор зависит от клиентов, инфраструктуры, объёма обмена и эксплуатации. Сам протокол не гарантирует производительность при медленном SQL или плохих границах сервисов.

[Клиент и сервер на Go](../../go/grpc.md).

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](rest.md)**<br>REST API | [API](../../TOPICS.md#api) | Конец раздела |

<!-- section-nav:end -->
