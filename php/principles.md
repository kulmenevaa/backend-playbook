# KISS, DRY и YAGNI на PHP

[← PHP](README.md) · [Принципы](../common/architecture/principles.md)

Одно небольшое правило можно выразить явным [value object](../common/GLOSSARY.md#term-value-object) вместо универсальной системы validators и plugins.

## Единое правило email

Файл App\Domain\EmailAddress, PHP 8.2+:

~~~php
<?php declare(strict_types=1);

namespace App\Domain;

final readonly class EmailAddress
{
    public string $value;

    public function __construct(string $value)
    {
        $normalized = strtolower(trim($value));
        if (filter_var($normalized, FILTER_VALIDATE_EMAIL) === false) {
            throw new \InvalidArgumentException('Invalid email');
        }
        $this->value = $normalized;
    }
}
~~~

Это пример прикладного контракта: адреса в данном продукте считаются нечувствительными к регистру целиком. Такое правило не является универсальной семантикой всех почтовых систем.

## Применение принципов

**DRY:** правило нормализации и допустимости находится в одном типе и используется [API](../common/GLOSSARY.md#term-api)/import.

**KISS:** понятное правило не требует иерархии универсальных email strategies.

**YAGNI:** поддержка выдуманных провайдеров, расширений синтаксиса и динамического DSL не добавляется без требования.

Value object не доказывает владение почтой. Для этого нужен отдельный verification-процесс.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](oop-solid.md)**<br>ООП и SOLID: примеры на PHP | [PHP и Laravel](README.md) | **[Далее →](patterns.md)**<br>Паттерны на PHP |

<!-- section-nav:end -->
