---
tags: [orm, meta]
---

# Model `Meta` Options

> **Summary** — `class Meta` is where you put per-model schema instructions that aren't fields: table name, ordering, indexes, constraints, abstract/proxy flags, app label. The five you'll touch most: `db_table`, `ordering`, `indexes`, `constraints`, and `unique_together` (deprecated — use `UniqueConstraint`).

## The reference (high-yield subset)

```python
class Order(models.Model):
    customer = models.ForeignKey("Customer", on_delete=models.PROTECT)
    placed_at = models.DateTimeField()
    status = models.CharField(max_length=20)
    total = models.DecimalField(max_digits=10, decimal_places=2)

    class Meta:
        db_table = "orders"                 # override default app_modelname
        ordering = ["-placed_at"]           # default ORDER BY for queries
        verbose_name = "order"
        verbose_name_plural = "orders"
        indexes = [
            models.Index(fields=["status", "-placed_at"], name="order_status_placed_idx"),
        ]
        constraints = [
            models.UniqueConstraint(
                fields=["customer", "placed_at"],
                name="uniq_customer_placed_at",
            ),
            models.CheckConstraint(
                condition=models.Q(total__gte=0),
                name="order_total_nonneg",
            ),
        ]
        permissions = [("can_refund_order", "Can refund order")]
        get_latest_by = "placed_at"
        default_related_name = "orders"
```

## The ones to know

### `db_table`

Defaults to `<app_label>_<modelname_lower>`. Override when:

- You're modeling an existing schema that uses different names.
- You want shorter / cross-app-stable names (`orders` rather than `sales_order`).

**Caveat:** changing `db_table` later forces a rename migration. Decide early.

### `ordering`

The default `ORDER BY` applied to **all** queries on this model unless overridden:

```python
class Meta:
    ordering = ["-placed_at"]
```

**Use sparingly.** It silently appends `ORDER BY` to every query, which:

- Forces a sort even when you don't need one.
- Makes pagination non-deterministic if the ordering field isn't unique.

Prefer **explicit `.order_by()` at the query site** for anything performance-sensitive.

### `indexes`

The right place for multi-column, partial, expression, or specialized indexes. See [[../01-Foundations/04-Indexes]] for examples.

### `constraints`

The right place for `UniqueConstraint`, `CheckConstraint`, and (in 5.1+) `ExclusionConstraint` (Postgres). See [[../01-Foundations/05-Constraints]].

### `abstract = True` — base classes

```python
class TimestampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True  # no table created; subclasses get these fields

class Order(TimestampedModel):
    ...  # has created_at, updated_at automatically
```

Use abstract base classes to share fields/methods. No table is created for the abstract model.

### `proxy = True` — different Python, same table

```python
class ActiveOrder(Order):
    class Meta:
        proxy = True

    objects = ActiveOrderManager()  # only returns active rows

    def cancel(self):
        ...
```

Use proxy models to attach different managers or methods to the same underlying table. No migration needed.

### `default_related_name`

Sets the default `related_name` for all FK/M2M fields on the model:

```python
class Meta:
    default_related_name = "orders"
```

So `customer.orders` works without per-field `related_name=` (still nice to be explicit on each FK).

### `app_label`

Almost never needed — Django infers it from the app the model lives in. Override only for advanced setups (split apps, replaced models).

## Deprecated and what to use instead

| Deprecated | Replace with |
|---|---|
| `unique_together` | `Meta.constraints = [UniqueConstraint(...)]` |
| `index_together` | `Meta.indexes = [Index(...)]` |

These deprecated options still work in Django 5.x but warn. Modernize as you touch models.

## See also

- [[../01-Foundations/04-Indexes]]
- [[../01-Foundations/05-Constraints]]
- [[04-Managers-and-QuerySets]] — `objects =` is set on the model, not in `Meta`.
