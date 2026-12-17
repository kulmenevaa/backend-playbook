# Trait в PHP

[← PHP](README.md) · [ООП](oop.md) · [Абстрактные классы](abstract-classes.md)

**[Trait](../common/GLOSSARY.md#term-trait)** — механизм переиспользования реализации в разных классах без создания общего родителя.

Class подключает trait через use. Его методы становятся частью поведения использующего класса по правилам композиции. Отдельный экземпляр trait через new не создаётся.

Примеры ориентированы на PHP 8.2+. [Документация traits](https://www.php.net/manual/en/language.oop5.traits.php).

## Отличие от интерфейса и наследования

Для сравнения: [интерфейс](interfaces.md) описывает требуемое поведение, [абстрактный класс](abstract-classes.md) задаёт общую основу, а [композиция](oop.md#composition) использует отдельный объект.

Trait сам не создаёт отношение подтипа. Класс не становится экземпляром типа trait, и параметр функции нельзя типизировать именем trait.

Один класс может подключать несколько traits и при этом наследовать одного родителя.

## Trait с явным требованием

Каждый именованный тип — отдельный [PSR-4](../common/GLOSSARY.md#term-psr4) файл.

Файл `app/References/FormatsReference.php`:

~~~php
<?php declare(strict_types=1);

namespace App\References;

trait FormatsReference
{
    abstract protected function prefix(): string;

    public function format(int $id): string
    {
        if ($id <= 0) {
            throw new \InvalidArgumentException('Id must be positive');
        }

        return $this->prefix() . '-' . $id;
    }
}
~~~

Файл `app/References/OrderReference.php`:

~~~php
<?php declare(strict_types=1);

namespace App\References;

final class OrderReference
{
    use FormatsReference;

    protected function prefix(): string
    {
        return 'ORD';
    }
}
~~~

Файл `trait-demo.php`:

~~~php
<?php declare(strict_types=1);

require __DIR__ . '/app/References/FormatsReference.php';
require __DIR__ . '/app/References/OrderReference.php';

echo (new \App\References\OrderReference())->format(42) . PHP_EOL;
~~~

Из папки с файлами: `php trait-demo.php`. Ожидается ORD-42.

Abstract method trait явно описывает зависимость от поведения класса. Неконкретизированный обязательный метод не должен случайно выясняться только во время выполнения.

## Доступ к this

Метод trait выполняется в контексте использующего класса и может работать с его состоянием. Это удобно, но скрытые ожидания вроде «у класса обязательно есть поле logger» затрудняют понимание.

Явное требование метода или constructor dependency обычно понятнее неописанной зависимости от magic properties.

## Конфликты имён

Два traits с одним именем метода требуют разрешения конфликта. Для выбора реализации используется insteadof; as добавляет alias или меняет доступность.

Файл `app/Labels/ShortLabel.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Labels;

trait ShortLabel
{
    public function label(): string
    {
        return 'short';
    }
}
~~~

Файл `app/Labels/LongLabel.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Labels;

trait LongLabel
{
    public function label(): string
    {
        return 'detailed';
    }
}
~~~

Файл `app/Labels/LabelFormatter.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Labels;

final class LabelFormatter
{
    use ShortLabel, LongLabel {
        ShortLabel::label insteadof LongLabel;
        LongLabel::label as detailedLabel;
    }
}
~~~

Файл `trait-conflict-demo.php`:

~~~php
<?php declare(strict_types=1);

require __DIR__ . '/app/Labels/ShortLabel.php';
require __DIR__ . '/app/Labels/LongLabel.php';
require __DIR__ . '/app/Labels/LabelFormatter.php';

$formatter = new \App\Labels\LabelFormatter();
echo $formatter->label() . PHP_EOL;
echo $formatter->detailedLabel() . PHP_EOL;
~~~

`php trait-conflict-demo.php` выводит short и detailed.

As не переименовывает метод с удалением старого имени: он создаёт дополнительный способ доступа или адаптирует видимость. Только alias без разрешения исходного конфликта не заменяет insteadof.

## Приоритет методов

Для обычной допустимой композиции собственный метод класса имеет приоритет над trait method, а trait method — над унаследованным методом родителя.

Совместимость сигнатур и запреты final остаются обязательными. Правило приоритета не разрешает нарушить контракт родителя.

Поведение конфликтующих свойств, constants и static state менялось между версиями PHP. Правило приоритета методов нельзя без проверки переносить на все другие виды членов.

## Свойства и static state

Trait может объявлять свойства. После использования они принадлежат состоянию использующего класса; сам trait не становится отдельным объектом с общим состоянием для всех классов.

Static property живёт в class scope и зависит от правил наследования/повторного использования trait конкретной версии PHP. Её нельзя безусловно считать одним глобальным значением на все классы.

Конфликт объявлений свойств требует проверки совместимости и версии. Примеры выше намеренно не рассчитывают на неявные правила разделения static state.

## Trait и DRY

Trait полезен для связного поведения, которое действительно должно совпадать у нескольких классов.

Если одинаковый код относится к разным бизнес-правилам, объединение через trait свяжет их изменения. DRY касается общего знания, а не только одинаковых строк.

## Trait и dependency injection

Сетевой [adapter](../common/GLOSSARY.md#term-adapter), [repository](../common/GLOSSARY.md#term-repository) или clock чаще удобнее передавать отдельной dependency: её можно заменить, ограничить контракт и явно увидеть в constructor.

Trait, который скрыто получает сервис из [контейнера зависимостей](../common/GLOSSARY.md#term-service-container) и выполняет [HTTP](../common/GLOSSARY.md#term-http) при чтении поля, затрудняет тестирование и диагностику.

## Особенности Laravel

[Framework](../common/GLOSSARY.md#term-framework) traits могут добавлять [lifecycle](../common/GLOSSARY.md#term-lifecycle) hooks, методы и состояние модели. Подключение trait иногда влияет на запросы и поведение persistence, поэтому требуется понимать его контракт.

Custom trait не является автоматически подходящей границей для всех бизнес-правил. Права доступа и критические эффекты не должны зависеть от случайного использования нужного trait в одном из путей записи.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](abstract-classes.md)**<br>Абстрактный класс в PHP | [PHP и Laravel](README.md) | **[Далее →](copy-on-write.md)**<br>Copy-on-write, ссылки и clone в PHP |

<!-- section-nav:end -->
