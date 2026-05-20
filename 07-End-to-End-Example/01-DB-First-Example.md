---
tags: [example, db-first, cheatsheet]
---

# DB-First Example — Cheatsheet

> **Summary** — The "I just inherited a database, get me to running queries in 30 minutes" cheatsheet. Companion to [[00-End-to-End-Example|the model-first example]], with the full treatment over in [[../06-DB-First/00-DB-First-Overview|section 6]]. Read this for the steps; read section 6 for the *why*.

## The five-step path

```mermaid
flowchart LR
    A[Wire up DATABASES] --> B[inspectdb to scratch file]
    B --> C[Hand-edit into models.py]
    C --> D[makemigrations + migrate --fake-initial]
    D --> E[Use it from the shell]
```

## Step 1 — Wire up the connection

```python
# settings.py
DATABASES = {
    "default": {
        "ENGINE":   "django.db.backends.postgresql",
        "NAME":     "legacy_catalog",
        "USER":     "catalog_ro",
        "PASSWORD": os.environ["CATALOG_DB_PASSWORD"],
        "HOST":     "db.internal",
        "PORT":     "5432",
    },
}
```

Multi-database setup with routers → [[../06-DB-First/05-Multi-Database-and-Routers]].

## Step 2 — Bootstrap with `inspectdb`

```bash
python manage.py inspectdb               > catalog/models_raw.py
python manage.py inspectdb --include-views >> catalog/models_raw.py
```

Always pipe to a *scratch* file, never directly to `models.py` — you'll be rewriting most of it. Full coverage of flags and what to expect: [[../06-DB-First/02-inspectdb-Workflow]].

## Step 3 — Hand-edit into `models.py`

The five edits you make every time, with the publishing-domain example:

```python
# catalog/models.py
from django.db import models


class Publisher(models.Model):
    id   = models.AutoField(primary_key=True, db_column="publisher_id")
    name = models.CharField(max_length=200, unique=True, db_column="publisher_nm")

    class Meta:
        managed = True                       # take ownership; was False from inspectdb
        db_table = "publishers"
        ordering = ["name"]

    def __str__(self):
        return self.name


class Format(models.Model):
    code = models.CharField(primary_key=True, max_length=2, db_column="format_code")
    name = models.CharField(max_length=50, unique=True, db_column="format_name")

    class Meta:
        managed = True
        db_table = "formats"

    def __str__(self):
        return self.name


class Book(models.Model):
    id    = models.AutoField(primary_key=True, db_column="book_id")
    title = models.CharField(max_length=300, db_column="book_title")
    publisher = models.ForeignKey(
        Publisher,
        on_delete=models.PROTECT,            # 1. Fix on_delete (was DO_NOTHING)
        db_column="publisher_id",
        related_name="books",                # 2. Add related_name
    )
    published_on = models.DateField()

    class Meta:
        managed = True
        db_table = "books"
        indexes = [
            models.Index(
                fields=["publisher", "-published_on"],
                name="ix_books_publisher_published",
            ),
        ]


class BookEdition(models.Model):
    id = models.AutoField(primary_key=True, db_column="edition_id")
    book = models.ForeignKey(
        Book, on_delete=models.CASCADE,
        db_column="book_id", related_name="editions",
    )
    format = models.ForeignKey(
        Format, on_delete=models.PROTECT,
        db_column="format_code",
        to_field="code",                     # 3. to_field for non-integer PK target
        related_name="editions",
    )
    isbn       = models.CharField(max_length=17, unique=True)
    list_price = models.DecimalField(max_digits=8, decimal_places=2)

    class Meta:
        managed = True
        db_table = "book_editions"
        constraints = [                      # 4. Modernize unique_together
            models.UniqueConstraint(fields=["book", "format"], name="uq_book_format"),
        ]
```

The five edits, every time:

1. **`on_delete=DO_NOTHING` → real semantics** (`PROTECT` / `CASCADE` / `SET_NULL`). The single most important change.
2. **`related_name=`** on every FK.
3. **`to_field=`** when the FK targets a non-default PK (here: `format_code` is a `CHAR(2)`).
4. **`unique_together` → `Meta.constraints = [UniqueConstraint(name=…)]`**, naming to match the real DB constraint.
5. **`db_column=`** to keep DB column names intact while presenting idiomatic Python attribute names.

Full playbook with every category of edit: [[../06-DB-First/03-Cleaning-Up-Generated-Models]].

## Step 4 — Take ownership

```bash
python manage.py makemigrations catalog
python manage.py migrate catalog --fake-initial
python manage.py check
python manage.py makemigrations --dry-run     # should say "No changes detected"
```

After this, day-two schema changes go through the regular migration workflow. Detailed walkthrough including when `--fake-initial` refuses: [[../06-DB-First/04-Taking-Ownership]].

## Step 5 — Use it

```python
from catalog.models import Publisher, Book, Format, BookEdition

# Read — works exactly like any Django ORM
Book.objects.select_related("publisher").filter(published_on__year__gte=2020)
beloved = Book.objects.get(title="Beloved")
list(beloved.editions.select_related("format"))

# Filter through a FK that targets a non-integer PK
BookEdition.objects.filter(format__code="HC")

# Write — PROTECT enforced by both Django (pre-flight) and the DB
from django.db.models import ProtectedError
try:
    beloved.publisher.delete()
except ProtectedError as exc:
    print(f"Refused: {exc}")
```

## When the path forks

- **Schema is owned by another system, can't take ownership** → keep `managed = False`, plan for the testing complication. See [[../06-DB-First/04-Taking-Ownership#sidebar--when-not-to-take-ownership|the sidebar]] and [[../06-DB-First/06-Testing-Adopted-Schemas|the testing patterns]].
- **Legacy DB sits alongside a Django-owned DB** → multi-database routing. See [[../06-DB-First/05-Multi-Database-and-Routers]].
- **Surprised by something** → [[../06-DB-First/07-Caveats-and-Sharp-Edges|the caveats catalog]] before you blame your code.

## See also

- [[../06-DB-First/00-DB-First-Overview|Section 6 — full DB-First treatment]]
- [[00-End-to-End-Example|Model-first end-to-end example]] — same domain, opposite direction
- [Django docs — Integrating with a legacy database](https://docs.djangoproject.com/en/stable/howto/legacy-databases/)
