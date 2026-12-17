# GitLab CI

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

**CI — Continuous Integration** автоматизирует интеграционные проверки изменений. **CD** может означать Continuous Delivery или Continuous Deployment: готовность к выпуску либо автоматический выпуск по процессу команды. GitLab CI/CD описывает этот процесс через jobs и runners.

## Stage, job, runner и needs

Job — набор команд; runner исполняет его через выбранный executor. Stages задают общий порядок. Needs задаёт зависимости и позволяет запускать job раньше завершения всего предыдущего stage. Image/services применяются не одинаково для всех executors. [YAML reference](https://docs.gitlab.com/ci/yaml/).

## Cache и artifacts

Cache ускоряет повторное получение зависимостей и может отсутствовать/устареть. Artifacts передают результат конкретной job и хранят отчёты/бинарники. Правильность сборки не должна зависеть от наличия cache. [Caching](https://docs.gitlab.com/ci/caching/).

## Повторяемая сборка и выпуск

Зафиксировать зависимости, собрать артефакт один раз, присвоить immutable identity и продвигать тот же артефакт через окружения. Не пересобирать «тот же release» из меняющихся base image tags без контроля. Секреты и доступ к deploy ограничиваются доверенными pipelines.

## Миграции и expand/contract

Expand/contract: сначала совместимое добавление схемы, затем код с поддержкой перехода, backfill, переключение чтения и только позже удаление старого. Во время rollout работают старые и новые API/workers. Rollback образа не возвращает автоматически данные и схему.

## Сериализация deployment

Два pipeline могут конкурировать за одно окружение. Resource group ограничивает одновременный запуск соответствующих jobs. Дополнительно нужны правила устаревших deploy, protected environments и проверка готовности. Один lock не делает весь процесс корректным.

## Пример кода

[GitLab CI для Go](../../go/gitlab-ci.md).

## Добавление deploy

Определи неизменяемый image digest, права service account, environment, resource_group, правила запуска и health verification. Deploy job должна использовать проверенный артефакт. Manual gate и protected environment выбираются по процессу команды.

## Выпуск Laravel-приложения

Типичная цепочка: Composer install из lock, стиль и тесты на целевой БД, build image, совместимая миграция, rollout и smoke test. Queue workers перезапускаются управляемо после выпуска и завершают текущие jobs в пределах timeout. Старые и новые процессы используют совместимые схемы и payload.

**Типичная ошибка:** кешировать весь workspace и считать, что cache — гарантированный результат предыдущей job.
