---
tags: [db-first, schema, example]
---

# The Legacy Schema

> **Summary** — Concrete example database used across the rest of section 6. A publishing catalog that's been alive long enough to accumulate the patterns every adopted schema has: column-name prefixes, a non-integer primary key, real referential constraints, a view, and inconsistent naming. Read this once; subsequent pages cite it without restating it.

## The DDL

```sql
-- Reference table — string primary key, lookup-style data
CREATE TABLE publishers (
    publisher_id   SERIAL        PRIMARY KEY,
    publisher_nm   VARCHAR(200)  NOT NULL UNIQUE,        -- column-prefix anti-pattern
    created_at     TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE formats (
    format_code    CHAR(2)       PRIMARY KEY,            -- string PK, not an int
    format_name    VARCHAR(50)   NOT NULL UNIQUE         -- 'Hardcover', 'Paperback', …
);

CREATE TABLE books (
    book_id        SERIAL        PRIMARY KEY,
    book_title     VARCHAR(300)  NOT NULL,
    publisher_id   INT           NOT NULL
        REFERENCES publishers(publisher_id) ON DELETE RESTRICT,
    published_on   DATE          NOT NULL
);

CREATE INDEX ix_books_publisher_published
    ON books (publisher_id, published_on DESC);

CREATE TABLE book_editions (
    edition_id     SERIAL        PRIMARY KEY,
    book_id        INT           NOT NULL
        REFERENCES books(book_id)        ON DELETE CASCADE,
    format_code    CHAR(2)       NOT NULL
        REFERENCES formats(format_code)  ON DELETE RESTRICT,
    isbn           VARCHAR(17)   NOT NULL UNIQUE,
    list_price     NUMERIC(8,2)  NOT NULL,
    CONSTRAINT uq_book_format UNIQUE (book_id, format_code)
);

CREATE VIEW recent_books AS
SELECT b.book_id,
       b.book_title,
       p.publisher_nm,
       b.published_on
FROM   books      b
JOIN   publishers p ON p.publisher_id = b.publisher_id
WHERE  b.published_on >= CURRENT_DATE - INTERVAL '5 years';
```

## The shape of the data

```mermaid
erDiagram
    PUBLISHERS    ||--o{ BOOKS         : publishes
    BOOKS         ||--o{ BOOK_EDITIONS : "released as"
    FORMATS       ||--o{ BOOK_EDITIONS : "issued in"
    RECENT_BOOKS  }o--|| BOOKS         : "view over"
```

One imprint to many books, one book to many editions, one format to many editions. `recent_books` is a denormalized view over `books` joined to `publishers` — common in operational databases that want to insulate report queries from the underlying join.

## Anti-patterns to notice

Every one of these will trip `inspectdb`. Cataloguing them up front makes the cleanup page easier to follow.

| Pattern in the DDL                                   | What it implies for Django modeling                                                       |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `publisher_nm`, `book_title`, `format_code`          | Idiomatic Django field names are `name`, `title`, `code`. Use `db_column=` to keep the DB column name while presenting the idiomatic attribute name in Python. |
| `formats.format_code CHAR(2) PRIMARY KEY`            | FKs to this table need `to_field="code"` because Django's default is to FK against the integer surrogate PK. |
| `ON DELETE RESTRICT` / `ON DELETE CASCADE`           | `inspectdb` emits `models.DO_NOTHING` for every FK regardless of the real `ON DELETE`. Restore the real semantics by hand. |
| `CREATE INDEX ix_books_publisher_published`          | `inspectdb` does emit `db_index=True` on single-column indexes but **not** composite ones. Declare composite indexes explicitly in `Meta.indexes`. |
| `CONSTRAINT uq_book_format UNIQUE (...)`             | Comes through as the legacy `unique_together` form. Modernize to `Meta.constraints = [UniqueConstraint(...)]`. |
| `CREATE VIEW recent_books`                           | Won't appear in `inspectdb` output without `--include-views`. Has no primary key — Django will guess. |
| `snake_case_plural` table names                      | Auto-CamelCase produces `Books`, `Publishers`, `BookEditions`. Rename the *model* to singular, keep `db_table` pointing at the legacy plural. |

## Sanity-check the schema before you start

Before running `inspectdb`, get a read on what's actually in the database — never trust the documentation you were handed.

```sql
-- PostgreSQL: list user tables and views
SELECT table_schema, table_name, table_type
FROM   information_schema.tables
WHERE  table_schema NOT IN ('pg_catalog', 'information_schema')
ORDER  BY table_schema, table_name;

-- List foreign keys and their ON DELETE actions — inspectdb won't capture these
SELECT tc.table_name,
       kcu.column_name,
       ccu.table_name  AS references_table,
       ccu.column_name AS references_column,
       rc.delete_rule
FROM   information_schema.table_constraints tc
JOIN   information_schema.key_column_usage  kcu USING (constraint_schema, constraint_name)
JOIN   information_schema.referential_constraints rc USING (constraint_schema, constraint_name)
JOIN   information_schema.constraint_column_usage ccu USING (constraint_schema, constraint_name)
WHERE  tc.constraint_type = 'FOREIGN KEY';
```

Capture the output of that second query — you'll need it for the cleanup pass, because `inspectdb` throws away `delete_rule` and `inspectdb` can't tell you what *should* be there, only what is.

## See also

- [[02-inspectdb-Workflow|Next — running inspectdb against this schema]]
- [[../01-Foundations/03-Foreign-Keys-and-Integrity|Foundations — what ON DELETE actually means]]
- [[../01-Foundations/04-Indexes|Foundations — indexes]]
