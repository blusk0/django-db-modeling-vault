---
tags: [migrations, data]
---

# Data Migrations — `RunPython` and `RunSQL`

> **Summary** — A schema migration changes the *shape* of the database. A data migration changes the *content*. Use `RunPython` for Python-side logic and `RunSQL` for set-based operations. **Always use the historical model accessor (`apps.get_model`)**, not the imported model — your `models.py` is the future, the migration is the past. Always provide a `reverse_code`, or explicitly `RunPython.noop`.

## When to write a data migration

- Backfilling a new column from existing data.
- Splitting one field into two (or vice versa).
- Renaming enum values stored as strings.
- One-time cleanup of bad rows.

When **not** to write one:

- Anything that should happen on every save going forward — that's a `signal` or model logic.
- Anything dependent on user activity — that's an admin action or management command.

## The skeleton

```bash
./manage.py makemigrations orders --empty --name backfill_legacy_status
```

Edit the resulting file:

```python
# orders/migrations/0010_backfill_legacy_status.py
from django.db import migrations


def forwards(apps, schema_editor):
    Order = apps.get_model("orders", "Order")
    Order.objects.filter(status="OLD_PENDING").update(status="pending")
    Order.objects.filter(status="OLD_PAID").update(status="paid")


def backwards(apps, schema_editor):
    Order = apps.get_model("orders", "Order")
    Order.objects.filter(status="pending").update(status="OLD_PENDING")
    Order.objects.filter(status="paid").update(status="OLD_PAID")


class Migration(migrations.Migration):
    dependencies = [
        ("orders", "0009_some_schema_change"),
    ]
    operations = [
        migrations.RunPython(forwards, backwards),
    ]
```

## The `apps.get_model` rule

```python
# WRONG — uses the current Order class with current logic/fields
from orders.models import Order

def forwards(apps, schema_editor):
    for o in Order.objects.all():
        ...
```

This works *today*. It breaks the next time someone changes `Order`. Migrations run from scratch on every fresh environment, so they must use the **historical** version of the model at the time the migration was authored:

```python
def forwards(apps, schema_editor):
    Order = apps.get_model("orders", "Order")
    ...
```

`apps` is the historical state — `Order` here has only the fields that existed at this migration's point in history. No custom methods, no managers, no signals. It's a plain model.

## `RunSQL` — when set-based is right

For bulk updates on big tables, Python row-by-row will take hours. SQL is seconds:

```python
operations = [
    migrations.RunSQL(
        sql="UPDATE orders_order SET status = 'pending' WHERE status = 'OLD_PENDING';",
        reverse_sql="UPDATE orders_order SET status = 'OLD_PENDING' WHERE status = 'pending';",
    ),
]
```

**Don't mix `RunSQL` with portability concerns.** If your codebase claims to run on multiple backends, you'll need backend-specific branches or stick to `RunPython`.

## Reversibility

Every `RunPython` and `RunSQL` should be reversible, or explicitly not:

```python
migrations.RunPython(forwards, migrations.RunPython.noop)  # "no reverse, but that's ok"
migrations.RunSQL("...", reverse_sql=migrations.RunSQL.noop)
```

Reverse migrations are run when:

- Someone runs `migrate <app> <prior>`.
- A test framework rolls back between tests.
- You're recovering from a botched deploy.

If reversal is impossible (data has been destroyed/munged irreversibly), say so with `noop` and a comment.

## Separate schema and data migrations

Mixing schema ops and data ops in one migration is **almost always a bug**:

```python
# AVOID — schema + data in one
operations = [
    migrations.AddField(model_name="order", name="region", field=...),
    migrations.RunPython(backfill_regions),
    migrations.AlterField(model_name="order", name="region", field=models.CharField(null=False, ...)),
]
```

Why it breaks: data migrations can't run inside the same transaction as schema changes on some backends, and squashing breaks in confusing ways.

The pattern:

1. Migration N: add nullable `region` column.
2. Migration N+1: data migration to backfill `region`.
3. Migration N+2: schema migration to set `region` NOT NULL.

This is the **expand/contract** pattern in [[03-Zero-Downtime-Patterns]].

## Migrations and signals

`RunPython` blocks **do not fire signals** when you go through `apps.get_model` — there's no `post_save` for the historical class. That's a feature: data migrations should not trigger downstream side effects (emails, jobs).

If you *need* to call signal-aware code, you usually want a **management command**, not a migration.

## Sample run

```bash
$ ./manage.py migrate
Running migrations:
  Applying orders.0010_backfill_legacy_status... OK
```

For long migrations, write progress logging *inside* the function (Django won't show progress otherwise):

```python
def forwards(apps, schema_editor):
    Order = apps.get_model("orders", "Order")
    total = Order.objects.count()
    for i, o in enumerate(Order.objects.iterator(chunk_size=1000), start=1):
        ...
        if i % 10_000 == 0:
            print(f"  {i}/{total}")
```

## See also

- [[03-Zero-Downtime-Patterns]] — the expand/contract pattern.
- [[04-Squashing-and-Cleanup]]
- [[../02-Django-ORM/06-Transactions]]
