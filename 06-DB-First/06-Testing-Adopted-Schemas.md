---
tags: [db-first, testing, pytest, fixtures]
---

# Testing Adopted Schemas

> **Summary** — `managed = False` solves your production problem and creates your testing problem: Django's test runner only creates tables for models with `managed = True`, so your adopted-schema tests will fail with `relation "publishers" does not exist`. This page covers the four workable patterns, ranked by maintenance burden. Easiest first: just take ownership ([[04-Taking-Ownership]]) and the testing problem disappears. The rest are for projects that have to stay unmanaged.

## The problem, stated

```python
# tests/test_books.py
def test_can_create_a_book(db):
    publisher = Publisher.objects.create(name="Knopf")
    Book.objects.create(title="Beloved", publisher=publisher, published_on=...)
```

```
django.db.utils.ProgrammingError: relation "publishers" does not exist
```

Django's test runner walks every app with `migrate` to set up the test DB. With `managed = False`, there's no `CreateModel` operation, so the table never gets created. The model exists; the table doesn't.

## Pattern 1 — Take ownership (recommended)

If you can take ownership of the schema ([[04-Taking-Ownership]]), do that. `managed = True` means migrations create the test tables exactly like any other Django app, and your test setup is unremarkable.

Most "we can't take ownership" objections evaporate under scrutiny: the production DB and the test DB are different DBs; the test DB doesn't share anything with the system that owns prod. You can have `managed = False` in production *and* `managed = True` in tests — see Pattern 3 below for exactly that.

The rest of these patterns are for when ownership genuinely isn't on the table, usually because production is shared with a non-Django writer.

## Pattern 2 — Settings-time `managed` flip

Set `managed = True` for tests only by swapping it in a test-only settings module.

```python
# tests/settings.py
from project.settings import *  # noqa

# Run our managed-flip hook before the test runner sets up the DB
import django
django.setup()

from django.apps import apps
for model in apps.get_models():
    if model._meta.app_label == "catalog":
        model._meta.managed = True
```

Pros:

- Zero changes to `models.py`.
- The test DB is built by Django, exactly matching the model state.

Cons:

- **The migration that would create the tables doesn't exist** unless you also run `makemigrations` against test-settings, which is awkward.
- **Schema-only test parity.** If the legacy DB has CHECK constraints, triggers, or default values that aren't in your models, the test DB won't have them either.

This pattern works best when the model state is genuinely a *complete* description of the schema. The moment the DB has features the models don't, prefer Pattern 3.

## Pattern 3 — `RunSQL` data migration owns the DDL

Generate a one-time migration that uses `RunSQL` to issue the legacy DDL verbatim. The model is still `managed = False`, but the migration creates the table.

```python
# catalog/migrations/0001_legacy_schema.py
from django.db import migrations

SCHEMA_SQL = """
    CREATE TABLE publishers (
        publisher_id   SERIAL        PRIMARY KEY,
        publisher_nm   VARCHAR(200)  NOT NULL UNIQUE,
        created_at     TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP
    );

    CREATE TABLE formats (
        format_code    CHAR(2)       PRIMARY KEY,
        format_name    VARCHAR(50)   NOT NULL UNIQUE
    );

    CREATE TABLE books (
        book_id        SERIAL        PRIMARY KEY,
        book_title     VARCHAR(300)  NOT NULL,
        publisher_id   INT           NOT NULL
            REFERENCES publishers(publisher_id) ON DELETE RESTRICT,
        published_on   DATE          NOT NULL
    );

    -- … the rest of the DDL …
"""

DROP_SQL = """
    DROP VIEW  IF EXISTS recent_books;
    DROP TABLE IF EXISTS book_editions, books, formats, publishers CASCADE;
"""


class Migration(migrations.Migration):
    initial = True
    dependencies = []

    operations = [
        migrations.RunSQL(SCHEMA_SQL, reverse_sql=DROP_SQL),
    ]
```

In production you fake-apply this migration (`migrate catalog --fake 0001_legacy_schema`) so it doesn't run against the live DB. In tests, you let it run normally, and you get a test DB that's byte-identical to the legacy DDL — including CHECK constraints, defaults, and triggers, if you put them in the SQL.

Pros:

- One source of truth for the schema (the SQL itself).
- Test DB matches production DDL exactly.
- Schema drift is detectable: if the legacy DB changes upstream and the migration doesn't, your tests' assumptions about the schema will start failing.

Cons:

- You write SQL by hand and maintain it as the legacy DB evolves.
- Different SQL per backend if you test against multiple DBs.

This is the pattern most production-grade DB-first integrations end up at.

## Pattern 4 — Snapshot the legacy DB and `--keepdb`

Restore a sanitized snapshot of the legacy DB into a test DB once, then run the test suite with `--keepdb` so Django doesn't drop it between runs.

```bash
# One-time, per developer or CI worker
createdb test_legacy_catalog
pg_restore --no-owner --no-acl -d test_legacy_catalog catalog_snapshot.dump

# Each test run
python manage.py test --keepdb catalog
# or with pytest-django:
pytest --reuse-db
```

Pros:

- Production-realistic data, including the data shapes that surface bugs your synthetic fixtures wouldn't.
- Zero hand-written SQL.

Cons:

- **PII risk.** Snapshots must be sanitized before being shared.
- **Schema drift between snapshot and prod** is silent until somebody refreshes.
- **CI integration is harder.** Each runner needs the snapshot baked into its image or pulled from a shared store.

A snapshot is excellent for *integration* tests; a hand-written `RunSQL` migration is better for *unit* tests where you want fast, deterministic setup.

## Routing in tests

If you've split into multiple DBs ([[05-Multi-Database-and-Routers]]), the router runs in tests too — and `allow_migrate` must permit table creation for each app on its expected test DB:

```python
def allow_migrate(self, db, app_label, model_name=None, **hints):
    if app_label in self.legacy_apps:
        return db == self.legacy_db
    return db == "default"
```

Without that, `pytest-django` will create no tables in the legacy alias and every test that touches a `catalog.*` model will fail. Configure per-alias TEST settings explicitly:

```python
DATABASES["legacy"]["TEST"] = {"NAME": "test_legacy_catalog"}
```

And declare the legacy alias in your test class so Django knows to migrate it:

```python
class CatalogTests(TestCase):
    databases = {"default", "legacy"}     # without this, only 'default' is set up

    def test_book_creates(self):
        ...
```

For `pytest-django`:

```python
# conftest.py
@pytest.fixture(scope="session")
def django_db_setup(django_db_setup, django_db_blocker):
    # any extra DB setup that the router can't express
    ...
```

## Views in tests

Views are the hardest case. Three options:

1. **Recreate the view in the `RunSQL` migration** (Pattern 3). The test DB then has the same view as production. This is usually the right answer.
2. **Mock the view-backed model** in unit tests. Brittle, but acceptable when the view's logic is complex and the test isn't about that logic.
3. **Pre-populate a real table with the same shape** in tests and treat the model as table-backed for test purposes. Works only if the model never reaches into view-specific behavior (like ROW_NUMBER columns).

## Fixtures vs. factories

For DB-first projects, prefer factories (`factory_boy`, `model_bakery`) over JSON fixtures.

- Fixtures hard-code IDs that collide with whatever's already in a restored snapshot.
- Fixtures break when you rename a Python attribute via `db_column` (the JSON references the old name).
- Factories invoke `Model(...)` exactly like production code does, so any validation or `save()` override is exercised.

```python
# tests/factories.py
import factory
from catalog.models import Publisher, Book, Format, BookEdition

class PublisherFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = Publisher

    name = factory.Sequence(lambda n: f"Publisher {n}")


class BookFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = Book

    title        = factory.Faker("sentence", nb_words=3)
    publisher    = factory.SubFactory(PublisherFactory)
    published_on = factory.Faker("date_between", start_date="-30y", end_date="today")
```

## Cheat-sheet — picking a pattern

```
Is taking ownership viable?
├── Yes  → Pattern 1 (take ownership; you're done)
└── No
    ├── Does the schema have features (CHECKs, triggers, defaults) the models don't?
    │   ├── Yes → Pattern 3 (RunSQL migration owns the DDL)
    │   └── No  → Pattern 2 (settings-time managed flip)
    └── Do tests need production-realistic data?
        └── Yes → Pattern 4 (sanitized snapshot + --keepdb) on top of 2 or 3
```

## See also

- [[07-Caveats-and-Sharp-Edges|Next — the caveats catalog]]
- [[04-Taking-Ownership|Take ownership]] — the pattern that makes most of this unnecessary
- [[05-Multi-Database-and-Routers|Routers]] — required reading if tests span multiple DBs
- [pytest-django docs — Database access](https://pytest-django.readthedocs.io/en/latest/database.html)
