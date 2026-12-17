# Copy-on-write, ссылки и clone в PHP

[← PHP](README.md) · [Основы](fundamentals.md) · [Runtime и память](runtime.md)

**[Copy-on-write](../common/GLOSSARY.md#term-cow) — COW, копирование при изменении** — оптимизация хранения значений. После обычного присваивания массивов или строк [runtime](../common/GLOSSARY.md#term-runtime) может разделять внутреннее хранение до тех пор, пока одна сторона не начнёт изменять значение.

На уровне поведения обычные независимые значения должны оставаться независимыми. Реальная организация памяти, interned strings и число ссылок зависят от runtime; код не должен рассчитывать на точные [refcount](../common/GLOSSARY.md#term-refcount) или адрес.

Механизм COW для строк и массивов описан в [документации Zend](https://www.zend.com/resources/php-extensions/copy-on-write).

## Массив по значению

Самостоятельный файл `array-cow.php`:

~~~php
<?php declare(strict_types=1);

$original = ['status' => 'pending', 'items' => 2];
$copy = $original;

$copy['status'] = 'paid';

echo $original['status'] . PHP_EOL;
echo $copy['status'] . PHP_EOL;
~~~

Из папки с файлом: `php array-cow.php`. Ожидается pending и paid.

Присваивание не обязано сразу полностью дублировать данные массива. При изменении копии runtime отделяет нужное хранение так, чтобы изменение значения массива не поменяло original.

COW — оптимизация, а не обещание, что все операции копирования бесплатны.

## Вложенные массивы

Самостоятельный файл `nested-cow.php`:

~~~php
<?php declare(strict_types=1);

$original = ['settings' => ['limit' => 10]];
$copy = $original;

$copy['settings']['limit'] = 20;

echo $original['settings']['limit'] . PHP_EOL;
echo $copy['settings']['limit'] . PHP_EOL;
~~~

Ожидается 10 и 20. Без явных references и вложенных изменяемых объектов изменение вложенного массива сохраняет независимую семантику значений.

Это не означает немедленного рекурсивного клонирования всего графа при первом присваивании. Отделение хранения происходит по нужным изменяемым частям.

## Строки

Самостоятельный файл `string-cow.php`:

~~~php
<?php declare(strict_types=1);

$original = str_repeat('x', 3);
$copy = $original;
$copy[0] = 'y';

echo $original . PHP_EOL;
echo $copy . PHP_EOL;
~~~

Ожидается xxx и yxx. Смещение строки обращается к байту, а не к произвольному Unicode-символу.

Строки могут иметь специальные способы хранения, например interning. Общий смысл COW — не копировать разделяемое значение раньше необходимости; точные детали выделения не являются [API](../common/GLOSSARY.md#term-api) приложения.

## Передача массива в функцию

Самостоятельный файл `array-argument.php`:

~~~php
<?php declare(strict_types=1);

/** @param array{status: string} $data
 *  @return array{status: string}
 */
function markPaid(array $data): array
{
    $data['status'] = 'paid';
    return $data;
}

$order = ['status' => 'pending'];
$result = markPaid($order);

echo $order['status'] . PHP_EOL;
echo $result['status'] . PHP_EOL;
~~~

Ожидается pending и paid. Указанная PHPDoc shape помогает описать пример, но runtime не проверяет все её элементы автоматически.

Обычный аргумент по значению не требует & «ради скорости». Передача по ссылке меняет контракт и может открыть изменение вызывающей переменной.

<a id="references"></a>

## Reference через &

Reference связывает имена с одним изменяемым значением:

~~~php
<?php declare(strict_types=1);

$original = ['status' => 'pending'];
$alias =& $original;
$alias['status'] = 'paid';

echo $original['status'] . PHP_EOL;

unset($alias);
$original['status'] = 'cancelled';
echo $original['status'] . PHP_EOL;
~~~

Самостоятельный файл `reference.php` выводит paid и cancelled. Unset(alias) убирает это связывание, но не удаляет автоматически данные, доступные через original.

Reference — не обычная независимая копия массива. [PHP references](https://www.php.net/manual/en/language.references.whatdo.php).

## Reference внутри массива

Самостоятельный файл `nested-reference.php`:

~~~php
<?php declare(strict_types=1);

$shared = 1;
$original = ['value' => &$shared];
$copy = $original;

$copy['value'] = 2;

echo $shared . PHP_EOL;
echo $original['value'] . PHP_EOL;
echo $copy['value'] . PHP_EOL;
~~~

Все три строки — 2. Скопированная структура содержит то же явное связывание элемента; ожидание глубокой независимости неверно.

Даже массив, скопированный по значению, может содержать общее изменяемое состояние.

<a id="objects"></a>

## Объекты

Обычное присваивание объекта копирует идентификатор экземпляра, а не создаёт независимый экземпляр. Это отличается от reference переменной через &.

Самостоятельный файл `object-assignment.php`:

~~~php
<?php declare(strict_types=1);

$original = (object) ['status' => 'pending'];
$copy = $original;
$copy->status = 'paid';

echo $original->status . PHP_EOL;
echo (int) ($original === $copy) . PHP_EOL;

$copy = (object) ['status' => 'cancelled'];
echo $original->status . PHP_EOL;
~~~

Ожидается paid, 1, paid. До переприсваивания переменные указывали на один объект; после него original продолжает указывать на прежний.

COW массива или строки не даёт универсального автоматического клонирования объектов. [Объекты и ссылки](https://www.php.net/manual/en/language.oop5.references.php).

## Объект внутри массива

Самостоятельный файл `array-object.php`:

~~~php
<?php declare(strict_types=1);

$account = (object) ['balance' => 100];
$original = ['account' => $account];
$copy = $original;

$copy['account']->balance = 70;

echo $original['account']->balance . PHP_EOL;
echo $copy['account']->balance . PHP_EOL;
~~~

Ожидается 70 и 70. Неизменившаяся связь элемента массива всё ещё ведёт к тому же объекту.

Возвращение массива из getter не обеспечивает глубокую неизменяемость вложенных объектов.

<a id="clone"></a>

## Clone и shallow copy

Clone создаёт новый объект, копируя его свойства по правилам языка. Это **[shallow copy](../common/GLOSSARY.md#term-shallow-copy)**: вложенные объекты не становятся независимыми автоматически.

Самостоятельный файл `clone.php`:

~~~php
<?php declare(strict_types=1);

$original = (object) [
    'settings' => (object) ['enabled' => false],
];

$copy = clone $original;
$copy->settings->enabled = true;

echo (int) ($original === $copy) . PHP_EOL;
echo (int) $original->settings->enabled . PHP_EOL;

$independent = clone $original;
$independent->settings = clone $original->settings;
$independent->settings->enabled = false;

echo (int) $original->settings->enabled . PHP_EOL;
echo (int) $independent->settings->enabled . PHP_EOL;
~~~

Ожидается 0, 1, 1, 0. Первые два объекта разные, но settings первоначально общий; затем конкретное вложенное значение клонировано явно.

Метод __clone может задавать нужное восстановление независимости. Универсальный [deep clone](../common/GLOSSARY.md#term-deep-copy) сложен: циклы, shared identity, resources и внешние connections требуют собственного смысла. [PHP cloning](https://www.php.net/manual/en/language.oop5.cloning.php).

## Foreach по ссылке

После foreach с &$value переменная продолжает ссылаться на последний элемент, пока это связывание не снято.

Самостоятельный файл `foreach-reference.php`:

~~~php
<?php declare(strict_types=1);

$values = [1, 2, 3];
foreach ($values as &$value) {
    $value *= 2;
}
unset($value);

foreach ($values as $value) {
    echo $value . PHP_EOL;
}
~~~

Ожидается 2, 4, 6. Без unset повторное использование переменной value может неожиданно перезаписать последний элемент, даже если следующий цикл уже без &.

Это свойство reference-переменной, а не ошибка COW.

## Память и стоимость

Первая запись в большой разделяемый массив может заметно увеличить память. Измерение зависит от allocator, типов элементов, вложенности и окружения.

Memory_get_usage показывает определённую метрику памяти PHP, а не весь [RSS](../common/GLOSSARY.md#term-rss) процесса. Нельзя обещать одинаковое число байтов в разных версиях и сборках.

Debug_zval_dump может сам увеличить наблюдаемый refcount при передаче аргумента. Его вывод не следует читать как независимую фотографию состояния до вызова. [Документация debug_zval_dump](https://www.php.net/manual/en/function.debug-zval-dump.php).

Изменение большого значения в каждом [worker](../common/GLOSSARY.md#term-worker) может превратить экономию от первоначального разделения в множество реальных копий.

## COW, GC и readonly

COW откладывает копирование разделяемых значений. Reference counting/GC управляют временем жизни достижимых данных и циклов. Это разные задачи.

Ограничение повторного присваивания описано отдельно: [readonly и вложенные объекты](interfaces.md#final-readonly). Оно не является механизмом копирования.

## Сравнение с Go

| Присваивание | PHP | Go |
|---|---|---|
| Массив значений | Независимая семантика с возможным COW | Array копирует элементы |
| Slice | Прямого аналога встроенного slice нет | Копируется описание среза; [массив элементов](../common/GLOSSARY.md#term-backing-array) остаётся общим |
| Объект / pointer | Идентификатор объекта остаётся общим | Pointer сохраняет ссылку на то же значение |
| Явная связь переменных | & связывает переменные | Pointers и иные механизмы с собственной семантикой |

Присваивание Go slice не использует PHP-подобный COW: изменение общего элемента видно через другой slice. [Массивы и slice Go](../go/arrays-slices.md).

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](traits.md)**<br>Trait в PHP | [PHP и Laravel](README.md) | **[Далее →](runtime.md)**<br>Выполнение PHP и память |

<!-- section-nav:end -->
