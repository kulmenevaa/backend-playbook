# Sentry для PHP и Laravel

[← PHP и Laravel](README.md) · [Главная](../README.md)

Группировка ошибок и диагностика: [общий раздел Sentry](../common/observability/sentry.md).

## Версии и Laravel

Проверь версии командой `composer show sentry/sentry` и `composer show sentry/sentry-laravel` из корня приложения. Laravel [adapter](../common/GLOSSARY.md#term-adapter) определяет совместимую версию базового SDK. Подключение [framework](../common/GLOSSARY.md#term-framework) integration: [Sentry Laravel](https://docs.sentry.io/platforms/php/guides/laravel/).

**В SDK 5.0** scope [API](../common/GLOSSARY.md#term-api) изменился: вместо withScope используется withIsolationScope, тип — IsolationScope. Не копируй этот пример в SDK 4.x без адаптации. [Upgrade 4.x → 5.0](https://github.com/getsentry/sentry-php/blob/5.0.0/UPGRADE-5.0.md).

## Код: локальный контекст события

Фрагмент **уже инициализированного PHP-приложения с sentry/sentry 5.x**:

~~~php
<?php declare(strict_types=1);

use Sentry\State\IsolationScope;

function reportConsumerFailure(\Throwable $error, string $requestId): void
{
    \Sentry\withIsolationScope(
        static function (IsolationScope $scope) use ($error, $requestId): void {
            $scope->setTag('component', 'order-consumer');
            $scope->setContext('correlation', [
                'request_id' => $requestId,
            ]);
            \Sentry\captureException($error);
        },
    );
}
~~~

Request id не помещён в tag, чтобы не строить бессмысленную группировку по уникальному значению. Вызов показан для явно выбранного ручного пути reporting. Если integration сама зарегистрирует этот же exception, второй вызов не нужен.

В SDK 4.x соответствующая пара — `withScope` и `Sentry\State\Scope`. Переход на новый major проверяют по upgrade guide; настройки приватности нельзя переносить вслепую.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](testing.md)**<br>Тестирование Laravel | [PHP и Laravel](README.md) | **[Далее →](oop-solid.md)**<br>ООП и SOLID: примеры на PHP |

<!-- section-nav:end -->
