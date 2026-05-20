---
tags: [dal, recommendation, opinionated]
---

# Our DAL Convention (Opinionated)

> **Summary** — **Custom QuerySets for reads. Services for non-trivial writes. Fat-model methods only for trivial single-row operations.** No repository pattern. Models stay thin. Views stay even thinner. This convention is small enough to teach in five minutes and scales from prototype to large codebase without rewrite.

## The convention, in one diagram

```mermaid
flowchart TD
    V["View / API endpoint"] -->|"parsed input"| S["Service function<br/>(write op)"]
    V -->|"queryset call"| Q["Model.objects.&lt;qs_method&gt;()<br/>(read op)"]
    S -->|"creates / mutates"| M["Model"]
    Q -->|"filters / annotates"| M
    M -->|"row helpers (.cancel, .clean)"| M
```

## The three layers

### 1. Reads → custom QuerySets

Every reusable filter / annotation / join lives as a method on a custom `QuerySet`, exposed via `.as_manager()`. Pattern in [[02-Custom-QuerySets-and-Managers]].

```python
class OrderQuerySet(models.QuerySet):
    def active(self): ...
    def for_customer(self, customer): ...
    def with_line_total(self): ...

class Order(models.Model):
    ...
    objects = OrderQuerySet.as_manager()
```

Views and services consume the queryset directly:

```python
overdue = Order.objects.active().overdue().with_customer()
```

**Why:** Composable, lazy, idiomatic Django, ~zero ceremony, easy to teach.

### 2. Writes → services

Every non-trivial mutation lives in `<app>/services.py` as a keyword-only function, wrapped in `@transaction.atomic`. Pattern in [[03-Services-Layer]].

```python
@transaction.atomic
def place_order(*, customer, items, payment_method_id) -> Order:
    ...
```

"Non-trivial" means: touches more than one model, calls an external service, has multi-step logic, or needs explicit transaction boundaries.

**Why:** Centralizes transaction scope, side effects, and external calls. Tests can target the service directly without going through HTTP.

### 3. Trivial single-row operations → model methods

When the operation is "change one field on one row," it lives on the model:

```python
class Order(models.Model):
    ...

    def mark_paid(self):
        self.status = "paid"
        self.save(update_fields=["status"])
```

**Why:** A whole service file for `mark_paid` is overkill. The bar to graduate to a service: any cross-model write, any external call, any logic beyond "set a field."

## What we don't do

- **No Repository pattern.** [[04-Repository-Pattern|Here's why]].
- **No business logic in views.** Views parse inputs and call services or queryset methods. Period.
- **No business logic in signals.** Signals are for orthogonal concerns (cache invalidation, search reindexing). Not for "send an email when X happens" — that goes in the service that did X.
- **No imports from `services.py` into `models.py`.** One-way dependency: services know about models; models do not know about services.

## File layout convention

Per app:

```
orders/
  __init__.py
  apps.py
  models.py          # field definitions, Meta, trivial row methods
  querysets.py       # OrderQuerySet (or in models.py for small apps)
  services.py        # write operations, transaction boundaries
  selectors.py       # read helpers that don't fit a queryset method
  serializers.py     # DRF (if used)
  views.py
  urls.py
  admin.py
  signals.py         # ONLY orthogonal concerns
  apps.py
  migrations/
  tests/
    test_services.py     # behavioral tests of write ops
    test_querysets.py    # tests of read primitives
    test_views.py        # thin HTTP-layer tests
```

For small apps, fold `querysets.py` into `models.py`. Don't fold `services.py` — keeping it separate is part of the discipline.

## Five-minute "convention" pitch for new hires

> *"Reads go on custom QuerySets. Writes go in `services.py`. Models hold fields plus tiny one-line helpers. Views parse input, call something, render output. If you're tempted to do anything fancier, talk to the team — we've probably already had that conversation."*

## Why this convention

- **Easy to teach.** Three layers, one rule each.
- **Maps to Django defaults.** Custom QuerySets and services are both first-class Django patterns; nothing exotic.
- **Doesn't lock you in.** You can graduate to a stricter Repository/hexagonal architecture later if you actually need it — the codebase will be ready (services already centralize writes).
- **Tested in the field.** This is roughly the [HackSoft styleguide](https://github.com/HackSoftware/Django-Styleguide) with some softening (we keep model methods for trivial row helpers; HackSoft pushes more into services).

## When to deviate

- **Prototypes** can keep everything on the model.
- **One-off scripts** can call the ORM directly; no need to invent a service.
- **Genuinely complex domains** may want a `domain/` package with dataclasses and a strict repository. Don't reach for it preemptively — earn the complexity.

## See also

- [[00-Does-Django-Have-a-DAL]]
- [[02-Custom-QuerySets-and-Managers]]
- [[03-Services-Layer]]
- [HackSoftware Django Styleguide](https://github.com/HackSoftware/Django-Styleguide)
- [Two Scoops of Django](https://www.feldroy.com/books/two-scoops-of-django-3-x)
