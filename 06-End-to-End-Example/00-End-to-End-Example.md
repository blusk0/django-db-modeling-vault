---
tags: [example, end-to-end, copy-pasteable]
---

# End-to-End Example — Four Models, a Migration, and CRUD

> **Summary** — The "I just want to know exactly how to do this" page. Define four normalized models (`Imprint`, `Title`, `Edition`, `Format`), generate and apply the migration, then run through Create / Read / Update / Delete in the Django shell. Everything below assumes a Django 5.x project with a `catalog` app already registered in `INSTALLED_APPS`.

## The four models

Publishing-domain example. **One imprint → many titles → many editions**, and **one format → many editions**, all FK-normalized.

```python
# catalog/models.py
from django.db import models


class Imprint(models.Model):
    name = models.CharField(max_length=200, unique=True)

    class Meta:
        ordering = ["name"]

    def __str__(self):
        return self.name


class Title(models.Model):
    name = models.CharField(max_length=300)
    imprint = models.ForeignKey(
        Imprint,
        on_delete=models.PROTECT,        # can't delete an imprint with titles
        related_name="titles",
    )
    published_on = models.DateField()

    class Meta:
        ordering = ["-published_on"]
        indexes = [
            models.Index(
                fields=["imprint", "-published_on"],
                name="title_imprint_pub_idx",
            ),
        ]

    def __str__(self):
        return self.name


class Format(models.Model):
    code = models.CharField(max_length=2, unique=True)   # "HC", "PB", "EB", "AB"
    name = models.CharField(max_length=50, unique=True)  # "Hardcover", "Paperback", …

    class Meta:
        ordering = ["name"]

    def __str__(self):
        return self.name


class Edition(models.Model):
    title = models.ForeignKey(
        Title,
        on_delete=models.CASCADE,        # deleting a title removes its editions
        related_name="editions",
    )
    format = models.ForeignKey(
        Format,
        on_delete=models.PROTECT,        # don't lose editions if a format row is removed
        related_name="editions",
    )
    isbn = models.CharField(max_length=17, unique=True)
    list_price = models.DecimalField(max_digits=8, decimal_places=2)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["title", "format"],
                name="uniq_title_format",
            ),
        ]

    def __str__(self):
        return f"{self.title.name} ({self.format.name})"
```

```mermaid
erDiagram
    IMPRINT ||--o{ TITLE   : publishes
    TITLE   ||--o{ EDITION : "released as"
    FORMAT  ||--o{ EDITION : "issued in"
```

Why each choice was made:

- `Format` is its own table, not a `TextChoices` enum on `Edition` — formats are a real-world reference list. Putting them in a table means you can add `LARGE_PRINT` without a code change or migration, and you can attach attributes to a format later (e.g. `is_digital`, `default_tax_code`) without bloating `Edition`.
- `on_delete=PROTECT` on `Title.imprint` — refuses to delete an imprint that still has titles. Catalogue data shouldn't silently vanish.
- `on_delete=PROTECT` on `Edition.format` — same reasoning: deleting a `Format` row shouldn't quietly drop every edition that used it.
- `on_delete=CASCADE` on `Edition.title` — editions are *owned* by a title; if the title is gone, the editions are meaningless.
- `unique=True` on `Imprint.name`, `Format.code`, `Format.name`, and `Edition.isbn` — all are real-world unique identifiers.
- `UniqueConstraint(["title", "format"])` — you can have one Hardcover of *Beloved*, not two.
- `Meta.indexes` on `(imprint, -published_on)` — supports the common "show recent titles from this imprint" query.

## Generate and apply the migration

```bash
$ ./manage.py makemigrations catalog
Migrations for 'catalog':
  catalog/migrations/0001_initial.py
    + Create model Format
    + Create model Imprint
    + Create model Title
    + Create model Edition
    + Create constraint uniq_title_format on model edition
    + Create index title_imprint_pub_idx on model title

$ ./manage.py migrate
Operations to perform:
  Apply all migrations: admin, auth, catalog, contenttypes, sessions
Running migrations:
  Applying catalog.0001_initial... OK
```

Want to see the SQL Django will run *before* applying?

```bash
$ ./manage.py sqlmigrate catalog 0001
```

## The generated migration file (abridged)

```python
# catalog/migrations/0001_initial.py
import django.db.models.deletion
from django.db import migrations, models


class Migration(migrations.Migration):
    initial = True
    dependencies = []

    operations = [
        migrations.CreateModel(
            name="Format",
            fields=[
                ("id", models.BigAutoField(auto_created=True, primary_key=True, serialize=False)),
                ("code", models.CharField(max_length=2, unique=True)),
                ("name", models.CharField(max_length=50, unique=True)),
            ],
            options={"ordering": ["name"]},
        ),
        migrations.CreateModel(
            name="Imprint",
            fields=[
                ("id", models.BigAutoField(auto_created=True, primary_key=True, serialize=False)),
                ("name", models.CharField(max_length=200, unique=True)),
            ],
            options={"ordering": ["name"]},
        ),
        migrations.CreateModel(
            name="Title",
            fields=[
                ("id", models.BigAutoField(auto_created=True, primary_key=True, serialize=False)),
                ("name", models.CharField(max_length=300)),
                ("published_on", models.DateField()),
                ("imprint", models.ForeignKey(
                    on_delete=django.db.models.deletion.PROTECT,
                    related_name="titles",
                    to="catalog.imprint",
                )),
            ],
            options={"ordering": ["-published_on"]},
        ),
        migrations.CreateModel(
            name="Edition",
            fields=[
                ("id", models.BigAutoField(auto_created=True, primary_key=True, serialize=False)),
                ("isbn", models.CharField(max_length=17, unique=True)),
                ("list_price", models.DecimalField(max_digits=8, decimal_places=2)),
                ("format", models.ForeignKey(
                    on_delete=django.db.models.deletion.PROTECT,
                    related_name="editions",
                    to="catalog.format",
                )),
                ("title", models.ForeignKey(
                    on_delete=django.db.models.deletion.CASCADE,
                    related_name="editions",
                    to="catalog.title",
                )),
            ],
        ),
        migrations.AddIndex(
            model_name="title",
            index=models.Index(fields=["imprint", "-published_on"], name="title_imprint_pub_idx"),
        ),
        migrations.AddConstraint(
            model_name="edition",
            constraint=models.UniqueConstraint(fields=("title", "format"), name="uniq_title_format"),
        ),
    ]
```

## CRUD in the Django shell

Open the shell:

```bash
$ ./manage.py shell
```

### Setup

```python
from datetime import date
from decimal import Decimal
from catalog.models import Imprint, Title, Edition, Format
```

### Create

```python
# Seed the reference table once — in a real project this lives in a data migration
hardcover = Format.objects.create(code="HC", name="Hardcover")
paperback = Format.objects.create(code="PB", name="Paperback")
ebook     = Format.objects.create(code="EB", name="Ebook")
audiobook = Format.objects.create(code="AB", name="Audiobook")

# Make an imprint
knopf = Imprint.objects.create(name="Knopf")

# Make a title under that imprint
beloved = Title.objects.create(
    name="Beloved",
    imprint=knopf,
    published_on=date(1987, 9, 2),
)

# Make editions for that title
Edition.objects.create(
    title=beloved,
    format=hardcover,
    isbn="978-0-1400-6243-0",
    list_price=Decimal("28.00"),
)
Edition.objects.create(
    title=beloved,
    format=paperback,
    isbn="978-1-4000-3341-6",
    list_price=Decimal("16.00"),
)
```

### Read

```python
# Fetch a single row
Title.objects.get(name="Beloved")

# Filter — lookups use double-underscores
Title.objects.filter(published_on__year__lt=2000)
Edition.objects.filter(list_price__gte=Decimal("20.00"))

# Follow a FK forward
beloved.imprint.name                       # 'Knopf'

# Follow a FK backward (via related_name)
list(knopf.titles.all())                   # [<Title: Beloved>]
list(beloved.editions.all())               # [<Edition: Beloved (Hardcover)>, ...]

# Avoid N+1 going forward — one query, joins the imprint
for t in Title.objects.select_related("imprint"):
    print(t.imprint.name, "—", t.name)

# Avoid N+1 going reverse — three queries total (titles, editions, formats),
# regardless of N titles. select_related("format") on the prefetch joins the
# format row so e.format.name doesn't trigger a query per edition.
from django.db.models import Prefetch
for t in Title.objects.prefetch_related(
    Prefetch("editions", queryset=Edition.objects.select_related("format")),
):
    for e in t.editions.all():
        print(t.name, e.format.name, e.list_price)

# Aggregate — let SQL count
from django.db.models import Count
Imprint.objects.annotate(title_count=Count("titles"))
```

### Update

```python
# Single field — use update_fields to avoid touching unrelated columns
beloved.published_on = date(1987, 9, 1)
beloved.save(update_fields=["published_on"])

# Bulk update — atomic at the DB level, bypasses save() and signals
Edition.objects.filter(title=beloved, format=hardcover).update(
    list_price=Decimal("30.00"),
)

# Filtering by a FK's column also works without first fetching the Format row
Edition.objects.filter(title=beloved, format__code="HC").update(
    list_price=Decimal("30.00"),
)

# Atomic increment — use F() to avoid race conditions
from django.db.models import F
Edition.objects.filter(pk=1).update(list_price=F("list_price") + Decimal("1.00"))
```

### Delete

```python
# Delete one row
Edition.objects.filter(title=beloved, format=ebook).delete()

# CASCADE in action — deleting a Title removes all its Editions
# (because of on_delete=CASCADE on Edition.title)
beloved.delete()

# PROTECT in action — can't delete an Imprint that still has Titles
from django.db.models import ProtectedError
try:
    knopf.delete()
except ProtectedError as exc:
    print(f"Refused: {exc}")
```

## What this example skipped (and where to read about it)

- **Multi-author books** — real catalogs use a M2M between `Title` and `Author`. See [[../02-Django-ORM/02-Relationships]] and [[../01-Foundations/01-Normalization]].
- **Database-level CHECK constraints** — e.g., `list_price >= 0`. See [[../01-Foundations/05-Constraints]].
- **Custom managers / querysets** — once you find yourself repeating `.filter(published_on__year__lt=2000)`, move it onto an `TitleQuerySet`. See [[../02-Django-ORM/04-Managers-and-QuerySets]].
- **Transactions** — multi-row writes should be wrapped in `transaction.atomic()`. See [[../02-Django-ORM/06-Transactions]].
- **Zero-downtime schema changes** — `0001_initial` is easy; *altering* a populated table is not. See [[../03-Migrations/03-Zero-Downtime-Patterns]].

## See also

- [[../01-Foundations/01-Normalization]] — why this schema is shaped the way it is.
- [[../01-Foundations/03-Foreign-Keys-and-Integrity]] — what `on_delete` actually does.
- [[../02-Django-ORM/00-ORM-Overview]] — the broader ORM tour.
- [[../03-Migrations/01-Workflow]] — the day-to-day migration commands.
