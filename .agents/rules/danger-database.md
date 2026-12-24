---
trigger: glob
description: "Danger zone: destroying ledger data, purge, restore, VACUUM and Room migrations (CLAUDE.md 7)."
globs: "core/database/**, core/data/**, core/domain/**, **/*Purge*, **/*Bin*, **/*Deleted*"
---

# Danger zone: destroying ledger data, purge, restore, VACUUM and Room migrations

### Destroying ledger data
`PurgeDeletedEntriesUseCase` is the only thing in the app that removes a
committed `ledger_entry` row from the file, and the only irreversible operation
anywhere in it. `LedgerSingleWriterTest` guards **all four** doors into that
table — `approve`, `softDeleteEntry`, `restoreEntry`, `purgeDeletedEntries` (and
its per-row `purgeDeletedEntry`) — and a fifth would need the same guard on the
day it appears. Restoring is guarded too, for all that it destroys nothing: it
is a write that makes past totals change again.

- **Every one of those statements binds `:ledger`.** The bin shows both books
  at once (ADR-0015), so it is the one screen where a write can be issued
  against the wrong ledger — and with the predicate in place that affects no
  rows and returns `EntryNotFound` rather than quietly hitting something else.
- **A purge takes the entries' receipts everywhere** (BUG90): the files on the
  phone, and the sealed copies in the backup folder, read by id **before** the
  delete and removed only if the statement destroyed something. Drive's copies
  follow on its next pass (ADR-0035 §4). A folder that cannot be reached never
  stops the purge.
- **The per-row purge also binds `deleted_at IS NOT NULL`.** Without it, that
  statement would destroy any entry by id, live or not. The bin only ever shows
  binned rows, so nothing in the UI would have caught the difference.

- **Never make the purge reachable without a `Warning` confirmation** that names
  the count. It is one tap from a Settings row and cannot be undone.
- **Never offer to back up first as though the app could.** Backups are
  phrase-derived (ADR-0011) and the app never holds the phrase; the dialog tells
  the user to export, it does not pretend to do it for them.
- **`VACUUM` runs outside a transaction, after a WAL checkpoint.** SQLite
  refuses it inside one, and an uncheckpointed WAL means rewriting a file that
  does not yet contain the deletes. It rewrites the whole encrypted database, so
  a mistake here does not fail loudly — it surfaces as an unreadable vault on
  the user's next launch. `PurgeDeletedEntriesTest` opens and reads the vault
  afterwards for exactly that reason.

### `:core:database` migrations
- A pre-migration snapshot is written and verified before any migration runs (`PreMigrationGuard`). Don't remove this. It is a **copy of the encrypted database file, not a `.lfbk`** — ADR-0019: a `.lfbk` is phrase-derived and the app never holds the phrase at launch, so the `.lfbk` form this line used to claim was never implementable. Don't "fix" it back.
- **The snapshot is not a backup and must never be presented as one.** It is not portable, it dies with the device, and it is deleted on the first clean launch after the migration. The same rule as the purge dialog: the app tells the user to export, it does not pretend it can back up for them.
- Migrations use `CREATE new / INSERT SELECT / DROP old / RENAME`, not `ALTER` chains — `ALTER` chains can half-apply and leave a corrupt schema.
- `PRAGMA foreign_key_check` after every migration; a violation aborts and rolls back.
