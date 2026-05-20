---
tags: [dal, repository]
---

# Repository Pattern — When (Rarely) It Helps

> **Summary** — The Repository pattern hides persistence behind a domain-level interface, so the rest of the code talks to `OrderRepository.find_overdue()` instead of `Order.objects.filter(...)`. In Django this is usually **redundant** — the ORM is already a repository — and trying to enforce it leads to anemic models and a lot of boilerplate. There are a few cases where it earns its keep. This note is honest about both.

## What the pattern is

```python
class OrderRepository:
    def get(self, order_id: int) -> Order: ...
    def list_overdue(self) -> list[Order]: ...
    def save(self, order: Order) -> None: ...
    def delete(self, order: Order) -> None: ...
```

Callers depend on `OrderRepository`, not on `Order.objects`. In strict implementations, the domain "Order" is a separate dataclass *unrelated* to the Django model — the repository translates between them.

## Why it's mostly wrong for Django

Django's `Manager`/`QuerySet` already abstracts:

- The actual SQL dialect (works across backends).
- Connection management.
- Lazy evaluation and caching.

Adding a `Repository` on top means:

1. **Reimplementing methods you already have.** `save()`, `delete()`, `filter()` are already on the model/manager.
2. **Losing chainability.** A `Repository` returns lists or single objects, not queryset chains. You give up `select_related`, `prefetch_related`, slice/limit composition.
3. **Anemic models.** If all logic lives in services and all persistence lives in repositories, the model is reduced to a row container.
4. **Coupling tests to the repository contract**, not the actual DB behavior — which is what the bugs come from.

For the vast majority of Django projects, **use custom QuerySets + services**. See [[02-Custom-QuerySets-and-Managers]] and [[03-Services-Layer]].

## Where it actually helps

### 1. Hexagonal architecture / domain-driven design

If you're committed to a strict separation between domain logic and infrastructure (think: "Cosmic Python" book), a repository is the bridge. The domain doesn't import Django at all; the repository is the translator.

```python
# domain/orders.py — no Django imports
@dataclass
class Order:
    id: OrderId
    customer_id: CustomerId
    status: OrderStatus
    lines: list[OrderLine]

# infrastructure/orders.py
class DjangoOrderRepository(OrderRepository):
    def get(self, order_id: OrderId) -> Order:
        row = OrderModel.objects.get(pk=order_id)
        return Order(id=row.pk, ..., lines=[...])

    def save(self, order: Order) -> None:
        OrderModel.objects.update_or_create(
            pk=order.id, defaults={...}
        )
```

This is real architecture if your business logic genuinely needs to be portable away from Django, runnable without the ORM, or testable purely in-memory. It is **a lot of code** for what most apps don't need.

### 2. Multiple storage backends behind one operation

```python
class OrderRepository:
    def __init__(self, db: DjangoOrderStore, cache: RedisOrderStore, search: ElasticOrderStore):
        ...

    def save(self, order: Order):
        self.db.save(order)
        self.cache.save(order)
        self.search.save(order)
```

If a "save" coherently means "write to three places," a repository centralizes the orchestration. Even here, **a service** typically does the job equally well.

### 3. Genuinely swappable storage

You're writing a library that may run against Django, SQLAlchemy, or DynamoDB. You provide adapters. The library code talks to a `Repository` interface.

This is rare in product engineering.

## What to call your indirection if you're going to add one

If you find yourself reaching for "Repository" because **services are getting large** and you want to share read primitives across them: that's a **selector** (see [[03-Services-Layer]]), not a repository.

If you find yourself reaching for "Repository" because **tests are slow** and you want an in-memory fake: build a fake that implements the same `QuerySet` API and inject it via the manager. Or use real database tests — they're more correct.

## Recommendation

Don't use the Repository pattern in a Django app unless you're committing to a domain-driven design with a real, durable reason. The default Django patterns ([[02-Custom-QuerySets-and-Managers]] + [[03-Services-Layer]]) handle 99% of cases with less code and more idiomatic Django.

## See also

- [[00-Does-Django-Have-a-DAL]]
- [[03-Services-Layer]]
- [[05-Team-Recommendation]]
