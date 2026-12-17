# REST endpoint на Laravel

[← PHP](README.md) · [REST API](../common/api/rest.md)

Пример читает заказ только в границе аутентифицированного владельца. Предполагаются Laravel 12.x, настроенный guard api и модель Order с id/user_id/status/total_cents.

Это фрагменты существующего приложения. Каждый именованный тип — отдельный PSR-4 файл.

## Маршрут

Фрагмент routes/api.php:

~~~php
<?php declare(strict_types=1);

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\OrderController;

Route::middleware('auth:api')
    ->get('/orders/{orderId}', [OrderController::class, 'show'])
    ->whereNumber('orderId');
~~~

Итоговый префикс маршрута зависит от bootstrap приложения. Здесь предполагается GET /api/orders/{orderId}.

## DTO представления

Файл app/Application/Orders/OrderView.php:

~~~php
<?php declare(strict_types=1);

namespace App\Application\Orders;

final readonly class OrderView
{
    public function __construct(
        public int $id,
        public string $status,
        public int $totalCents,
    ) {}
}
~~~

## Чтение данных

Файл app/Application/Orders/OrderReader.php:

~~~php
<?php declare(strict_types=1);

namespace App\Application\Orders;

use App\Models\Order;

final class OrderReader
{
    public function getForOwner(int $orderId, int $ownerId): OrderView
    {
        $order = Order::query()
            ->where('id', $orderId)
            ->where('user_id', $ownerId)
            ->firstOrFail();

        return new OrderView(
            id: (int) $order->id,
            status: (string) $order->status,
            totalCents: (int) $order->total_cents,
        );
    }
}
~~~

В этой учебной модели status — строка. При enum cast mapping использует согласованное enum value.

## Controller

Файл app/Http/Controllers/OrderController.php:

~~~php
<?php declare(strict_types=1);

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;
use App\Application\Orders\OrderReader;

final readonly class OrderController
{
    public function __construct(private OrderReader $orders) {}

    public function show(Request $request, int $orderId): JsonResponse
    {
        $ownerId = (int) $request->user('api')->getAuthIdentifier();
        $order = $this->orders->getForOwner($orderId, $ownerId);

        return new JsonResponse([
            'id' => $order->id,
            'status' => $order->status,
            'totalCents' => $order->totalCents,
        ]);
    }
}
~~~

Middleware гарантирует аутентифицированный principal по настроенному guard. Значение ownerId не принимается из тела или query клиента.

Controller преобразует вход и выход, а чтение и ограничение данных находятся в OrderReader. В существующем проекте имена слоёв, error envelope и Resource должны следовать его конвенциям.

## Поведение

Свой заказ возвращает 200. Неаутентифицированный запрос получает 401 по guard-контракту. Чужой/отсутствующий заказ в этой политике возвращает 404 без раскрытия его содержимого.

[Feature-тест](testing.md) проверяет чужой объект. Изменяющий endpoint дополнительно требует входной валидации, допустимого перехода, идемпотентности и транзакционной границы.

## OpenAPI

Schema документации должна сохранять единицы суммы, тип id, варианты status и все ожидаемые ответы. Переименование totalCents или смена значения на рубли является изменением контракта, даже если JSON остаётся валидным.
