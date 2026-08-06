# Урок 05 — Git Branches / Ветки Git

Статус: `Освоено`

## Цель урока

Научиться готовить изменение отдельно от стабильной ветки `main`, проверить его, объединить с `main` и отправить на GitHub.

## Что такое ветка

`Branch` `[brɑːntʃ]` — ветка.

Ветка позволяет работать над отдельным изменением, не затрагивая стабильное состояние проекта в `main`.

Пример названия ветки:

```text
docs/n8n-naming-rules
```

* `docs` — тип изменения: документация;
* `n8n-naming-rules` — краткое описание задачи.

## Рабочий процесс

```text
main
  └── рабочая ветка
          └── изменение
                  └── commit
                          └── merge в main
                                  └── push на GitHub
```

## 1. Проверить исходное состояние

```powershell
git branch --show-current
git status
```

Ожидаемый результат:

* активна ветка `main`;
* локальная ветка синхронизирована с `origin/main`;
* рабочая папка чистая.

Фраза:

```text
nothing to commit, working tree clean
```

означает, что незаписанных изменений нет.

## 2. Создать рабочую ветку

```powershell
git switch -c docs/n8n-naming-rules
```

Где:

* `switch` — переключиться;
* `-c` — создать новую ветку;
* `docs/n8n-naming-rules` — название ветки.

Проверка:

```powershell
git branch
```

Символ `*` показывает активную ветку:

```text
* docs/n8n-naming-rules
  main
```

## 3. Создать или изменить файл

В этом уроке был создан файл:

```text
docs/n8n-naming-rules.md
```

Git не отслеживает пустые папки. Папка появляется в изменениях только после создания внутри неё файла.

## 4. Проверить изменения

```powershell
git status
```

Новый файл сначала отображается в разделе:

```text
Untracked files
```

`Untracked` — неотслеживаемый: Git видит файл, но ещё не включил его в историю.

## 5. Добавить файл в Staging Area

```powershell
git add docs/n8n-naming-rules.md
```

`Staging Area` `[ˈsteɪdʒɪŋ ˈeriə]` — область подготовленных изменений.

После добавления файл отображается как:

```text
Changes to be committed
```

Проверка подготовленного изменения:

```powershell
git diff --staged
```

Краткий список:

```powershell
git diff --staged --name-status
```

Обозначения:

* `A` — Added / добавлен;
* `M` — Modified / изменён;
* `D` — Deleted / удалён;
* `R` — Renamed / переименован.

## 6. Создать коммит

```powershell
git commit -m "docs: add n8n naming rules"
```

`Commit` `[kəˈmɪt]` — зафиксированное состояние изменений в истории Git.

Структура сообщения:

```text
тип: краткое описание
```

Частые типы:

* `docs` — документация;
* `fix` — исправление;
* `feat` — новая возможность;
* `chore` — обслуживание проекта;
* `refactor` — изменение структуры без новой функции.

После коммита:

```powershell
git status
```

Ожидаемый результат:

```text
nothing to commit, working tree clean
```

## 7. Вернуться в main

```powershell
git switch main
```

Проверка:

```powershell
git branch
```

Ожидаемый результат:

```text
  docs/n8n-naming-rules
* main
```

## 8. Объединить ветки

```powershell
git merge docs/n8n-naming-rules
```

`Merge` `[mɜːrdʒ]` — объединение изменений одной ветки с другой.

В уроке Git выполнил:

```text
Fast-forward
```

`Fast-forward` — прямое перемещение указателя `main` на новый коммит без создания дополнительного merge-коммита.

## 9. Отправить main на GitHub

До отправки `git status` показал:

```text
Your branch is ahead of 'origin/main' by 1 commit.
```

Это означает, что локально есть один коммит, которого ещё нет на GitHub.

Отправка:

```powershell
git push origin main
```

Проверка:

```powershell
git status
```

Ожидаемый результат:

```text
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
```

## 10. Удалить завершённую ветку

```powershell
git branch -d docs/n8n-naming-rules
```

Ключ `-d` безопасно удаляет только объединённую ветку.

Проверка:

```powershell
git branch
```

Ожидаемый результат:

```text
* main
```

## 11. Проверить историю

```powershell
git log --oneline --decorate -3
```

Команда показывает последние три коммита в компактном виде.

Пример:

```text
6c5626c (HEAD -> main, origin/main) docs: add n8n naming rules
```

Где:

* `HEAD -> main` — текущая локальная ветка;
* `origin/main` — состояние ветки на GitHub;
* одинаковое положение меток означает синхронизацию.

## Разобранные ошибки

### Pathspec did not match any files

Ошибка:

```text
fatal: pathspec 'docs/n8n-naming-rules.md' did not match any files
```

Причина: файл ещё не существовал либо его имя или путь были введены неверно.

Проверка:

```powershell
Get-ChildItem .\docs -Name
```

### Предупреждение CRLF и LF

Предупреждение:

```text
CRLF will be replaced by LF
```

Это не ошибка.

* `CRLF` — перенос строк Windows;
* `LF` — перенос строк Linux и стандарт репозитория;
* правила преобразования задаются в `.gitattributes`.

### Git не показывает пустую папку

Git отслеживает файлы, а не папки. Чтобы папка появилась в репозитории, внутри неё должен находиться отслеживаемый файл.

## Краткий алгоритм

```powershell
git status
git switch -c тип/название-задачи

# создать или изменить файлы

git status
git diff --check
git add путь-к-файлу
git diff --staged
git commit -m "тип: описание"

git switch main
git merge название-ветки
git push origin main
git status
git branch -d название-ветки
```

## Словарь урока

| English   | Произношение | Русский перевод         |
| --------- | ------------ | ----------------------- |
| Branch    | `[brɑːntʃ]`  | Ветка                   |
| Switch    | `[swɪtʃ]`    | Переключиться           |
| Create    | `[kriˈeɪt]`  | Создать                 |
| Commit    | `[kəˈmɪt]`   | Зафиксировать изменение |
| Merge     | `[mɜːrdʒ]`   | Объединить              |
| Push      | `[pʊʃ]`      | Отправить изменения     |
| Status    | `[ˈsteɪtəs]` | Состояние               |
| Staged    | `[steɪdʒd]`  | Подготовлено            |
| Untracked | `[ʌnˈtrækt]` | Не отслеживается        |
| Clean     | `[kliːn]`    | Чисто                   |
| Ahead     | `[əˈhed]`    | Впереди                 |
| Current   | `[ˈkɜːrənt]` | Текущий                 |

## Результат урока

Создан документ с правилами названий n8n в отдельной ветке, изменение проверено, зафиксировано, объединено с `main`, отправлено на GitHub, а завершённая ветка удалена.
