# Eloquent и доступ к данным

[← PHP](README.md) · [Laravel](laravel.md)

**[ORM](../common/GLOSSARY.md#term-orm) (Object-Relational Mapping)** связывает объекты приложения со строками реляционной БД. Eloquent использует Active Record: модель представляет запись и предоставляет операции чтения и сохранения.

## Model

Модель знает таблицу, ключ, casts и relations. Она не является автоматически изолированным [DDD](../common/GLOSSARY.md#term-ddd) [aggregate](../common/GLOSSARY.md#term-aggregate).

Пример отдельного app/Models/Order.php для существующего приложения:

~~~php
<?php declare(strict_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

final class Order extends Model
{
    protected $fillable = ['delivery_comment'];

    protected function casts(): array
    {
        return [
            'total_cents' => 'integer',
            'paid_at' => 'immutable_datetime',
        ];
    }

    public function items(): HasMany
    {
        return $this->hasMany(OrderItem::class);
    }
}
~~~

Предполагается существующая модель OrderItem и соответствующая схема. Пример не предназначен для замены модели другого учебного фрагмента без согласования полей.

Total/status/user_id здесь не разрешены для произвольного массового изменения из пользовательского input.

## Mass assignment

Fillable/guarded ограничивают присваивание через соответствующие массовые [API](../common/GLOSSARY.md#term-api). Прямое присваивание свойства или иной SQL может обходить эту защиту.

Поэтому правило оплаты и доступа не строится только на fillable. [Eloquent](https://laravel.com/docs/12.x/eloquent).

## Casts и DTO

Casts преобразуют представление значений между persistence и моделью. Enum cast требует mapping enum value наружу; money units всё равно определяются бизнес-контрактом.

[DTO](../common/GLOSSARY.md#term-dto) задаёт выбранный набор данных сценария. Копирование всей ORM-модели в queue/API создаёт зависимость от внутренних полей.

## Relations

HasMany и belongsTo описывают связи. Внешние ключи нужны Eloquent для сопоставления записей.

Метод отношения возвращает объект запроса; свойство отношения может вызвать lazy loading. Смешение этих путей создаёт неожиданные SQL.

## N+1

Загрузить 20 заказов и в цикле читать customer без eager loading может дать отдельный запрос для каждого заказа.

With заранее загружает нужные связи для коллекции. WithCount получает количество без загрузки объектов. [Пример списка](laravel.md).

Слишком глубокий eager graph тоже расходует память. Полезно измерять и число SQL, и объём полученных данных.

## Collections и query

Query исполняется при terminal operation вроде get/first. Collection работает с уже полученными значениями.

Get()->filter() может загрузить всё и фильтровать в PHP вместо SQL. Если условие выражается в БД, его часто нужно применять до materialization.

## Пакетное чтение

ChunkById/lazyById подходят последовательной обработке изменяемого набора по стабильному ключу. [Offset](../common/GLOSSARY.md#term-offset) chunks при изменении условий могут пропустить или повторить строки.

Cursor имеет особенности connection/driver buffering и загрузки relations. Название «lazy» не доказывает отсутствие удержания больших ресурсов во всех зависимостях.

## Updates и observers

Model save и mass update могут запускать разные механизмы [lifecycle](../common/GLOSSARY.md#term-lifecycle) events. Массовое SQL-обновление не обязано создавать отдельный model event на каждую строку.

Критический внешний эффект не должен зависеть от неявного observer, который обходится другим допустимым путём записи.

## Soft delete

Soft delete сохраняет строку с deleted_at и меняет обычную видимость. Она продолжает занимать место и участвует в ограничениях согласно схеме.

Уникальность только активных записей должна быть защищена подходящим [constraint](../common/GLOSSARY.md#term-constraint)/index, а не одной проверкой в приложении.

## Query scopes и доступ

Scope помогает переиспользовать условия, но его легко не вызвать. Приложение должно выбрать обязательную границу доступа, которая покрывает API, экспорт и [jobs](../common/GLOSSARY.md#term-job).

Global scopes имеют широкую область влияния и могут мешать явным административным сценариям. Они вводятся осознанно, а не как скрытая универсальная правка.

## Транзакция и optimistic version

Eloquent не устраняет гонку read-modify-save. Атомарный UPDATE с условием версии/состояния и проверкой числа строк часто выражает [инвариант](../common/GLOSSARY.md#term-invariant) точнее.

[Locks](../common/data/locks.md) · [Индексы](../common/data/indexes.md) · [Планы](../common/data/query-plans.md)

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](laravel-components.md)**<br>Компоненты Laravel | [PHP и Laravel](README.md) | **[Далее →](laravel.md)**<br>Laravel |

<!-- section-nav:end -->
