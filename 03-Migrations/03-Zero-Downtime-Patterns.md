---
tags: [migrations, production, zero-downtime]
---

# Zero-Downtime Migration Patterns

> **Summary** — On a live system with a populated database, naive schema changes lock tables, break running code, or both. The cure is the **expand/contract pattern**: make additive changes first, deploy code that tolerates both shapes, backfill, then remove the old shape. Specific tactics: add columns as nullable, use `CREATE INDEX CONCURRENTLY` on Postgres, never `RENAME` a column blindly, decouple schema and data migrations.

## Why "just run the migration" sometimes breaks production

When an `ALTER TABLE` runs on Postgres, it takes an `ACCESS EXCLUSIVE` lock — blocking **all** reads and writes on that table until done. On a 10-row dev table, instantaneous. On a 100M-row production table, the migration can:

- Hold the lock for minutes or hours.
- Get blocked behind a long-running query, and **block every new query** that wants the table.
- Time out at the application's connection pool.

Symptom: the deploy runs `migrate`, the migration "starts," and the entire app stops serving requests.

## The expand/contract pattern

Three deploys, never the database and code out of sync:

```mermaid
flowchart LR
    A["Deploy 1: EXPAND<br/>(add new shape)"] --> B["Deploy 2: MIGRATE<br/>(backfill / switch reads/writes)"]
    B --> C["Deploy 3: CONTRACT<br/>(remove old shape)"]
```

### Renaming a column — the wrong way

```python
# Before
class User(models.Model):
    name = models.CharField(max_length=200)

# After
class User(models.Model):
    full_name = models.CharField(max_length=200)
```

Django generates `RenameField`. SQL: `ALTER TABLE ... RENAME COLUMN name TO full_name;`. Sounds fine — until you realize:

1. The new code reads `user.full_name`.
2. The migration runs.
3. Old workers still running reference `user.name` → instant `ProgrammingError`.

Even a tiny rolling-deploy window breaks.

### Renaming a column — the right way (expand/contract)

**Deploy 1 (EXPAND):**

- Add `full_name` column, nullable, alongside `name`.
- Application writes to **both** on save.

```python
class User(models.Model):
    name = models.CharField(max_length=200)
    full_name = models.CharField(max_length=200, null=True, blank=True)

    def save(self, *args, **kwargs):
        self.full_name = self.name
        super().save(*args, **kwargs)
```

**Deploy 2 (MIGRATE):**

- Data migration to backfill `full_name = name` for old rows.
- Application reads from `full_name`, still writes both.
- Add NOT NULL (now safe).

**Deploy 3 (CONTRACT):**

- Drop `name`. Stop dual-writing.

Tedious? Yes. The alternative is a downtime window.

## Adding a NOT NULL column

The naive `AddField(name="region", field=CharField(max_length=2, null=False))` on a populated table fails: existing rows have no value.

Three-step pattern:

```python
# Migration N
migrations.AddField(
    model_name="order",
    name="region",
    field=models.CharField(max_length=2, null=True, blank=True),
)

# Migration N+1 (separate file)
def backfill(apps, schema_editor):
    Order = apps.get_model("orders", "Order")
    Order.objects.filter(region__isnull=True).update(region="US")

migrations.RunPython(backfill, migrations.RunPython.noop)

# Migration N+2 (separate file, after code is deployed)
migrations.AlterField(
    model_name="order",
    name="region",
    field=models.CharField(max_length=2, null=False),
)
```

> Add a model-level `default=` in the field when you generate the migration; Django can sometimes do this in one shot. But for big tables, still prefer the three-step approach so you control timing.

## Adding indexes without downtime — Postgres

`CREATE INDEX` locks the table against writes. **`CREATE INDEX CONCURRENTLY`** does not. Django supports this via `AddIndexConcurrently`:

```python
from django.contrib.postgres.operations import AddIndexConcurrently
from django.db import migrations, models

class Migration(migrations.Migration):
    atomic = False  # required — CREATE INDEX CONCURRENTLY can't be in a transaction
    dependencies = [...]
    operations = [
        AddIndexConcurrently(
            model_name="order",
            index=models.Index(fields=["status", "-placed_at"], name="ord_status_placed_idx"),
        ),
    ]
```

Two gotchas:

- `atomic = False` is **required**. Migrations are otherwise wrapped in a transaction; `CREATE INDEX CONCURRENTLY` can't run inside one.
- If the concurrent create fails partway, you'll have an *invalid* index. Drop it (`DROP INDEX CONCURRENTLY`) and try again.

## Removing a column

Drop in three steps:

1. Stop reading and writing it in code; deploy.
2. Wait long enough that no running worker still uses it (a deploy cycle).
3. `migrations.RemoveField(...)` in its own migration; deploy.

## Long-running migrations — the locking pitfall

Long `ALTER TABLE` operations on Postgres are dangerous **not because they take time** but because they **block every other query that touches the table** the moment they wait for a lock. A 10-second `ALTER` can stall the app for far longer if it queues behind active sessions.

Mitigations:

- Set a **lock_timeout** at the start of the migration so it gives up rather than blocking the world:
  ```sql
  SET lock_timeout = '5s';
  ```
- Run during low-traffic windows.
- Break large operations into many smaller ones.
- For huge backfills, use a management command with batching outside the migration system entirely.

## Tools to know

- [django-pg-zero-downtime-migrations](https://github.com/tbicr/django-pg-zero-downtime-migrations) — replaces dangerous operations with safer Postgres-aware equivalents.
- [`strict_mode` + lock_timeout config](https://docs.djangoproject.com/en/5.0/ref/databases/#server-side-parameters) — set per-connection.

## See also

- [[00-How-Migrations-Work]]
- [[02-Data-Migrations]]
- [[05-Common-Pitfalls]]
- [[../05-Databases/01-PostgreSQL-Deep-Dive]]
