## Быстрый старт

### Что понадобится

- Docker и Docker Compose;
- Make;
- Go 1.26.2 или новее — только если запускать приложение без Docker.

### 1. Получение проекта и настройка окружения

```bash
git clone https://github.com/nkondratev/golang-todoapp.git
cd golang-todoapp
cp .env.example .env
```

Откройте файл `.env` и заполните параметры базы данных (они пустые в примере):

```env
POSTGRES_USER=todo
POSTGRES_PASSWORD=придумайте_пароль
POSTGRES_DB=todoapp
```

Файл `.env` добавлен в `.gitignore` и не попадёт в репозиторий.

### 2. Запуск в Docker (рекомендуется)

```bash
make env-up          # запустить PostgreSQL
make migrate-up      # создать таблицы в базе данных
make todoapp-deploy  # собрать и запустить приложение
```

Приложение будет доступно по адресу **http://127.0.0.1:5050**:

| Адрес | Что открывается |
|---|---|
| http://127.0.0.1:5050/ | веб-интерфейс |
| http://127.0.0.1:5050/swagger/ | Swagger UI с описанием API |
| http://127.0.0.1:5050/api/v1 | базовый адрес REST API |

Остановить приложение: `make todoapp-undeploy`, остановить базу данных: `make env-down`.

### 3. Запуск без Docker для приложения (режим разработки)

База данных по-прежнему запускается в Docker, а само приложение — локально:

```bash
make env-up              # PostgreSQL
make env-port-forward    # открыть порт 5432 базы данных на localhost
make migrate-up          # миграции
make todoapp-run         # запуск приложения из исходного кода
```

Закрыть проброс порта: `make env-port-close`.
