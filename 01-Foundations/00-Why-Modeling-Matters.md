---
tags: [foundations, overview]
---

# Why Modeling Matters

> **Summary** — The ORM, or Object Relational Mapper, provides the means to ensure that database entities and application models are always in alignment. It also fits nicely with the Inversion of Control paradigm that dictates that the UI should drive the business logic should drive the data layer.

## What lives in this section

1. [[01-Normalization]] — How to structure tables so the same fact lives in exactly one place.
2. [[02-Primary-Keys]] — The identity of every row, and why the choice matters.
3. [[03-Foreign-Keys-and-Integrity]] — How relational databases prevent broken pointers between tables.
4. [[04-Indexes]] — Making queries fast (and writes a little slower) on purpose.
5. [[05-Constraints]] — Rules the DB enforces, no matter what the application code does.

## The two questions every model must answer

1. **What is true here?** Schema, constraints, foreign keys, and nullability — the things the database guarantees on your behalf. It's important to find the correct balance between data integrity and data agility.
2. **What is fast here?** Indexes, denormalization, query shape — the things you tune for performance.

If your model can't answer (1), you'll write defensive Python forever. If it can't answer (2), your app will work great until it doesn't.

## Three principles that recur throughout

- **Push invariants to the database**, not the application. This effectively means that rules about data integrity and logic should exist in the database whenever possible, so that as the potential number of callers grows the data can still be trusted.
- **Indexes should be deliberate** - Every index adds a performance cost to writes, however, one of the best ways to optimize reads is to align disk order with logical order.
- **Denormalize for speed only when needed.** Start normalized. Denormalize only when it is determined there isn't a better alternative to improve a performance plan.

## See also

- [[02-Django-ORM/00-ORM-Overview]] — how Django translates these concepts into Python.
- [[05-Databases/01-PostgreSQL-Deep-Dive]] — the database used by Django at HarperCollins.
