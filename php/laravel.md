# Laravel

[← PHP и Laravel](README.md) · [Главная](../README.md)

**Laravel** — PHP framework с маршрутизацией, контейнером зависимостей, ORM, очередями и другими компонентами backend. Примеры ориентированы на Laravel 12.x.

[REST endpoint](rest-api.md) · [Тестирование](testing.md) · [Outbox](../common/messaging/outbox-inbox.md)

## Жизненный цикл HTTP-запроса

Front controller загружает приложение; bootstrap и providers настраивают зависимости, middleware обрабатывают запрос, router выбирает маршрут, controller вызывает сценарий. Ответ проходит обратную часть middleware. Авторизация, валидация, транзакция и логирование должны иметь явные границы в этом lifecycle.

## Время жизни зависимостей: bind, singleton, scoped

`bind` создаёт экземпляр при разрешении зависимости. `singleton` возвращает один экземпляр в контейнере. `scoped` ограничивает время жизни текущим lifecycle, например запросом Octane или job поддерживаемого worker. Не сохраняй пользователя запроса в singleton; учитывай режим запуска.

## Eager loading и проблема N+1

`with` заранее загружает отношения для коллекции, `withCount` получает количества без загрузки объектов. Обращения к другим незагруженным отношениям всё ещё создают N+1. Проверяй итоговое число запросов и память. [Relationships](https://laravel.com/docs/12.x/eloquent-relationships).

## Dispatch после commit и окно потери события

Он откладывает dispatch до commit, чтобы worker видел зафиксированные данные. Процесс всё ещё может упасть после commit и до публикации. Для устойчивой передачи намерения нужен outbox. [Jobs and transactions](https://laravel.com/docs/12.x/queues#jobs-and-database-transactions).

## Timeout, повторная выдача и число попыток

Timeout ограничивает исполнение; `retry_after` у поддерживающих его соединений определяет, когда зависшую зарезервированную job выдать снова; `tries` ограничивает попытки. Timeout делают короче retry_after с запасом. Сетевые вызовы получают отдельные таймауты. У SQS и сторонних RabbitMQ-драйверов механизм другой. Ошибка попытки не всегда означает финальный `failed`. [Queues](https://laravel.com/docs/12.x/queues).

## Код: список без N+1

Фрагмент класса чтения. Нужна модель `App\Models\Order` с отношениями `customer` и `items`. `ownerId` берётся из аутентифицированного контекста.

~~~php
<?php declare(strict_types=1);

use App\Models\Order;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;

final class OrderList
{
    public function forOwner(int $ownerId): LengthAwarePaginator
    {
        return Order::query()
            ->where('user_id', $ownerId)
            ->with('customer:id,name')
            ->withCount('items')
            ->orderByDesc('id')
            ->paginate(20);
    }
}
~~~

В основной выборке оставлен `customer_id` для сопоставления отношения. Resource использует уже загруженные поля. Для высокого offset обсуди `cursorPaginate`.

## Код: переход состояния и outbox

Фрагмент use case. Нужны `orders(id,user_id,status)`, `outbox_events(id,type,payload,created_at)` и доменное исключение `OrderAlreadyChanged`.

~~~php
<?php declare(strict_types=1);

use Illuminate\Support\Str;
use Illuminate\Database\ConnectionInterface;

final readonly class PayOrder
{
    public function __construct(private ConnectionInterface $db) {}

    public function handle(int $orderId, int $ownerId): void
    {
        $this->db->transaction(function () use ($orderId, $ownerId): void {
            $changed = $this->db->table('orders')
                ->where('id', $orderId)
                ->where('user_id', $ownerId)
                ->where('status', 'pending')
                ->update(['status' => 'paid']);

            if ($changed !== 1) {
                throw new OrderAlreadyChanged();
            }

            $this->db->table('outbox_events')->insert([
                'id' => (string) Str::uuid(),
                'type' => 'order.paid.v1',
                'payload' => json_encode(
                    ['order_id' => $orderId],
                    JSON_THROW_ON_ERROR,
                ),
                'created_at' => now(),
            ]);
        });
    }
}
~~~

Это запись подтверждённого факта, а не вызов платёжной системы. Подлинность уведомления оплаты проверяется до сценария. Повторный вызов здесь даёт конфликт; возврат прежнего результата требует idempotency key и сохранённого ответа. Отдельный publisher доставляет outbox с подтверждением, допуская повторы.

## Границы транзакции

Проверки сценария охватывают владельца, повторный вызов, ошибку вставки outbox и конкурентную смену статуса. Rollback откатывает локальную запись и outbox, но не может отменить ранее выполненное внешнее списание.

**Типичная ошибка:** считать, что rollback SQL отменит внешнее списание денег.
