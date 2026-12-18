# Синхронизация деталей из CMS

## Workflow

![Workflow](docs/screenshots/workflow.jpg)

## Результат первого этапа

![Результат](docs/screenshots/result.jpg)

## Результат второго этапа

Добавлено 50 деталей, обновлено 10, ещё 40 отмечены как удалённые. В отчёт вошли последние известные данные всех 100 деталей.

![Ответ Report API за второй этап](docs/screenshots/result-stage-2.jpg)

## Запуск

1. Заполните .env по образцу и выполните docker compose up -d

2. Импортируйте workflow.json в n8n

3. В ноде Get CMS Spares выберите Basic Auth, для логина и пароля возьмите значения STUDENT_USERNAME и STUDENT_PASSWORD из .env

4. В ноде Get DB Spares создайте подключение Postgres, в поле Host укажите postgres, в Port 5432. Для Database, User и Password возьмите значения POSTGRES_DB, POSTGRES_USER и POSTGRES_PASSWORD из .env

5. В остальных четырёх нодах Postgres выберите то же подключение

6. Нажмите **Execute workflow** для синхронизации и отправки CSV в `/report/csv`.
