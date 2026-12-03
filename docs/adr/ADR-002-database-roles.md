# ADR-002 — Separate database roles for the application and migrations

- **Date:** 2026-12-02
- **Status:** accepted
- **Decides:** Wendy Gómez
- **Depends on:** ADR-001 (synchronous persistence)

## Context

With a single database user, the application has whatever the user has. If that user owns the schema — as it does when it is the one created by `POSTGRES_USER` — then an SQL injection, a bug in a query builder, or a careless `db.drop_all()` in a script can destroy the schema in production.

Most tutorials solve this with one superuser in `.env` and never revisit it. The cost is invisible until it is not.

## Decision

Three roles, each with a different job:

| Role | Purpose | Privileges | Credential used by |
|---|---|---|---|
| `postgres` | container administration | superuser | nobody at runtime; interactive use only |
| `migrator` | owns tables, runs migrations | DDL inside the database | `MIGRATION_DATABASE_URL` (Alembic) |
| `energy_app` | the running application | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | `DATABASE_URL` (FastAPI) |

The database is owned by `migrator`, not by the application role. Since PostgreSQL 15 the `public` schema is owned by `pg_database_owner`, which resolves to the database owner — so changing the database owner is what hands schema control to `migrator`.

Privileges are granted in two ways:

1. **Now**, over the objects that exist (`GRANT ... ON ALL TABLES`).
2. **For the future**, with `ALTER DEFAULT PRIVILEGES FOR ROLE migrator`, so every table a migration creates is born with the application's grants already applied.

The second is what makes the design survive. Without it, the third migration produces a table the application cannot read and the failure looks like a permissions bug in the ORM.

## Consequences

**Positive**

- The blast radius of an application-level SQL failure is data, not structure. No `DROP TABLE`, no `ALTER`, no new schemas.
- The application does not know the migration credential. There is no code path where it could alter the schema, even by accident.
- Migrations become a deliberate operational step, not something the app might do at import time.
- The separation is testable: one query attempt proves it (see Evidence).

**Negative**

- Two credentials to store and rotate instead of one.
- New object types (schemas, types, functions) still need explicit grants; only tables and sequences are covered by the default privileges.
- A superuser exists inside the local container. It is administration-only by convention, not by enforcement — nothing stops a developer from using it.

**Cost to reverse**

Low. Dropping the two roles and pointing both URLs at `postgres` returns the project to the single-user model in minutes. The migrations and the schema are unaffected.

## Evidence (2026-12-02, local PostgreSQL 17.12)

```
$ psql -h 127.0.0.1 -U energy_app -d energy_dev -c "select current_user;"
 current_user
--------------
 energy_app

energy_dev=> SELECT 1;
 ?column?
----------
        1

energy_dev=> CREATE TABLE should_fail (x int);
ERROR:  permission denied for schema public
```

The connection over TCP also proves the credential works under SCRAM; the socket inside the container is `trust` and would not have proven it.

## Alternatives rejected

**One application user with full privileges.** Simplest to configure and what most examples do. It makes the application the owner of its own schema, which is precisely the risk this ADR exists to remove.

**A separate database cluster per role.** Real isolation, but it doubles the infrastructure for a benefit that row-level grants already provide inside one database.

**Row-level security instead of role separation.** Solves a different problem (which rows a user may see). It does not prevent `DROP TABLE`.

## Review

Revisit when the database moves to RDS and credentials move to Secrets Manager, or when a second schema or a reporting role appears. At that point the grants are managed as code, not as a runbook.
