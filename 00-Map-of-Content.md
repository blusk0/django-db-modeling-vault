---
tags: [moc, index]
---

# Map of Content

> **Summary** — The full vault index. Read top-to-bottom for a guided tour, or jump in by topic.

## 1. Foundations — the RDBMS concepts the ORM hides
- [[01-Foundations/00-Why-Modeling-Matters|0. Why modeling matters]]
- [[01-Foundations/01-Normalization|1. Normalization (1NF → 3NF, and when to denormalize)]]
- [[01-Foundations/02-Primary-Keys|2. Primary keys (BigAutoField vs UUID vs composite)]]
- [[01-Foundations/03-Foreign-Keys-and-Integrity|3. Foreign keys & referential integrity]]
- [[01-Foundations/04-Indexes|4. Indexes — purpose, cost, best practices]]
- [[01-Foundations/05-Constraints|5. Constraints (CHECK, UNIQUE, NOT NULL)]]

## 2. Django ORM — the idiomatic way to model and query
- [[02-Django-ORM/00-ORM-Overview|0. How Django's ORM works]]
- [[02-Django-ORM/01-Fields-and-Types|1. Field types and their SQL equivalents]]
- [[02-Django-ORM/02-Relationships|2. Relationships (FK, OneToOne, M2M)]]
- [[02-Django-ORM/03-Meta-Options|3. Model `Meta` options]]
- [[02-Django-ORM/04-Managers-and-QuerySets|4. Custom Managers and QuerySets]]
- [[02-Django-ORM/05-Query-Performance|5. Query performance & the N+1 problem]]
- [[02-Django-ORM/06-Transactions|6. Transactions & isolation]]

## 3. Migrations — schema evolution
- [[03-Migrations/00-How-Migrations-Work|0. How migrations actually work]]
- [[03-Migrations/01-Workflow|1. The day-to-day workflow]]
- [[03-Migrations/02-Data-Migrations|2. Data migrations (`RunPython`, `RunSQL`)]]
- [[03-Migrations/03-Zero-Downtime-Patterns|3. Zero-downtime patterns]]
- [[03-Migrations/04-Squashing-and-Cleanup|4. Squashing & cleanup]]
- [[03-Migrations/05-Common-Pitfalls|5. Common pitfalls]]

## 4. Data Access Layer — where business logic lives
- [[04-Data-Access-Layer/00-Does-Django-Have-a-DAL|0. Does Django even have a DAL?]]
- [[04-Data-Access-Layer/01-Fat-Models|1. Fat models — the default]]
- [[04-Data-Access-Layer/02-Custom-QuerySets-and-Managers|2. Custom QuerySets & Managers — the idiomatic answer]]
- [[04-Data-Access-Layer/03-Services-Layer|3. Services layer — the HackSoft approach]]
- [[04-Data-Access-Layer/04-Repository-Pattern|4. Repository pattern — when (rarely) it helps]]
- [[04-Data-Access-Layer/05-Team-Recommendation|5. **Our team's convention** (opinionated)]]

## 5. Databases — picking and using a backend
- [[05-Databases/00-Officially-Supported-Backends|0. Officially-supported backends]]
- [[05-Databases/01-PostgreSQL-Deep-Dive|1. PostgreSQL deep-dive]]
- [[05-Databases/02-PostgreSQL-Django-Specific|2. `django.contrib.postgres` — Postgres-only features]]
- [[05-Databases/03-SQL-Server-Caveats|3. SQL Server caveats]]
- [[05-Databases/04-Choosing-a-Backend|4. Choosing a backend]]

## 6. End-to-end example — the "just show me the code" page
- [[06-End-to-End-Example/00-End-to-End-Example|0. Three models, a migration, and CRUD]]

## Presentation reading order

For a 30-45 minute talk, walk:

1. README → MOC (1 min context)
2. Foundations 1 → 4 (10 min — concepts)
3. ORM 0 → 5 (10 min — Django mechanics)
4. Migrations 0, 3, 5 (8 min — workflow + landmines)
5. DAL 0 + 5 (5 min — the question and our answer)
6. Databases 1 + 3 (5 min — Postgres love + SQL Server warnings)
7. End-to-end example (5 min — closing demo / takeaway page)
