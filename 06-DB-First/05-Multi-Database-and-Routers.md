---
tags: [db-first, multi-database, routers]
---

# Multiple Databases and Routers

> **Summary** — When the legacy DB lives *alongside* a Django-owned DB rather than being the only DB, you need to tell Django which models live where. Django's answer is a **database router**: a small Python class with four methods that intercepts every read, write, relation check, and migration. This page covers the standard `app_label`-based router pattern, the catch around cross-database foreign keys, and the escape hatches when the rules don't fit.

## When you need this

If `DATABASES` has more than one entry, you need a router (or explicit `.using()` calls in every query, which is worse). The two common shapes:

```mermaid
flowchart LR
    subgraph Project
        django_app[Django app]
    end
    django_app -->|reads + writes| default_db[(default DB<br/>Django-owned)]
    django_app -->|reads + writes| legacy_db[(legacy DB<br/>shared with ETL)]
```

You almost always end up with one or both of:

- **Default + legacy.** New Django-owned tables live in `default`; the adopted schema lives in `legacy`. The router pins `auth`, `contenttypes`, `sessions`, and your new apps to `default`, and your `catalog` app to `legacy`.
- **Reads from replica, writes to primary.** Less DB-first specific, but commonly stacked with the above.

## Wiring up the aliases

```python
# settings.py
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME":     "appdb",
        "USER":     "app",
        "PASSWORD": os.environ["APP_DB_PASSWORD"],
        "HOST":     "db.internal",
        "PORT":     "5432",
    },
    "legacy": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME":     "legacy_catalog",
        "USER":     "catalog_rw",
        "PASSWORD": os.environ["CATALOG_DB_PASSWORD"],
        "HOST":     "legacy-db.internal",
        "PORT":     "5432",
    },
}

DATABASE_ROUTERS = ["catalog.routers.LegacyCatalogRouter"]
```

`DATABASE_ROUTERS` is a list — Django asks each router in order until one returns a non-None answer. Most projects ship a single router; the list-shape gives you room to add more later (e.g. a primary/replica router for the rest of the app).

## The standard `app_label`-based router

```python
# catalog/routers.py
class LegacyCatalogRouter:
    """Pin every model in the `catalog` app to the `legacy` DB."""

    legacy_apps = {"catalog"}
    legacy_db   = "legacy"

    def db_for_read(self, model, **hints):
        if model._meta.app_label in self.legacy_apps:
            return self.legacy_db
        return None  # let Django use 'default' (or the next router)

    def db_for_write(self, model, **hints):
        if model._meta.app_label in self.legacy_apps:
            return self.legacy_db
        return None

    def allow_relation(self, obj1, obj2, **hints):
        # Allow relations within the same DB; reject relations across DBs.
        db_set = {self.legacy_db, "default"}
        if obj1._state.db in db_set and obj2._state.db in db_set:
            return obj1._state.db == obj2._state.db
        return None

    def allow_migrate(self, db, app_label, model_name=None, **hints):
        if app_label in self.legacy_apps:
            return db == self.legacy_db        # catalog migrations only run against legacy
        return db == "default"                 # everything else only against default
```

What each method does, in order:

| Method            | When Django calls it                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------------- |
| `db_for_read`     | Every `SELECT`. Return the alias to read from, or `None` to fall through.                                |
| `db_for_write`    | Every `INSERT`/`UPDATE`/`DELETE`/`save()`/`delete()`. Same rules as read.                                 |
| `allow_relation`  | Whenever Django validates a relation traversal between two model instances. Returns `True`/`False`/`None`. |
| `allow_migrate`   | Every `migrate` invocation. Returns `True`/`False`/`None` per `(db, app_label, model_name)` triple.       |

The `allow_migrate` method is the safety belt that prevents `python manage.py migrate` from creating `catalog_*` tables in the `default` DB or `django_session` in the `legacy` DB. Get this wrong and you'll discover duplicate tables in the wrong databases that you then have to clean up by hand.

## The catch: cross-database foreign keys are not enforced

If a model in `default` declares a `ForeignKey` to a model in `legacy`, **the FK is a Python-level reference, not a DB-level constraint**. PostgreSQL has no concept of a constraint that spans servers; Django stores the id in a regular column and trusts you not to delete the target.

Concretely, if you have:

```python
class Review(models.Model):           # lives in 'default'
    book = models.ForeignKey("catalog.Book", on_delete=models.CASCADE)
    rating = models.IntegerField()
```

…and `Book` lives in `legacy`, then:

- **No `FOREIGN KEY` constraint** appears in `default.reviews`. The column is just an `INTEGER`.
- **`on_delete=CASCADE` becomes Django-only.** A `DELETE FROM books WHERE …` issued directly in `legacy` will leave orphan reviews in `default`. Cascades only fire when you `Book.objects.filter(...).delete()` from Django.
- **`allow_relation` won't save you.** It's consulted at relation traversal time (e.g. `review.book`), not at delete time across DBs.

Treatment options, in descending order of preference:

1. **Avoid cross-DB FKs.** If the new model would tightly couple to a legacy model, ask whether the new model should live in the same DB. Often yes.
2. **Store the id as a plain `IntegerField` with a comment** and resolve it explicitly in queries:
   ```python
   class Review(models.Model):
       book_id = models.IntegerField()    # FK by convention; legacy.books.book_id
   ```
3. **If you keep the `ForeignKey`,** never rely on `on_delete=CASCADE` and write integration tests that exercise the cleanup path explicitly.

## Routing app fixtures and `loaddata`

`loaddata` honors the router, but `fixture_dirs` is global. Two patterns to be aware of:

```bash
python manage.py loaddata --database=legacy catalog/fixtures/sample.json
```

The `--database` flag forces the alias. Without it, Django falls back to `db_for_write` for every model in the fixture; if your fixture mixes models that route to different DBs, you'll get a confusing error. Either split the fixture or always pass `--database`.

## The escape hatch: `.using()` and `Model.save(using=…)`

When the router's rules don't fit a one-off case, override them per-query:

```python
# Read from the legacy DB even from code that normally routes to default
Book.objects.using("legacy").filter(published_on__year__gte=2020)

# Write to a specific DB
publisher.save(using="legacy")
```

Use this *sparingly*. A codebase littered with `.using()` calls is a router that should have been written differently — the whole point of the router is to keep query code DB-agnostic.

## Testing with a router

Two test-time gotchas:

1. **`allow_migrate` must permit each app on its expected test DB**, or `pytest-django` / Django's test runner won't create the tables and your tests will fail with `relation does not exist`.
2. **`TEST` settings** are per-alias:
   ```python
   DATABASES["legacy"]["TEST"] = {"NAME": "test_legacy_catalog"}
   ```
   Without an explicit `TEST.NAME`, Django prepends `test_` to the DB name, which usually works — but if your CI's role can't create databases, you need a `--keepdb` flow that preserves a pre-baked test DB.

See [[06-Testing-Adopted-Schemas]] for the full testing workflow when routers are in play.

## Routing strategies, ranked

For when the `app_label` pattern doesn't fit:

| Strategy                          | When it fits                                                                          | Trade-off                                                    |
| --------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **By `app_label`** (above)        | Default. Apps are already organized by domain; each domain has one DB.               | Forces one DB per app — can't split a domain across DBs.    |
| **By model name set**             | A handful of legacy models live inside an otherwise-default-DB app.                  | Verbose, easy to forget a model when adding one.            |
| **By `_meta.db_table` prefix**    | Adopted schema uses a consistent naming prefix (`legacy_*`).                          | Couples routing to table naming.                            |
| **By model attribute / mixin**    | Models inherit from a `LegacyModel` base that the router checks for.                  | Cleanest at the model layer; requires touching every model. |

For most adoption scenarios, `app_label` is the right answer — keep the legacy models in their own app and let the router handle the rest.

## See also

- [[06-Testing-Adopted-Schemas|Next — testing across multiple databases]]
- [[../05-Databases/00-Officially-Supported-Backends|Choosing backends]]
- [Django docs — Multiple databases](https://docs.djangoproject.com/en/stable/topics/db/multi-db/)
