# Паттерны на PHP

[← PHP](README.md) · [Описание паттернов](../common/architecture/design-patterns.md)

Каждый именованный тип ниже размещается в отдельном [PSR-4](../common/GLOSSARY.md#term-psr4) файле. Фрагменты находятся в [namespace](../common/GLOSSARY.md#term-namespace) App\Patterns; предполагается соответствующая autoload-конфигурация.

## Контракт отправки

~~~php
<?php declare(strict_types=1);

namespace App\Patterns;

interface NotificationSender
{
    public function send(string $to, string $text): void;
}
~~~

## Adapter

Контракт существующего клиента:

~~~php
<?php declare(strict_types=1);

namespace App\Patterns;

interface LegacyMailer
{
    public function deliver(string $to, string $subject, string $body): void;
}
~~~

[Adapter](../common/GLOSSARY.md#term-adapter) переводит его в нужную приложению операцию:

~~~php
<?php declare(strict_types=1);

namespace App\Patterns;

final readonly class MailAdapter implements NotificationSender
{
    public function __construct(private LegacyMailer $client) {}

    public function send(string $to, string $text): void
    {
        $this->client->deliver($to, 'Order update', $text);
    }
}
~~~

## Decorator

~~~php
<?php declare(strict_types=1);

namespace App\Patterns;

final class CountingSender implements NotificationSender
{
    private int $completed = 0;

    public function __construct(
        private readonly NotificationSender $next,
    ) {}

    public function send(string $to, string $text): void
    {
        $this->next->send($to, $text);
        $this->completed++;
    }

    public function completed(): int
    {
        return $this->completed;
    }
}
~~~

Wrapper добавляет счётчик успешно завершившихся вызовов и сохраняет интерфейс. Повторять send автоматически он не пытается: доставка может иметь неидемпотентный эффект.

## Factory Method

Общий процесс использует переопределяемый метод создания:

~~~php
<?php declare(strict_types=1);

namespace App\Patterns;

abstract class NotificationCreator
{
    abstract protected function createSender(): NotificationSender;

    final public function notify(string $to, string $text): void
    {
        $this->createSender()->send($to, $text);
    }
}
~~~

Конкретный creator выбирает реализацию:

~~~php
<?php declare(strict_types=1);

namespace App\Patterns;

final class EmailNotificationCreator extends NotificationCreator
{
    public function __construct(private readonly LegacyMailer $client) {}

    protected function createSender(): NotificationSender
    {
        return new MailAdapter($this->client);
    }
}
~~~

Это Factory Method: базовый процесс делегирует создание. Для одного фиксированного Sender обычная constructor injection может быть проще.

## Observer

Событие — факт:

~~~php
<?php declare(strict_types=1);

namespace App\Patterns;

final readonly class OrderPaid
{
    public function __construct(public int $orderId) {}
}
~~~

Локальный dispatcher вызывает подписчиков:

~~~php
<?php declare(strict_types=1);

namespace App\Patterns;

final class OrderPaidDispatcher
{
    /** @var list<\Closure(OrderPaid): void> */
    private array $listeners = [];

    public function subscribe(\Closure $listener): void
    {
        $this->listeners[] = $listener;
    }

    public function dispatch(OrderPaid $event): void
    {
        foreach ($this->listeners as $listener) {
            $listener($event);
        }
    }
}
~~~

Подписчик передаётся как `static function (OrderPaid $event): void { ... }` с реальной реализацией приложения. Исключение listener в этом простом dispatcher прерывает дальнейший обход; политика ошибок должна быть явной.

Вызов существует только внутри процесса. После падения незавершённые listeners не восстановятся автоматически. Для внешней доставки используется [outbox](../common/GLOSSARY.md#term-outbox).

## Strategy, State и Command

[Тариф доставки](oop-solid.md) демонстрирует Strategy через интерфейс. State выражает поведение допустимых состояний, например запрет редактирования paid-заказа.

Command представляет намерение выполнить действие. [Job](../common/GLOSSARY.md#term-job) экспорта может быть command, но его сериализация и очередь требуют отдельного [retry](../common/GLOSSARY.md#term-retry)/idempotency-контракта.

Использование интерфейса не требует превращать каждую функцию в отдельный паттерн.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](principles.md)**<br>KISS, DRY и YAGNI на PHP | [PHP и Laravel](README.md) | **[Далее →](practice.md)**<br>Разборы PHP и Laravel |

<!-- section-nav:end -->
