---
tags: [migrations, pitfalls]
---

# Common Migration Pitfalls

> **Summary** — The things that go wrong with migrations almost always trace to a small list: editing applied migrations, the rename trap, missing migrations from `git`, transaction wrapping on non-transactional DDL, and forgetting that production data is bigger and slower than dev data. This note enumerates them.

## 1. Editing a migration that's already been applied

**Symptom:** "It works on my machine, fails on my teammate's."

You change a `field=models.CharField(max_length=200)` to `max_length=300` in an already-applied migration. Your DB is fine (it already has the column). Your teammate's DB is fine (they applied the original). Production is fine. But a fresh DB built today applies the *new* version — silent divergence.

**Rule:** never edit a migration once it's left your machine. Write a new migration.

## 2. The rename trap

`makemigrations` cannot tell `rename` from `delete + create`. When you change `name` to `full_name`:

```
Did you rename user.name to user.full_name (a CharField)? [y/N]
```

If you answer `N` (the default), it generates `RemoveField` + `AddField` — which **destroys the data** in `name` and creates an empty `full_name`. Be deliberate.

When in doubt:

- Read the generated migration file.
- For shared production schemas, **always** use the expand/contract pattern from [[03-Zero-Downtime-Patterns]] rather than relying on `RenameField`.

## 3. Migration files not committed

`makemigrations` is not run on every machine. If you change `models.py` but forget `git add` on the migration file:

- Your local DB has the change.
- CI applies an inconsistent state.
- Teammates' `migrate` succeeds without applying your model change → silent drift.

**Mitigation:** add a CI step:

```bash
./manage.py makemigrations --check --dry-run
```

Fails CI if any model is missing a migration.

## 4. Cross-app dependency that should be explicit

```python
# in orders/models.py
customer = models.ForeignKey("customers.Customer", on_delete=models.PROTECT)
```

Django usually figures out the cross-app dependency. Sometimes it doesn't, and you get migration ordering errors at apply time. The fix is explicit:

```python
class Migration(migrations.Migration):
    dependencies = [
        ("orders", "0006_..."),
        ("customers", "0003_initial"),  # explicit
    ]
```

## 5. Transactions on non-transactional DDL

Some operations cannot run in a transaction. Postgres examples: `CREATE INDEX CONCURRENTLY`, `ALTER TYPE ... ADD VALUE` (enum types), `CREATE DATABASE`.

If you put them in a normal migration, you get:

```
ALTER TYPE ... ADD VALUE cannot run inside a transaction block
```

Fix: set `atomic = False` on the migration class.

```python
class Migration(migrations.Migration):
    atomic = False
    operations = [...]
```

The trade-off: a failure partway through is **not rolled back**. Plan accordingly.

## 6. Mixing schema and data in one migration

Already covered in [[02-Data-Migrations]]. Repeat for emphasis: **don't**. Separate migrations.

## 7. The "fake" migration trap

`migrate --fake` marks migrations applied without running them. Two legitimate uses:

- A schema-already-exists migration after a manual DB change (`--fake-initial`).
- Squash cleanup.

Misuse: someone's migration fails locally, they `--fake` it to "move on," and now the DB is silently wrong.

If you find yourself reaching for `--fake`, stop and ask why the real migration failed.

## 8. Migration runs locally but kills production

The first migration of a junior career, all over again:

```python
operations = [
    migrations.AddField(
        model_name="huge_table",
        name="new_col",
        field=models.CharField(max_length=200, default="x", null=False),
    ),
]
```

On a 10-row dev table: instant. On a 100M-row production table: minutes-long `ACCESS EXCLUSIVE` lock, app down.

The cure is in [[03-Zero-Downtime-Patterns]]. The rule of thumb:

- **Add columns nullable, backfill, then set NOT NULL** for any table with >100K rows.
- **Use `CREATE INDEX CONCURRENTLY`** for any non-trivial index.
- **Schedule it** — don't run it at 9am Monday.

## 9. Forgetting `on_delete` consequences during migration

```python
# Was:
class Membership(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)

# Now:
class Membership(models.Model):
    user = models.ForeignKey(User, on_delete=models.PROTECT)
```

This generates an `AlterField`. The DB schema doesn't change much (Django enforces `on_delete` in code, not the DB), but **future deletes behave differently**. Make sure callers handle `ProtectedError`.

## 10. The "I just wanted to test it" problem

Running `./manage.py migrate` against staging or prod when you "just wanted to see what would happen" is how you find out. Use:

```bash
./manage.py migrate --plan      # show what would run
./manage.py sqlmigrate <app> <N> # show the SQL
```

For one-off safety: `--dry-run` is not implemented on `migrate` itself. Use a copy of the DB.

## See also

- [[00-How-Migrations-Work]]
- [[01-Workflow]]
- [[03-Zero-Downtime-Patterns]]
