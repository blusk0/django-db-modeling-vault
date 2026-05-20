---
tags: [db-first, inspectdb, overview, moc]
---

# DB-First — Adopting an Existing Database

> **Summary** — The whole-section index for working *backwards* from an existing database into Django models. Model-first is the default for greenfield work; **DB-first** is what you reach for when the schema already exists and Django is joining the party. This page frames the decision and the lifecycle; the rest of section 6 walks the workflow end-to-end on a single worked example.

## When to choose DB-first

| Scenario                                                                                       | Model-first | DB-first |
| ---------------------------------------------------------------------------------------------- | :---------: | :------: |
| Brand-new Django project, no other system touches the DB                                       |      ✅      |          |
| Porting an existing app to Django; existing schema cannot be migrated yet                      |             |     ✅    |
| Sharing a DB with non-Django producers (ETL, vendor product, another microservice)            |             |     ✅    |
| Exposing read-only reporting tables or SQL views                                                |             |     ✅    |
| Greenfield models that *also* need to integrate with a few legacy tables                       |  mostly ✅   |  partial |
| Want Django to own future schema changes                                                       |      ✅      |  after  |

The summary: **default to model-first**. DB-first is a bootstrap, not an architecture. The point of running `inspectdb` is to get to a place where Django's ORM and migration system can take over — not to maintain a hand-edited "shadow" model layer forever.

## The lifecycle

```mermaid
flowchart LR
    A[Legacy DB exists] --> B[Wire up settings.DATABASES]
    B --> C[Run inspectdb to scratch file]
    C --> D[Hand-edit models]
    D --> E{Who owns the schema?}
    E -->|Django takes over| F[managed=True + fake-initial migration]
    E -->|Another system owns it| G[Keep managed=False indefinitely]
    F --> H[Regular migration workflow]
    G --> I[Re-run inspectdb when upstream drifts]
```

The two terminal states are **take ownership** (the default, and the one this section assumes unless noted) and **stay unmanaged** (the right answer when another system genuinely owns the schema). Both are covered.

## The example we'll trace through

A single fictional publishing database threads through every page in this section, chosen to surface every pattern `inspectdb` mis-handles:

- column-prefix anti-pattern (`publisher_nm`, `book_title`)
- a non-integer primary key (`formats.format_code CHAR(2)`)
- `ON DELETE RESTRICT` and `ON DELETE CASCADE` constraints `inspectdb` will erase
- a SQL view (`recent_books`) that needs special flags to surface
- snake-cased plural table names that auto-camelcase to ugly model names

The full DDL lives on [[01-The-Legacy-Schema]] and is referenced by every page after it.

## Section roadmap

- [[01-The-Legacy-Schema|1. The legacy schema]] — the example DDL, ER diagram, and the anti-patterns to notice before we touch Django.
- [[02-inspectdb-Workflow|2. The `inspectdb` workflow]] — the command, its flags, what it can and can't do.
- [[03-Cleaning-Up-Generated-Models|3. Cleaning up generated models]] — the hand-editing playbook, before/after across every model.
- [[04-Taking-Ownership|4. Taking ownership]] — flipping `managed = True`, faking the initial migration, validating the result.
- [[05-Multi-Database-and-Routers|5. Multiple databases and routers]] — when the legacy DB lives alongside a Django-owned DB.
- [[06-Testing-Adopted-Schemas|6. Testing adopted schemas]] — the testing problem `managed = False` creates and how to solve it.
- [[07-Caveats-and-Sharp-Edges|7. Caveats and sharp edges]] — the grab-bag of footguns `inspectdb` plants in the output.

For a brief, copy-pasteable cheatsheet version, see [[../07-End-to-End-Example/01-DB-First-Example|the E2E cheatsheet]].

## See also

- [[../07-End-to-End-Example/00-End-to-End-Example|Model-first end-to-end example]] — the inverse direction in the same domain.
- [[../03-Migrations/00-How-Migrations-Work|How migrations work]] — pre-reading for the take-ownership step.
- [[../02-Django-ORM/02-Relationships|Relationships]] — `db_column`, `to_field`, `related_name` all show up in cleanup.
- [Django docs — Integrating with a legacy database](https://docs.djangoproject.com/en/stable/howto/legacy-databases/) — the official walkthrough.
