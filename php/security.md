# Авторизация и безопасные запросы в Laravel

[← PHP и Laravel](README.md) · [Главная](../README.md)

Модель доступа и границы доверия: [общий раздел безопасности](../common/architecture/security.md).

## Код: выборка в границе владельца

Фрагмент [repository](../common/GLOSSARY.md#term-repository) существующего Laravel-приложения:

~~~php
<?php declare(strict_types=1);

use App\Models\Order;

final class OrderRepository
{
    public function getForOwner(int $orderId, int $ownerId): Order
    {
        return Order::query()
            ->where('id', $orderId)
            ->where('user_id', $ownerId)
            ->firstOrFail();
    }
}
~~~

`ownerId` передаётся из проверенного серверного [principal](../common/GLOSSARY.md#term-principal). Маршрут также защищён [middleware](../common/GLOSSARY.md#term-middleware) аутентификации. Для административного доступа нужен отдельный разрешённый сценарий; нельзя принимать произвольный ownerId из тела.

## Код: allowlist сортировки

Фрагмент метода с уже валидированным request-параметром:

~~~php
$columns = [
    'newest' => 'created_at',
    'amount' => 'total_cents',
];
$column = $columns[$sort] ?? 'created_at';

$query->orderByDesc($column)->orderByDesc('id');
~~~

Значения фильтров передаются параметрами query builder. Не передавай клиентскую строку в orderByRaw.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](rest-api.md)**<br>REST endpoint на Laravel | [PHP и Laravel](README.md) | **[Далее →](testing.md)**<br>Тестирование Laravel |

<!-- section-nav:end -->
