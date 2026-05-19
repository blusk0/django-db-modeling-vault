---
tags: [foundations, normalization]
---

# Normalization

> **TL;DR** — Normalization is the process of restructuring tables so that **each fact lives in exactly one place**. The practical target for most Django apps is **3rd Normal Form (3NF)**: no repeating groups, every non-key column depends on the *whole* primary key, and on *nothing but* the primary key. Start normalized, denormalize only when measurement proves you need to.

## Why normalize

A denormalized catalog table looks convenient until you have to update something.

```text
catalog (denormalized)
─────────────────────────────────────────────────────────────────────────────────────────
id │ title    │ author_name     │ author_email │ format    │ imprint │ division
─────────────────────────────────────────────────────────────────────────────────────────
 1 │ Beloved  │ Toni Morrison   │ tm@pub.com   │ Hardcover │ Knopf   │ Knopf Doubleday
 2 │ Beloved  │ Toni Morrison   │ tm@pub.com   │ Paperback │ Knopf   │ Knopf Doubleday
 3 │ The Road │ Cormac McCarthy │ cm@pub.com   │ Hardcover │ Knopf   │ Knopf Doubleday
 4 │ The Road │ Cormac McCarthy │ cm@pub.com   │ Audiobook │ Knopf   │ Knopf Doubleday
```

Problems already visible:

- **Update anomaly** — Toni's contact email changes; you must update *every* row for every title × every format, or the data lies.
- **Insertion anomaly** — Can't record a newly-signed author until they have a title in print.
- **Deletion anomaly** — Cancel every edition of *The Road* and Cormac disappears from the system entirely. The same problem hits at the imprint and division levels: if Knopf temporarily has no active titles, the imprint-to-division mapping vanishes too.

## The forms, plain English

### 1NF — Atomic columns, no repeating groups

Each cell holds a single value. No comma-separated lists, no `formats` column with `"hardcover,paperback,ebook"` jammed in.

**Violation** — a co-authored title with both names smashed into one cell:
```text
id │ title                 │ authors
 1 │ The Elements of Style │ "Strunk, William; White, E. B."
```

**Fixed** — pull authors into their own table; relate via an `authorship` join row per author:
```text
titles:      id │ title                       authorship:  title_id │ author_id │ sort_order
             1  │ The Elements of Style                         1   │     1     │     1
                                                                1   │     2     │     2

authors:     id │ name
             1  │ William Strunk
             2  │ E. B. White
```

The `sort_order` column matters here — book covers don't list authors alphabetically.

### 2NF — Non-key columns depend on the *whole* primary key

Only matters when you have a **composite primary key**. Every non-key column must depend on *all* parts of the key.

**Violation** — `editions` with composite PK `(title_id, format_code)`:
```text
title_id │ format_code │ isbn           │ list_price │ format_name
   1     │    HC       │ 978-0-...-001  │   28.00    │ Hardcover
   1     │    PB       │ 978-0-...-002  │   16.00    │ Paperback
   2     │    HC       │ 978-0-...-003  │   26.00    │ Hardcover
   2     │    AB       │ 978-0-...-004  │   34.99    │ Audiobook
```

`format_name` depends only on `format_code`, not on the whole PK — every "HC" row in the table repeats "Hardcover" forever. Move `format_name` to a `formats` lookup table keyed on `format_code`. `isbn` and `list_price` *do* depend on both parts of the key (a paperback of *Beloved* has a different ISBN and price than the hardcover), so those stay.

### 3NF — No transitive dependencies through non-key columns

Every non-key column depends *directly* on the PK, not via another non-key column.

**Violation** — `titles`:
```text
id │ title    │ imprint_id │ division_name
 1 │ Beloved  │     7      │ Knopf Doubleday
 2 │ The Road │     7      │ Knopf Doubleday
 3 │ Dune     │    12      │ Random House
```

`division_name` depends on `imprint_id` (every title under Knopf belongs to Knopf Doubleday, no matter which title), which in turn depends on `id`. That's a transitive dependency. The division belongs on the `imprints` table; the `titles` table only needs to know its imprint.

### BCNF and beyond

BCNF (Boyce-Codd) is a tighter 3NF that catches some edge cases with overlapping candidate keys. 4NF and 5NF deal with multi-valued and join dependencies. **You will essentially never hit these in normal application development.** If you do, you'll know — and Codd's textbook is waiting.

## What 3NF looks like in Django

The denormalized catalog, normalized into a publishing schema:

```python
# models.py
class Division(models.Model):
    name = models.CharField(max_length=200, unique=True)

class Imprint(models.Model):
    name = models.CharField(max_length=200, unique=True)
    division = models.ForeignKey(Division, on_delete=models.PROTECT, related_name="imprints")

class Author(models.Model):
    name = models.CharField(max_length=200)
    email = models.EmailField(unique=True, null=True, blank=True)

class Format(models.Model):
    code = models.CharField(max_length=10, primary_key=True)   # "HC", "PB", "EB", "AB"
    name = models.CharField(max_length=50)                      # "Hardcover", "Paperback", "Ebook", "Audiobook"

class Title(models.Model):
    title = models.CharField(max_length=300)
    imprint = models.ForeignKey(Imprint, on_delete=models.PROTECT, related_name="titles")
    authors = models.ManyToManyField(Author, through="Authorship", related_name="titles")

class Authorship(models.Model):
    title = models.ForeignKey(Title, on_delete=models.CASCADE)
    author = models.ForeignKey(Author, on_delete=models.PROTECT)
    sort_order = models.PositiveSmallIntegerField()

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["title", "author"], name="uniq_authorship"),
        ]

class Edition(models.Model):
    title = models.ForeignKey(Title, on_delete=models.CASCADE, related_name="editions")
    format = models.ForeignKey(Format, on_delete=models.PROTECT)
    isbn = models.CharField(max_length=17, unique=True)
    list_price = models.DecimalField(max_digits=8, decimal_places=2)
    published_on = models.DateField()

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["title", "format"], name="uniq_title_format"),
        ]
```

Where deliberate **denormalization** would belong: if we added a `SalesRecord` model, it would snapshot `list_price_at_sale` separate from `Edition.list_price`, because a royalty statement printed for Q1 must not retroactively change when the imprint raises a list price in Q3. **3NF is a *default*, not a religion** — when historical accuracy demands a copy, copy.

```mermaid
erDiagram
    DIVISION ||--o{ IMPRINT : owns
    IMPRINT ||--o{ TITLE : publishes
    TITLE }o--o{ AUTHOR : "written by"
    TITLE ||--|{ EDITION : "released as"
    EDITION }o--|| FORMAT : "is a"
```

## When to deliberately denormalize

Denormalize when:

1. **Read performance demands it** and you've measured. Reporting tables, materialized views, dashboards.
2. **Historical accuracy demands it.** Like the hypothetical `list_price_at_sale` above — a copy is more correct than a reference once a financial event has crystallized.
3. **The data is genuinely append-only and read-heavy.** Event logs, audit tables.

Don't denormalize:

- Because joins "feel slow." Postgres on a properly-indexed 3NF schema joins billions of rows happily.
- For convenience in templates. That's what `select_related` is for.
- Without a way to keep the denormalized copies in sync (triggers, signals, scheduled jobs).

## See also

- [[02-Primary-Keys]] — what the PK does for normalization.
- [[03-Foreign-Keys-and-Integrity]] — the glue between normalized tables.
- [[02-Django-ORM/05-Query-Performance]] — joins are not the enemy.
