---
tags: [dal, querysets, managers]
---

# Custom QuerySets & Managers — the Idiomatic Read Layer

> **Summary** — Reads belong on the queryset. Every reusable filter, annotation, or join becomes a method on a custom `QuerySet`. Expose it via `.as_manager()`. The result: composable, testable, named query primitives that live next to the model they operate on. This is the closest thing Django has to a built-in "repository for reads."

## The shape

```python
from django.db import models
from django.db.models import F, Q, Sum
from django.utils import timezone


class OrderQuerySet(models.QuerySet):
    # Filters
    def active(self):
        return self.exclude(status="cancelled")

    def for_customer(self, customer):
        return self.filter(customer=customer)

    def placed_between(self, start, end):
        return self.filter(placed_at__gte=start, placed_at__lt=end)

    def overdue(self, *, today=None):
        today = today or timezone.localdate()
        return self.filter(due_on__lt=today, status__in=("pending", "partial"))

    # Annotations
    def with_line_total(self):
        return self.annotate(
            line_total=Sum(F("lines__quantity") * F("lines__unit_price"))
        )

    # Common joins
    def with_customer(self):
        return self.select_related("customer")

    def with_lines(self):
        return self.prefetch_related("lines__product")


class Order(models.Model):
    customer = models.ForeignKey("Customer", on_delete=models.PROTECT)
    status = models.CharField(max_length=20, default="pending")
    placed_at = models.DateTimeField(default=timezone.now)
    due_on = models.DateField(null=True, blank=True)

    objects = OrderQuerySet.as_manager()
```

Now every read site reads like English:

```python
Order.objects.active().for_customer(c).with_customer().with_line_total()
Order.objects.overdue().with_customer()
```

Compare to the alternative — every view doing its own `filter(...).exclude(...).select_related(...)`:

```python
# Without queryset methods — duplication and drift
qs = Order.objects.filter(customer=c).exclude(status="cancelled") \
    .select_related("customer").annotate(...)
```

## Why this works for reads

1. **Composable.** Methods return `QuerySet`s, so they chain.
2. **Lazy.** Nothing hits the DB until the final iteration. Compose freely.
3. **Discoverable.** All read primitives live on `OrderQuerySet`, sorted alphabetically when you scroll.
4. **Testable.** A pure queryset method can be tested without spinning up views.
5. **DRY.** Domain queries don't get re-invented in every view.

## What goes on the queryset vs. on the model

| Goes on `QuerySet` | Goes on `Model` |
|---|---|
| Filters | Per-instance computed properties |
| Annotations | Domain methods on a single row (`cancel`, `mark_shipped`) |
| Reusable joins (`select_related` / `prefetch_related`) | Validation (`clean`) |
| Aggregations over many rows | Helpers reading `self` |

> Rule of thumb: if a method takes a queryset and returns a queryset, it's a queryset method. If it takes `self` and acts on a single row, it's a model method.

## Combining model methods with queryset methods

```python
class Order(models.Model):
    ...
    objects = OrderQuerySet.as_manager()

    def cancel(self, *, reason: str):
        self.status = "cancelled"
        self.save(update_fields=["status"])
        CancellationLog.objects.create(order=self, reason=reason)

# Use both freely
for order in Order.objects.overdue().with_customer():
    if order.can_cancel():
        order.cancel(reason="overdue auto-cancel")
```

## Limitations — when querysets aren't enough

- **Cross-model writes.** A queryset chain can't represent "create an order *and* charge a card *and* schedule a shipment." That's a service.
- **External calls.** Methods that hit Stripe or send emails don't belong on a queryset.
- **Logic across multiple models with no clear "primary" model.** A "reconcile inventory" operation touches Product, Order, Shipment — there's no obvious place for the queryset method to live.

For those, see [[03-Services-Layer]].

## See also

- [[../02-Django-ORM/04-Managers-and-QuerySets]]
- [[../02-Django-ORM/05-Query-Performance]]
- [[05-Team-Recommendation]]
