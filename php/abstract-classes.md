# Абстрактный класс в PHP

[← PHP](README.md) · [ООП](oop.md) · [Интерфейсы](interfaces.md)

**Абстрактный класс** — класс, который задаёт основу для потомков, но не допускает прямое создание своего экземпляра через new.

Он может содержать состояние, constructor, готовые методы и abstract methods. Abstract method объявляет требуемую операцию без тела; конкретный потомок должен предоставить совместимую реализацию.

Примеры используют синтаксис PHP 8.2+. [Абстракция классов PHP](https://www.php.net/manual/en/language.oop5.abstract.php).

## Отличие от обычного класса

| Свойство | Обычный конкретный класс | Абстрактный класс |
|---|---|---|
| Создание экземпляра | Допускается, если доступен constructor и выполнены остальные условия | Напрямую запрещено |
| Готовые методы | Допускаются | Допускаются |
| Свойства и constructor | Допускаются | Допускаются |
| Abstract methods без реализации | Не допускаются | Допускаются |
| Обязательные шаги для потомка | Через наследуемый контракт/другие конструкции | Можно явно задать abstract methods |
| Использование как тип параметра | Допускается | Допускается; передаётся конкретный потомок |

Abstract class может не содержать ни одного abstract method: одного объявления abstract достаточно, чтобы запретить прямое создание.

Обычный класс с private constructor тоже нельзя произвольно создать снаружи, но это другой механизм. Он может создавать собственные экземпляры разрешённым способом; abstract class не становится конкретным от доступности constructor.

## Abstract method

Пример объявления внутри abstract class:

~~~php
abstract protected function renderTitle(string $title): string;
~~~

Это фрагмент класса, не самостоятельный PHP-файл. Вместо тела стоит точка с запятой.

В PHP 8.2 abstract method должен иметь допустимую видимость public/protected, не private: потомок обязан участвовать в реализации. Конкретный наследник реализует все оставшиеся abstract methods либо сам остаётся abstract.

Сигнатуры и видимость сохраняют совместимость: protected можно сделать public, а public нельзя сузить до protected.

## Общий алгоритм с обязательным шагом

Каждый именованный тип ниже — отдельный файл.

Файл `app/Rendering/ReportRenderer.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Rendering;

abstract class ReportRenderer
{
    public function __construct(private readonly string $prefix) {}

    final public function render(string $title): string
    {
        if (trim($title) === '') {
            throw new \InvalidArgumentException('Title must not be empty');
        }

        return $this->prefix . $this->renderTitle($title);
    }

    abstract protected function renderTitle(string $title): string;
}
~~~

Файл `app/Rendering/HtmlReportRenderer.php`:

~~~php
<?php declare(strict_types=1);

namespace App\Rendering;

final class HtmlReportRenderer extends ReportRenderer
{
    protected function renderTitle(string $title): string
    {
        return '<h1>' . htmlspecialchars(
            $title,
            ENT_QUOTES | ENT_SUBSTITUTE,
            'UTF-8',
        ) . '</h1>';
    }
}
~~~

Файл `abstract-demo.php`:

~~~php
<?php declare(strict_types=1);

require __DIR__ . '/app/Rendering/ReportRenderer.php';
require __DIR__ . '/app/Rendering/HtmlReportRenderer.php';

$renderer = new \App\Rendering\HtmlReportRenderer('Report: ');
echo $renderer->render('Sales & Returns') . PHP_EOL;
~~~

Из папки с файлами: `php abstract-demo.php`. Ожидается:

~~~text
Report: <h1>Sales &amp; Returns</h1>
~~~

ReportRenderer фиксирует валидацию и общий порядок; HtmlReportRenderer реализует изменяемый шаг. Это [Template Method](../common/architecture/design-patterns.md).

Prefix в примере — доверенный текст конфигурации, не пользовательский HTML. Экранирование title само по себе не делает безопасным произвольный prefix.

## Роль final

Final render запрещает потомку заменить весь алгоритм и случайно убрать проверку. Abstract renderTitle намеренно оставляет место реализации.

Final и abstract не объединяются для одного класса: final запрещает наследование, тогда как abstract требует конкретной реализации через потомка для обычного использования.

## Constructor

Abstract class может иметь обычный constructor. Его использует конкретный потомок, если не объявил собственный constructor.

Если потомок объявил свой, инициализация родителя выполняется явным parent::__construct при необходимости. Оставить typed-свойство родителя неинициализированным и затем прочитать его — ошибка.

## Полиморфизм

Параметр ReportRenderer принимает HtmlReportRenderer и другие корректные конкретные реализации. Клиенту не нужно создавать abstract class, чтобы использовать его как общий тип.

Состояние и реализация родителя связывают потомков сильнее, чем один независимый interface.

## Абстрактный класс и interface

| Критерий для примеров PHP 8.2 | Abstract class | Interface |
|---|---|---|
| Главная роль | Общая основа и обязательные шаги | Контракт требуемого поведения |
| Instance state | Можно хранить | Не предоставляет состояние экземпляра |
| Готовые тела методов | Допускаются | Не предоставляет реализацию методов |
| Несколько независимых контрактов | Класс наследует одного родителя | Класс может implements несколько interfaces |
| Общий алгоритм | Может реализовать | Алгоритм находится в реализующем компоненте |

В PHP 8.4 появились дополнительные возможности контрактов свойств и property hooks, в том числе abstract properties. Они требуют отдельной версии и не используются в этих примерах.

## Выбор конструкции

Interface подходит для сменных adapters: MailSender, PaymentGateway, OrderReader. Abstract class полезен, когда действительно стабилен общий алгоритм и семейство реализаций.

Если разделяется только несколько независимых вспомогательных методов, возможен [trait](traits.md). Если поведение требуется заменять отдельно, часто проще композиция через dependency.

Родитель не должен превращаться в универсальный BaseService с unrelated SQL, email, cache и HTTP: такое общее основание связывает разные причины изменения.
