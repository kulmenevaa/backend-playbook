# Компоненты Laravel

[← PHP](README.md) · [Сценарии Laravel](laravel.md)

Laravel предоставляет инфраструктурные компоненты; бизнес-правило остаётся ответственностью приложения. Понимание компонента включает его [lifecycle](../common/GLOSSARY.md#term-lifecycle) и границу гарантий.

## Router

Router сопоставляет [HTTP](../common/GLOSSARY.md#term-http)-метод и URI с обработчиком. Ограничения параметров задают допустимый формат маршрута, но не право доступа к объекту.

Route model [binding](../common/GLOSSARY.md#term-binding) может загрузить модель. Прикладная policy всё равно должна ограничить чтение и изменение чужих данных.

## Middleware

[Middleware](../common/GLOSSARY.md#term-middleware) выполняет действия до/после следующего HTTP-слоя: authentication, request id, [rate limit](../common/GLOSSARY.md#term-rate-limit) и другие задачи.

Порядок влияет на поведение. Пользовательский контекст должен быть установлен до компонента, который на него рассчитывает.

## Request и FormRequest

Request представляет HTTP-вход. FormRequest объединяет правила валидации и проверку разрешения запроса в выбранной модели проекта.

Validating поля не делает весь request безопасным для массового присваивания. [DTO](../common/GLOSSARY.md#term-dto) содержит только согласованные значения; owner/role/status из недоверенного ввода не становятся разрешёнными автоматически.

Отсутствующее поле и null разделяются там, где [API](../common/GLOSSARY.md#term-api) различает «не менять» и «очистить».

## Controller

Controller принимает валидированный ввод, преобразует его в command/DTO, вызывает сценарий и формирует ответ.

Тяжёлые SQL и внешние вызовы можно вынести в прикладной слой с явной ответственностью. Число слоёв выбирается по сложности и правилам проекта.

## Service Container

[Контейнер зависимостей](../common/GLOSSARY.md#term-service-container) создаёт объекты и передаёт им нужные зависимости. Конкретный класс с доступными конструкторами часто может быть создан автоматически; [interface](../common/GLOSSARY.md#term-interface) требует binding.

Фрагмент метода register существующего provider:

~~~php
$this->app->bind(
    \App\Contracts\ShippingRate::class,
    \App\Shipping\FlatShippingRate::class,
);
~~~

Используются типы из [SOLID-примера](oop-solid.md). Container должен знать, какую реализацию передать клиенту. [Laravel container](https://laravel.com/docs/12.x/container).

Bind, singleton и scoped задают время жизни и переиспользование; они не делают любой сервис stateless.

## Service Provider

Provider регистрирует bindings и bootstrap-настройки компонентов. Register описывает регистрацию зависимостей; boot выполняется на этапе загрузки приложения с готовой необходимой инфраструктурой.

Долгий сетевой запрос при каждом bootstrap может увеличить startup и время обработки.

## Eloquent и Query Builder

Eloquent связывает модели с persistence и отношениями. Query Builder строит SQL без обязательной полной модели.

Ни один из них не заменяет понимание [индексов](../common/GLOSSARY.md#term-index), планов, [locks](../common/GLOSSARY.md#term-lock) и числа запросов. [Подробности ORM](eloquent.md).

## Resource

API Resource задаёт представление ответа. Он не должен неожиданно выполнять много дополнительных lazy queries и раскрывать внутренние поля.

Response contract отделяется от хранения: schema таблицы может измениться без обязательного копирования всех полей в JSON.

## Events и listeners

Event описывает факт или сигнал, listeners реагируют. Синхронный listener выполняется в текущем процессе; queued listener создаёт отдельную границу исполнения.

Dispatch после [commit](../common/GLOSSARY.md#term-commit) не обеспечивает сохранность между commit и publish. Для обязательного события используется [outbox](../common/GLOSSARY.md#term-outbox).

## Jobs и queues

[Job](../common/GLOSSARY.md#term-job) сериализует необходимые данные и исполняется [worker](../common/GLOSSARY.md#term-worker). Модели могут восстанавливаться из БД позднее, поэтому переданные ссылки не равны [snapshot](../common/GLOSSARY.md#term-snapshot) исходных полей.

Не следует помещать произвольный открытый connection или request в [payload](../common/GLOSSARY.md#term-payload). Обработчик учитывает [retries](../common/GLOSSARY.md#term-retry) и [идемпотентность](../common/GLOSSARY.md#term-idempotency).

## Scheduler

[Scheduler](../common/GLOSSARY.md#term-scheduler) определяет запуск периодических команд. Несколько [replicas](../common/GLOSSARY.md#term-replica) scheduler без согласованного lock могут выполнить одну команду несколько раз.

Lock против перекрытия и lock «один сервер» имеют собственную область хранения и срок жизни. Периодическое действие всё равно может требовать идемпотентности.

## Config и env

Env задаёт внешнюю конфигурацию; config-файлы формируют значения приложения. При config caching чтение env в произвольном бизнес-коде может отличаться от ожиданий.

Секреты не помещаются в репозиторий и публичный response. [CLI](../common/GLOSSARY.md#term-cli) и worker проверяют фактическую конфигурацию своего окружения.

## Facade и DI

Laravel facade даёт статический [proxy](../common/GLOSSARY.md#term-proxy) к container service. Constructor injection делает обязательные зависимости заметными в сигнатуре.

Способ доступа выбирается по границам и конвенциям проекта. Facade не делает инфраструктуру частью чистого доменного контракта.

## Migration, factory и seeder

Migration изменяет схему. Factory создаёт тестовые/учебные записи. Seeder наполняет данными по сценарию.

Миграция большого production-набора требует оценки locks, [backfill](../common/GLOSSARY.md#term-backfill) и совместимости старых процессов. Быстрый локальный запуск на пустой таблице не доказывает безопасный [rollout](../common/GLOSSARY.md#term-rollout).

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](basics.md)**<br>Деньги и неизменяемые значения в PHP | [PHP и Laravel](README.md) | **[Далее →](eloquent.md)**<br>Eloquent и доступ к данным |

<!-- section-nav:end -->
