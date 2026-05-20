---
tags: [db-first, inspectdb, cleanup, models]
---

# Cleaning Up Generated Models

> **Summary** — `inspectdb` gives you the rough shape; this is where you make the file *idiomatic Django*. You'll rename, you'll set `on_delete` properly, you'll add `related_name` and `__str__`, you'll modernize `unique_together`, you'll teach Django about indexes and views. By the end, the only trace of `inspectdb` is the table names. Working from the raw output in [[02-inspectdb-Workflow]] against the schema in [[01-The-Legacy-Schema]].

## The end state

Here's the file you want to land on — before reading *why*, read *what*:

```python
# catalog/models.py
from django.db import models


class Publisher(models.Model):
    id   = models.AutoField(primary_key=True, db_column="publisher_id")
    name = models.CharField(max_length=200, unique=True, db_column="publisher_nm")
    created_at = models.DateTimeField(editable=False)

    class Meta:
        managed = False
        db_table = "publishers"
        ordering = ["name"]

    def __str__(self):
        return self.name


class Format(models.Model):
    code = models.CharField(primary_key=True, max_length=2, db_column="format_code")
    name = models.CharField(max_length=50, unique=True, db_column="format_name")

    class Meta:
        managed = False
        db_table = "formats"
        ordering = ["name"]

    def __str__(self):
        return self.name


class Book(models.Model):
    id    = models.AutoField(primary_key=True, db_column="book_id")
    title = models.CharField(max_length=300, db_column="book_title")
    publisher = models.ForeignKey(
        Publisher,
        on_delete=models.PROTECT,          # mirrors ON DELETE RESTRICT
        db_column="publisher_id",
        related_name="books",
    )
    published_on = models.DateField()

    class Meta:
        managed = False
        db_table = "books"
        ordering = ["-published_on"]
        indexes = [
            models.Index(
                fields=["publisher", "-published_on"],
                name="ix_books_publisher_published",
            ),
        ]

    def __str__(self):
        return self.title


class BookEdition(models.Model):
    id = models.AutoField(primary_key=True, db_column="edition_id")
    book = models.ForeignKey(
        Book,
        on_delete=models.CASCADE,
        db_column="book_id",
        related_name="editions",
    )
    format = models.ForeignKey(
        Format,
        on_delete=models.PROTECT,
        db_column="format_code",
        to_field="code",                   # FK targets formats.format_code (CHAR), not its int PK
        related_name="editions",
    )
    isbn       = models.CharField(max_length=17, unique=True)
    list_price = models.DecimalField(max_digits=8, decimal_places=2)

    class Meta:
        managed = False
        db_table = "book_editions"
        constraints = [
            models.UniqueConstraint(
                fields=["book", "format"],
                name="uq_book_format",
            ),
        ]

    def __str__(self):
        return f"{self.book.title} ({self.format.name})"


class RecentBook(models.Model):
    """Read-only projection over the ``recent_books`` SQL view."""
    book_id      = models.IntegerField(primary_key=True)
    book_title   = models.CharField(max_length=300)
    publisher_nm = models.CharField(max_length=200)
    published_on = models.DateField()

    class Meta:
        managed = False
        db_table = "recent_books"
```

The rest of this page walks the categories of change.

## 1. Singularize model names; keep `db_table` pointing at the legacy table

`inspectdb` derives Python class names by `''.join(t.title() for t in table.split('_'))`, which produces `BookEditions` from `book_editions`. That's plural, ugly, and won't be what your callers want to import.

```python
# Before
class BookEditions(models.Model):
    class Meta:
        db_table = "book_editions"

# After
class BookEdition(models.Model):
    class Meta:
        db_table = "book_editions"
```

`db_table = "book_editions"` keeps the actual SQL targeting the real table. The model name is now `BookEdition`, which is what shows up in admin, error messages, and `repr()`.

## 2. Rename Python attributes via `db_column`

Legacy column names — prefixes, abbreviations, `_nm` suffixes — should not bleed into your Python code. Rename the attribute, keep the column via `db_column`.

```python
# Before
publisher_nm = models.CharField(unique=True, max_length=200)

# After
name = models.CharField(max_length=200, unique=True, db_column="publisher_nm")
```

The SQL emitted still references `publisher_nm`; your callers write `publisher.name`. Same applies to `book_title → title`, `format_code/format_name → code/name`, `edition_id/book_id/publisher_id → id`.

A pragmatic note: don't rename mechanically. If a column name carries domain meaning the team uses in conversation (`isbn`, `list_price`), leave it. Renaming is for legibility, not aesthetics.

## 3. Fix `on_delete` — never ship `DO_NOTHING`

`inspectdb` emits `models.DO_NOTHING` for every FK regardless of the real `ON DELETE` rule. **This is the single most important edit on the page.**

```python
# Before — inspectdb default
publisher = models.ForeignKey(Publishers, models.DO_NOTHING)

# After — matching the real DDL (ON DELETE RESTRICT)
publisher = models.ForeignKey(Publisher, on_delete=models.PROTECT, db_column="publisher_id")
```

Mapping table:

| DDL `ON DELETE` clause | Django `on_delete=`                                                                                   |
| ---------------------- | ----------------------------------------------------------------------------------------------------- |
| `CASCADE`              | `models.CASCADE`                                                                                      |
| `RESTRICT`             | `models.PROTECT` (Django-level pre-flight check + DB-level enforcement)                              |
| `NO ACTION`            | `models.DO_NOTHING` only if you really mean it; otherwise prefer `PROTECT`                            |
| `SET NULL`             | `models.SET_NULL` (column must be `null=True`)                                                        |
| `SET DEFAULT`          | `models.SET_DEFAULT` (column must have a default)                                                     |

Get this wrong and Django will happily issue a `DELETE` that the database refuses, leaving the ORM and the DB in disagreement about what just happened. Pull the real values from the `information_schema` query in [[01-The-Legacy-Schema#sanity-check-the-schema-before-you-start|the schema sanity-check]].

## 4. Add `to_field` when the FK targets a non-default PK

`formats.format_code` is a `CHAR(2)` primary key. Django's default is to FK against the integer surrogate PK, so without `to_field` you'll get type-mismatched SQL.

```python
# Before — inspectdb emits this, and queries silently produce wrong results
format_code = models.ForeignKey(Formats, models.DO_NOTHING, db_column="format_code")

# After
format = models.ForeignKey(
    Format,
    on_delete=models.PROTECT,
    db_column="format_code",
    to_field="code",          # the Python attribute name on Format that maps to format_code
    related_name="editions",
)
```

Two subtleties:

- `to_field` points at the *Python attribute*, not the DB column. Because we already renamed `format_code → code` on `Format` (via its own `db_column`), `to_field="code"` is correct.
- The target column must have `unique=True` (or be the primary key). Django enforces this at model-load time and will raise a `ValueError` otherwise.

## 5. Set `related_name=` everywhere

`inspectdb` never emits `related_name`. Reverse traversal falls back to `<model>_set` (`bookedition_set`), which is verbose, awkward, and breaks every caller when you rename the model.

```python
publisher = models.ForeignKey(Publisher, on_delete=models.PROTECT, related_name="books")
book      = models.ForeignKey(Book,      on_delete=models.CASCADE, related_name="editions")
format    = models.ForeignKey(Format,    on_delete=models.PROTECT, related_name="editions")
```

Now `publisher.books.all()`, `book.editions.all()`, `format.editions.all()` — clean, stable.

## 6. Modernize `unique_together` to `UniqueConstraint`

`inspectdb` emits the legacy form. Django still accepts it but the documentation has discouraged it for several releases — and a named `UniqueConstraint` lets you match the actual constraint name in the DB, which makes `pg_dump` diffs and integrity-error messages line up.

```python
# Before
class Meta:
    unique_together = (("book", "format_code"),)

# After
class Meta:
    constraints = [
        models.UniqueConstraint(
            fields=["book", "format"],
            name="uq_book_format",       # match the real CONSTRAINT name in the DB
        ),
    ]
```

The DDL had `CONSTRAINT uq_book_format UNIQUE (book_id, format_code)`; preserving the name means errors and `\d book_editions` output read the same on both sides.

## 7. Declare composite indexes that `inspectdb` dropped

The DDL has `CREATE INDEX ix_books_publisher_published ON books (publisher_id, published_on DESC)`. `inspectdb` reads single-column indexes (emitting `db_index=True`) but silently drops composite indexes — including this one. Declare them in `Meta.indexes` so Django knows they exist:

```python
class Meta:
    indexes = [
        models.Index(
            fields=["publisher", "-published_on"],
            name="ix_books_publisher_published",   # match the real index name
        ),
    ]
```

With `managed = False`, Django won't try to *create* the index. With `managed = True` (after taking ownership), the matching name prevents Django from generating a duplicate.

## 8. Model the views read-only

```python
class RecentBook(models.Model):
    """Read-only projection over the ``recent_books`` SQL view."""
    book_id      = models.IntegerField(primary_key=True)
    book_title   = models.CharField(max_length=300)
    publisher_nm = models.CharField(max_length=200)
    published_on = models.DateField()

    class Meta:
        managed = False
        db_table = "recent_books"
```

Three rules of thumb:

1. **Always `managed = False`** on views, even if you take ownership of the rest of the schema — Django can't issue `CREATE OR REPLACE VIEW`.
2. **`primary_key=True` on a column that's actually unique in the view's result set.** Views have no real primary key; Django still requires one and will silently misroute `.get()` and admin if the chosen column isn't unique. Add `ROW_NUMBER() OVER (...) AS row_id` to the view definition if no natural unique column exists.
3. **Block writes at the model layer.** Override `save()` and `delete()` to raise, or attach a `ModelAdmin` with `has_add/change/delete_permission = False`. The DB will refuse writes anyway, but failing early is friendlier.

## 9. Add `__str__` everywhere

`inspectdb` emits none, so every model is `<Edition: BookEdition object (47)>` in shell, admin, and error messages. Adding `__str__` is a 30-second pass that pays off forever.

```python
def __str__(self):
    return self.title                              # for Book
    return f"{self.book.title} ({self.format.name})"   # for BookEdition
```

## 10. Add `Meta.ordering` where queries assume one

If callers do `Title.objects.filter(...)` and expect a sensible default order, set it on `Meta.ordering`. The DDL itself rarely tells you what's expected; ask the domain. Common patterns:

```python
class Meta:
    ordering = ["name"]              # for reference tables
    ordering = ["-published_on"]     # for chronological data
```

## The cleanup checklist

Once you've made a pass on a model, walk this list:

- [ ] Model name is singular CamelCase.
- [ ] `Meta.db_table` matches the real table.
- [ ] Every legacy column name lives in a `db_column=` argument, not in the attribute name.
- [ ] Every `ForeignKey` has an explicit `on_delete=` that matches the DDL.
- [ ] Every `ForeignKey` has a `related_name=`.
- [ ] FKs to non-integer PKs carry `to_field=`.
- [ ] `unique_together` rewritten as `Meta.constraints = [UniqueConstraint(...)]` with the real DB name.
- [ ] Composite indexes declared in `Meta.indexes` with their real names.
- [ ] `__str__` defined.
- [ ] `Meta.ordering` set (or deliberately left empty with a comment).
- [ ] `managed = False` retained until you've decided to take ownership.

That's it. The next page picks up at the take-ownership step.

## See also

- [[04-Taking-Ownership|Next — flipping `managed = True` and faking the initial migration]]
- [[../02-Django-ORM/02-Relationships|Relationships — `db_column`, `to_field`, `related_name`]]
- [[../02-Django-ORM/03-Meta-Options|Meta options — `constraints`, `indexes`, `ordering`]]
- [[07-Caveats-and-Sharp-Edges|Caveats — the things that still bite even after a careful cleanup]]
