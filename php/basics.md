# Деньги и неизменяемые значения в PHP

[← PHP и Laravel](README.md) · [Главная](../README.md)

Денежная сумма хранит количество минимальных денежных единиц и код валюты. Модель ниже проверяет допустимость суммы, совпадение валют при сложении и переполнение.

Используемые возможности языка: [строгая типизация](fundamentals.md#strict-types), [ограничения readonly](interfaces.md#final-readonly), [объект-значение](../common/GLOSSARY.md#term-value-object).

## Код: денежная сумма

Самостоятельный пример, PHP 8.2+. Сохрани как `money.php`.

~~~php
<?php declare(strict_types=1);

final readonly class Money
{
    public function __construct(
        public int $minorUnits,
        public string $currency,
    ) {
        if ($minorUnits < 0 || !preg_match('/^[A-Z]{3}$/D', $currency)) {
            throw new InvalidArgumentException('Invalid money value');
        }
    }

    public function add(self $other): self
    {
        if ($this->currency !== $other->currency) {
            throw new InvalidArgumentException('Currency mismatch');
        }
        if ($other->minorUnits > PHP_INT_MAX - $this->minorUnits) {
            throw new OverflowException('Amount is too large');
        }

        return new self($this->minorUnits + $other->minorUnits, $this->currency);
    }
}

$total = (new Money(199, 'RUB'))->add(new Money(101, 'RUB'));
if ($total->minorUnits !== 300) {
    throw new RuntimeException('Unexpected total');
}
echo $total->minorUnits . PHP_EOL;
~~~

Из папки с файлом: `php money.php`. Ожидается `300`.

Хранение в целых числах устраняет неточность двоичного представления многих десятичных дробей. Здесь единица — копейка, суммы неотрицательные. Для возвратов, валют с другой точностью и округления нужны дополнительные правила. Регулярное выражение проверяет формат кода, а не справочник валют.

## Границы модели Money

Неотрицательная сумма и одинаковая валюта проверяются кодом модели. Readonly защищает присваивание, но не обеспечивает правила округления, валютного обмена или возврата. Переполнение должно приводить к явной ошибке; нулевая сумма остаётся допустимой.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](runtime.md)**<br>Выполнение PHP и память | [PHP и Laravel](README.md) | **[Далее →](laravel-components.md)**<br>Компоненты Laravel |

<!-- section-nav:end -->
