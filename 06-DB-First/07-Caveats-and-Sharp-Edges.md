---
tags: [db-first, caveats, pitfalls]
---

# Caveats and Sharp Edges

> **Summary** — The grab-bag of `inspectdb` defaults, Django assumptions, and database features that bite even after a careful cleanup pass. Skim once before your first adoption project; come back to it whenever something surprises you. Loosely ordered by frequency, not by severity.

## 1. `on_delete=DO_NOTHING` is the silent killer

Already covered in [[03-Cleaning-Up-Generated-Models]], repeated here because it's the single most common cause of "but the test passed locally."

`inspectdb` emits `models.DO_NOTHING` for every FK regardless of the real `ON DELETE` clause. With `DO_NOTHING`, Django will *issue* the parent `DELETE` and let the database decide. If the database has `ON DELETE RESTRICT`, the delete fails with an `IntegrityError`. If it has `ON DELETE CASCADE`, the dependent rows vanish silently — without Django's cascade signals firing, without admin's "deleting this will also delete N other things" warning, without anything in your logs.

**Always replace `DO_NOTHING`** with `PROTECT`, `CASCADE`, `SET_NULL`, or `SET_DEFAULT` — whichever matches the actual DDL.

## 2. Composite primary keys

Django 5.2 added `models.CompositePrimaryKey("a", "b")` for true composite PKs. Before 5.2, the workaround was to mark one column as `primary_key=True` and rely on a `unique_together` for the rest, which produced subtly broken `.get()` calls and admin URLs.

`inspectdb` now emits `CompositePrimaryKey` against 5.2+, but you should review it:

- The order of columns in `CompositePrimaryKey(...)` should match the actual PK column order.
- Foreign keys that target a composite-PK model can't be expressed as a single `ForeignKey` — you'll need multiple columns and manual joins, or a surrogate.

If you're on a pre-5.2 Django, consider adding a surrogate `id` column to the legacy table (if you can take ownership) before you try to model it.

## 3. Views have no real primary key

`inspectdb --include-views` picks the first column and stamps it `primary_key=True`. Sometimes that column is genuinely unique in the view's output and queries work fine. Sometimes it isn't, and:

- `.get(pk=x)` returns one row, not all matching rows.
- The admin's URL routing collapses multiple "rows" into the same edit URL.
- `prefetch_related` may dedupe rows you didn't intend to dedupe.

If the view's natural key isn't unique, **edit the view DDL** to expose a unique row number:

```sql
CREATE OR REPLACE VIEW recent_books AS
SELECT ROW_NUMBER() OVER (ORDER BY b.book_id) AS row_id,
       b.book_id, b.book_title, p.publisher_nm, b.published_on
FROM   books b
JOIN   publishers p ON p.publisher_id = b.publisher_id
WHERE  b.published_on >= CURRENT_DATE - INTERVAL '5 years';
```

Then point `primary_key=True` at `row_id` in the model.

## 4. M2M through-tables come out as explicit models

If the legacy schema has a join table like `book_authors(book_id, author_id, role)`, `inspectdb` produces a `BookAuthors` model — *not* a `ManyToManyField`. You have two options:

- **Keep the explicit model.** Right answer when the join carries extra columns (`role`, `created_at`).
- **Collapse to `ManyToManyField` with `through=`.** Right answer when the join is purely a link:

```python
class Book(models.Model):
    authors = models.ManyToManyField("Author", through="BookAuthor", related_name="books")

class BookAuthor(models.Model):
    book   = models.ForeignKey(Book, on_delete=models.CASCADE)
    author = models.ForeignKey("Author", on_delete=models.CASCADE)

    class Meta:
        managed = False
        db_table = "book_authors"
        constraints = [models.UniqueConstraint(fields=["book", "author"], name="uq_book_author")]
```

The trick: even when you collapse, you usually still need an explicit `through` model unless every join table column is one of the two FKs. Composite PKs and extra timestamps both force the explicit through.

## 5. Postgres-specific column types

`inspectdb` does a passable job for vanilla types and a worse job for everything else. The common surprises:

| DDL type             | `inspectdb` emits                          | Should be                                                                |
| -------------------- | ------------------------------------------ | ------------------------------------------------------------------------ |
| `JSONB`              | `JSONField` (good on modern Django)        | `models.JSONField()` — the built-in, since Django 3.1                  |
| `tsvector`           | `TextField`                                | `django.contrib.postgres.search.SearchVectorField`                       |
| `inet` / `cidr`      | `TextField`                                | `django.contrib.postgres.fields.InetAddressField` / `CIDRAddressField` |
| `int4range`, `int8range`, etc. | `TextField` (or import error)    | `django.contrib.postgres.fields.IntegerRangeField`, etc.                |
| `hstore`             | Generates an unimportable model            | `django.contrib.postgres.fields.HStoreField` (after enabling `hstore`)  |
| `geometry`, `geography` | `TextField`                            | `django.contrib.gis.db.models.GeometryField`, etc. (requires GIS app)   |
| `enum`-typed column  | `CharField` with no `choices`              | Use `choices=` for type-checker friendliness; still routes through the enum |
| `numeric` (no precision) | `DecimalField(max_digits=10, decimal_places=5)` (Django-default fudge) | Match production: pull `numeric_precision`/`numeric_scale` from `information_schema.columns`. |

If you're heavy on Postgres-specific types, install `django.contrib.postgres` and walk through the [field reference](https://docs.djangoproject.com/en/stable/ref/contrib/postgres/fields/) before assuming any of `inspectdb`'s defaults are correct.

## 6. SQL Server caveats

SQL Server isn't officially supported by Django; the community `mssql-django` backend covers most of the gap, but `inspectdb` against SQL Server has extra rough edges:

- **`uniqueidentifier` PKs** come out as `CharField(primary_key=True, max_length=36)`, not `UUIDField`. Convert by hand.
- **`datetime2` precision** isn't reflected in `DateTimeField`. If the schema relies on millisecond precision and yours doesn't, you'll get rounding mismatches.
- **Computed columns** come through as regular columns; Django doesn't model `PERSISTED` / `COMPUTED` semantics. Mark them `editable=False` and never assign to them.
- **Schema names other than `dbo`** require `db_table = "schema.table"` and may require quoting depending on the backend version.

See [[../05-Databases/03-SQL-Server-Caveats]] for the full SQL Server adoption story.

## 7. Reserved Python identifiers

Columns named `class`, `from`, `pass`, `def`, etc. come through with a rename:

```python
class_field = models.CharField(max_length=50, db_column="class")
# Field renamed because it was a Python reserved word.
```

The `db_column=` keeps the SQL correct. The Python name is awkward but unavoidable. Don't try to "fix" it by renaming the column in production — change the field name in Python only.

## 8. Generated columns, identity columns, defaults Django doesn't see

Modern SQL has features Django's ORM doesn't model:

- **Generated columns** (`GENERATED ALWAYS AS … STORED`) come through as regular columns. Assigning to them will fail at write time; mark `editable=False` and never include them in `update_fields`.
- **`GENERATED BY DEFAULT AS IDENTITY` vs `SERIAL`** — both emit `AutoField` / `BigAutoField` in `inspectdb`. Functionally close enough; if you take ownership, Django will switch to `BigAutoField` (which uses `IDENTITY` on PG 10+), which is a no-op on the database side.
- **Column-level `DEFAULT` expressions** like `DEFAULT now()` or `DEFAULT uuid_generate_v4()` are not reflected. The DB still applies them; Django just doesn't know. Add `default=...` in the model only if you want Django's value to *override* the DB's — usually you don't.
- **CHECK constraints** are dropped entirely. Add them back in `Meta.constraints = [CheckConstraint(...)]` so Django knows they exist, and so the validation can also run at form-validation time.

## 9. Charsets, collations, and `COLLATE`

`inspectdb` ignores collation. A `VARCHAR(200) COLLATE "C"` and a `VARCHAR(200)` look identical in the generated model, but sort and compare differently in SQL. If your test DB uses the default collation and production uses `C` (or vice versa), queries that rely on `ORDER BY name` can return rows in a different order between environments.

The fix is environmental, not code: ensure the test DB is created with the same collation as production. For Postgres, `template0` + explicit `LC_COLLATE` / `LC_CTYPE` at `CREATE DATABASE` time. For SQL Server, `COLLATE` in the test DB creation.

## 10. Schema drift — `inspectdb` is one-shot

The legacy DB will change. Treat schema synchronization as a real CI concern:

- Commit a `pg_dump --schema-only` (or equivalent) to the repo.
- Run a CI job that dumps the current legacy DB schema and `diff`s it against the committed file.
- Fail the build on diff. The fix is *human* — somebody needs to walk the diff and decide which changes to reflect in `models.py`.

Without this, you'll find out about schema drift through production errors. Setting up the CI gate is a half-day; the alternative is permanent low-grade pain.

## 11. Connection-level settings the ORM doesn't see

A few legacy-DB settings sit at the connection level and never show up in your `models.py`:

- **`search_path`** (Postgres) — controls which schemas Django sees by default. If the legacy DB uses non-`public` schemas, set this in `DATABASES[alias]["OPTIONS"]["options"] = "-c search_path=catalog,public"` rather than prefixing every `db_table`.
- **Transaction isolation level** — Django defaults to `READ COMMITTED` on Postgres. If the legacy app relied on `REPEATABLE READ` or `SERIALIZABLE`, set it explicitly via `DATABASES[alias]["OPTIONS"]["isolation_level"]`.
- **Timezone handling** — Django assumes the connection is in UTC and stores everything as UTC under the hood. If the legacy DB stores naive timestamps in local time, set `USE_TZ = False` only as a last resort — the more durable fix is a data migration that normalizes everything to UTC.

## 12. `inspectdb` doesn't capture comments, descriptions, or any human metadata

`COMMENT ON TABLE` / `COMMENT ON COLUMN` (Postgres), MSSQL extended properties, MySQL `COMMENT` clauses — none of them survive. If they're load-bearing documentation for the schema, copy them into model and field docstrings by hand:

```python
class Book(models.Model):
    """Catalog book. One row per published work, FK'd by editions."""

    title = models.CharField(
        max_length=300,
        db_column="book_title",
        help_text="The work's primary title; subtitles live in editions.",
    )
```

`help_text` appears in the admin and in DRF browseable API output, which makes it the closest thing Django has to `COMMENT ON COLUMN`.

## See also

- [[03-Cleaning-Up-Generated-Models|The cleanup playbook these caveats inform]]
- [[../03-Migrations/05-Common-Pitfalls|Migration pitfalls — overlaps with several items here]]
- [[../05-Databases/02-PostgreSQL-Django-Specific|`django.contrib.postgres` — Postgres-only field types]]
- [Django docs — `inspectdb`](https://docs.djangoproject.com/en/stable/ref/django-admin/#inspectdb)
