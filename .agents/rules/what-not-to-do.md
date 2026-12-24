---
trigger: model_decision
description: "Table of banned patterns and their replacements (CLAUDE.md 9). Read before writing or reviewing code."
---

## 9. What NOT To Do

| ❌ | ✅ |
|---|---|
| `fallbackToDestructiveMigration()` | explicit `Migration` + test |
| `Float`/`Double` for money | `Money(minor: Long)` |
| Auto-inserting parsed SMS into the ledger | `pending_transaction` + user approval |
| A "Total balance" that nets credits against debits | two separate totals, always |
| `android.widget.Toast` | `LfFeedback`, the one snackbar |
| MPAndroidChart / any View-based chart | Compose-native charts |
| Any charting dependency at all | hand-rolled `Lf*` Canvas (ADR-0005) |
| Handing a chart the whole 5Y series | pre-binned to pixel width; zoom re-queries |
| A unit price or item name in `daily_rollup` | item-observation view (P4) |
| `SUM(sum_minor)` without binding `ledger` | a literal `'DEBIT'`/`'CREDIT'` or `:ledger` |
| A donut bigger than the list beside it | the graphic orients; the list is the content |
| Apache POI for XLSX | lightweight writer (see ADR-0004) |
| `allowBackup="true"` | `false` + own `.lfbk` backup |
| Storing anything in `cacheDir` | `filesDir` |
| Hardcoded versions in `build.gradle.kts` | `libs.versions.toml` |
| Dynamic versions (`1.2.+`) | pinned versions |
| `adb uninstall` during dev | `installDebug` (install-over-install) |
| Feature module depending on another feature | shared code → `:core:*` |
| Hardcoded colours/dp/sp | `LfTheme` tokens |
| A card per row in a list | one panel with hairlines (`LfPanel` / `lfGroupSlice`) |
| An error or a budget in a money colour | `status.danger` / `action.primary` |
| `!!` | `requireNotNull` with a message |
| Business logic in a Composable | ViewModel + use case |
| A `Row` of 3 action buttons in a card | `LfActionRow`; labels never wrap (BUG9) |
| Silently dropping an unparsed bank SMS | `PENDING` with `confidence = 0` |
| Wiping the DB when decryption fails | Recovery screen |
| Fetching an FX rate for an entry, or offering a fetched one on the form | user-entered `fx_rate_micro`, or require base amount at review (ADR-0036) |
| Summing mixed currencies in analytics | `amount_minor` is always base currency — there is nothing to mix |
| Encrypting `.lfbk` with any user-chosen secret | phrase-derived key only |
| `if (source == SMS)` outside an adapter | source-agnostic pipeline |
| A network call outside `:core:drive` / `:core:rates` | raise an ADR (Law 6, ADR-0034, ADR-0036) |
| Reading a notification before the allowlist check | filter first, then touch the body |
| Shipping only `smsFull` | both flavours build and test on every PR |
