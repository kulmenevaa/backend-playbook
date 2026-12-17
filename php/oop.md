# ООП в PHP: инкапсуляция, полиморфизм и наследование

[← PHP](README.md) · [Классы и интерфейсы](interfaces.md) · [SOLID](oop-solid.md)

**Объектно-ориентированное программирование** организует состояние и операции над ним через объекты с определёнными контрактами. В PHP доступны классы, [интерфейсы](../common/GLOSSARY.md#term-interface), наследование и [трейты](../common/GLOSSARY.md#term-trait).

Примеры рассчитаны на PHP 8.2+. Каждый именованный тип размещается в отдельном указанном файле. Приведённые запускные файлы подключают зависимости явно.

<a id="class-object"></a>

## Класс и объект

Класс задаёт поля и методы. Объект — экземпляр со своим состоянием. Конструктор формирует начальное состояние, а методы определяют допустимые действия.

Два объекта одного класса могут содержать разные данные. Две переменные могут также обращаться к одному экземпляру; обычное присваивание объекта не создаёт clone.

## Инкапсуляция

[Инкапсуляция](../common/GLOSSARY.md#term-encapsulation) скрывает детали и защищает правила изменения. Счёт не предоставляет setter произвольного баланса, а разрешает проверенную операцию Withdraw.

Файл `app/Oop/Account.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Oop;

final class Account
{
    public function __construct(private int $balanceCents)
    {
        if ($balanceCents < 0) {
            throw new \InvalidArgumentException('Balance must not be negative');
        }
    }

    public function withdraw(int $amountCents): void
    {
        if ($amountCents <= 0 || $amountCents > $this->balanceCents) {
            throw new \InvalidArgumentException('Invalid withdrawal');
        }
        $this->balanceCents -= $amountCents;
    }

    public function balanceCents(): int
    {
        return $this->balanceCents;
    }
}
~~~

Файл `account-demo.php`:

~~~php
<?php declare(strict_types=1);

require __DIR__ . '/app/Oop/Account.php';

$account = new \App\Oop\Account(1000);
$account->withdraw(300);

echo $account->balanceCents() . PHP_EOL;
~~~

Из папки с файлами: `php account-demo.php`. Ожидается 700. Некорректное списание не меняет баланс.

Это локальная модель, а не протокол платежа и не защита от двух параллельных записей в БД.

<a id="visibility"></a>

## Видимость: public, protected и private

| Видимость | Доступ |
|---|---|
| public | Код клиентов и семейства класса |
| protected | Код класса и его иерархии |
| private | Область класса, объявившего член |

Private — ограничение обычного доступа на уровне языка, а не средство защиты от Reflection или выполнения недоверенного кода в процессе.

Protected увеличивает связность с наследниками. Изменяемое protected-поле можно сделать доступным для обхода [инварианта](../common/GLOSSARY.md#term-invariant).

## Абстракция

Абстракция показывает нужное поведение и скрывает детали. Клиенту отправки важна операция send, а не формат [HTTP](../common/GLOSSARY.md#term-http)-заголовков конкретного провайдера.

Абстракция — общая идея проектирования. Она может выражаться интерфейсом, обычным классом или функцией; ключевое слово abstract нужно не всегда.

## Полиморфизм через интерфейс

Файл `app/Oop/Notifier.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Oop;

interface Notifier
{
    public function format(string $text): string;
}
~~~

Файл `app/Oop/EmailNotifier.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Oop;

final class EmailNotifier implements Notifier
{
    public function format(string $text): string
    {
        return 'email: ' . $text;
    }
}
~~~

Файл `app/Oop/SmsNotifier.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Oop;

final class SmsNotifier implements Notifier
{
    public function format(string $text): string
    {
        return 'sms: ' . $text;
    }
}
~~~

Файл `polymorphism-demo.php`:

~~~php
<?php declare(strict_types=1);

require __DIR__ . '/app/Oop/Notifier.php';
require __DIR__ . '/app/Oop/EmailNotifier.php';
require __DIR__ . '/app/Oop/SmsNotifier.php';

function announce(\App\Oop\Notifier $notifier): void
{
    echo $notifier->format('order paid') . PHP_EOL;
}

announce(new \App\Oop\EmailNotifier());
announce(new \App\Oop\SmsNotifier());
~~~

`php polymorphism-demo.php` выводит email: order paid и sms: order paid на разных строках.

Функция принимает контракт и вызывает нужную реализацию. Пример форматирует строки и не выполняет внешнюю отправку.

## Наследование классов

Наследование через extends создаёт отношение подтипа: экземпляр потомка может передаваться вместо родителя при сохранении поведенческого контракта. PHP допускает одного непосредственного родителя класса. [Наследование PHP](https://www.php.net/manual/en/language.oop5.inheritance.php).

Файл `app/Oop/Report.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Oop;

class Report
{
    public function title(): string
    {
        return 'Report';
    }

    public function heading(): string
    {
        return '[' . $this->title() . ']';
    }
}
~~~

Файл `app/Oop/SalesReport.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Oop;

final class SalesReport extends Report
{
    public function title(): string
    {
        return 'Sales';
    }
}
~~~

Файл `inheritance-demo.php`:

~~~php
<?php declare(strict_types=1);

require __DIR__ . '/app/Oop/Report.php';
require __DIR__ . '/app/Oop/SalesReport.php';

function printHeading(\App\Oop\Report $report): void
{
    echo $report->heading() . PHP_EOL;
}

printHeading(new \App\Oop\Report());
printHeading(new \App\Oop\SalesReport());
~~~

`php inheritance-demo.php` выводит [Report] и [Sales].

Метод `heading` унаследован от `Report`, но вызов `$this->title` использует переопределённый метод `SalesReport`. Отличие от Go разобрано на примере [получателя метода](../common/GLOSSARY.md#term-receiver) при [встраивании типов](../go/oop.md).

## Переопределение и совместимость

Переопределение сохраняет совместимые параметры, возвращаемый тип и доступность. Ограничения на переопределение описаны в [разделе final](interfaces.md#final-readonly).

Совпадающей сигнатуры недостаточно: потомок не должен неожиданно требовать меньше допустимых входов или возвращать данные в других единицах. Это поведенческая сторона LSP.

Метод с тем же именем не следует путать с «перегрузкой по нескольким сигнатурам». PHP не предоставляет обычную Java-подобную перегрузку методов одной фамилии по типам аргументов.

<a id="constructor"></a>

## Конструктор и parent

Если потомок определил свой конструктор, нужный конструктор родителя вызывается явно через `parent::__construct`. Это важно для инициализации состояния родителя.

`parent::method` вызывает выбранную родительскую реализацию; `$this->method` допускает динамический выбор переопределённого метода по правилам языка.

<a id="composition"></a>

## Композиция и наследование

Композиция передаёт объекту отдельную зависимость: Checkout использует Notifier. Наследование говорит, что SalesReport является Report.

Композиция подходит для независимо заменяемого поведения. Наследование полезно при устойчивом отношении подстановки, но связывает потомков с контрактом и частью реализации родителя.

[Абстрактные классы](abstract-classes.md) · [Traits](traits.md) · [Copy-on-write и clone](copy-on-write.md)

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](fundamentals.md)**<br>PHP: язык, типы и функции | [PHP и Laravel](README.md) | **[Далее →](interfaces.md)**<br>Интерфейсы, enum и модификаторы PHP |

<!-- section-nav:end -->
