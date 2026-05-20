---
tags: [orm, transactions, atomicity]
---

# Transactions & Isolation

> **Summary** — Django runs in **autocommit mode** by default: every statement is its own transaction. Wrap related writes in `transaction.atomic()` to make them succeed-or-fail together. Use `select_for_update()` to take row locks. Understand that **integrity errors inside an atomic block poison the transaction** — you cannot do more writes until you exit the block.

## Why transactions matter

Two writes that should be one logical operation:

```python
# BAD — partial state possible
account_from.balance -= 100
account_from.save()
account_to.balance += 100
account_to.save()
```

If the second `save()` fails, the first one already committed. Money disappears.

```python
# GOOD — both succeed or both roll back
from django.db import transaction

with transaction.atomic():
    account_from.balance -= 100
    account_from.save()
    account_to.balance += 100
    account_to.save()
```

## `transaction.atomic()` — the one tool you need 90% of the time

Three ways to use it:

```python
# 1. As a context manager
with transaction.atomic():
    ...

# 2. As a decorator
@transaction.atomic
def transfer_funds(...):
    ...

# 3. Nested — uses savepoints under the hood
with transaction.atomic():
    do_thing_one()
    try:
        with transaction.atomic():
            do_thing_two()
    except SomeError:
        # thing_two rolled back via savepoint; thing_one still in flight
        log_and_continue()
    do_thing_three()
```

Nested `atomic()` blocks create **savepoints** — partial rollback is possible without losing the outer transaction.

## The "transaction is broken" trap

This is the single most common Django transactions footgun:

```python
with transaction.atomic():
    try:
        Order.objects.create(...)  # IntegrityError, e.g. duplicate
    except IntegrityError:
        # The transaction is now in a broken state.
        Order.objects.filter(...).first()  # raises TransactionManagementError!
```

Once an `IntegrityError` (or any DB error) fires inside an `atomic()` block, **no further queries** can run in that transaction. You either:

1. Let the exception propagate to the end of the `atomic()` block (which rolls everything back), or
2. Wrap the risky operation in a **nested** `atomic()` block:

```python
with transaction.atomic():
    try:
        with transaction.atomic():
            Order.objects.create(...)  # may raise
    except IntegrityError:
        # Nested savepoint rolled back; outer transaction still healthy.
        pass
    Order.objects.filter(...).first()  # works
```

## Row locking — `select_for_update`

When two requests might modify the same row concurrently:

```python
with transaction.atomic():
    account = Account.objects.select_for_update().get(pk=user_id)
    account.balance -= 100
    account.save()
```

The row is locked from `SELECT ... FOR UPDATE` until the transaction commits. Other transactions doing the same will **wait**.

**Postgres-specific options:**

```python
.select_for_update(nowait=True)           # raise immediately if locked
.select_for_update(skip_locked=True)      # skip locked rows (queue consumer pattern)
.select_for_update(of=("self",))          # only lock the listed tables
```

**Must be inside `atomic()`** or Django raises `TransactionManagementError`.

## Atomic writes without explicit locking — `update`

For single-row counters, `update()` with `F()` is lock-free at the application level (the DB serializes it):

```python
Product.objects.filter(pk=1).update(stock=F("stock") - 1)
```

The DB acquires a row lock for the duration of the `UPDATE` itself — no Python-side coordination needed.

## Isolation levels

Postgres defaults to **READ COMMITTED**. Django doesn't change it. You can configure it per-database:

```python
# settings.py
DATABASES = {
    "default": {
        ...
        "OPTIONS": {
            "isolation_level": psycopg.IsolationLevel.REPEATABLE_READ,
        },
    }
}
```

| Level | Sees | Allows |
|---|---|---|
| `READ UNCOMMITTED` | Uncommitted writes | (Not actually different from READ COMMITTED in Postgres) |
| `READ COMMITTED` (default) | Only committed writes | Non-repeatable reads |
| `REPEATABLE READ` | Snapshot at txn start | Reports needing consistent reads |
| `SERIALIZABLE` | Strict serial order | Highest cost; serialization failures need retry logic |

Switch only with reason. For most apps, READ COMMITTED + explicit `select_for_update()` is the right combination.

## `on_commit` — run code after the transaction succeeds

Avoid sending emails / firing background jobs from inside a transaction that might roll back:

```python
def place_order(...):
    with transaction.atomic():
        order = Order.objects.create(...)
        transaction.on_commit(lambda: send_confirmation_email.delay(order.pk))
```

The lambda runs only after the outer transaction commits. If anything rolls back, the email never sends.

## See also

- [[../01-Foundations/05-Constraints]]
- [[05-Query-Performance]]
- [[../04-Data-Access-Layer/03-Services-Layer]] — services are typically wrapped in `atomic()`.
