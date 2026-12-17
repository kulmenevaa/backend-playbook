# Оформление GitHub

[← Главная](README.md)

**Repository name:** `senior-backend-playbook`

**Description:**

> Подготовка к Senior Backend на PHP/Laravel и Go: от основ языка и ООП до SQL, Kafka, RabbitMQ, Highload, REST/gRPC, DDD и Clean Architecture. Теория, примеры кода и разборы сбоев.

## Topics

~~~text
interview-preparation, senior-backend, backend, laravel, php, golang,
sql, postgresql, mysql, rabbitmq, kafka, elasticsearch, docker,
kubernetes, gitlab-ci, system-design, solid, grafana, sentry, russian
~~~

## Публикация

Создай пустой репозиторий с этим названием в своём аккаунте GitHub. Через веб-интерфейс добавь файлы и каталоги `php`, `go` и `common` с сохранением структуры.

Для Git выполни команды из корня этой папки. Первый блок подходит для папки, которая ещё не является Git-репозиторием:

~~~bash
git init -b main
git add -- '*.md' php go common
git commit -m "docs: add senior backend interview playbook"
~~~

Замени `YOUR_USERNAME` на свой логин:

~~~bash
git remote add origin https://github.com/YOUR_USERNAME/senior-backend-playbook.git
git push -u origin main
~~~

Если Git уже настроен, сначала проверь `git status`, `git branch --show-current` и `git remote -v`. Существующий `origin` повторно добавлять не нужно.

Description и Topics задаются в блоке **About**.

## Лицензия

Перед публичным распространением выбери лицензию на материалы и кодовые примеры и добавь соответствующий файл. Решение о лицензии принимает автор репозитория.
