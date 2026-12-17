# Docker

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

## Контейнеры и изоляция

[Контейнер](../GLOSSARY.md#term-container) использует процессы и ядро host с [namespaces](../GLOSSARY.md#term-namespace)/cgroups и дополнительными ограничениями. Image описывает слои файловой системы и конфигурацию запуска. Изоляция не делает привилегированный контейнер безопасным автоматически.

## Multi-stage build

Сборочный stage содержит compiler/dependencies, финальный — нужные [runtime](../GLOSSARY.md#term-runtime)-артефакты. Это уменьшает размер и количество лишних компонентов. Воспроизводимость требует также фиксированных зависимостей и базовых образов. [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/).

## Секреты при сборке

Он может попасть в историю, [metadata](../GLOSSARY.md#term-metadata), logs или layers. Для build-time credentials используются secret mounts и контролируемые команды, которые не копируют секрет в результат. Runtime secrets передаются отдельно. [Build secrets](https://docs.docker.com/build/building/secrets/).

## Bind mount и volume

Bind mount связывает путь host с контейнером, volume управляется Docker. Writable layer контейнера не подходит как единственное хранилище важных данных. Учитывай права владельца, [backup](../GLOSSARY.md#term-backup) и поведение при пересоздании.

## PID 1 и обработка сигналов

Процесс должен получать сигналы и корректно завершать дочерние процессы. Shell wrapper может мешать доставке сигналов, если не делает exec. JSON exec form ENTRYPOINT запускает бинарник непосредственно; необходимость init зависит от дочерних процессов приложения.

## Пример кода

[Docker для Go](../../go/docker.md).

## Диагностика

~~~bash
docker ps
docker logs --tail 100 backend-api
docker stats --no-stream backend-api
docker inspect --format '{{json .State}}' backend-api
~~~

В scratch не получится обычный `docker exec ... sh`. Для диагностики нужны внешние инструменты или отдельный debug image.

## Свойства runtime-образа

Multi-stage отделяет compiler от runtime. Non-root пользователь уменьшает привилегии процесса, exec form сохраняет доставку сигналов. Копирование [файлов фиксации версий зависимостей](../GLOSSARY.md#term-dependency-lock-file) до исходников позволяет переиспользовать слой зависимостей. Секреты исключаются из build context и не копируются в финальный образ.

**Типичная ошибка:** считать HEALTHCHECK механизмом автоматического рестарта Docker-контейнера при любом unhealthy.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](linux.md)**<br>Linux | [Инфраструктура и выпуск](../../TOPICS.md#инфраструктура-и-выпуск) | **[Далее →](kubernetes.md)**<br>Kubernetes |

<!-- section-nav:end -->
