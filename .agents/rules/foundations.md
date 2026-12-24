---
trigger: model_decision
description: "Locked decisions, the Seven Laws, repository layout and module dependency rules (CLAUDE.md 0-3). Read before changing architecture, modules, dependencies, permissions, or anything a Law covers."
---

# Foundations — LedgerFlow

Sections 0-3 of the long-form manual (`AGENTS.md` maps every section to its file). `SPEC.md` is the source of truth for *what* to build; `AGENTS.md` and `.agents/rules/` are the source of truth for *how*.

---

## 0. Locked Decisions

These are settled. Do not relitigate them, do not "helpfully" suggest alternatives mid-task. Changing any of them requires a superseding ADR.

| | Decision |
|---|---|
| **Stack** | Native Kotlin + Jetpack Compose. Not Flutter. Not XML Views. |
| **Currency** | One base currency per install (default INR), chosen at onboarding. `amount_minor` is **always** base currency. Foreign spend stores `original_amount_minor` + `original_currency` + `fx_rate_micro`, all user-entered. **No FX lookup for an entry and no conversion engine** — an entry's rate is user-entered, never fetched. The one fetched rate is the Utilities converter's: public ECB reference rates, on a tap, labelled indicative, and never written into an entry (ADR-0036). (The app declares `INTERNET` from P4; see Law 6.) |
| **Recovery** | 24-word BIP-39 phrase is mandatory and primary. It wraps the DEK *and* encrypts `.lfbk` backups. The optional passphrase wrap (KEK-C) is **dropped** — ADR-0011. Two factors: Keystore and phrase. Do not reintroduce a user-chosen secret anywhere on the key path; it would silently downgrade the scheme to whatever the user typed. |
| **Ingest** | SMS **and** notification listening are co-equal first-class sources, both shipped in P2, sharing one rule engine and one dedupe layer. Notification ingest is in **both** product flavours; SMS is `smsFull` only. |

Everything downstream of a capture adapter is **source-agnostic**. If you find yourself writing `if (source == SMS)` outside `:feature:ingest`'s adapter package, you've broken the abstraction.

---

## 1. What LedgerFlow Is

An Android-only, offline-first, encrypted personal expense tracker. Four ingest sources — **live SMS**, **bank/UPI notifications**, **receipt OCR**, **manual entry** — all of which land in an approval Inbox. **Nothing reaches the ledger without an explicit user tap.** Debits and credits are two isolated ledgers that never interact.

Dev environment: **Windows 11 + Android Studio**, testing on a physical device (Android 17 / API 37).

---

## 2. The Seven Laws (violating any of these is a build failure, not a code-review comment)

1. **No auto-commit.** Only `ApproveTransactionUseCase` may insert into `ledger_entry`. Parsers, workers, and receivers write to `pending_transaction` only.
2. **Ledgers never mix.** Every query touching `ledger_entry` must filter on `ledger`. No SUM, JOIN, or UI element may combine DEBIT and CREDIT into one figure.
3. **Money is `Long` minor units.** No `Float` or `Double` for a monetary amount, and no currency arithmetic outside `Money`. Ever. The ban is on *money*, not on floating point generally — parser `confidence`, Jaro-Winkler scores and σ/μ ratios are legitimately real-valued, and the CI check is correspondingly scoped to money-shaped identifiers in `core/model` (`amount`, `price`, `total`, `balance`).
4. **No destructive migrations.** `fallbackToDestructiveMigration()` is banned. Every schema change ships an explicit `Migration` + a `MigrationTest` + an updated committed schema JSON.
5. **Persistent data lives in `filesDir`/`databases/`.** Never `cacheDir`, never external storage. `cacheDir` is for decoded-image scratch only.
6. **Nothing this app computes touches a network.** All parsing, OCR, analytics and encryption are on-device. No user data leaves the phone **except files already encrypted on it, copied to the user's own Google Drive when they turn that on** (ADR-0034, owner 2026-11-07): the sealed `.lfbk` and receipt sidecars, byte for byte, with the `drive.file` scope only. The one other request is for **a public exchange-rate table, when the user asks for it in the converter, and it carries nothing about them** (ADR-0036, owner 2026-11-09). **Every network call lives in `:core:drive` or `:core:rates`**, and `bannedApiCheck` fails on a JDK network API anywhere else. Neither module sees the vault, the database or a key. If you think *other* code needs the network, you're wrong: raise it as an ADR instead.
   **The `INTERNET` permission is not how this is checked** (ADR-0021). From the commit that adds bundled ML Kit, release declares it: the recognizer drags in `transport-backend-cct` (Google's telemetry uploader), R8 refuses to build without those classes, and the owner chose to accept the permission rather than strip it. Recognition itself stays local *structurally* — the model ships inside the APK, so a receipt is never uploaded to be read. What replaces the grep is `EXPECTED_MERGED_PERMISSIONS` in `app/build.gradle.kts`, which pins the packaged permission set per variant and fails on a **second** unexpected entry, plus `OcrRunsWithoutNetworkTest`, plus the module rule above. Adding a dependency that merges a new permission is now a deliberate act with a pin to update.

7. **Every bug fixed gets a named regression test.** Name it after the bug (`Bug6_DraftSurvivesProcessDeathTest`). The suite only grows.

---

## 3. Repository Layout

```
LedgerFlow/
├─ SPEC.md                        ← what to build (authoritative)
├─ CLAUDE.md                      ← this file (how to build)
├─ TESTING.md                     ← manual test matrix, run before every release
├─ docs/adr/NNNN-*.md             ← architecture decision records
├─ .github/workflows/             ← ci.yml (PR gate), release.yml (tag-triggered)
├─ scripts/                       ← guard-schema.sh, guard-version.sh, guard-corpus-order.sh,
│                                   guard-workflows.sh (bash — see §11)
├─ gradle/libs.versions.toml      ← ALL dependency versions. No exceptions.
├─ build-logic/                   ← convention plugins (android-library, compose, hilt, room)
├─ version.properties             ← monotonic versionCode. Auto-incremented. Committed.
├─ keystore.properties            ← gitignored. Back up off-repo. Losing it = can't ship updates.
├─ app/
├─ core/
│  ├─ model  common  crypto  database  datastore  domain  data  designsystem  ui  testing
│  │  drive          ← network: the encrypted backup to the user's Drive (ADR-0034)
│  │  rates          ← network: the converter's public rate table (ADR-0036)
├─ feature/
│  ├─ onboarding  dashboard  inbox  entry  ledger  analytics  budget
│  ├─ categories  ingest  ocr  export  settings  tools
│     └─ ingest/src/
│        ├─ main/          ← rule engine, dedupe, worker, adapters/NotificationAdapter
│        ├─ smsFull/       ← adapters/SmsAdapter + RECEIVE_SMS manifest entry
│        └─ playSafe/      ← no-op SMS adapter
├─ benchmark/                     ← Macrobenchmark + baseline profile generation
└─ testdata/
   ├─ sms/                        ← golden SMS corpus (input .txt + expected .json)
   ├─ notifications/              ← golden notification corpus (same expected-JSON format)
   └─ receipts/                   ← manifest + README only. Images AND expected
                                    output live in a PRIVATE store (ADR-0023 sibling
                                    decision); see testdata/receipts/README.md
```

**Dependency rule (enforced by `moduleDependencyRuleCheck`, part of `preMergeCheck`):**
This line claimed a Gradle check for months before one existed; it was added at
P5 step 4 (2026-10-01). It reads declared, non-test project dependencies.
- `:feature:*` → `:core:*` only. **Features never depend on features.**
- `:core:model` depends on nothing (pure Kotlin, no Android).
- `:core:domain` depends on `:core:model` + `:core:common` — **plus
  `androidx.paging:paging-common`, and nothing else from AndroidX** (ADR-0014).
  That artifact is the Kotlin/JVM half of Paging 3 (`PagingData`, `Pager`,
  `PagingSource`); it contains no `android.*` and the module still compiles and
  unit-tests off-device, which is the property this rule exists to protect.
  `paging-runtime` and `paging-compose` are the Android halves and belong to
  `:feature:*`. **This is a carve-out, not a precedent:** a second AndroidX
  coordinate proposed for `:core:domain` is the trigger to reopen ADR-0014, not
  to widen this bullet.
- `:app` wires everything; it contains no business logic.
