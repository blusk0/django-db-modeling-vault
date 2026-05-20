# Django Relational DB Modeling — Vault

> A reference vault for **standards and practices** when modeling relational data in Django. Targeted at a mixed/junior Django audience. Doubles as presentation source and as a long-lived team reference.

## How to use this vault

- Open the folder in **Obsidian** (`File → Open Vault → Open folder as vault`).
- Start with [[00-Map-of-Content]] for the full reading order.
- Notes are numbered for linear reading, but liberally cross-link — follow the `[[wikilinks]]`.
- Code targets **Django 5.x** and **Python 3.12+**.

## Five pillars (plus DB-first and worked examples)

1. **Foundations** — Normalization, keys, indexes, constraints. The RDBMS concepts that the ORM is hiding from you.
2. **Django ORM** — How Django maps classes to tables, and the idiomatic ways to ask questions of your data.
3. **Migrations** — How schema evolves. Where teams get burned.
4. **Data Access Layer** — How business logic, queries, and persistence are organized. Opinionated.
5. **Databases** — PostgreSQL as the recommended production backend, with caveats for SQL Server (which is *not* officially supported by Django core).
6. **DB-First** — Adopting an existing database with `inspectdb`, cleaning up the generated models, taking ownership.
7. **End-to-end examples** — Model-first (three models, a migration, CRUD) and DB-first cheatsheet. The "just show me the code" references.

## Conventions in this vault

- `> **Summary**` — one paragraph at the top of every note. Read this if nothing else.
- `## In Django` — Python/Django code.
- `## SQL Django generates` — the actual SQL emitted. Always inspect with `./manage.py sqlmigrate` or `QuerySet.query` when in doubt.
- `## When to use / when not to` — practical guidance.
- Mermaid diagrams render natively in Obsidian.

## Quick links

- [[01-Foundations/00-Why-Modeling-Matters|Why modeling matters]]
- [[02-Django-ORM/00-ORM-Overview|How Django's ORM works]]
- [[03-Migrations/03-Zero-Downtime-Patterns|Zero-downtime migrations]]
- [[05-Databases/01-PostgreSQL-Deep-Dive|PostgreSQL deep-dive]]
- [[05-Databases/03-SQL-Server-Caveats|SQL Server caveats]]
- [[06-DB-First/00-DB-First-Overview|DB-first — adopting an existing database]]
- [[07-End-to-End-Example/00-End-to-End-Example|End-to-end example — models, migration, CRUD]]
- [[07-End-to-End-Example/01-DB-First-Example|DB-first cheatsheet]]
