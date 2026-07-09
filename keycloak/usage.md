# Local Keycloak + PostgreSQL

## Start

Start the stack (creates containers if they don't exist, otherwise starts them):

```bash
docker compose up -d
```

---

## Stop

Stop and remove the containers (database is preserved because the Docker volume is kept):

```bash
docker compose down
```

---

## Remove Everything (Fresh Start)

⚠️ This removes the PostgreSQL volume and **deletes all data**, including:

* Keycloak realms
* Users
* Clients
* Roles
* Sessions
* PostgreSQL databases

```bash
docker compose down -v
```

---

## Check Running Containers

```bash
docker ps
```

Show all containers (including stopped):

```bash
docker ps -a
```

---

## View Logs

Keycloak:

```bash
docker logs -f keycloak
```

PostgreSQL:

```bash
docker logs -f keycloak-postgres
```

Or view logs for the entire stack:

```bash
docker compose logs -f
```

---

# Keycloak

URL:

```
http://localhost:8080
```

Admin Username:

```
admin
```

Admin Password:

```
admin123
```

---

# PostgreSQL

The PostgreSQL instance initially contains only the Keycloak database.

| Database | Owner    |
| -------- | -------- |
| keycloak | keycloak |

Do **not** use the `keycloak` database or PostgreSQL user for your application.

Create a separate database and PostgreSQL user for every application.

---

## Connect to PostgreSQL

```bash
docker exec -it keycloak-postgres psql -U keycloak
```

---

## Example: Create Database for an Application

```sql
CREATE USER notz_user WITH PASSWORD 'notz123';

CREATE DATABASE notz_db OWNER notz_user;

GRANT ALL PRIVILEGES ON DATABASE notz_db TO notz_user;
```

Now configure Spring Boot:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/notz_db
spring.datasource.username=notz_user
spring.datasource.password=notz123
```

---

# Keycloak Setup (Per Project)

For every new project:

1. Create a new Realm.
2. Create a Client.
3. Create Roles.
4. Create Users (or configure your preferred registration flow).

Point Spring Boot to the correct realm:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8080/realms/<your-realm>
```

Example:

```yaml
issuer-uri: http://localhost:8080/realms/mynotz
```

---

# Notes

* Use **one Realm per unrelated project**.
* Use **one PostgreSQL database per application**.
* Use **one PostgreSQL user per application**.
* Never let your application use the `keycloak` PostgreSQL user.
* Pin Docker images to specific versions (avoid `latest`).

---

# Daily Workflow

```bash
# Start or resume everything
docker compose up -d

# Work on your project...

# Stop when finished
docker compose down
```

`docker compose up -d` is safe to run repeatedly:

* Creates containers if they don't exist.
* Starts them if they are stopped.
* Leaves them running if they're already up.
* Recreates them only when the Compose configuration changes.

