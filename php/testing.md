# Тестирование Laravel

[← PHP и Laravel](README.md) · [Главная](../README.md)

Виды проверок и конкурентные сценарии: [общий раздел тестирования](../common/architecture/testing.md).

## Код: тест доступа к чужому заказу

Фрагмент `tests/Feature/ShowOrderTest.php` существующего Laravel-приложения. Нужны factories User/Order, маршрут `GET /api/orders/{id}` и согласованный контракт 404 для чужого объекта. Guard `api` должен быть настроен в приложении.

~~~php
<?php declare(strict_types=1);

namespace Tests\Feature;

use Tests\TestCase;
use App\Models\User;
use App\Models\Order;
use PHPUnit\Framework\Attributes\Test;
use Illuminate\Foundation\Testing\RefreshDatabase;

final class ShowOrderTest extends TestCase
{
    use RefreshDatabase;

    #[Test]
    public function hidesAnotherUsersOrder(): void
    {
        $viewer = User::factory()->create();
        $owner = User::factory()->create();
        $order = Order::factory()->create(['user_id' => $owner->id]);

        $this->actingAs($viewer, 'api')
            ->getJson('/api/orders/' . $order->id)
            ->assertNotFound();
    }
}
~~~

Запуск из корня Laravel-приложения: `php artisan test --filter=ShowOrderTest`. Если приложение находится в `src/`, сначала `cd src`. Для текущего репозитория документации Laravel не установлен. [API](../common/GLOSSARY.md#term-api) [assertions](../common/GLOSSARY.md#term-assertion): [HTTP tests](https://laravel.com/docs/12.x/http-tests).

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](security.md)**<br>Авторизация и безопасные запросы в Laravel | [PHP и Laravel](README.md) | **[Далее →](sentry.md)**<br>Sentry для PHP и Laravel |

<!-- section-nav:end -->
