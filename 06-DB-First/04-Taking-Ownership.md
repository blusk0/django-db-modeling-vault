---
tags: [db-first, migrations, ownership, fake-initial]
---

# Taking Ownership

> **Summary** — The default endpoint of the DB-first workflow: Django takes over schema management going forward. You flip `managed = True` on every adopted model, generate an initial migration that reflects the current schema, and tell Django that migration is *already applied* without running it. After this step, day-two schema changes go through Django's regular migration workflow. The "stay unmanaged" alternative is covered in the [sidebar at the bottom](#sidebar--when-not-to-take-ownership).

## The decision, framed

The hand-edited `models.py` from [[03-Cleaning-Up-Generated-Models]] has `Meta.managed = False` on every model — the safe default `inspectdb` ships. `managed = False` means **Django will not generate migrations for these tables**, which is right for a one-week bootstrap and wrong as a steady state. Two reasons it's wrong as a steady state:

1. **You can't evolve the schema through Django.** Adding a column means writing raw SQL and applying it out-of-band — Django's migration history won't reflect it, your test database won't match production, and onboarding any new developer becomes a manual checklist.
2. **You lose Django's safety net.** `makemigrations` warns you when models and migrations disagree. `managed = False` mutes that warning forever.

If you've decided Django is the long-term owner of this database, **take ownership now**. Postponing it doesn't get easier.

## The mechanics

Three commands and a settings flip.

### Step 1 — Flip `managed = True` on every adopted model

```python
# catalog/models.py
class Publisher(models.Model):
    ...
    class Meta:
        managed = True               # was False
        db_table = "publishers"
        ordering = ["name"]
```

Do this on every model **except views**. Views can never be `managed = True` — Django doesn't know how to `CREATE OR REPLACE VIEW`, and `makemigrations` will emit `CreateModel` for a "table" that already exists as a view, breaking your next `migrate`. Leave `RecentBook` and its peers at `managed = False`.

### Step 2 — Generate the initial migration

```bash
python manage.py makemigrations catalog
```

This produces `catalog/migrations/0001_initial.py` describing every newly-managed model. **Do not run it yet** — running it would try to `CREATE TABLE publishers` against a database where `publishers` already exists, and the migration would fail with a duplicate-relation error.

### Step 3 — Fake-apply the initial migration

```bash
python manage.py migrate catalog --fake-initial
```

`--fake-initial` is the safe option: it walks the migration's `CreateModel` operations and, for each one, checks that a table with the same name already exists in the database. If every table matches, it inserts the row in `django_migrations` *without* running the SQL. If any table is missing or the migration has operations beyond `CreateModel`, it falls back to running them normally.

The harder fallback — for when `--fake-initial` refuses:

```bash
python manage.py migrate catalog --fake 0001_initial
```

`--fake` does not check anything. It just records the migration as applied. Reach for it when you know the schema matches but `--fake-initial` is being picky (e.g. because of view tables or non-default schemas Django doesn't see).

### Step 4 — Validate the result

```bash
python manage.py check                    # checks model state for inconsistencies
python manage.py sqlmigrate catalog 0001  # see what Django *would* run — should be a no-op against your DB
python manage.py makemigrations --dry-run # should now say "No changes detected"
```

`makemigrations --dry-run` saying *no changes detected* is the green light. If it wants to make a migration, your `models.py` doesn't match the database — either the DDL drifted from what you modeled or your cleanup pass missed something. Reconcile before continuing.

## What "ownership" buys you, day two

Once the initial migration is faked-applied, every schema change goes through Django's normal flow:

```python
# Add a column the Django way
class Book(models.Model):
    ...
    page_count = models.IntegerField(null=True, blank=True)
```

```bash
python manage.py makemigrations catalog
python manage.py migrate catalog
```

Django emits the `ALTER TABLE books ADD COLUMN page_count INTEGER NULL`, records it in `django_migrations`, and the next deploy sees the schema in sync. The legacy DB is no longer "legacy" — it's a Django-managed schema that happens to have a history.

For the broader migration playbook from here on out, see [[../03-Migrations/01-Workflow]] and especially [[../03-Migrations/03-Zero-Downtime-Patterns]] — large adopted tables make zero-downtime patterns mandatory, not optional.

## Handling drift between models and the DB

`--fake-initial` will refuse if your model state doesn't match the DB. Common causes:

| Symptom from `migrate --fake-initial`                             | What it usually means                                                                    |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `relation "books" already exists` (no fallback)                   | A `CreateModel` op disagrees with the DB (different field set, different `db_table`).   |
| `--fake-initial only works on initial migrations`                 | You already have a non-initial migration in the app. Squash, or use `--fake` directly.   |
| `--fake-initial only works on the first migration of an app`     | Same root cause — you have prior migrations Django expects to apply first.               |

To diagnose, dump the current schema with `pg_dump --schema-only -t <table>` and compare it to `python manage.py sqlmigrate catalog 0001`. The diff is your hand-edit punch list.

## What about the views?

Keep views at `managed = False` forever. When you take ownership of the rest of the schema, the initial migration that gets faked-applied will *not* include the view models — that's correct, because there's no `CreateModel` Django can emit for a view that would round-trip cleanly.

If you want Django to also own the view definition, do it as a `RunSQL` data migration:

```python
# catalog/migrations/0002_recent_books_view.py
from django.db import migrations

class Migration(migrations.Migration):
    dependencies = [("catalog", "0001_initial")]

    operations = [
        migrations.RunSQL(
            sql="""
                CREATE OR REPLACE VIEW recent_books AS
                SELECT b.book_id, b.book_title, p.publisher_nm, b.published_on
                FROM   books b
                JOIN   publishers p ON p.publisher_id = b.publisher_id
                WHERE  b.published_on >= CURRENT_DATE - INTERVAL '5 years';
            """,
            reverse_sql="DROP VIEW IF EXISTS recent_books;",
        ),
    ]
```

The model stays `managed = False`; the migration is the source of truth for the view DDL.

## Sidebar — when *not* to take ownership

The case for staying at `managed = False` indefinitely:

- **Another system actively owns the schema.** An ETL pipeline runs `DROP/CREATE` on tables nightly; a vendor product's installer reshapes tables on every minor upgrade; a sibling microservice maintains the canonical schema. In all three cases, *you can't* own it without breaking the other system.
- **Read-only consumption.** You only ever `SELECT` from the legacy DB. There's no upside to `managed = True` because you'll never `makemigrations`.
- **Short-lived integration.** You're shimming Django onto a DB that's being decommissioned in three months. Don't pay the cost of ownership.

If you're staying unmanaged, three follow-ups:

1. **Lock down DB credentials.** Use a read-only user; let the DB refuse writes you didn't intend.
2. **Tests are harder.** See [[06-Testing-Adopted-Schemas]] for the pattern that flips `managed = True` only inside the test settings module.
3. **Re-running `inspectdb`** is your only drift detection. Schedule it as a CI job that fails on diff.

The rest of section 6 assumes you've taken ownership unless it explicitly says otherwise.

## See also

- [[05-Multi-Database-and-Routers|Next — when the legacy DB lives next to a Django-owned DB]]
- [[../03-Migrations/00-How-Migrations-Work|How migrations work]]
- [[../03-Migrations/03-Zero-Downtime-Patterns|Zero-downtime patterns — required reading for large adopted tables]]
- [Django docs — `migrate --fake-initial`](https://docs.djangoproject.com/en/stable/ref/django-admin/#cmdoption-migrate-fake-initial)
