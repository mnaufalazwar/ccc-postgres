# ChitChatClub — Database

Docker Compose setup for PostgreSQL and pgAdmin, used for local development of the ChitChatClub platform.

## Related Repositories

| Repository | Description |
|------------|-------------|
| [ccc-backend](https://github.com/YOUR_USERNAME/ccc-backend) | Spring Boot 3 REST API |
| [ccc-frontend](https://github.com/YOUR_USERNAME/ccc-frontend) | React + TypeScript frontend |
| [ccc-documentation](https://github.com/YOUR_USERNAME/ccc-documentation) | Full project documentation |

## Quick Start

```bash
cd dev
docker compose up -d
```

## Services

| Service | URL | Credentials |
|---------|-----|-------------|
| PostgreSQL | `localhost:5433` | User: `postgres`, Password: `postgres`, DB: `chitchatclub` |
| pgAdmin | http://localhost:5050 | Email: `admin@local.dev`, Password: `admin` |

> Port 5433 is used instead of the default 5432 to avoid conflicts with locally installed PostgreSQL.

## Connecting pgAdmin to the Database

1. Open http://localhost:5050 and log in
2. Right-click **Servers** → **Register** → **Server**
3. **General** tab: Name = `chitchatclub`
4. **Connection** tab:
   - Host: `postgres` (Docker service name, **not** `localhost`)
   - Port: `5432`
   - Username: `postgres`
   - Password: `postgres`
5. Click **Save**

## Useful Commands

```bash
cd dev

# Check container status
docker compose ps

# View database logs
docker compose logs postgres

# Stop (keeps data)
docker compose down

# Stop and wipe all data (fresh start)
docker compose down -v
```
