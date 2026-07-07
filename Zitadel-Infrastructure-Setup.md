This page covers how to set up the Zitadel infrastructure for local development.

## Prerequisites

- Docker and Docker Compose
- The `LiturgicalCalendarAPI` repository cloned (the `docker-compose.yml` and `infrastructure/` directory are in the repo root)

## Quick Start

From the `LiturgicalCalendarAPI` directory:

```bash
docker compose up -d
```

This starts the following services:

| Service    | URL                                 | Purpose                                       |
| ---------- | ----------------------------------- | --------------------------------------------- |
| Zitadel    | <http://localhost:8080/ui/console>  | Admin console                                 |
| Login V2   | <http://localhost:8081/ui/v2/login> | Authentication UI                             |
| PostgreSQL | localhost:5432                      | Database (zitadel, litcal, openfga databases) |
| OpenFGA    | <http://localhost:8083>             | Fine-grained authorization (HTTP API)         |
| Adminer    | <http://localhost:8088>             | Database management UI                        |
| Mailpit    | <http://localhost:8025>             | Local email testing UI                        |

After the services are up, create the OpenFGA store and load the authorization model (see
[[OpenFGA Fine-Grained Authorization]]):

```bash
./scripts/setup-openfga.sh --update-env
```

## Initial Zitadel Configuration

After the services are running, configure the Zitadel project:

### 1. Log in to the Console

Open <http://localhost:8080/ui/console> and log in with the default admin credentials:

- **Username:** `root@LiturgicalCalendar.localhost`
- **Password:** `RootPassword1!`

### 2. Create the Project

Create a project named **"LiturgicalCalendar"**.

### 3. Create Roles

In the project, create these roles:

| Role              | Description                            |
| ----------------- | -------------------------------------- |
| `admin`           | System administrator                   |
| `developer`       | API consumer (register apps, API keys) |
| `calendar_editor` | Calendar data contributor              |
| `test_editor`     | Test definition author                 |

### 4. Create Applications

**API Application (Machine-to-Machine):**

- Name: "LiturgicalCalendar API"
- Type: API
- Auth Method: Private Key JWT or Client Credentials
- Generate a Personal Access Token (PAT) for `ZITADEL_MACHINE_TOKEN`

**Frontend Application (Web with PKCE):**

- Name: "LiturgicalCalendar Frontend"
- Type: Web
- Auth Method: PKCE
- Redirect URIs:
  - `http://localhost:3000/auth/callback` (development)
  - `https://your-production-domain.com/auth/callback` (production)
- Post Logout URIs:
  - `http://localhost:3000` (development)
  - `https://your-production-domain.com` (production)

### 5. Enable User Self-Registration

In Organization Settings > Login Behavior:

- Enable self-registration
- Configure email verification

### 6. Configure Environment Variables

Copy the client IDs from the applications you created and update your API `.env.local`:

```env
ZITADEL_ISSUER=http://localhost:8080
ZITADEL_CLIENT_ID=<frontend-client-id>
ZITADEL_PROJECT_ID=<project-id>
ZITADEL_MACHINE_TOKEN=<machine-user-pat>

DB_HOST=localhost
DB_PORT=5432
DB_NAME=litcal
DB_USER=litcal
DB_PASSWORD=litcal_secure_password
```

## Database Initialization

The `scripts/init-db.sql` script runs automatically on first PostgreSQL startup. It is
bootstrap-only: it creates the database roles and databases (including the `zitadel` database
managed entirely by Zitadel, the `litcal` application database, and the `openfga` database) and
enables the `pgcrypto` extension for UUID generation.

## Running Migrations

The application schema (access requests, applications, API keys, outbox, audit log) is managed
with [Doctrine Migrations](https://www.doctrine-project.org/projects/migrations.html). Migration
classes live in `src/Migrations/`. Apply them with:

```bash
composer db:migrate              # Apply pending migrations
composer db:migrations:status    # Show applied/pending versions
```

In deployed environments, migrations can also be applied through the operations endpoints
(`POST /_ops/migrate`, `GET /_ops/migrate/status`).

## Useful Commands

```bash
# Start services
docker compose up -d

# Stop services
docker compose down

# View logs
docker compose logs -f zitadel
docker compose logs -f login
docker compose logs -f db

# Reset everything (WARNING: destroys all data)
docker compose down -v
docker compose up -d

# Connect to PostgreSQL as superuser
docker compose exec db psql -U postgres

# Connect to application database
docker compose exec db psql -U litcal -d litcal

# Check login names if you can't log in
docker compose exec db psql -U postgres -d zitadel -c "select * from projections.login_names3;"
```

## Troubleshooting

### Zitadel won't start

Check if PostgreSQL is healthy:

```bash
docker compose ps
docker compose logs db
```

### Login V2 not working

Check if Zitadel is healthy and the PAT was generated:

```bash
docker compose logs login
```

The Login V2 service uses `network_mode: service:zitadel` to share Zitadel's network, so it can reach Zitadel at `localhost:8080` internally.

### Cannot connect to Zitadel Console

Ensure port 8080 is not in use by another service:

```bash
lsof -i :8080
```

### Database connection issues

Verify both databases were created:

```bash
docker compose exec db psql -U postgres -c '\l'
```

You should see both `zitadel` and `litcal` databases listed.

---

**Authentication & RBAC**: ← [[OpenFGA Fine-Grained Authorization]] | [[Home]] | [[Zitadel Production Deployment]] →
