# Практическая работа № 7. PostgreSQL из Go с помощью GORM

## Содержание
- [Выполнено](#выполнено)
- [Запуск базы данных и приложения](#запуск-базы-данных-и-приложения)
- [Модели и операции репозитория](#модели-и-операции-репозитория)
- [Примеры работы CLI-команд](#примеры-работы-cli-команд)

## Выполнено
Подключено консольное Go-приложение [`cmd/task-db`](cmd/task-db) к реляционной базе данных PostgreSQL (`tasks_lab`) с помощью ORM-библиотеки GORM. В [`cmd/task-db/repository.go`](cmd/task-db/repository.go) реализованы CRUD-операции, фильтрация задач по проекту (`by-project`), предзагрузка связанных сущностей (`Preload("Project")`), а также обработка ошибок валидации и отсутствующих записей (`gorm.ErrRecordNotFound` и проверка `RowsAffected`).

## Запуск базы данных и приложения

1. Запуск контейнера PostgreSQL из каталога ПР № 6:
   ```bash
   docker compose -f project-06/compose.yaml up -d
   docker compose -f project-06/compose.yaml ps
   ```

2. Задание переменной окружения для подключения (из корня `go-practice-01`):
   ```bash
   export TASKS_DSN='host=127.0.0.1 port=55432 user=student password=local_training_only dbname=tasks_lab sslmode=disable'
   ```

3. Запуск команд приложения и проверок:
   ```bash
   go run ./project-07/cmd/task-db projects
   go run ./project-07/cmd/task-db list
   go test ./project-07/cmd/task-db
   go vet ./project-07/cmd/task-db
   ```

## Модели и операции репозитория

* **Модели ([`cmd/task-db/model.go`](cmd/task-db/model.go)):** структуры `Project` и `Task` отображаются на таблицы `projects` и `tasks` без вызова `AutoMigrate`, чтобы сохранить все ограничения схемы из ПР № 6 (`FOREIGN KEY`, `CHECK`, `UNIQUE`, `ON DELETE RESTRICT`).
* **Репозиторий ([`cmd/task-db/repository.go`](cmd/task-db/repository.go)):**
  * `listProjects` / `listTasks` / `listProjectTasks` — выборка списков с сортировкой по `id` и подгрузкой проекта через `Preload("Project")`.
  * `getTask` — поиск задачи по ID с проверкой `errors.Is(err, gorm.ErrRecordNotFound)`.
  * `createTask` — валидация входных данных, проверка существования проекта и создание записи через `Create`.
  * `completeTask` / `deleteTask` — обновление статуса и удаление записи с проверкой `RowsAffected == 0`.

## Примеры работы CLI-команд

* **Исходный код:** [`cmd/task-db/repository.go`](cmd/task-db/repository.go)

```text
\$ go run ./project-07/cmd/task-db projects
1 | Учебный бэкенд
2 | Мобильный клиент

\$ go run ./project-07/cmd/task-db create 1 "Сделать тест в СДО" 3
6 | проект 1 (Учебный бэкенд) | Сделать тест в СДО | статус=new | приоритет=3

\$ go run ./project-07/cmd/task-db list
1 | проект 1 (Учебный бэкенд) | Временная задача | статус=new | приоритет=1
2 | проект 1 (Учебный бэкенд) | Написать API | статус=new | приоритет=3
3 | проект 1 (Учебный бэкенд) | Изучить Go | статус=new | приоритет=2
4 | проект 2 (Мобильный клиент) | Настроить Flutter | статус=done | приоритет=2
6 | проект 1 (Учебный бэкенд) | Сделать тест в СДО | статус=new | приоритет=3

\$ go run ./project-07/cmd/task-db create 1 "Сделать тест в СДО" 9
ошибка: название должно быть непустым, приоритет от 1 до 3
```
