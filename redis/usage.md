# Redis

This project uses Redis as an in-memory cache for the Spring Boot application.

## Start Redis(detached mode = -d)

```bash
docker compose up -d
```

## Stop Redis

```bash
docker compose down
```

## View Logs

```bash
docker compose logs -f redis
```

## Open Redis CLI

```bash
docker exec -it redis redis-cli
```

## Test Connection

```text
PING
```

Expected output:

```text
PONG
```

## Configuration

Configure Redis using the `.env` file.

Example:

```env
REDIS_IMAGE=redis:8-alpine
REDIS_CONTAINER_NAME=redis
REDIS_PORT=6379
REDIS_APPEND_ONLY=no
```

## Spring Boot

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
```

## Notes

- Redis is used only as a cache.
- The database is the source of truth.
- `REDIS_APPEND_ONLY=no` disables persistence since cached data can be rebuilt from the database.
