# Процессы, потоки и память

[← Все темы](../../TOPICS.md) · [Главная](../../README.md)

Операционная система распределяет CPU, память, файлы и устройства между программами. [Backend](../GLOSSARY.md#term-backend) работает внутри этих ограничений даже при использовании [framework](../GLOSSARY.md#term-framework) и контейнеров.

## Программа и процесс

Программа — исполняемый код. Процесс — запущенный экземпляр с виртуальным адресным пространством, [descriptors](../GLOSSARY.md#term-descriptor), credentials и одним или несколькими threads.

Два процесса одного приложения не имеют автоматически общей map в памяти. Для обмена нужны IPC, сеть или внешнее хранилище.

## Thread

Поток ОС выполняет последовательность инструкций внутри процесса. Threads разделяют адресное пространство процесса, но имеют собственный execution context и [stack](../GLOSSARY.md#term-stack).

Общая память допускает гонки. Порядок исполнения задаётся [scheduler](../GLOSSARY.md#term-scheduler) и синхронизацией, а не порядком строк запуска.

[Goroutine](../GLOSSARY.md#term-goroutine) планируется Go [runtime](../GLOSSARY.md#term-runtime) и не является отдельным thread для каждой задачи.

## Concurrency и parallelism

Concurrency — несколько задач находятся в работе и продвигаются, возможно по очереди. Parallelism — задачи реально выполняются одновременно.

Ожидание сети позволяет обслуживать другие задачи даже при одном CPU. Ускорение CPU-bound вычисления требует доступного параллельного ресурса и подходящего алгоритма.

## CPU-bound и I/O-bound

CPU-bound задача расходует время на вычисления. I/O-bound ожидает сеть, диск или другой сервис.

Увеличение числа [workers](../GLOSSARY.md#term-worker) может помочь скрывать ожидание до определённого предела, но затем исчерпать [pool](../GLOSSARY.md#term-pool) и память. Для CPU-bound работы чрезмерное число workers увеличивает overhead.

## Виртуальная память

Процесс работает с виртуальными адресами. ОС сопоставляет виртуальные адреса с физической памятью и [отображёнными файлами](../GLOSSARY.md#term-memory-mapping).

Доступность виртуального адресного пространства не означает наличие физической памяти под все [allocations](../GLOSSARY.md#term-allocation). [Cgroup](../GLOSSARY.md#term-cgroup) memory limit может ограничить [контейнер](../GLOSSARY.md#term-container) раньше host.

## Stack и heap

Stack организует состояние вызовов. [Heap](../GLOSSARY.md#term-heap-memory) хранит объекты с другим временем жизни/размещением.

Детали распределения зависят от языка и compiler. [GC](../GLOSSARY.md#term-gc) управляет достижимостью heap-объектов, но не закрывает автоматически все внешние ресурсы в нужный бизнес-момент.

## Системный вызов

Syscall переводит выполнение в kernel для операций над ресурсами: read, write, socket и других.

Частые мелкие обращения могут создавать overhead. Batching уменьшает их количество, но добавляет буферизацию и ожидание.

## File descriptor

Descriptor — process-local идентификатор открытого ресурса: файла, socket, pipe.

Лимит descriptors и утечки response body/соединений могут вызвать too many open files. GC и увеличенный ulimit не заменяют правильный Close и ограничение concurrency.

## Context switch

Переключение выполнения сохраняет состояние одной задачи и восстанавливает другое. Слишком много runnable threads и [contention](../GLOSSARY.md#term-contention) увеличивают служебные расходы.

Ожидающие задачи также удерживают память и очередь; даже если они мало используют CPU, их число важно ограничивать.

## Mutex, semaphore и atomic

[Mutex](../GLOSSARY.md#term-mutex) разрешает одному участнику критический участок. [Semaphore](../GLOSSARY.md#term-semaphore) ограничивает число одновременно использующих ресурс. Atomic обеспечивает конкретную неделимую операцию с заданной memory semantics.

Atomic increment не превращает изменение нескольких связанных полей в атомарную бизнес-[транзакцию](../GLOSSARY.md#term-transaction).

## Deadlock, starvation, livelock

[Deadlock](../GLOSSARY.md#term-deadlock) — цикл ожидания без прогресса. Starvation — участник долго не получает ресурс. Livelock — участники продолжают действия, но не достигают результата, например синхронно повторяют конфликт.

Единый порядок [locks](../GLOSSARY.md#term-lock), ограниченные [retries](../GLOSSARY.md#term-retry) и [backoff](../GLOSSARY.md#term-backoff) решают разные части этих проблем.

## Сигналы и lifecycle

SIGTERM позволяет выполнить завершение по протоколу приложения. SIGKILL перехватить нельзя.

Дочерние процессы, текущие запросы и [jobs](../GLOSSARY.md#term-job) требуют drain/cleanup. Контейнерный grace period должен соответствовать бюджету приложения.

## Диагностика Linux

~~~bash
ps -eo pid,ppid,stat,%cpu,%mem,rss,cmd --sort=-%cpu
free -h
vmstat 1 5
ss -s
~~~

Эти команды читают состояние. Имена, доступность утилит и права зависят от окружения.

[Linux](../infrastructure/linux.md) · [Docker](../infrastructure/docker.md) · [Go runtime](../../go/runtime.md)

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| — | [Основы backend](../../TOPICS.md#основы-backend) | **[Далее →](network.md)**<br>Сети и путь backend-запроса |

<!-- section-nav:end -->
