---
tags: [migrations, maintenance]
---

# Squashing & Cleanup

> **Summary** — Migration files accumulate. Hundreds is fine; thousands becomes painful (slow CI, slow new-env setup, hard to follow history). **Squashing** merges a sequence of migrations into a single replacement file. Do it occasionally, never reflexively. Never squash a migration you might still need to roll back.

## When to squash

- A new developer's first `migrate` takes more than a minute or two.
- CI spends measurable time replaying migrations on a fresh DB.
- You have hundreds of files for an app and `showmigrations` is unreadable.

When **not** to squash:

- You're mid-refactor and might still need to roll back recent changes.
- Some of the migrations are doing data backfills that haven't completed on every environment.
- You don't have backups.

## How squashing works

```bash
./manage.py squashmigrations orders 0001 0042
```

Produces `orders/migrations/0001_squashed_0042_<name>.py` whose `replaces = [...]` lists every migration it consolidates. Django treats it as equivalent: a fresh DB applying the squashed migration sees the same final schema as one that applied the originals in order.

For some time, **both** the originals and the squashed file should coexist:

1. Run `squashmigrations`.
2. Test thoroughly on a fresh DB (`migrate --run-syncdb` on a blank schema).
3. Deploy to every environment.
4. Wait long enough that no environment still has unapplied originals.
5. Delete the original files. Update `replaces` to a no-op or remove it.

If you delete the originals too soon, environments that hadn't migrated up to the squash point lose their ability to upgrade.

## Squashing data migrations

`RunPython` ops are usually **left as-is** in the squashed file. The squasher copies them verbatim. If a `RunPython` op is no longer relevant (e.g., a backfill that all environments have already run), you can manually delete it from the squashed file before committing.

Annotate aggressively:

```python
# Removed: 0007's backfill of legacy_status; all envs have run this.
# Kept: 0019's region default backfill; new test DBs still need it.
```

## Resetting migrations — the nuclear option

Sometimes the right answer is: throw away all migrations and start over with a single `0001_initial.py` that creates the current schema.

The procedure:

1. Confirm no environment will need to migrate forward through old migrations (production schema matches current models).
2. Delete every migration file in every app's `migrations/` folder.
3. `./manage.py makemigrations` — generates a fresh `0001_initial.py` per app.
4. On each environment (including prod), run `./manage.py migrate --fake-initial` — Django sees the table exists and marks the migration applied without running it.

**This is a one-way door.** No prior history, no rollback to "before" the reset. Coordinate carefully.

## Deleting old data migrations safely

Backfill migrations that have run everywhere can be replaced with:

```python
operations = [
    migrations.RunPython(migrations.RunPython.noop, migrations.RunPython.noop),
]
```

Keeps the migration entry in history (so the chain isn't broken) without re-running the work on fresh databases.

## See also

- [[00-How-Migrations-Work]]
- [[01-Workflow]]
- [[05-Common-Pitfalls]]
