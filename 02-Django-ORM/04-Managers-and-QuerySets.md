---
tags: [orm, managers, querysets]
---

# Custom Managers and QuerySets

> **Summary** — A `Manager` is what `Model.objects` is. A `QuerySet` is the chainable, lazy query-builder it returns. The **idiomatic Django way** to encapsulate query logic is: write a custom `QuerySet` class with named methods, expose it as a `Manager`, and chain freely. This is the Django answer to "where do read-side queries live."

## The two-layer model

```mermaid
flowchart LR
    A[Model] -->|.objects| B[Manager]
    B -->|.get_queryset| C[QuerySet]
    C -->|.filter / .exclude / etc.| C
```

- **Manager** = the entry point. `Model.objects` is a Manager. You can have multiple (`Model.objects`, `Model.active`).
- **QuerySet** = the chainable result of any query operation. Lazy — no SQL until iteration, `.count()`, `.exists()`, `.first()`, indexing, etc.

## The cookbook pattern: `QuerySet` + `Manager.from_queryset`

This is the idiomatic Django pattern. Memorize it.

```python
from django.db import models
from django.utils import timezone


class OrderQuerySet(models.QuerySet):
    def active(self):
        return self.exclude(status="cancelled")

    def for_customer(self, customer):
        return self.filter(customer=customer)

    def placed_after(self, when):
        return self.filter(placed_at__gte=when)

    def with_line_totals(self):
        return self.annotate(
            line_total=models.Sum(
                models.F("lines__quantity") * models.F("lines__unit_price")
            )
        )


class Order(models.Model):
    customer = models.ForeignKey("Customer", on_delete=models.PROTECT)
    status = models.CharField(max_length=20, default="pending")
    placed_at = models.DateTimeField(default=timezone.now)

    objects = OrderQuerySet.as_manager()
```

You can now chain:

```python
Order.objects.active().for_customer(c).placed_after(last_week).with_line_totals()
```

Each method returns a `QuerySet`, so they compose. **This is where reusable read logic lives.** Not in views, not in services (usually) — on the manager.

## When you need both a custom Manager *and* a custom QuerySet

When the Manager itself needs methods that don't fit the chain semantic (creation helpers, etc.):

```python
class OrderManager(models.Manager.from_queryset(OrderQuerySet)):
    def place(self, *, customer, lines):
        with transaction.atomic():
            order = self.create(customer=customer)
            for line_data in lines:
                order.lines.create(**line_data)
            return order


class Order(models.Model):
    ...
    objects = OrderManager()
```

> `place()` is a *write* helper. As you'll see in [[../04-Data-Access-Layer/05-Team-Recommendation|the team recommendation]], we usually move non-trivial writes out to a services layer rather than the manager.

## Multiple managers — `objects` and something else

```python
class Order(models.Model):
    ...

    objects = models.Manager()       # the "everything" manager
    active = ActiveOrderManager()    # only non-cancelled
```

Usage: `Order.objects.all()` vs `Order.active.all()`. Useful for soft-delete patterns:

```python
class Post(models.Model):
    deleted_at = models.DateTimeField(null=True, blank=True)

    objects = models.Manager()  # sees deleted rows too
    public = PostQuerySet.as_manager()  # only non-deleted

# The first manager declared becomes the *default* manager (used by FK reverse
# accessors and admin). Be deliberate about ordering.
```

## Don't subclass `Manager` when a `QuerySet` will do

Old Django tutorials show subclassing `Manager` directly:

```python
# Old style — avoid
class ActiveManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().exclude(status="cancelled")
```

The downside: `Model.active_manager.filter(...)` works, but you can't chain `.active_manager()` from a regular queryset, and you have to re-implement every method on the manager.

The QuerySet-first approach (`OrderQuerySet.as_manager()`) gives you composable methods *and* the same shape as Django's built-in queryset.

## `bulk_create`, `bulk_update`, and `update()` — the bypasses

Worth knowing because they **bypass `save()` and signals**:

```python
Order.objects.bulk_create([Order(...), Order(...), ...])
Order.objects.filter(status="pending").update(status="cancelled")
Order.objects.bulk_update(orders, ["status"])
```

Fast, but:

- `pre_save` / `post_save` signals do not fire.
- `save()` overrides do not run.
- `auto_now` updates may not apply (varies by method).

Use them for **batch operations** where you've decided you don't need the per-row hooks.

## See also

- [[05-Query-Performance]] — the methods that matter for perf.
- [[06-Transactions]]
- [[../04-Data-Access-Layer/02-Custom-QuerySets-and-Managers]] — DAL-level treatment.
