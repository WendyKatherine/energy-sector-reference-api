# Runbook — Database roles

**Goal:** the application can read and write rows but cannot create, alter or drop schema objects. Only migrations can.

**Symptom this prevents:** a bug or an attacker reaches SQL injection and the worst case is data corruption, not `DROP TABLE`.

---

## 0. Container and environment (do this first)

The container is initialised **once**. If the data volume already exists, changing `POSTGRES_*` afterwards has no effect: PostgreSQL reads credentials from the volume, not from the environment. That is the cause of `role "postgres" does not exist`.

Names used throughout this runbook:

| Role | Purpose |
|---|---|
| `postgres` | container superuser. Administration only, never used by the application |
| `migrator` | owns tables and runs migrations |
| `energy_app` | the application: DML only |

`.env` (never committed) must contain:

```
POSTGRES_USER=postgres
POSTGRES_PASSWORD=<superuser password>
POSTGRES_DB=energy_dev
DATABASE_URL=postgresql+psycopg://energy_app:<app password>@localhost:5433/energy_dev
MIGRATION_DATABASE_URL=postgresql+psycopg://migrator:<migration password>@localhost:5433/energy_dev
ENVIRONMENT=local
DEBUG=true
```

`.env.example` carries the same keys with placeholder values, and `docker-compose.yml` should default `POSTGRES_USER` to `postgres`: a wrong fallback that silently creates a different superuser is worse than no fallback.

Then recreate the volume so the new credentials take effect:

```bash
docker compose down -v
docker compose up -d
docker compose exec postgres psql -U postgres -d energy_dev -c "select current_user, version();"
```

Expected: `postgres` and `PostgreSQL 17.x`. If the role is missing, the volume was not recreated.

## 1. Roles

Connect as the container superuser:

```bash
docker compose exec postgres psql -U postgres -d postgres
```

```sql
-- owner of every object created by migrations
CREATE ROLE migrator LOGIN PASSWORD '<from .env: MIGRATOR_PASSWORD>';

-- the application: no schema privileges at all
CREATE ROLE energy_app LOGIN PASSWORD '<from .env: APP_PASSWORD>';
```

**The application database already exists.** `POSTGRES_DB` created it during initialisation, owned by the superuser. Creating it again fails with `already exists`, so the owner is changed instead:

```sql
ALTER DATABASE energy_dev OWNER TO migrator;
```

Why this matters: since PostgreSQL 15 the `public` schema is owned by `pg_database_owner`, which resolves to **the database owner**. Changing the database owner therefore hands the schema to `migrator`, and that is what allows it to create tables and to set default privileges for future ones.

The test database does not exist yet, so it is created with the right owner from the start:

```sql
CREATE DATABASE energy_test OWNER migrator;
```

Verify:

```sql
\du
\l energy_dev
```

`energy_dev` must show `migrator` as owner. If it still says `postgres`, the `ALTER DATABASE` did not run in the right database — it must be executed while connected to `postgres`, not to `energy_dev`.

## 2. Privileges (run inside each database)
## 2. Privileges (run inside each database)

```bash
docker compose exec postgres psql -U postgres -d energy_dev
```

```sql
GRANT CONNECT ON DATABASE energy_dev TO energy_app;

-- without USAGE on the schema, the app cannot even see the tables
GRANT USAGE ON SCHEMA public TO energy_app;

GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO energy_app;

-- sequences are required for INSERT: they generate the ids
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO energy_app;

-- future objects created by migrator inherit these grants automatically
ALTER DEFAULT PRIVILEGES FOR ROLE migrator IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO energy_app;

ALTER DEFAULT PRIVILEGES FOR ROLE migrator IN SCHEMA public
  GRANT USAGE, SELECT ON SEQUENCES TO energy_app;

-- explicit, even though PostgreSQL 15+ already removed this
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
```

Repeat the same block for `energy_test` with its own `GRANT CONNECT ON DATABASE energy_test`.

**The line that makes this survive:** `ALTER DEFAULT PRIVILEGES`. Without it, every new table created by a migration is born without permissions for `energy_app`, and you would repeat the `GRANT` by hand after each migration.

## 3. Verification (the point of the exercise)

```bash
docker compose exec postgres psql -U energy_app -d energy_dev
```

```sql
SELECT 1;                          -- must work
CREATE TABLE should_fail (x int);  -- must fail
```

Expected error:

```
ERROR:  permission denied for schema public
```

**Save that message.** It is the evidence for ADR-002: the decision is real, not declarative.

## 4. How each component connects

| Component | Role | URL variable |
|---|---|---|
| FastAPI application | `energy_app` | `DATABASE_URL` |
| Alembic | `migrator` | `MIGRATION_DATABASE_URL` |
| psql for inspection | `postgres` | none (local only) |

The application not knowing a migration password is the whole point: there is no code path where it could alter the schema.

## 5. Rollback

```sql
-- inside the database
REVOKE ALL ON ALL TABLES IN SCHEMA public FROM energy_app;
REVOKE USAGE ON SCHEMA public FROM energy_app;
REVOKE CONNECT ON DATABASE energy_dev FROM energy_app;

-- as superuser
DROP ROLE energy_app;
```

Local development only: `docker compose down -v` removes the volume and every role with it.

## 6. Production note

Passwords never live in a runbook, a repository or a compose file. Locally they come from `.env` (ignored). In AWS they come from Secrets Manager, injected into the task at runtime — never baked into the image.
