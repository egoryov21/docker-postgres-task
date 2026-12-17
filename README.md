# Docker PostgreSQL (Vorobiev)

Контейнер PostgreSQL, запускаемый через Docker Compose.

## Запуск
```bash
docker compose up -d
```

## Параметры
- Имя контейнера: `vorobiev`
- Образ: `postgres:16`
- Порт: `5432:5432`
- БД: `vorobiev_db`
- Пользователь: `vorobiev`

## Проверка
```bash
docker ps --filter name=vorobiev
```
