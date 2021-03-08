# Deploy Steps

1. Start Containers

```bash
docker-compose up --detach
```

2. Run Migration

```bash
docker-compose exec tubee flask deploy
```

# Accessing

| Service | Endpoint            |
| ------- | ------------------- |
| Nginx   | http://localhost:80 |

## Gracefully Restart Nginx

```bash
docker-compose kill -s HUP nginx
```

## Gracefully Restart Gunicorn

```bash
docker-compose kill -s HUP tubee
```

## Gracefully Restart Celery

```bash
docker-compose kill -s HUP celery
```

## Remove Postgres Data

```bash
docker volume rm tubee_postgres_data
```

## Apply Upgrade

```bash
docker build --tag tomy0000000/tubee .
docker-compose up --detach --no-deps tubee
```