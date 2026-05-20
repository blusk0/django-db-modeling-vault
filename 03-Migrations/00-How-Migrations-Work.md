---
tags: [migrations, overview]
---

# How Migrations Actually Work

> **Summary** — Django migrations are **Python files** that describe a sequence of schema operations. Django keeps track of "applied" migrations in a `django_migrations` table in your database. `makemigrations` *generates* files by diffing your models against the migration history; `migrate` *applies* those files to the database. The migration files **are** the source of truth for schema — not `models.py`, and not the live DB.

## The conceptual model

```mermaid
flowchart LR
    A["models.py (current intent)"] -->|makemigrations| B["NNNN_*.py migration files"]
    B -->|migrate| C["Live database schema"]
    C -->|"records applied state"| D["django_migrations table"]
    D -.feeds back into.-> A
```

Three pieces of state to keep straight:

1. **Project state** — what `models.py` says today.
2. **Migration state** — the sequence of migration files. Replaying them all from zero yields a schema.
3. **Database state** — what's actually in the DB right now, plus which migrations the `django_migrations` table claims are applied.

`makemigrations` produces a migration when (1) ≠ (2). `migrate` reconciles (3) to (2).

## What lives in this section

- [[01-Workflow]] — the day-to-day commands.
- [[02-Data-Migrations]] — `RunPython` and `RunSQL` for moving rows, not just columns.
- [[03-Zero-Downtime-Patterns]] — how to ship schema changes without taking the app down.
- [[04-Squashing-and-Cleanup]] — keeping migration history manageable.
- [[05-Common-Pitfalls]] — where teams get burned.

## The single most important rule

**Commit your migrations.** They are code. They live in version control. The migration history *is* the schema, replayable on any new environment.

The second most important rule: **never edit a migration after it's been applied to a shared environment** (staging, prod, a teammate's machine). If you need to change it, write a new one.

## See also

- [[02-Django-ORM/00-ORM-Overview]]
- [Django docs: Migrations](https://docs.djangoproject.com/en/5.0/topics/migrations/)
