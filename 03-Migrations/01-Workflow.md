---
tags: [migrations, workflow]
---

# The Day-to-Day Migration Workflow

> **Summary** — Change your `models.py`. Run `makemigrations`. **Read the generated file.** Run `migrate`. Commit the migration. When in doubt about the SQL Django will emit, use `sqlmigrate`. Always read the migration before applying it to anything shared.

## The four commands you'll run weekly

| Command | What it does |
|---|---|
| `./manage.py makemigrations` | Diffs models vs migration history, writes a new migration file |
| `./manage.py migrate` | Applies pending migrations to the database |
| `./manage.py showmigrations` | Lists migrations and their applied status |
| `./manage.py sqlmigrate <app> <N>` | Shows the SQL a migration would emit (doesn't apply) |

## A normal change

You add a field:

```python
class Order(models.Model):
    ...
    notes = models.TextField(blank=True, default="")
```

Then:

```bash
$ ./manage.py makemigrations
Migrations for 'orders':
  orders/migrations/0007_order_notes.py
    - Add field notes to order
```

The generated file:

```python
# orders/migrations/0007_order_notes.py
from django.db import migrations, models


class Migration(migrations.Migration):
    dependencies = [
        ("orders", "0006_alter_order_status"),
    ]

    operations = [
        migrations.AddField(
            model_name="order",
            name="notes",
            field=models.TextField(blank=True, default=""),
        ),
    ]
```

Always **open the file and read it** before continuing. Two reasons:

1. `makemigrations` sometimes makes choices you didn't intend (especially around renames — see [[05-Common-Pitfalls]]).
2. You'll want to know what it does in code review later.

Check the SQL it will emit:

```bash
$ ./manage.py sqlmigrate orders 0007
BEGIN;
ALTER TABLE "orders_order" ADD COLUMN "notes" text DEFAULT '' NOT NULL;
ALTER TABLE "orders_order" ALTER COLUMN "notes" DROP DEFAULT;
COMMIT;
```

(Note the Postgres pattern: add column with default, then drop the default. Existing rows are populated in one shot.)

Apply it:

```bash
$ ./manage.py migrate
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, orders, sessions
Running migrations:
  Applying orders.0007_order_notes... OK
```

Commit the migration file alongside the model change.

## Naming migrations

By default migrations are auto-named (`0007_order_notes`). For data migrations or anything non-obvious, name it yourself:

```bash
./manage.py makemigrations orders --name backfill_legacy_status
```

→ `0008_backfill_legacy_status.py`. Future-you, doing `git log` over a string of `0008_alter_X` files, will thank you.

## Empty migrations — for data-only changes

```bash
./manage.py makemigrations orders --empty --name fix_invalid_statuses
```

Creates a migration with no operations. You then add `RunPython` or `RunSQL` ops. See [[02-Data-Migrations]].

## Splitting / merging migrations

### Multiple apps, one logical change

Just run `makemigrations` — it creates one migration per app with cross-app `dependencies =` if needed.

### Migration conflict on merge

Two teammates branch from `0006`, each writes `0007_*`. After merge: two `0007_*` files. `migrate` will fail.

```bash
$ ./manage.py makemigrations --merge
Merging orders
  Branch 0007_alpha
    - Add field alpha to order
  Branch 0007_beta
    - Add field beta to order

Created merge migration orders/migrations/0008_merge_*.py
```

Inspect the merge migration. Both branches now feed into `0008` and history is linear again.

## Migrating in production — the bare minimum

1. **Always back up first.** No exceptions for "small" migrations.
2. **Run `sqlmigrate` and review** — even for trivial changes.
3. **For large tables**, never apply a migration that does an `ACCESS EXCLUSIVE` lock at peak time (see [[03-Zero-Downtime-Patterns]]).
4. **Migrate before deploying new code**, for additive changes. **Deploy first**, then migrate for removals. ("Expand, then contract.")

## Useful flags

| Flag | What it does |
|---|---|
| `migrate <app> <N>` | Migrate to a specific migration (forwards or backwards) |
| `migrate <app> zero` | Roll all of an app's migrations back |
| `migrate --fake` | Mark as applied without running — dangerous, for schema-already-exists edge cases |
| `migrate --plan` | Print what would run, don't apply |
| `makemigrations --dry-run` | Show what would be generated |
| `makemigrations --check` | Exit non-zero if migrations are missing (great in CI) |

## CI: check for missing migrations

Add to CI:

```bash
./manage.py makemigrations --check --dry-run
```

Fails the build if someone changed `models.py` but forgot to commit the migration.

## See also

- [[00-How-Migrations-Work]]
- [[02-Data-Migrations]]
- [[03-Zero-Downtime-Patterns]]
- [[05-Common-Pitfalls]]
