---
tags: [databases, decision-guide]
---

# Choosing a Backend

> **Summary** — For new Django projects: **PostgreSQL.** Always. Unless an external constraint forces something else. SQLite for dev/test only. MySQL/MariaDB if the org is already invested. Oracle if dictated by the enterprise. SQL Server only when forced — and read [[03-SQL-Server-Caveats]] first.

## The decision tree

```mermaid
flowchart TD
    A["Greenfield Django project"] --> B{"External constraint<br/>(org, license, vendor)?"}
    B -- no --> C["PostgreSQL"]
    B -- yes --> D{"Which one?"}
    D -- "SQL Server mandated" --> E["mssql-django<br/>(read SQL Server Caveats)"]
    D -- "MySQL/MariaDB existing" --> F["MySQL/MariaDB<br/>(check charset=utf8mb4)"]
    D -- "Oracle on-prem" --> G["Oracle"]
    D -- "Other" --> H["Validate Django support<br/>before committing"]

    style C fill:#9f9
    style E fill:#fbb
```

## Backend by use case

### Production web app — choose **PostgreSQL**

The whole vault is biased toward Postgres because the ecosystem is. JSONB, arrays, GIN, transactional DDL, the most active third-party-tools support, the best `EXPLAIN` story. There's almost no reason to pick anything else for a new project.

### Dev / unit tests — **SQLite** (in some cases)

SQLite as the test runner is **fast** — in-memory tests fly. But:

- Schema differs from Postgres in subtle ways (type affinity, no real boolean, weaker constraints).
- A test that passes on SQLite can fail on Postgres in production.

Pragmatic rule: **dev and CI should use the same backend you run in production.** If that's Postgres, run a Postgres container in CI. Use SQLite only for projects where you've decided the risk is acceptable, or for libraries that need to support multiple backends and test against each.

### MySQL / MariaDB — choose when

- You already have an org-wide MySQL DBA practice.
- You're integrating with a MySQL-anchored existing system.
- Cost-sensitive deployment (managed MySQL is often cheaper than Postgres on some clouds).

Watch out for:

- **Charset must be `utf8mb4`** (not `utf8`, which is 3-byte and breaks emoji).
- **No transactional DDL** — failed migrations leave the schema half-applied.
- Less rich JSON support than Postgres JSONB.
- Stricter SQL mode is your friend (`STRICT_TRANS_TABLES`).

### Oracle — choose when

- You're at a place where Oracle is mandated. (You'll know.)

Notable Django-specific oddities:

- Identifier length limits (older versions).
- Sequences for PKs (not `IDENTITY`).
- `NUMBER` types map awkwardly to `IntegerField`.
- Bind parameter limits.

### SQL Server — see [[03-SQL-Server-Caveats]]

Recap: not core-supported. Use `mssql-django`. Plan for fewer features. Don't pick voluntarily.

## A word on managed offerings

For Postgres:

| Provider | Offering |
|---|---|
| AWS | RDS Postgres, Aurora Postgres |
| GCP | Cloud SQL Postgres, AlloyDB |
| Azure | Database for PostgreSQL Flexible Server |
| DigitalOcean | Managed Postgres |
| Crunchy Data | Crunchy Bridge (Postgres-first) |
| Supabase, Neon | Serverless / branched Postgres |

All work with Django. AlloyDB and Aurora have some divergent behaviors at scale — verify against the Django ORM if you're using non-standard features.

## A note on async, sharding, and multi-DB

Django's **async ORM** is real but young. As of Django 5.x, it works well on Postgres, less well elsewhere. If async is critical, validate on your target backend.

**Sharding** is not a built-in Django feature. You'll use third-party tools (`django-sharding`, manual routing) or design around it. Postgres has the best ecosystem for sharded patterns (CitusData, etc.).

**Multi-database routing** is built into Django (`DATABASE_ROUTERS`). Useful for read replicas, sharding, and multi-tenancy.

## See also

- [[00-Officially-Supported-Backends]]
- [[01-PostgreSQL-Deep-Dive]]
- [[03-SQL-Server-Caveats]]
- [Django docs: Multiple databases](https://docs.djangoproject.com/en/5.0/topics/db/multi-db/)
