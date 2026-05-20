---
tags: [dal, services]
---

# Services Layer — Non-Trivial Writes Live Here

> **Summary** — A "service" is a plain function (sometimes a class) that orchestrates a business operation. It takes domain inputs, possibly hits the DB, possibly calls external systems, and returns domain outputs. Popularized in the Django world by the [HackSoftware Django Styleguide](https://github.com/HackSoftware/Django-Styleguide). Services own transaction boundaries and side effects; they keep models and views thin.

## The shape

```python
# orders/services.py
from decimal import Decimal
from django.db import transaction
from .models import Order, OrderLine
from inventory.services import reserve_stock
from payments.services import charge


@transaction.atomic
def place_order(
    *,
    customer,
    items: list[dict],          # [{"product": Product, "quantity": int}, ...]
    payment_method_id: str,
) -> Order:
    order = Order.objects.create(customer=customer, status="pending")

    for item in items:
        OrderLine.objects.create(
            order=order,
            product=item["product"],
            quantity=item["quantity"],
            unit_price=item["product"].unit_price,
        )

    reserve_stock(order=order)
    charge(
        amount=order.total(),
        payment_method_id=payment_method_id,
        idempotency_key=f"order-{order.pk}",
    )

    order.status = "paid"
    order.save(update_fields=["status"])

    transaction.on_commit(
        lambda: send_confirmation_email.delay(order.pk)
    )
    return order
```

What this gives you:

1. **One place to look** for "what does it mean to place an order?"
2. **Transaction boundary** is obvious — `@transaction.atomic` wraps the whole thing.
3. **`on_commit`** for side effects (email) that must only fire on success.
4. **Inputs are explicit** — keyword-only arguments make call sites self-documenting.

## Calling services from views

```python
# orders/views.py
from .services import place_order

def place_order_view(request):
    form = PlaceOrderForm(request.POST)
    if not form.is_valid():
        return render(...)
    order = place_order(
        customer=request.user.customer,
        items=form.cleaned_data["items"],
        payment_method_id=form.cleaned_data["payment_method_id"],
    )
    return redirect("order-detail", pk=order.pk)
```

The view's only jobs: parse input (form), call the service, render or redirect. No DB writes, no transactions, no business logic.

## Service rules (from HackSoft Styleguide, lightly adapted)

1. **Services are functions, not classes** (most of the time). A class is fine when you have a coherent collection of related operations or when you genuinely need state.
2. **Keyword-only arguments.** Forces call sites to be explicit; safer to evolve over time.
3. **Return domain objects** (models or dataclasses), not HTTP responses or rendered templates.
4. **Transaction boundaries belong here**, not in views or models.
5. **Don't return querysets from services** — those are the read layer's job (the queryset methods).
6. **One service per business operation.** Resist mega-services that take a `kind` argument.

## Selectors — read-side helpers when querysets aren't enough

HackSoft separates **selectors** (read functions) from **services** (write functions). For most read needs, a queryset method is enough. Reach for a selector when:

- The read requires Python-side logic across multiple querysets.
- The read joins data from non-DB sources (cache, external API).

```python
# orders/selectors.py
def get_dashboard_metrics(*, customer):
    return {
        "open_orders": Order.objects.active().for_customer(customer).count(),
        "lifetime_spend": Order.objects.for_customer(customer).aggregate(
            total=Sum("total")
        )["total"] or 0,
        "loyalty_tier": loyalty_client.get_tier(customer.external_id),
    }
```

If a selector grows complex enough to want internal state or composition, it's a service in disguise.

## Where services live

Per HackSoft and most large Django codebases:

```
orders/
  models.py
  managers.py     (or queries.py — your custom QuerySets)
  services.py     (write operations)
  selectors.py    (read operations that don't fit a queryset)
  views.py
  serializers.py  (if DRF)
  urls.py
  migrations/
```

Don't import `services` from `models` — that creates cycles and confuses the layering. Models stay thin; services orchestrate.

## Anti-patterns

- **Services calling services calling services.** Mostly fine, but watch for transaction nesting and over-coupling. If service A always calls B which always calls C, maybe it's one service.
- **Services that wrap a single `.save()`.** That's just procedural overhead. Use a model method or call `.save()` directly.
- **Returning Django `HttpResponse` from a service.** That ties the service to the HTTP layer.
- **`models.py` importing `services.py`.** Inverts the dependency. Services use models; models don't know services exist.

## See also

- [[01-Fat-Models]] — what services replace.
- [[02-Custom-QuerySets-and-Managers]] — what services *don't* replace (reads).
- [[05-Team-Recommendation]]
- [HackSoftware Django Styleguide](https://github.com/HackSoftware/Django-Styleguide)
