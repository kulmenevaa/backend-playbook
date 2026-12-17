# Git

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

**Git** — распределённая система управления версиями. [Commit](../GLOSSARY.md#term-commit) сохраняет снимок состояния и связи с родителями, branch — изменяемую ссылку на commit. Worktree, staging area и история — разные уровни работы.

## Merge и rebase

Merge связывает ветки, сохраняя исходные commits. Rebase переносит изменения на другую базу и создаёт новые commit identities. Он удобен для локальной истории; переписывание общей ветки требует согласования и учёта работы коллег.

## Revert и reset

Revert создаёт commit, отменяющий изменения выбранного commit. Reset перемещает ссылку ветки и в зависимости от режима меняет index/worktree. Для уже опубликованного изменения revert обычно сохраняет понятную общую историю. Для merge revert важно выбрать mainline. [git-revert](https://git-scm.com/docs/git-revert).

## Восстановление commit через reflog

Сначала проверь reflog и создай ветку на найденном commit. Reflog локален, имеет срок хранения и не является [backup](../GLOSSARY.md#term-backup). До восстановления не запускай очистку объектов и не делай новых разрушительных операций.

## Cherry-pick и bisect

Cherry-pick применяет изменение commit в текущую ветку с новой identity. Bisect ищет первый плохой commit двоичным поиском по воспроизводимому признаку. Тест должен различать bad/good и корректно обозначать непроверяемые commits.

## Ограничения force-with-lease

Он проверяет ожидаемую позицию remote branch, но не оценивает ценность чужих изменений. Фоновый fetch может менять локальное представление remote. Понимай, какую именно ожидаемую ссылку проверяет команда, и не переписывай общую историю без договорённости.

## Код: обычная рабочая ветка

Команды для существующего репозитория; проверь чистоту worktree перед переключением.

~~~bash
git status
git fetch origin
git switch -c fix/order-access origin/main
git diff
git add path/to/changed-file.php
git diff --cached
git commit -m "fix: restrict order access to owner"
git push -u origin fix/order-access
~~~

Путь-заглушку замени своим файлом. Тесты запускаются до commit/push по правилам проекта.

## Код: восстановление ссылки

~~~bash
git reflog --date=iso
git branch rescue/order-fix COMMIT_SHA_FROM_REFLOG
git show rescue/order-fix
~~~

`COMMIT_SHA_FROM_REFLOG` — найденный [hash](../GLOSSARY.md#term-hash). Создание ветки сохраняет ссылку; решение о переносе изменений принимается после просмотра diff.

## Конфликты

1. Разбери намерение обеих сторон и актуальные требования.
2. Исправь результат, проверь diff и тесты.
3. Для merge: `git add FILE`, затем `git merge --continue`.
4. Для rebase: `git add FILE`, затем `git rebase --continue`.
5. Если нужно отменить текущую операцию: соответствующий `--abort`.

Не выбирай «ours»/«theirs» механически: при rebase смысл сторон часто воспринимают ошибочно.

## Разрешение конфликта

Итог конфликта должен сохранить согласованное поведение обеих сторон. После редактирования проверяются diff и тесты; затем продолжается текущая операция merge/rebase. Reflog позволяет восстановить ссылку на локальный commit до его удаления сборкой мусора.

**Типичная ошибка:** делать `reset --hard` до сохранения незакоммиченных изменений.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](kubernetes.md)**<br>Kubernetes | [Инфраструктура и выпуск](../../TOPICS.md#инфраструктура-и-выпуск) | **[Далее →](gitlab-ci.md)**<br>GitLab CI |

<!-- section-nav:end -->
