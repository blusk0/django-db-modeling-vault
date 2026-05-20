---
tags: [foundations, constraints, integrity]
---

# Constraints — Rules the Database Enforces

> **Summary** — A constraint is a rule the database refuses to violate, no matter what application code does. The four you'll use constantly: **NOT NULL**, **UNIQUE**, **CHECK**, and **FOREIGN KEY**. In Django 5.x, declare them via `Meta.constraints` (preferred over the older `unique_together` / `index_together`, which are deprecated). Constraints belong in the database. Validators belong in forms. Both, ideally.

## Why constraints, not just app-level validation

```python
# Tempting:
def save(self, *args, **kwargs):
    assert self.price >= 0
    super().save(*args, **kwargs)
```

This breaks the moment:

- A bulk SQL update bypasses `.save()`.
- A management command does `Model.objects.update(price=-5)`.
- A migration's `RunPython` block touches the row.
- Two processes race.

The DB doesn't care. Push the rule into the schema and *everything* using the DB inherits it.

## The four constraint types in Django

### 1. NOT NULL

The simplest. Default for most fields:

```python
class User(models.Model):
    name = models.CharField(max_length=200)              # NOT NULL by default
    nickname = models.CharField(max_length=200, null=True, blank=True)  # nullable
```

Important: `null=True` is a database concept (NULL allowed). `blank=True` is a form concept (empty input allowed in admin/forms). They are independent. **Do not use `null=True` on `CharField`/`TextField`** — Django convention is empty string `""`, not NULL.

### 2. UNIQUE

Field-level:

```python
class User(models.Model):
    email = models.EmailField(unique=True)
```

Multi-column (use `UniqueConstraint`, not `unique_together`):

```python
from django.db.models import UniqueConstraint, Q

class Membership(models.Model):
    user = models.ForeignKey("User", on_delete=models.CASCADE)
    org = models.ForeignKey("Org", on_delete=models.CASCADE)
    role = models.CharField(max_length=20)

    class Meta:
        constraints = [
            UniqueConstraint(
                fields=["user", "org"],
                name="uniq_user_per_org",
            ),
        ]
```

**Partial unique** (Postgres) — unique only when a condition holds:

```python
UniqueConstraint(
    fields=["org"],
    condition=Q(is_primary=True),
    name="one_primary_membership_per_org",
)
```

→ A user can have many memberships per org, but only **one primary**. Enforced by the DB.

### 3. CHECK

Arbitrary boolean conditions. Postgres, MySQL 8.0.16+, and SQLite all support `CHECK`. Use `CheckConstraint`:

```python
from django.db.models import CheckConstraint, Q, F

class OrderLine(models.Model):
    quantity = models.PositiveIntegerField()
    unit_price = models.DecimalField(max_digits=10, decimal_places=2)
    discount = models.DecimalField(max_digits=10, decimal_places=2, default=0)

    class Meta:
        constraints = [
            CheckConstraint(check=Q(quantity__gt=0), name="qty_positive"),
            CheckConstraint(check=Q(unit_price__gte=0), name="price_nonneg"),
            CheckConstraint(check=Q(discount__lte=F("unit_price")), name="discount_lte_price"),
        ]
```

SQL (Postgres):

```sql
ALTER TABLE "myapp_orderline" ADD CONSTRAINT "qty_positive" CHECK ("quantity" > 0);
ALTER TABLE "myapp_orderline" ADD CONSTRAINT "price_nonneg" CHECK ("unit_price" >= 0);
ALTER TABLE "myapp_orderline" ADD CONSTRAINT "discount_lte_price" CHECK ("discount" <= "unit_price");
```

> Note: Django 5.1+ uses `condition=` instead of `check=` as the kwarg name on `CheckConstraint`. Both work in 5.x with a deprecation path; use `condition=` going forward.

### 4. FOREIGN KEY

Covered in detail in [[03-Foreign-Keys-and-Integrity]]. The constraint is implicit in `ForeignKey()`.

## The new (Django 5.x) constraint kwargs to know

- **`violation_error_message`** — custom message shown on `IntegrityError`.
- **`violation_error_code`** — code for programmatic handling.
- **`deferrable`** — `Deferrable.DEFERRED` to defer until transaction commit (Postgres). Useful when inserting circular references.

```python
UniqueConstraint(
    fields=["slug"],
    name="uniq_slug",
    violation_error_message="That slug is already taken.",
    violation_error_code="duplicate_slug",
)
```

## Generated columns — adjacent topic worth knowing

Django 5.0 added `GeneratedField` — a column whose value is computed from other columns and persisted by the database:

```python
from django.db.models import GeneratedField, F, DecimalField

class OrderLine(models.Model):
    quantity = models.PositiveIntegerField()
    unit_price = models.DecimalField(max_digits=10, decimal_places=2)
    line_total = GeneratedField(
        expression=F("quantity") * F("unit_price"),
        output_field=DecimalField(max_digits=12, decimal_places=2),
        db_persist=True,
    )
```

This is a *kind* of constraint — the column cannot lie about its derived value because the DB enforces it.

## Migrating constraints onto existing data

Adding a CHECK or NOT NULL to a populated table will **fail** if any existing row violates it. The fix:

1. Add the column as nullable / write the constraint as deferred.
2. Backfill the bad data.
3. Tighten the constraint.

See [[03-Migrations/03-Zero-Downtime-Patterns]] for the expand/contract pattern.

## See also

- [[03-Foreign-Keys-and-Integrity]]
- [[02-Django-ORM/03-Meta-Options]] — full `Meta` reference.
- [[03-Migrations/03-Zero-Downtime-Patterns]] — adding constraints safely.
