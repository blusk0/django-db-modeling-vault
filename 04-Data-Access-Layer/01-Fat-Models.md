---
tags: [dal, fat-models]
---

# Fat Models — The Default

> **Summary** — "Fat models" means putting business logic as methods on the `Model` class. It's Django's out-of-the-box assumption and the right starting point. It scales until your `save()` overrides are several screens long, signals are firing other models' `save()`s, and you can't tell what triggered what. Then you graduate to [[03-Services-Layer|services]].

## The pattern

```python
class Order(models.Model):
    customer = models.ForeignKey("Customer", on_delete=models.PROTECT)
    status = models.CharField(max_length=20, default="pending")
    total = models.DecimalField(max_digits=10, decimal_places=2, default=0)

    def recalculate_total(self):
        self.total = self.lines.aggregate(
            t=Sum(F("quantity") * F("unit_price"))
        )["t"] or 0

    def can_cancel(self) -> bool:
        return self.status in ("pending", "paid")

    def cancel(self, *, reason: str):
        if not self.can_cancel():
            raise OrderCannotBeCancelled(self.status)
        self.status = "cancelled"
        self.save(update_fields=["status"])
        CancellationLog.objects.create(order=self, reason=reason)
```

Call sites stay readable:

```python
order.cancel(reason="customer request")
if order.can_cancel(): ...
```

## What fat models do well

- **Discoverability.** Everything about `Order` is in one class. Cmd-click from a model field lands you on the method.
- **Self-documenting.** Methods describe domain operations: `order.cancel(...)`, `order.mark_shipped(...)`.
- **Low ceremony.** No additional layer to invent or name.

## Where fat models start to hurt

The signals are pretty consistent:

1. **`save()` becomes a coordinator.** It dispatches to other methods, fires conditional logic, talks to external services.

   ```python
   def save(self, *args, **kwargs):
       is_new = self.pk is None
       super().save(*args, **kwargs)
       if is_new:
           send_welcome_email(self)
           subscribe_to_default_lists(self)
           charge_signup_fee(self)
   ```

   You now can't write a test without faking the email service, the list service, and the payments service.

2. **Cross-model logic is awkward.** When `Order.cancel()` needs to also refund a payment and notify a warehouse and update inventory, those side effects don't really belong on `Order`.

3. **Signals proliferate.** What `post_save` does becomes opaque. Junior devs (the audience you're presenting to!) struggle to trace "why did this happen?" through a chain of signal receivers.

4. **Testing requires the ORM.** Every test creates rows. Pure-logic tests are difficult.

## The signals trap

`post_save` and friends are seductive. Use them for **read-side denormalization or invalidation** (cache busts, search reindexing). Avoid them for business logic — the implicit nature ("things just happen") becomes a maintenance burden.

```python
# OK — orthogonal infrastructure concern
@receiver(post_save, sender=Order)
def invalidate_order_cache(sender, instance, **kwargs):
    cache.delete(f"order:{instance.pk}")

# AVOID — business logic hiding in a signal
@receiver(post_save, sender=Order)
def maybe_charge_customer(sender, instance, created, **kwargs):
    if created and instance.total > 0:
        ChargeService.charge(instance)
```

## When fat models are the right call

- Small apps, prototypes, side projects.
- Single-developer codebases where you keep the whole graph in your head.
- Models whose operations don't cross other models or external services.

For everything else, complement fat models with [[02-Custom-QuerySets-and-Managers|custom QuerySets]] (for reads) and [[03-Services-Layer|services]] (for non-trivial writes).

## See also

- [[00-Does-Django-Have-a-DAL]]
- [[02-Custom-QuerySets-and-Managers]]
- [[03-Services-Layer]]
- [[05-Team-Recommendation]]
