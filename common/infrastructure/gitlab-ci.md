# GitLab CI

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

**CI — Continuous Integration** автоматизирует интеграционные проверки изменений. **CD** может означать Continuous [Delivery](../GLOSSARY.md#term-delivery) или Continuous Deployment: готовность к выпуску либо автоматический выпуск по процессу команды. GitLab [CI/CD](../GLOSSARY.md#term-ci-cd) описывает этот процесс через [jobs](../GLOSSARY.md#term-job) и runners.

## Stage, job, runner и needs

Job — набор команд; runner исполняет его через выбранный executor. Stages задают общий порядок. Needs задаёт зависимости и позволяет запускать job раньше завершения всего предыдущего stage. Image/services применяются не одинаково для всех executors. [YAML reference](https://docs.gitlab.com/ci/yaml/).

## Cache и artifacts

[Cache](../GLOSSARY.md#term-cache) ускоряет повторное получение зависимостей и может отсутствовать/устареть. Artifacts передают результат конкретной job и хранят отчёты/бинарники. Правильность сборки не должна зависеть от наличия cache. [Caching](https://docs.gitlab.com/ci/caching/).

## Повторяемая сборка и выпуск

Зафиксировать зависимости, собрать артефакт один раз, присвоить immutable identity и продвигать тот же артефакт через окружения. Не пересобирать «тот же release» из меняющихся base image tags без контроля. Секреты и доступ к deploy ограничиваются доверенными pipelines.

## Миграции и expand/contract

[Expand/contract](../GLOSSARY.md#term-expand-contract): сначала совместимое добавление схемы, затем код с поддержкой перехода, [backfill](../GLOSSARY.md#term-backfill), переключение чтения и только позже удаление старого. Во время [rollout](../GLOSSARY.md#term-rollout) работают старые и новые [API](../GLOSSARY.md#term-api)/workers. [Rollback](../GLOSSARY.md#term-rollback) образа не возвращает автоматически данные и схему.

## Сериализация deployment

Два pipeline могут конкурировать за одно окружение. Resource group ограничивает одновременный запуск соответствующих jobs. Дополнительно нужны правила устаревших deploy, protected environments и проверка готовности. Один [lock](../GLOSSARY.md#term-lock) не делает весь процесс корректным.

## Пример кода

[GitLab CI для Go](../../go/gitlab-ci.md).

## Добавление deploy

Определи неизменяемый image digest, права service account, environment, resource_group, правила запуска и health verification. Deploy job должна использовать проверенный артефакт. Manual gate и protected environment выбираются по процессу команды.

## Выпуск Laravel-приложения

Типичная цепочка: Composer install из lock, стиль и тесты на целевой БД, build image, совместимая миграция, rollout и [smoke test](../GLOSSARY.md#term-smoke-test). Queue [workers](../GLOSSARY.md#term-worker) перезапускаются управляемо после выпуска и завершают текущие jobs в пределах [timeout](../GLOSSARY.md#term-timeout). Старые и новые процессы используют совместимые схемы и [payload](../GLOSSARY.md#term-payload).

**Типичная ошибка:** кешировать весь workspace и считать, что cache — гарантированный результат предыдущей job.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](git.md)**<br>Git | [Инфраструктура и выпуск](../../TOPICS.md#инфраструктура-и-выпуск) | Конец раздела |

<!-- section-nav:end -->
