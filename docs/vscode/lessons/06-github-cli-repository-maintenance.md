# Урок 06 — GitHub CLI и обслуживание репозитория

Статус: `Освоено`

## Цель урока

Научиться безопасно:

- устанавливать и проверять GitHub CLI;
- авторизоваться через браузер;
- переименовывать репозиторий GitHub;
- обновлять адрес удалённого репозитория;
- переименовывать локальную папку;
- проверять итоговую синхронизацию.

## Что такое GitHub CLI

`GitHub CLI` — официальный инструмент управления GitHub из терминала.

Его команды начинаются с:

```text
gh
```

## 1. Проверить GitHub CLI

```powershell
gh --version
```

Если команда не распознана, GitHub CLI ещё не установлен либо терминал нужно перезапустить после установки.

## 2. Установить GitHub CLI

В Windows PowerShell:

```powershell
winget install --id GitHub.cli --source winget
```

После установки открыть новое окно терминала и повторить:

```powershell
gh --version
```

## 3. Авторизоваться в GitHub

```powershell
gh auth login
```

В процессе авторизации были выбраны:

```text
GitHub.com
HTTPS
Authenticate Git with your GitHub credentials: Yes
Login with a web browser
```

GitHub CLI показывает одноразовый код и открывает страницу входа в браузере.

Одноразовый код:

- действует только во время текущего входа;
- не является постоянным паролем;
- не сохраняется в репозитории;
- не публикуется в документации.

## 4. Проверить авторизацию

```powershell
gh auth status
```

Успешный результат содержит:

```text
Logged in to github.com
Active account: true
Git operations protocol: https
```

Токены, пароли и другие учётные данные нельзя добавлять в Git.

## 5. Переименовать репозиторий

Старое название:

```text
Python-templates
```

Новое название:

```text
automation-knowledge-base
```

Команда:

```powershell
gh repo rename -R oleg977/Python-templates automation-knowledge-base
```

Обозначения:

- `repo rename` — переименовать репозиторий;
- `-R` — указать конкретный репозиторий;
- `oleg977/Python-templates` — владелец и старое название;
- `automation-knowledge-base` — новое название.

## 6. Проверить новое название

```powershell
gh repo view oleg977/automation-knowledge-base --json nameWithOwner,url,defaultBranchRef
```

Команда проверяет:

- полное название репозитория;
- новый URL;
- основную ветку `main`.

## 7. Обновить origin

`Origin` — стандартное имя удалённого репозитория, связанного с локальным проектом.

Новый адрес устанавливается командой:

```powershell
git remote set-url origin https://github.com/oleg977/automation-knowledge-base.git
```

Проверка:

```powershell
git remote -v
```

Новый адрес должен отображаться для:

```text
fetch
push
```

- `Fetch` — получить изменения;
- `Push` — отправить изменения.

## 8. Проверить связь с GitHub

```powershell
git fetch origin
git status
```

Ожидаемый результат:

```text
On branch main
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
```

## 9. Ошибка not a git repository

Ошибка:

```text
fatal: not a git repository
```

возникла при выполнении команды из системной или родительской папки, например:

```text
C:\Windows\System32\WindowsPowerShell\v1.0
D:\KnowledgeBase
```

Эти папки не являются Git-репозиторием.

Команды проекта необходимо выполнять внутри каталога:

```text
D:\KnowledgeBase\automation-knowledge-base
```

Проверка текущей папки:

```powershell
Get-Location
```

## 10. Переименовать локальную папку

Сначала перейти в родительскую папку:

```powershell
Set-Location D:\KnowledgeBase
```

Затем переименовать каталог:

```powershell
Rename-Item -Path .\Python-templates -NewName automation-knowledge-base
```

Проверка:

```powershell
Get-Item .\automation-knowledge-base | Select-Object FullName
```

## 11. Открыть переименованный проект

```powershell
code .\automation-knowledge-base
```

После открытия проверить путь:

```powershell
Get-Location
```

Ожидаемый результат:

```text
D:\KnowledgeBase\automation-knowledge-base
```

## 12. Итоговая проверка

Сначала необходимо находиться внутри папки репозитория:

```powershell
Set-Location D:\KnowledgeBase\automation-knowledge-base
```

Затем выполнить:

```powershell
git status
git remote -v
gh --version
```

Необходимо убедиться, что:

- открыта правильная папка;
- активна нужная ветка;
- рабочие изменения ожидаемы;
- `origin` содержит новый URL;
- команда `gh` работает в терминале VS Code.

## Важные правила безопасности

- Не сохранять токены, пароли и одноразовые коды.
- Перед командами Git проверять текущую папку.
- Перед переименованием проверять `git status`.
- После переименования обновлять `origin`.
- После обновления `origin` выполнять `git fetch`.
- Локальную папку переименовывать, а не удалять.

## Краткий алгоритм

```powershell
gh --version
gh auth status

git status

gh repo rename -R владелец/старое-имя новое-имя
gh repo view владелец/новое-имя --json nameWithOwner,url,defaultBranchRef

git remote set-url origin новый-url
git remote -v
git fetch origin
git status
```

Переименование локальной папки:

```powershell
Set-Location D:\KnowledgeBase
Rename-Item -Path .\старое-имя -NewName новое-имя
code .\новое-имя
```

## Словарь урока

| English | Произношение | Русский перевод |
|---|---|---|
| Repository | `[rɪˈpɑːzətɔːri]` | Репозиторий |
| Rename | `[ˌriːˈneɪm]` | Переименовать |
| Remote | `[rɪˈmoʊt]` | Удалённый |
| Origin | `[ˈɔːrɪdʒɪn]` | Имя удалённого репозитория |
| Authentication | `[ɔːˌθentɪˈkeɪʃən]` | Авторизация |
| Credentials | `[krəˈdenʃəlz]` | Учётные данные |
| Fetch | `[fetʃ]` | Получить изменения |
| Push | `[pʊʃ]` | Отправить изменения |
| Owner | `[ˈoʊnər]` | Владелец |
| Maintenance | `[ˈmeɪntənəns]` | Обслуживание |

## Результат урока

Репозиторий переименован в `automation-knowledge-base`. Локальная папка и адрес `origin` обновлены, GitHub CLI настроен, а синхронизация с GitHub проверена.