# ООП и SOLID: примеры на PHP

[← PHP и Laravel](README.md) · [Главная](../README.md)

Принципы и контракты: [ООП и SOLID](../common/architecture/oop-solid.md).

## Код: цена доставки через контракт

Фрагменты существующего PHP-приложения. Каждый блок — отдельный [PSR-4](../common/GLOSSARY.md#term-psr4) файл; автозагрузка `App\` должна быть настроена.

`app/Contracts/ShippingRate.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Contracts;

interface ShippingRate
{
    public function quote(int $weightGrams): int;
}
~~~

`app/Shipping/FlatShippingRate.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Shipping;

use App\Contracts\ShippingRate;

final class FlatShippingRate implements ShippingRate
{
    public function quote(int $weightGrams): int
    {
        if ($weightGrams <= 0) {
            throw new \InvalidArgumentException('Weight must be positive');
        }
        return $weightGrams <= 1000 ? 30000 : 50000;
    }
}
~~~

`app/Checkout/DeliveryPrice.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Checkout;

use App\Contracts\ShippingRate;

final readonly class DeliveryPrice
{
    public function __construct(private ShippingRate $shippingRate) {}

    public function calculate(int $weightGrams): int
    {
        return $this->shippingRate->quote($weightGrams);
    }
}
~~~

Контракт: положительный вес в граммах, результат — неотрицательная сумма в копейках. Все реализации должны соблюдать эти условия. Биндинг находится в [composition root](../common/GLOSSARY.md#term-composition-root), например provider Laravel. Для подключения тарифа провайдера не нужно менять DeliveryPrice.

## Контракт тарифа

Все реализации принимают положительный вес и возвращают сумму в одинаковых единицах. Некорректный вес — нарушение входного контракта, недоступность провайдера — инфраструктурная ошибка. Интерфейс полезен при нескольких реализациях; для одного простого правила может быть достаточно функции.

**Типичная ошибка:** объяснять SRP как «один метод на класс» или OCP как запрет на изменение любого существующего файла.

## S — Single Responsibility Principle

ShippingRate описывает правило тарифа. DeliveryPrice использует его, а [HTTP](../common/GLOSSARY.md#term-http) [adapter](../common/GLOSSARY.md#term-adapter) провайдера отдельно отвечает за сетевой формат. Изменение протокола провайдера не должно переписывать правило расчёта.

## O — Open/Closed Principle

WeightBasedRate может реализовать ShippingRate, не меняя DeliveryPrice. Биндинг выбирается снаружи. Это расширение конкретного места вариативности, а не запрет исправлять существующий код.

## L — Liskov Substitution Principle

Любой ShippingRate принимает допустимый положительный вес и возвращает сумму в копейках. Реализация, которая неожиданно возвращает рубли или запрещает часть согласованного входа, нарушает контракт при сохранённой PHP-сигнатуре.

## I — Interface Segregation Principle

Клиенту расчёта нужен quote. Он не должен зависеть от административного управления договорами провайдера. Связные дополнительные операции выносятся в контракт их собственных потребителей.

## D — Dependency Inversion Principle

DeliveryPrice знает ShippingRate, а concrete adapter реализует эту потребность. [Framework](../common/GLOSSARY.md#term-framework) provider выбирает реализацию. Constructor injection передаёт объект, а DIP определяет, от чьего контракта зависит правило.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](sentry.md)**<br>Sentry для PHP и Laravel | [PHP и Laravel](README.md) | **[Далее →](principles.md)**<br>KISS, DRY и YAGNI на PHP |

<!-- section-nav:end -->
