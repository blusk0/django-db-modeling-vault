---
tags: [db-first, inspectdb, workflow]
---

# The `inspectdb` Workflow

> **Summary** — `python manage.py inspectdb` is Django's introspection-to-models bootstrap. It reads the database catalog through whichever backend you've configured and emits Python model code on stdout. Treat it as a *generator*, not a sync tool: pipe to a scratch file, hand-edit aggressively into your real `models.py`, then never re-run it against the same file again. This page covers the command itself; the next page covers the editing.

## Prerequisites

A working `DATABASES` entry in `settings.py` for the database you're introspecting. The simplest case:

```python
# settings.py
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME":     "legacy_catalog",
        "USER":     "catalog_ro",                # a read-only user is plenty
        "PASSWORD": os.environ["CATALOG_DB_PASSWORD"],
        "HOST":     "db.internal",
        "PORT":     "5432",
    },
}
```

A read-only DB user is enough — `inspectdb` only issues `SELECT`s against `information_schema` and the backend-specific catalog tables. If the legacy DB will live alongside a Django-owned DB, define both aliases now; see [[05-Multi-Database-and-Routers]] for routing.

## The command

```bash
python manage.py inspectdb [--database DB] [--include-views] [--include-partitions] [table ...]
```

| Flag                    | What it does                                                                                                |
| ----------------------- | ----------------------------------------------------------------------------------------------------------- |
| `--database DB`         | Which `DATABASES` alias to introspect. Defaults to `default`.                                               |
| `--include-views`       | Also emit models for SQL views. Off by default. **Use this if you have views.**                            |
| `--include-partitions`  | Postgres-only — emit models for declarative partition children. Usually you only want the partitioned parent. |
| positional `table ...`  | Limit to specific tables. Useful when the legacy DB has hundreds of tables and you only want a handful.    |
| `--include-materialized-views` | Postgres-only. Emit materialized views. Off by default. Often safer to model these by hand.         |

## Run it to a scratch file, not directly to `models.py`

```bash
python manage.py inspectdb > catalog/models_raw.py
python manage.py inspectdb --include-views >> catalog/models_raw.py
```

Two reasons:

1. **You're going to delete most of what comes out.** Names will change, `on_delete` will change, `to_field` will appear, related names will appear. Treating the output as a draft is healthier than treating it as a starting point.
2. **`inspectdb` is idempotent against the *database*, not against your edits.** Re-running it overwrites whatever you've written, so it must live in a different file from the one you maintain.

If you only want a specific table, name it:

```bash
python manage.py inspectdb books book_editions > catalog/_books_raw.py
```

## Abridged sample output (against the schema from [[01-The-Legacy-Schema]])

```python
# catalog/models_raw.py — straight from inspectdb
from django.db import models


class Publishers(models.Model):
    publisher_id = models.AutoField(primary_key=True)
    publisher_nm = models.CharField(unique=True, max_length=200)
    created_at = models.DateTimeField()

    class Meta:
        managed = False
        db_table = 'publishers'


class Formats(models.Model):
    format_code = models.CharField(primary_key=True, max_length=2)
    format_name = models.CharField(unique=True, max_length=50)

    class Meta:
        managed = False
        db_table = 'formats'


class Books(models.Model):
    book_id = models.AutoField(primary_key=True)
    book_title = models.CharField(max_length=300)
    publisher = models.ForeignKey(Publishers, models.DO_NOTHING)
    published_on = models.DateField()

    class Meta:
        managed = False
        db_table = 'books'


class BookEditions(models.Model):
    edition_id = models.AutoField(primary_key=True)
    book = models.ForeignKey(Books, models.DO_NOTHING)
    format_code = models.ForeignKey(Formats, models.DO_NOTHING, db_column='format_code')
    isbn = models.CharField(unique=True, max_length=17)
    list_price = models.DecimalField(max_digits=8, decimal_places=2)

    class Meta:
        managed = False
        db_table = 'book_editions'
        unique_together = (('book', 'format_code'),)


class RecentBooks(models.Model):
    book_id = models.IntegerField(primary_key=True)
    book_title = models.CharField(max_length=300, blank=True, null=True)
    publisher_nm = models.CharField(max_length=200, blank=True, null=True)
    published_on = models.DateField(blank=True, null=True)

    class Meta:
        managed = False
        db_table = 'recent_books'
```

## What `inspectdb` gets right

- **Column types → field types** — `VARCHAR`/`CHAR` → `CharField`, `INT/SERIAL` → `IntegerField`/`AutoField`, `NUMERIC(p,s)` → `DecimalField`, `DATE` → `DateField`, `TIMESTAMP` → `DateTimeField`. Surprisingly good across PostgreSQL, MySQL, SQLite, and Oracle.
- **`NOT NULL` → no `null=True`** and the reverse.
- **`UNIQUE` constraints on single columns** → `unique=True`.
- **Single-column indexes** → `db_index=True`.
- **`db_table`** — always set, so the Python model name can be anything.
- **`managed = False`** — set on *every* model from a database Django didn't create, which is the safe default.
- **The note at the top** that the file is auto-generated and you should rearrange/rename before checking in.

## What `inspectdb` does NOT do

- **`on_delete=` is always `DO_NOTHING`** regardless of the actual `ON DELETE` rule in the database. This is the single most dangerous default in the output.
- **`to_field=`** — when a foreign key targets a non-PK column, `inspectdb` either guesses wrong or silently emits a model that won't query correctly.
- **`related_name=`** — never set. Reverse traversal falls back to `<model>_set`.
- **Composite indexes** — single-column `db_index=True` only. Composite indexes are silently dropped.
- **CHECK constraints** — dropped entirely. None of them survive the round trip.
- **`Meta.ordering`** — never inferred from anything (would have to be hand-set).
- **`__str__`** — never generated. Every model returns the default `<Model: object (1)>`.
- **Materialized views, partitioned tables, sequences, triggers, stored procs, comments** — all out of scope.
- **Postgres-specific types** — `JSONB`, `tsvector`, `inet`, range types, and PostGIS geometries often come out as `TextField` (or, worse, generate import errors). Replace by hand with the right field from `django.contrib.postgres` / `django.contrib.gis`.

## When the legacy DB lives in a different alias

```bash
python manage.py inspectdb --database=legacy > catalog/_legacy_raw.py
```

The `legacy` alias must be in `DATABASES`. See [[05-Multi-Database-and-Routers]] for the full router setup that pins each model to the right alias.

## Re-running `inspectdb` later

The legacy DB *will* drift. New columns, dropped columns, added tables, retyped fields — you'll hear about it from production before you hear about it from a memo. Two patterns:

1. **Diff against a fresh scratch file.** Re-run `inspectdb` to a *new* scratch file, then `diff catalog/_legacy_raw.py catalog/_legacy_raw_new.py`. Apply the deltas to your hand-edited `models.py` by hand.
2. **Pin a schema-dump in CI.** Dump the legacy DB's schema (e.g. `pg_dump --schema-only`) into your repo, and fail CI if the dump diverges from the committed snapshot without an accompanying `models.py` change. Slower to set up; much harder to drift unnoticed.

Either way, do not "just re-generate the file." The hand edits matter and are not reproducible by `inspectdb`.

## See also

- [[03-Cleaning-Up-Generated-Models|Next — the cleanup playbook]]
- [[01-The-Legacy-Schema|The example schema this output came from]]
- [[07-Caveats-and-Sharp-Edges|The full catalog of things to watch for]]
