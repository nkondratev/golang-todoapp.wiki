## Настройка

Все параметры задаются переменными окружения (файл `.env`, образец — `.env.example`).

| Переменная | Описание | Значение по умолчанию / пример |
|---|---|---|
| `HTTP_ADDR` | адрес и порт HTTP-сервера | `:5050` |
| `HTTP_SHUTDOWN_TIMEOUT` | время на корректное завершение работы | `30s` |
| `ALLOWED_ORIGINS` | разрешённые источники CORS, через запятую | `http://localhost:5050,null` |
| `POSTGRES_USER` | пользователь базы данных | *обязательно* |
| `POSTGRES_PASSWORD` | пароль базы данных | *обязательно* |
| `POSTGRES_DB` | имя базы данных | *обязательно* |
| `POSTGRES_TIMEOUT` | таймаут операций с базой данных | `10s` |
| `POSTGRES_HOST` | адрес базы данных (в Docker задаётся автоматически) | `todoapp-postgres` / `localhost` при локальном запуске |
| `POSTGRES_PORT` | порт базы данных | `5432` |
| `LOGGER_LEVEL` | уровень логирования | `DEBUG` |
| `LOGGER_FOLDER` | каталог для файлов логов (в Docker и `make todoapp-run` задаётся автоматически) | `out/logs` |
| `TIME_ZONE` | часовой пояс приложения | `UTC` |

## Команды Makefile

| Команда | Что делает |
|---|---|
| `make env-up` / `make env-down` | запускает / останавливает PostgreSQL |
| `make env-cleanup` | удаляет данные базы данных (с подтверждением) |
| `make env-port-forward` / `make env-port-close` | открывает / закрывает порт базы данных на `localhost:5432` |
| `make migrate-up` / `make migrate-down` | применяет / откатывает миграции |
| `make migrate-create seq=имя` | создаёт новую пару файлов миграции |
| `make todoapp-deploy` / `make todoapp-undeploy` | собирает и запускает / останавливает приложение в Docker |
| `make todoapp-run` | запускает приложение локально из исходного кода |
| `make swagger-gen` | пересоздаёт Swagger-документацию в каталоге `docs` |
| `make test` | запускает тесты |
| `make logs-cleanup` | удаляет файлы логов (с подтверждением) |
| `make ps` | показывает состояние контейнеров |
