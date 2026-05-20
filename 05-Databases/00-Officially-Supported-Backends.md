---
tags: [databases, overview]
---

# Officially Supported Backends

> **Summary** — Django officially supports **PostgreSQL, MariaDB, MySQL, SQLite, and Oracle**. SQL Server is **not** in core — it requires the third-party `mssql-django` backend. For new projects, choose PostgreSQL unless an external constraint forces you elsewhere.

## The official matrix

| Backend | In core? | Min version (Django 5.x) | Notes |
|---|---|---|---|
| **PostgreSQL** | yes | 13+ | Best-supported. Use this unless you can't. |
| **MariaDB** | yes | 10.5+ | Drop-in `mysqlclient` driver. |
| **MySQL** | yes | 8.0.11+ | Watch charset/collation; use `utf8mb4`. |
| **SQLite** | yes | 3.31+ | Excellent for dev/test, careful in prod. |
| **Oracle** | yes | 19c+ | Officially supported but rarely chosen for greenfield Django. |
| **SQL Server** | **no** | n/a | Via `mssql-django` (Microsoft-maintained). See [[03-SQL-Server-Caveats]]. |
| CockroachDB, YugabyteDB, etc. | no | n/a | Third-party backends; varying maturity. |

Authoritative source: [Django docs: Databases](https://docs.djangoproject.com/en/5.0/ref/databases/).

## Why this matters for your modeling

Some Django features depend on backend capabilities. The ones to know:

- **`JSONField`** works on all five core backends, but with **JSONB on Postgres** (indexed, queryable subkeys) and weaker support elsewhere.
- **`ArrayField`, `HStoreField`, `RangeField`s, `unaccent`, trigram search, `SearchVector`** are **Postgres-only** (in `django.contrib.postgres`).
- **Concurrent index creation** (`CREATE INDEX CONCURRENTLY`) is Postgres-only.
- **Transactional DDL** — Postgres has it; MySQL/MariaDB don't (a failed migration leaves you in a broken state).
- **Case sensitivity** — Postgres is case-sensitive; MySQL and SQL Server default to case-**in**sensitive.

## What lives in this section

- [[01-PostgreSQL-Deep-Dive]] — JSONB, arrays, GIN/GiST/BRIN, full-text search, partial indexes.
- [[02-PostgreSQL-Django-Specific]] — the `django.contrib.postgres` toolkit.
- [[03-SQL-Server-Caveats]] — the gotchas if you're forced onto SQL Server.
- [[04-Choosing-a-Backend]] — a short decision guide.

## See also

- [[02-Django-ORM/01-Fields-and-Types]] — which fields exist on which backends.
