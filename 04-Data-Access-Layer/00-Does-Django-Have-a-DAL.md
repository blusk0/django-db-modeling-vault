---
tags: [dal, architecture]
---

# Does Django Even Have a Data Access Layer?

> **Summary** — No, not in the formal "DAO pattern" sense. Django's ORM *is* the data access layer — every `Model` and `QuerySet` is part of it. But the framework is silent on **where business logic lives**, and the community has developed several conventions. This section walks through them and then commits to [[05-Team-Recommendation|one]].

## The question every Django codebase eventually faces

> *"Where do I put the code that does the actual work?"*

`models.py`? `views.py`? A new `services.py`? A `repositories/` package?

Django itself shrugs. It gives you:

- **Models** — schema + minimal helpers (`save`, `delete`, `clean`).
- **Managers / QuerySets** — query construction.
- **Views** — HTTP handlers.
- **Forms / Serializers** — input validation.

Notably absent: any guidance about a "service layer," "domain layer," or "repository." For a small CRUD app, you don't need one. For anything non-trivial, the question becomes unavoidable.

## The four patterns in the wild

| Pattern | What it is | Good for | Bad for |
|---|---|---|---|
| **Fat models** | Business logic lives on `Model` methods | Tiny apps, prototypes | Anything with cross-model transactions, external side effects |
| **Custom QuerySets / Managers** | Reusable query logic encapsulated on the model | Read paths | Write logic that touches multiple models |
| **Services layer** | Plain functions/classes orchestrate writes | Non-trivial mutations, external integrations | Pure read flows (over-engineering) |
| **Repository pattern** | A class abstracts persistence behind a domain interface | Multi-backend or hexagonal-architecture projects | 95% of Django apps (you're re-implementing the ORM) |

These aren't mutually exclusive. A real codebase typically combines two or three.

## What lives in this section

- [[01-Fat-Models]] — the Django default, where it shines and where it breaks down.
- [[02-Custom-QuerySets-and-Managers]] — the idiomatic Django answer for queries.
- [[03-Services-Layer]] — the HackSoft approach for writes.
- [[04-Repository-Pattern]] — when (rarely) you actually need it.
- [[05-Team-Recommendation]] — **our convention**.

## See also

- [HackSoftware Django Styleguide](https://github.com/HackSoftware/Django-Styleguide) — the most widely cited services-layer reference.
- [Two Scoops of Django](https://www.feldroy.com/books/two-scoops-of-django-3-x) — community-standard book on Django conventions.
