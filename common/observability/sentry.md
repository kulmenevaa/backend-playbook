# Sentry

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

## Контекст ошибки и группировка событий

Группировку событий, контекст, [breadcrumbs](../GLOSSARY.md#term-breadcrumbs), привязку к release/environment и сигналы регрессии. Конкретный набор tracing/profiling зависит от SDK и конфигурации. Число issues не равно числу ошибочных [HTTP](../GLOSSARY.md#term-http)-запросов.

## Дублирование reporting

Её может вручную отправить captureException и затем повторно обработать [framework](../GLOSSARY.md#term-framework) integration или log handler. Выбери один путь регистрации для одного сбоя. Не подавляй исключение только ради отсутствия дубля: бизнес-поведение должно остаться корректным.

## Ожидаемые ошибки и окончательный failure

Ожидаемый отказ валидации/доступа обычно не требует отдельного error issue. Неожиданные ошибки требуют контекста и alerting по влиянию. Ретраи [jobs](../GLOSSARY.md#term-job) полезно отличать от окончательного failure: иначе временная проблема создаёт множество шумных событий.

## Изоляция контекста workers

Контекст одной job/запроса не должен попадать в следующую. Используй [lifecycle](../GLOSSARY.md#term-lifecycle) integration и правильные scope [API](../GLOSSARY.md#term-api) для установленной версии. Release и environment должны совпадать с реально работающей версией [worker](../GLOSSARY.md#term-worker).

## Sampling и очистка данных

[Sampling](../GLOSSARY.md#term-sampling) выбирает, какие события сохранять, но не очищает чувствительные поля оставшихся событий. Проверяй состав [payload](../GLOSSARY.md#term-payload), query strings, headers, breadcrumbs и exception messages. Настройки сбора данных и callbacks зависят от major SDK.

## Пример кода

[Sentry для PHP и Laravel](../../php/sentry.md).

## Диагностика после релиза

1. Сравни environment/release и время начала регрессии.
2. Найди затронутый [endpoint](../GLOSSARY.md#term-endpoint)/job и реальную долю ошибок по метрикам.
3. Проверь [stack](../GLOSSARY.md#term-stack) [trace](../GLOSSARY.md#term-trace), breadcrumbs и trace при наличии.
4. Сопоставь со схемой БД, конфигом и новой версией сообщения.
5. Исправь причину и добавь проверку воспроизводимого сценария.
6. Проверь отсутствие регрессии после выпуска.

## Границы контекста и попыток

Request id и данные пользователя очищаются между jobs. Ошибка одной попытки и окончательный failure обозначаются разными состояниями процесса. Release и environment позволяют сопоставить регрессию с реально работающей версией worker.

**Типичная ошибка:** отправлять в Sentry весь request body и токены «для удобства отладки».

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](grafana.md)**<br>Grafana, метрики и observability | [Наблюдаемость](../../TOPICS.md#наблюдаемость) | Конец раздела |

<!-- section-nav:end -->
