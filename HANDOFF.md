# HANDOFF.md - LedgerFlow

Written 2026-12-24, moving from Claude Code to Google Antigravity. This is a snapshot: re-check it with git before acting, and delete it once it is out of date. Rules are in `AGENTS.md` and `.agents/rules/`; the full plan is `docs/V2-PLAN.md`.

## 1. Current goal

- **Product work: V2-7 "More tools" (`docs/V2-PLAN.md` §4), between PRs.** The next feature is **Debts & loans** (§4.3, schema v17), then **split expense** (§4.4). No code exists for either.
- **In progress now:** only this migration, docs on branch `docs/antigravity-handoff`, cut from `main` @ `b441b61d`.

## 2. Current state

**Done, merged to `main`:** V2-1 to V2-6, and from V2-7:

| PR | What | Device check (`TESTING.md` §11a) |
|---|---|---|
| #38 | ADR-0036, converter fetches rates on a tap | - |
| #39 | Savings goals, schema v15 | K1-K4 passed |
| #40 | Recurring data layer, schema v16 | K5 passed |
| #41 | Recurring screens, Home "Coming up" | K6-K8 passed |
| #42 | Calculator, converter, `:core:rates` | K9-K10 passed |

**This branch:** adds `AGENTS.md`, 12 files in `.agents/rules/` (split from `CLAUDE.md`, text kept) and this file. `CLAUDE.md` is unchanged. Named files, symbols and Gradle task names were checked. **Not done:** no build or test run was made for these docs, and the rules have not been loaded in Antigravity.

**Half-finished code:** none. No stashes, no open PRs, and every worktree is clean.

**Uncommitted in `D:\LedgerFlow` on purpose:**
- `docs/KICKOFF-V2-3-REST.md`, `KICKOFF-V2-4.md`, `KICKOFF-V2-5.md`, `KICKOFF-V2-7.md`: old session briefs.
- `import-samples/` (one CSV, one XLSX): may be real bank statements. It is **not** in `.gitignore` and the repo is public, so stage files by name, never `git add .`.

**Branches:** local `main` is 10 commits behind `origin/main`. `redesign/design-system` is merged (PR #13). Nine worktrees remain in `.claude/worktrees/` for finished work; merges are squashed, so git reports their branches as ahead. Ask the owner before removing any.

## 3. Active decisions and trade-offs

**Debts, loans and splits (owner, 2026-11-09 and 11-10; don't re-ask):**
- One model for all three: a `debt` (who, direction, principal, optional rate in basis points with a tenure) plus `debt_event` rows. Separate models were rejected because they overlap.
- Lending is not spending and a repayment is not income. An Inbox candidate gets "Repayment" and "Lent", which set it aside (kept, visible) and never write to a book.
- EMI: reducing balance, rounded to the nearest rupee. Monthly interest = outstanding x rate / 12, to the paisa, half up. The last instalment absorbs the remainder. Integer arithmetic only.
- Split expense creates one debit for the user's share plus "owed to me" debts, never a netted figure. So it ships with or after debts.

**Ruled out, don't retry:**
- Setting `ledger_entry.is_recurring`: it would add another writer to the ledger. Links live in `recurring_occurrence`.
- Widening the capture dedupe for recurring items: its window is about 3 minutes, a due date spans days. `RecurringMatcher` decides instead.
- Offering a fetched rate on an entry, or remembering a typed converter rate (ADR-0036).
- Calculator inside the entry form: "Use as amount" opens a new manual entry instead.
- A foreign key on a goal's linked category (ADR-0016).
- Replacing the Drive API with a Drive folder picked in Android's file picker: it does work on the phone, but the owner kept the API for automatic copies and in-app status (ADR-0034).
- Flattening Inbox, Organise, bin and Analytics rows: measured slower and reverted (`docs/PERF-120HZ-PLAN.md` §3).

**Later:** the LedgerFlow PIN comes after V2-7. It locks screens only, never the key path, and needs its own ADR first.

## 4. Known issues and blockers

1. **Loans are blocked on the owner** for a real bank amortisation schedule to pin the EMI tests. Remove identifying details before it becomes a fixture.
2. **CI on `main` is red** (last run 2026-11-11) for one known reason: `ReceiptCorpusTest > theCorpusIsReachableInCi` in `:feature:ocr`, both flavours. CI cannot reach the private receipt store; the owner has to grant it. Don't disable the test. It also makes CI **skip** the `instrumented` and `assemble` jobs, so run migration and backup tests on the phone.
3. **Known gap, accepted:** a capture arriving more than two days after a recurring item's due date can still create a duplicate candidate.
4. **Stale docs:** `docs/V2-PLAN.md` line 46 says the calculator/converter is "Not yet merged" (it is #42, `b441b61d`); `.github/pull_request_template.md` line 33 says "No `INTERNET` permission in release" (ADR-0021 allows it); `docs/play/listing.md` line 58 says "sends nothing anywhere" (the owner will reword it).
5. **Owner tasks before a Play release:** publish the Google OAuth consent screen (in testing mode, users sign in again every 7 days), which needs a hosted home page and privacy policy; create the Android OAuth clients (ADR-0034); update the Data safety answers for Drive.
6. **Questions not yet put to the owner:** should a recurring item's category carry into its Inbox candidate? The Converter and Recurring icons look alike on Profile; change one?

## 5. Ordered next steps

- [ ] **1. Check the rules load.** Antigravity: Settings > project > Customizations. *Verify:* `AGENTS.md` and all 12 rules are listed.
- [ ] **2. Merge this branch** when the owner says so. *Verify:* CI shows only the failure in 4.2. Then update local `main`.
- [ ] **3. Set up the shell.** `JAVA_HOME` and `ANDROID_HOME` per `AGENTS.md` §2. *Verify:* `.\gradlew :core:model:test`.
- [ ] **4. Fix the stale V2-PLAN row** (4.4) in the next PR's first docs commit.
- [ ] **5. Get the bank schedule** from the owner. If it isn't ready, ask whether to build debts without interest first, or start the PIN's ADR.
- [ ] **6. Show the owner the v17 migration and phone-width mockups** (list, a debt's page, form, Inbox actions) in Night Vault style. Wait for approval before coding.
- [ ] **7. PR A, debts data layer (`db:`).** PR #40 (`546dec09`) is the pattern to copy:
  - `core/database/src/main/java/com/ledgerflow/core/database/`: new `entity/DebtEntities.kt`, `dao/DebtDao.kt`, `migration/Migration_16_17.kt`; register it in the migration list in `migration/Migration_1_2.kt` and in `LedgerFlowDatabase.kt`; commit the generated `17.json`.
  - Backup and export: `backup/BackupPayload.kt`, `BackupMappers.kt`, `DatabaseBackupManager.kt`, and `core/data/.../export/CsvTables.kt`.
  - `core/domain/.../debt/`: repository interface and the EMI schedule; `core/data/.../debt/`: implementation, bound in `di/VaultModule.kt`; a fake in `core/testing`.
  - Tests: `MigrationV16ToV17Test`, additions to `BackupRestoreRoundTripTest` and `OlderSchemaBackupRestoresTest`, and EMI tests against the bank schedule.
  - *Verify:* `.\gradlew :core:database:connectedSmsFullDebugAndroidTest`, then `:core:data:connectedSmsFullDebugAndroidTest`, on the phone.
- [ ] **8. PR B, debts screens.** PR #41 (`c4691c4d`) is the pattern: `feature/tools/.../debts/`, a `DebtRoutes.kt` in `app/.../navigation/` wired into `Destination.kt` and `LedgerFlowShell.kt`, the Money tools panel in `ProfileScreen.kt`, and the Inbox actions in `feature/inbox/`. *Verify:* goldens at 1x/2x, light/dark, RTL, 1.15x; new K rows in `TESTING.md` §11a run on the playSafe copy.
- [ ] **9. PR C, split expense** on the same model, with no schema change planned. *Verify:* one debit for the user's share, approved through `ApproveTransactionUseCase`; debts for the rest; no netted total.
- [ ] **10. Every PR:** update `SPEC.md`, `docs/V2-PLAN.md` and `TESTING.md` in the same commit; run `.\gradlew preMergeCheck --no-build-cache --rerun-tasks --continue` and the guard scripts. Ask before pushing, opening a PR or merging.

Next free numbers: schema **v17**, ADR **0037**, bug **BUG93**.
