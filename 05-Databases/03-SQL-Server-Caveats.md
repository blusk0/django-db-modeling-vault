---
tags: [databases, sql-server, caveats]
---

# SQL Server Caveats

> **Summary** — **SQL Server is not officially supported by Django core.** Using it requires the third-party backend **`mssql-django`** (maintained by Microsoft, built on `pyodbc` + an ODBC driver). It works, but you should plan around real feature gaps: no JSONB-equivalent indexing, no array fields, weaker `RETURNING` semantics, case-insensitive collations by default, and significant migration footguns under load. Pick SQL Server only when an external constraint forces you to — never as a greenfield default.

## What "not supported" means

Django's official supported list (per [the docs](https://docs.djangoproject.com/en/5.0/ref/databases/)) is:

- PostgreSQL
- MariaDB
- MySQL
- Oracle
- SQLite

SQL Server is **absent** from that list. The Django team does not test against it, doesn't ship features for it, and doesn't guarantee that ORM features work correctly there. Use of SQL Server depends entirely on **`mssql-django`**, a third-party backend.

## The backend: `mssql-django`

- Repository: https://github.com/microsoft/mssql-django
- Maintainer: **Microsoft**.
- Driver: `pyodbc` (Python) + Microsoft's **ODBC Driver 18 for SQL Server** (system-level).
- Django version support: tracks recent Django LTS + current. Verify their matrix before pinning a Django version.

### Install

```bash
pip install mssql-django pyodbc
# On macOS:
brew tap microsoft/mssql-release https://github.com/Microsoft/homebrew-mssql-release
brew install msodbcsql18 mssql-tools18
# On Debian/Ubuntu:
sudo apt-get install -y unixodbc unixodbc-dev
# Then the msodbcsql18 .deb from Microsoft's apt repo
```

ODBC driver setup is the **first place new projects get stuck**. Containerize it (Microsoft publishes Dockerfiles) or document it ruthlessly in your README.

### `DATABASES` configuration

```python
DATABASES = {
    "default": {
        "ENGINE": "mssql",
        "NAME": "mydb",
        "USER": "sa",
        "PASSWORD": os.environ["DB_PASSWORD"],
        "HOST": "db.internal",
        "PORT": "1433",
        "OPTIONS": {
            "driver": "ODBC Driver 18 for SQL Server",
            "extra_params": "TrustServerCertificate=yes;",
        },
    }
}
```

The `extra_params` is needed against dev instances with self-signed TLS certs.

## Feature gaps vs Postgres

| Feature | Postgres | SQL Server (via `mssql-django`) |
|---|---|---|
| `JSONField` queries | JSONB, indexed, rich operators | Works but `JSON_QUERY`/`JSON_VALUE`; indexing is awkward |
| `ArrayField` | yes | **no** (not even in `mssql-django`) |
| `HStoreField` | yes | no |
| Range fields | yes | no |
| `CITextField` | yes (citext) | n/a — collation-driven (see below) |
| Trigram search | `pg_trgm` | no |
| `ExclusionConstraint` | yes | no |
| `GeneratedField` (db_persist=True) | yes | yes (computed columns) — but with caveats |
| `CREATE INDEX CONCURRENTLY` | yes | **no** — SQL Server has `ONLINE = ON` for some operations, not as direct |
| Transactional DDL | partial | yes, but with edge cases around schema modifications |
| `RETURNING` clause | yes | partial — uses `OUTPUT` instead; some quirks via the ORM |
| Case-sensitive comparisons | default | **case-insensitive by default** (CI_AS collation) |

### Case sensitivity is the silent killer

SQL Server's default collation is **case-insensitive, accent-sensitive** (`SQL_Latin1_General_CP1_CI_AS`). Two consequences:

1. `Customer.objects.filter(email="ada@example.com")` matches `Ada@Example.com`. **This may not be what you want.** Users named "ADMIN" and "admin" collide.
2. Unique constraints become case-insensitive too — `UniqueConstraint(fields=["username"])` will reject `Admin` if `admin` exists.

You can override per-column with a `CS_AS` (case-sensitive, accent-sensitive) collation, but the migration syntax is bespoke and `mssql-django` doesn't make it ergonomic.

### Identity columns and bulk insert

SQL Server uses `IDENTITY` columns for auto-incrementing PKs. Two gotchas:

1. **`bulk_create` with explicit IDs** requires `SET IDENTITY_INSERT ON`, which Django doesn't do automatically. Work around: don't set explicit IDs, or use raw SQL.
2. **Identity gaps** are normal (a rollback "burns" the IDs). Don't rely on contiguous IDs.

### Migrations under load

SQL Server's schema modification under concurrent traffic is more invasive than Postgres. Adding a NOT NULL column triggers a metadata lock for the duration of the operation. The [[03-Zero-Downtime-Patterns|expand/contract pattern]] applies even more strictly here — and several of the advanced "online" options (e.g., `WITH (ONLINE = ON)`) are Enterprise-edition-only.

### What doesn't work or works poorly with `mssql-django`

(Verify against the project's current docs — this list evolves.)

- **Some `django.contrib.postgres` features that have no equivalent** — array, range, hstore, citext, GIN/GiST indexes — are simply unavailable.
- **`Meta.indexes` with `condition=`** (partial indexes) — SQL Server supports filtered indexes, but `mssql-django`'s support has historically been incomplete.
- **`StrIndex`, certain string lookups** — may produce inefficient queries because the dialect translation is approximate.
- **Async ORM** — under-tested on this backend; assume rough edges.

## Performance differences to be aware of

- **No `EXPLAIN ANALYZE` equivalent on the wire.** Use `SET STATISTICS IO ON` / `SET SHOWPLAN_XML ON` in SSMS to inspect query plans. Django's `.explain()` will return something but not as detailed as on Postgres.
- **Query Store** is your friend — it persists execution plans and lets you compare regressions over time.
- **Parameter sniffing** — SQL Server caches an execution plan for the *first* parameter value it sees. A query that's fast for small inputs can become slow when called with large inputs (and vice versa). Tune via `OPTION (RECOMPILE)` hints or `WITH ENCRYPTION` if needed.

## Connection considerations

- Use **named instances** carefully — port routing via SQL Browser is fragile in containerized setups.
- `CONN_MAX_AGE` works, but ODBC connections are heavier than libpq's. Tune lower than you would for Postgres if you have many short-lived processes.
- **Always-On Availability Groups** + listener routing — Django doesn't know about read replicas natively; use the multi-database routing feature.

## When choosing SQL Server is the right call

Honestly: **rarely.**

- Your org has a SQL Server license, an existing DBA team, and an existing data warehouse — and they will not approve another DB.
- You're integrating with a SQL Server-anchored ecosystem (SSRS, SSAS, on-prem Power BI).
- A regulatory or vendor constraint dictates it.

For greenfield Django, default to PostgreSQL. See [[04-Choosing-a-Backend]].

## See also

- [[00-Officially-Supported-Backends]]
- [[01-PostgreSQL-Deep-Dive]] — for comparison.
- [[../03-Migrations/03-Zero-Downtime-Patterns]]
- [mssql-django docs](https://github.com/microsoft/mssql-django)
- [Django docs note on third-party backends](https://docs.djangoproject.com/en/5.0/ref/databases/#using-a-3rd-party-database-backend)
