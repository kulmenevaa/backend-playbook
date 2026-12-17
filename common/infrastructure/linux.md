# Linux

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

**Linux** — ядро операционной системы; дистрибутив добавляет userspace, package manager и сервисы. [Backend](../GLOSSARY.md#term-backend) использует процессы, сеть, файловую систему и ограничения ресурсов этого окружения.

## Load average и загрузка CPU

Load average в Linux отражает сглаженное число runnable и находящихся в непрерываемом ожидании задач. Сравни число CPU, runnable queue и I/O wait; высокий load возможен без полной загрузки CPU.

## Доступная память и cgroup limits

Не обязательно: память используется page [cache](../GLOSSARY.md#term-cache). Смотри available, swap activity, major faults, [RSS](../GLOSSARY.md#term-rss) процесса и ограничения [cgroup](../GLOSSARY.md#term-cgroup). [Контейнер](../GLOSSARY.md#term-container) может получить OOM при наличии свободной памяти на host из-за собственного лимита.

## SIGTERM и SIGKILL

SIGTERM позволяет приложению завершиться штатно: прекратить приём, закончить/отменить работу, закрыть ресурсы. SIGKILL перехватить нельзя. Если таймаут остановки меньше длительности операции, graceful shutdown не успеет завершиться.

## Диски, inode и открытые файлы

Процесс может удерживать открытый удалённый файл; место освободится после закрытия [descriptor](../GLOSSARY.md#term-descriptor). Другие причины — заполнение другого mount, reserved space или нехватка inode. Сравни df, du, mount и lsof.

## File descriptors и лимиты процесса

Проверь лимит descriptor процесса и фактическое количество sockets/files. Утечка response body или соединений может исчерпать лимит. Повышение ulimit не заменяет исправление утечки и ограничение конкурентности.

## Код: диагностический набор

Команды только читают состояние. Выполняй на нужном Linux host; некоторые утилиты нужно установить. Журналы и чужие процессы могут требовать прав.

~~~bash
uptime
nproc
free -h
vmstat 1 5
df -h
df -i
ss -s
ss -lntp
ps -eo pid,ppid,stat,%cpu,%mem,rss,cmd --sort=-%cpu
~~~

Для конкретного процесса подставь его PID, а для unit — реальное имя сервиса:

~~~bash
TASK_PID=1234
cat "/proc/$TASK_PID/limits"
ls "/proc/$TASK_PID/fd"
lsof -p "$TASK_PID"
journalctl -u backend.service --since "15 minutes ago" --no-pager
~~~

Не копируй полный вывод в публичные обсуждения: командная строка и журналы могут содержать данные окружения.

## Порядок разбора «API медленно»

| Наблюдение | Следующая проверка |
|---|---|
| CPU занят | Hot path, [профилирование](../GLOSSARY.md#term-profiling), [throttling](../GLOSSARY.md#term-throttling) контейнера |
| CPU свободен, запросы ждут | БД, сеть, [pool](../GLOSSARY.md#term-pool), [locks](../GLOSSARY.md#term-lock) |
| Рост RSS | Heap/утечка, число [goroutine](../GLOSSARY.md#term-goroutine)/jobs, buffers |
| Диск заполнен | df/du, inode, deleted open files |
| Много соединений | Pool, keep-alive, утечки, upstream limits |

## Ограничения контейнера

Свободные ресурсы host не отменяют CPU quota, throttling и memory limit конкретной cgroup. Descriptor/PID limits и ожидание сетевого dependency также замедляют приложение при низкой общей загрузке. Состояние и метрики сохраняются до restart, чтобы причина оставалась проверяемой.

**Типичная ошибка:** начинать с restart, не сохранив метрики, время инцидента и состояние процесса.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| — | [Инфраструктура и выпуск](../../TOPICS.md#инфраструктура-и-выпуск) | **[Далее →](docker.md)**<br>Docker |

<!-- section-nav:end -->
