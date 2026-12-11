# Практическая работа № 6. PostgreSQL, SQL и связанные таблицы

## Содержание
- [Выполнено](#выполнено)
- [Запуск базы данных и скриптов](#запуск-базы-данных-и-скриптов)
- [Структура базы данных](#структура-базы-данных)
- [Примеры работы запросов (JOIN и самостоятельная часть)](#примеры-работы-запросов-join-и-самостоятельная-часть)
- [Ответы на теоретические вопросы](#ответы-на-теоретические-вопросы)

## Выполнено
Развёрнута учебная база данных `tasks_lab` в PostgreSQL 17 (через Docker Compose), создана реляционная схема из двух связанных таблиц (`projects` и `tasks`), выполнены сценарии заполнения, выборки, мутаций и проверки ограничений целостности, а также написан скрипт самостоятельных заданий [`sql/07_assignments.sql`](sql/07_assignments.sql).

## Запуск базы данных и скриптов

Все команды выполняются из каталога `project-06`:

1. Поднятие контейнера и проверка статуса:
   ```bash
   docker compose up -d
   docker compose ps
   ```

2. Последовательный запуск базовых сценариев:
   ```bash
   docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/01_schema.sql
   docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/02_seed.sql
   docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/03_select.sql
   docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/04_mutations.sql
   docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/05_verify.sql
   docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/06_assert_constraints.sql
   ```

3. Запуск самостоятельных заданий (`sql/07_assignments.sql`):
   ```bash
   docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/02_seed.sql
   docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/07_assignments.sql
   ```

## Структура базы данных

В БД реализована связь **один-ко-многим (1:N)** (`projects.id → tasks.project_id`): один проект может включать множество задач, каждая задача относится к одному проекту.

* **`projects`** ([`sql/01_schema.sql`](sql/01_schema.sql)) — таблица проектов (`id` — `PRIMARY KEY`, `name` — `UNIQUE NOT NULL` с проверкой `CHECK` на непустую строку, `created_at` — `TIMESTAMPTZ`).
* **`tasks`** ([`sql/01_schema.sql`](sql/01_schema.sql)) — таблица задач (`id` — `PRIMARY KEY`, `project_id` — `FOREIGN KEY` на `projects(id)` с политикой `ON DELETE RESTRICT`, `title` — `NOT NULL` с проверкой `CHECK`, `status` — `'new'` или `'done'`, `priority` — от `1` до `3`, `created_at` — `TIMESTAMPTZ`).

## Примеры работы запросов (JOIN и самостоятельная часть)

* **Исходный код самостоятельных заданий:** [`sql/07_assignments.sql`](sql/07_assignments.sql)

1. Выборка задач с названиями проектов (`JOIN`):
```text
 id |       title       |   project_name   | status | priority 
----+-------------------+------------------+--------+----------
  4 | Настроить Flutter | Мобильный клиент | done   |        2
  1 | Изучить Go        | Учебный бэкенд   | new    |        2
  2 | Написать API      | Учебный бэкенд   | new    |        3
  3 | Временная задача  | Учебный бэкенд   | new    |        1
(4 rows)
```

2. Подсчёт задач по всем проектам, включая новый проект «Аналитика» без задач (`LEFT JOIN` + `COUNT(t.id)`):
```text
   project_name   | tasks_count 
------------------+-------------
 Учебный бэкенд   |           3
 Мобильный клиент |           1
 Аналитика        |           0
(3 rows)
```

## Ответы на теоретические вопросы

* **Как работают `LEFT JOIN` и `COUNT(t.id)`:** `LEFT JOIN` возвращает все записи из левой таблицы (`projects`), даже если в правой (`tasks`) нет связанных строк (для них поля задач равны `NULL`). Функция `COUNT(t.id)` подсчитывает только непустые (`NOT NULL`) значения, поэтому для проекта «Аналитика» без задач выводится `0`.
* **Почему `UPDATE` по `id` надёжнее, чем по заголовку (`title`):** в схеме таблицы столбец `title` не является уникальным (`UNIQUE`), поэтому в базе могут существовать задачи с одинаковым названием. Обновление по первичному ключу `id` гарантированно затрагивает только одну конкретную запись.
* **Преимущества PostgreSQL перед хранением в JSON (из ПР № 5):** СУБД автоматически проверяет целостность данных и связей (`PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `UNIQUE`), поддерживает транзакции с откатом (`BEGIN` / `COMMIT` / `ROLLBACK`), позволяет выполнять сложные выборки и объединения на стороне сервера и обеспечивает безопасную многопользовательскую работу без перезаписи всего файла.
