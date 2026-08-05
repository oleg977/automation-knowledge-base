# Python Templates

Личная база знаний с учебными примерами, шаблонами и небольшими проектами на Python.

Репозиторий используется как рабочий справочник. Здесь хранятся примеры по основам Python, алгоритмам, базам данных, параллельному выполнению задач, веб-разработке, тестированию и веб-скрейпингу.

> **Важно:** репозиторий публичный. Секреты, токены, пароли и настоящие `.env`-файлы здесь не хранятся.

## Быстрый старт

Клонировать репозиторий и перейти в его папку:

```powershell
git clone https://github.com/oleg977/Python-templates.git
cd Python-templates
```

Создать и активировать виртуальное окружение в Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Зависимости каждого самостоятельного примера устанавливаются из файла `requirements.txt` в соответствующей папке. Например:

```powershell
python -m pip install -r .\web_scraping\requirements.txt
```

## Правила хранения материалов

- Каждый самостоятельный пример хранится в отдельной тематической папке.
- Исполняемый код хранится в файлах `.py`, а пояснения — в `README.md`.
- Прямые зависимости примера записываются в его `requirements.txt`.
- Образец переменных окружения хранится в `.env.example`.
- Настоящие `.env`-файлы, токены, пароли и ключи не добавляются в Git.
- Виртуальное окружение `.venv` создаётся локально и не публикуется.
- Изменения готовятся в отдельной ветке, проверяются и только затем объединяются с `main`.

## Навигация по разделам

| Раздел | Содержимое |
|---|---|
| [`algorithms`](./algorithms) | Учебные примеры алгоритмов |
| [`basics`](./basics) | Базовые конструкции Python |
| [`concurrency`](./concurrency) | Потоки, процессы и асинхронное выполнение |
| [`data_structures`](./data_structures) | Структуры данных |
| [`database`](./database) | Работа с базами данных |
| [`django_basic`](./django_basic) | Базовые примеры Django |
| [`exceptions`](./exceptions) | Обработка исключений |
| [`files`](./files) | Работа с файлами |
| [`flask_basic`](./flask_basic) | Базовые примеры Flask |
| [`functions`](./functions) | Функции Python |
| [`git_basic`](./git_basic) | Команды и учебные материалы по Git |
| [`modules_and_packages`](./modules_and_packages) | Модули, импорты и пакеты |
| [`new_shoplist`](./new_shoplist) | Учебный проект Django |
| [`oop`](./oop) | Объектно-ориентированное программирование |
| [`python_basic`](./python_basic) | Дополнительные примеры Python |
| [`telegram_bot`](./telegram_bot) | Примеры Telegram-ботов |
| [`testing`](./testing) | Тестирование Python-кода |
| [`web_scraping`](./web_scraping) | HTTP-запросы и веб-скрейпинг |