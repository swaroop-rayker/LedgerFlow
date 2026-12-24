---
description: "LedgerFlow engineering rules: seven laws, architecture, Gradle commands, danger zones, conventions. Read in full before any edit."
---

# AGENTS.md - LedgerFlow

Android-only, offline-first, encrypted personal expense tracker. `SPEC.md` says *what* to build; this file says *how*.

- Written against `main` @ `b441b61d` (2026-11-11, DB schema v16). Older branches differ.
- **Keep this file under 24,000 bytes**: Antigravity truncates a longer rule file.
- The long form, with the reasoning, is in `.agents/rules/`. Open the matching file before touching its area, even if it did not load by itself. About 276 source files cite these sections as `CLAUDE.md §N`:
  - §0-3 `foundations.md` | §4 `commands.md` | §8 `performance.md` | §9 `what-not-to-do.md`
  - §5 `kotlin-and-room.md`, `compose-ui.md`, `charts-and-analytics.md`
  - §7 `danger-crypto-backup.md`, `danger-ingest.md`, `danger-network.md`, `danger-database.md`
  - §6, 10, 11, 12 `workflow-git-ci.md`
- Resuming work? Start with `HANDOFF.md`.
- Also read, by task: `docs/DESIGN_SYSTEM.md` (UI), `docs/V2-PLAN.md` (status, decisions), `docs/DATAVIZ-PLAN.md` (charts), `docs/PERF-120HZ-PLAN.md`, `docs/OCR-PIPELINE.md`, `docs/adr/`, `TESTING.md` (device matrix), `testdata/README.md`.

---

## 1. Project Overview & Architecture

### The Seven Laws (breaking one is a build failure; flag conflicts, never work around them)

1. **No auto-commit.** Only `ApproveTransactionUseCase` inserts into `ledger_entry`, after an explicit user tap. Parsers, workers, receivers, OCR, import and recurring items write to `pending_transaction` only.
2. **Ledgers never mix.** DEBIT and CREDIT are isolated books. Every query on `ledger_entry` or `daily_rollup` binds `ledger`. No sum, join, chart or label nets the two.
3. **Money is `Long` minor units** (`Money(minor)`). Never `Float`/`Double`, including when parsing or formatting. Confidence scores, ratios and pixel positions may be real-valued.
4. **No destructive migrations.** Every schema change ships a `Migration`, a `MigrationTest` and a new committed schema JSON.
5. **Persistent data lives in `filesDir`/`databases/`.** Never `cacheDir` (decoded-image scratch only) or external storage.
6. **Nothing computed here touches a network.** Network code lives only in `:core:drive` (already-encrypted backups to the user's own Drive, opt-in, ADR-0034) and `:core:rates` (public ECB table, on a tap, ADR-0036). Anything else needs an ADR.
7. **Every bug fixed gets a named regression test** (`Bug6_DraftSurvivesProcessDeathTest`) and a SPEC §8 row, even if found before merge.

### Locked decisions (changing one needs a superseding ADR)

- **Stack:** native Kotlin + Jetpack Compose, single Activity, Hilt, Room + SQLCipher, Coroutines/Flow. No Flutter, XML Views, RxJava or LiveData.
- **Currency:** one base currency per install (default INR). `amount_minor` is always base currency. An entry's FX rate (`fx_rate_micro`) is typed by the user, never fetched or suggested.
- **Recovery:** the 24-word BIP-39 phrase is mandatory. Two factors only: Keystore and phrase. No user-chosen passphrase anywhere on the key path (ADR-0011).
- **Ingest:** SMS and notifications are co-equal. Notifications ship in both flavours; SMS is `smsFull` only. Everything after a capture adapter is source-agnostic: no `if (source == SMS)`.

### Modules

```
app/                 Application, MainActivity, NavHost, DI wiring, app lock. No business logic.
core/model           pure Kotlin; depends on nothing
core/common crypto database datastore domain data
core/drive  rates    the only network modules
core/designsystem    theme, Lf* components, charts, page templates, formatting
core/ui  testing     shared composites; fakes and harnesses (test scope only)
feature/  onboarding dashboard inbox entry ledger analytics budget categories
          ingest ocr export settings tools
benchmark/           Macrobenchmark + baseline profile (device only)
build-logic/         convention plugins; SDK/JVM levels are set here once
testdata/            golden corpora: sms, notifications, statements, receipts (manifest only)
scripts/             guard-*.sh
```

`moduleDependencyRuleCheck` enforces:
- Features depend on `:core:*` only, never on another feature. Core never depends on features or `:app`.
- `:core:domain` depends on `:core:model`, `:core:common` and `paging-common` only (ADR-0014; not a precedent for more AndroidX).
- `:core:drive` is used by settings, onboarding and `:app` only, and never sees `:core:data`, `:core:database` or `:core:crypto`. `:core:rates` is used by tools and `:app` only.
- Only `:app` sees `:core:data`; it binds domain ports to implementations.

### Entry points

- App: `app/.../LedgerFlowApplication.kt`, `MainActivity.kt` (theme, recomposer, lock), `navigation/LedgerFlowShell.kt` (NavHost). Tabs: Home, Ledger, +, Analytics, Profile. Settings live under Profile.
- Capture: `feature/ingest/.../adapters/NotificationIngestService.kt`; `SmsIngestReceiver.kt` in `src/smsFull`; `notify/InboxActionReceiver.kt`.
- Background: `ParseIngestWorker`, `RollupWorker`, `NightlyBackupWorker`, `RecurringWorker`.
- Vault: `core/data/.../vault/VaultSession.kt`. Database: `core/database/.../LedgerFlowDatabase.kt`. Parser rules: `core/data/src/main/assets/parser_rules/v1.json`.

### Data flow

```
SMS / notification -> adapter -> RawIngestEvent, stored raw first -> ParseIngestWorker
  -> allowlist -> ParserRuleEngine -> cross-source dedupe -> pending_transaction
OCR / statement import / recurring items ----------------------^
  -> Inbox -> user approves -> ApproveTransactionUseCase
  -> one @Transaction: ledger_entry + line_item + pending status + daily_rollup
```

- UI: stateless Composable <-> ViewModel (`StateFlow<UiState>`, `(Event) -> Unit`) -> use case -> repository interface (`:core:domain`) -> implementation (`:core:data`) -> DAO.
- Ledger reads use the `debit_entries` / `credit_entries` views (ADR-0002). Analytics reads `daily_rollup`; drill-downs use Paging 3 on base tables. Rollups recompute touched buckets; on disagreement base tables win (ADR-0006).
- Manual-entry drafts persist to Room on each field change (300 ms debounce).

### Flavours and installs

| Build | Application id |
|---|---|
| `smsFull` release / debug | `com.ledgerflow` / `com.ledgerflow.debug` |
| `playSafe` release / debug (no `RECEIVE_SMS`) | `com.ledgerflow.playsafe` / `.playsafe.debug` |
| benchmark (release code, throwaway vault) | `com.ledgerflow.bench` |

---

## 2. Commands & Environment

Windows 11 + PowerShell; CI is Linux. JDK 17 target, Gradle 9.7, AGP 9.3, Kotlin 2.3, minSdk 26, compile/targetSdk 37. All dependency versions live in `gradle/libs.versions.toml`, pinned.

**Per shell** (not set globally): `JAVA_HOME` = Android Studio's bundled JBR (`D:\Software\Android App development\jbr`); `ANDROID_HOME` = `%LOCALAPPDATA%\Android\Sdk`. `adb` is not on PATH; use `%ANDROID_HOME%\platform-tools\adb.exe`.

```powershell
# Build, install
.\gradlew assembleSmsFullDebug
.\gradlew assemblePlaySafeDebug
.\gradlew installSmsFullDebug                 # install-over-install; never adb uninstall
# Test
.\gradlew testSmsFullDebugUnitTest            # also testPlaySafeDebugUnitTest, :core:model:test
.\gradlew :core:data:testSmsFullDebugUnitTest --tests "*ClassName*"
.\gradlew verifyRoborazziSmsFullDebug         # screenshot goldens
.\gradlew recordRoborazziSmsFullDebug         # re-record, then review every diff
.\gradlew :core:database:connectedSmsFullDebugAndroidTest   # device; migrations
.\gradlew :core:data:connectedSmsFullDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=a.B"  # one module per command
# Static checks
.\gradlew detekt lintSmsFullDebug lintPlaySafeDebug
.\gradlew bannedApiCheck designTokenCheck goldenThemePairsCheck moduleDependencyRuleCheck restrictedPermissionCheck
# Full gate, once per item, at the end (about 20 min, both flavours)
.\gradlew preMergeCheck --no-build-cache --rerun-tasks --continue
# Performance (device)
.\gradlew :benchmark:connectedSmsFullBenchmarkAndroidTest
.\gradlew generateBaselineProfile
.\gradlew assembleSmsFullRelease "-Pledgerflow.enableComposeCompilerReports=true"   # quote -P
```

Run every guard before a push. Use Git Bash: plain `bash` may be the WSL launcher, which fails on this repo.

```powershell
$b = "D:\Software\Git\bin\bash.exe"
foreach ($s in 'guard-schema','guard-version','guard-corpus-order','guard-workflows','test-guard-version') { & $b "scripts/$s.sh" }
```

**Variable, secret and property names (values are never committed or printed):**
- Environment: `JAVA_HOME`, `ANDROID_HOME`, `LEDGERFLOW_RECEIPT_CORPUS` (path to the private receipt store).
- `local.properties`: `sdk.dir`, optional `ledgerflow.receiptCorpusDir`.
- `keystore.properties`: `storeFile`, `storePassword`, `keyAlias`, `keyPassword`.
- GitHub secrets: `RELEASE_KEYSTORE_BASE64`, `RELEASE_KEYSTORE_PASSWORD`, `RELEASE_KEY_ALIAS`, `RELEASE_KEY_PASSWORD`.
- Gradle `-P`: `ledgerflow.abiSplits`, `.goldensOnly`, `.requireReleaseSigning`, `.enableComposeCompilerReports`.

**New git worktree:** copy `local.properties`, then run `git lfs checkout`.

**Release:** `incrementVersionCode`, run `TESTING.md` on a device, then tag `vX.Y.Z` (`release.yml` signs and publishes). `versionCode` only goes up. Losing the release key means no more updates.

---

## 3. Codebase Quirks & Gotchas

### Build and test

- **A fast green gate proves nothing.** About 25 s means everything was cached; read "N actionable tasks: X executed". `connectedAndroidTest` can also be UP-TO-DATE.
- **Unresolved `internal` symbols in files you didn't touch** mean a poisoned build cache. Find the first `^e: ` line; fix with `--no-build-cache --rerun-tasks` (`--rerun-tasks` alone restores the bad entry).
- **The dev box has 16 GB and overheats.** Don't raise the worker or heap limits in `gradle.properties`. One heavy job at a time, no synthetic load tests, clean up child processes. Iterate with module-scoped tests. After a small fix, rerun the gate without `--rerun-tasks` but keep `--no-build-cache`.
- **`gradlew --stop` kills every build on the machine.** Check for other builds first. "Stop command received" is not a code failure.
- **Known local flakes:** `CrashReportFilesTest` and androidTest packaging in heavy modules (OCR, onboarding). Rerun that task alone with `--rerun`; if it fails twice, it is real.
- **PKIX / "plugin not found" on a new dependency** is the antivirus re-signing HTTPS. The owner must exclude `repo.maven.apache.org`, `dl.google.com`, `plugins.gradle.org` and `plugins-artifacts.gradle.org`. Never patch a truststore.
- Don't pipe a running Gradle command into `Select-Object -First N`; it ends the build. Write to a file.
- **CI on `main` is red for one known reason:** `ReceiptCorpusTest.theCorpusIsReachableInCi` (CI lacks the private corpus). Don't disable it. It also makes CI **skip** the instrumented and assemble jobs, so run the migration and backup tests on a device. Read each failure by name; anything else is new.
- A CI run with no jobs and zero duration is an unparseable workflow (BUG32), not a test failure.
- Never add `continue-on-error` to the `instrumented` job.

### Files and shell

- LF endings; `testdata/**` is byte-exact. Python text mode writes CRLF on Windows: use `newline=''`. Backslashes in heredoc'd Python get mangled (that caused BUG32); put such text in a file. No case-only filename differences.
- When undoing a deliberate mutation, rewrite the file; restoring an older mtime leaves Kotlin's incremental build on the mutant.
- In Git Bash, prefix `adb` calls that name device paths with `MSYS_NO_PATHCONV=1`.

### Screenshots and Robolectric

- Goldens are Git LFS. An NPE in Roborazzi's image read means LFS pointers: run `git lfs checkout`, never re-record.
- Tolerance (`LfScreenshotOptions`, 0.055) covers Windows/Linux anti-aliasing only. Never raise it.
- Layout or text tests need `@GraphicsMode(NATIVE)`, or text measures zero wide and passes falsely. Render at the host's width. Prove a new test fails on the broken case.
- Static `PagingData` needs explicit `NotLoading` `LoadStates`. A dialog holding a text field cannot be captured; check it on the phone. Pin the time zone to UTC in dialog goldens. Robolectric has no system bars or working accessibility checker.

### Database

- Committed schema JSONs are append-only. Migrate with create/copy/drop/rename, not `ALTER` chains, then `PRAGMA foreign_key_check`.
- A new column needs a `BackupPayload` field whose default equals what the migration writes; never remove a field. Otherwise older backups stop restoring. A new table also needs payload and CSV export coverage (`ExportCoversEveryTableTest`).
- Indices or CHECKs Room can't express are created in raw SQL (SPEC §6).
- `PreMigrationGuard`'s snapshot is an encrypted file copy, not a backup; never present it as one.
- `VACUUM` runs outside a transaction, after a WAL checkpoint.
- Every purge/restore/delete statement binds `:ledger`; per-row purge also binds `deleted_at IS NOT NULL`. A purge needs a warning dialog naming the count, and also removes receipts and their backup-folder copies (BUG90).
- Never put unit prices, item names or ratios in `daily_rollup`.

### Crypto and backup (ask first; run backup -> wipe -> restore before committing)

- Phrase-to-key derivation is pinned by golden vectors. If that test fails, the code is wrong; never re-record it.
- `DatabaseKey`'s 256,000 iterations are SQLCipher's default, not a tunable (ADR-0029).
- Never: make Keystore the only wrap; set `setUserAuthenticationRequired(true)` on the wrapping key; wipe the DB on a decryption failure (route to Recovery); add "skip" to the word challenge; write a `.lfbk` whose header isn't GCM AAD.
- Backups: `.tmp` -> fsync -> decrypt-and-parse -> rename. Only then update `lastBackupAt`. A Drive failure never affects the local backup.
- Restore from Settings sets the old vault aside and never deletes it up front (ADR-0033). `keepKeystoreKey` is for that case only.
- Phrase screens clear their words on success and on leaving (their ViewModels outlive the screen, BUG30) and use `phraseSecret()` on every node showing a word.
- The app lock is an overlay. It never gates the vault, keys or background work.
- StrongBox unwrap costs about 262 ms at launch; that is expected. Time crypto in the benchmark build; debug overstates it about 3x.

### Ingest

- Adapters only normalize, persist raw, and enqueue. The receiver has about 10 s; never call `abortBroadcast()`.
- The notification package allowlist check runs **before** any body is read. Never log or store non-allowlisted content.
- Code reachable with no Activity must open the vault itself: `openForBackgroundWork()`, or `openForCapture()` where a message would be lost. Otherwise it reports success and does nothing (BUG13, BUG50).
- Never drop a financial message: unparsed ones become `PENDING` with `confidence = 0`. Suppressed duplicates stay visible but never notify.
- Merchants are created at approval, not at parse time.
- `EntrySource.RECURRING` is a generator, not a capture; `RecurringMatcher` decides its duplicates. Don't widen the capture dedupe for it.
- A real message that fails to parse becomes a permanent fixture **before** the rule is written. Redact account last-4 and reference only.

### Network and permissions

- Release declares `INTERNET` because bundled ML Kit merges it (ADR-0021). The PR template's "No INTERNET permission" box is out of date. A new merged permission must be pinned in `EXPECTED_MERGED_PERMISSIONS` (`app/build.gradle.kts`).
- Drive: `drive.file` scope only; no stored token; upload only already-sealed files; an upload counts only when its MD5 matches; turning Drive off deletes nothing.
- Rates: one fixed address, on tap only, no user data, no redirects; label results indicative with the ECB's date.
- A receipt leaves the phone only when Drive holds a checked copy (ADR-0035).

### Device testing (Samsung SM-S721B, Android 17, text size 1.15)

- It is the owner's personal phone with **live data** in `com.ledgerflow.debug`. Never uninstall or `pm clear` that package. Use the playSafe debug build for clean-install cases (the phone has one user).
- Keep `android.injected.androidTest.leaveApksInstalledAfterRun=true`; without it tests delete the vault. Instrumented tests open their own database, never the app's.
- Check the focused package in the same command as every tap, launch or dump, and stop if it isn't the expected one. Never touch a fingerprint or lock prompt, or press Back on it; ask the owner.
- The owner alone handles the 24 words. UI dumps of phrase screens contain them: filter and delete the dump.
- Dismiss the keyboard with `keyevent 4` before using dump coordinates.
- A black app area is the screenshot block; an entirely black image is a wedged `screencap` (sleep/wake fixes it).
- Debug uses StrictMode `penaltyDeath`: a screen that closes on opening is a crash. Common cause: disk reads in a constructor Hilt runs on the main thread (BUG51, 86, 92).
- "No device" or a drop mid-test is usually the loose USB socket: ask for the cable to be reseated.
- Installs share one icon, and most the name "LedgerFlow" (playSafe debug is "LF PlaySafe"); check the package before chasing a "missing feature".
- For nightly jobs, read WorkManager's own database (`no_backup/androidx.work.workdb`), not overnight logs.
- Benchmarks: whole run at most 20 min including cooling; compare only at thermal status 0, interleaved; record start temperature. Emulator timings are noise.
- Check platform behaviour on the phone before proposing a design that depends on it.

### Stale text to distrust

- SPEC §5.1 says `ParseSmsWorker`; the code has `ParseIngestWorker`.
- `docs/V2-PLAN.md` says the calculator/converter is "Not yet merged"; it merged as PR #42.
- `docs/play/listing.md` still says the app "sends nothing anywhere"; the owner will rewrite it.

---

## 4. Coding Conventions & Preferences

### Kotlin

- Explicit API mode in `:core:*`. Structured concurrency, injected dispatchers (`@IoDispatcher`). Sealed state/events with exhaustive `when`, no `else`. Typed errors at repository boundaries, not exceptions as control flow.
- DAO reads return `Flow`; writes are `suspend`; multi-writes are `@Transaction`.
- Names: `VerbNounUseCase` (one `operator fun invoke`), `XViewModel` / `XUiState` / `XEvent`, `Lf*` for design-system composables, tests `method_condition_result` or `BugN_Description`.
- detekt fails on lines over 120 characters, more than 3 returns, complexity over 15, methods over 60 lines, more than 20 functions per file or object, and a file name that doesn't match its single declaration.

### Compose and UI

- Stateless composables; one `@Immutable` `UiState` per screen; `collectAsStateWithLifecycle()`; `key` and `contentType` on lazy items; previews for screen sizes, font scale and light/dark.
- Start a screen from a template (`LfTabPage`, `LfDetailPage`, `LfSettingsPage`, `LfFormPage`, `LfFlowStep`). Use `LfScaffold`, never Material's `Scaffold` or `safeDrawing`; insets are consumed once (BUG49).
- Values come from `LfTheme` **by role**, plus `LfLayout`. No raw dp, sp, colour or Material overlay. Missing piece: add it to `:core:designsystem`, tokens first, with goldens.
- Look ("Night Vault", ADR-0031): compact; a list is **one panel with hairlines** (`LfPanel`, `lfGroupSlice`), not a card per row; hairlines over elevation; one container shape per screen; in-card actions `LfButtonStyle.Inline`; never change the palette to fix a layout.
- Words in Inter, figures in IBM Plex Mono. Money colours are for amounts only; errors use `status.danger`, budgets `action.primary`.
- Labels never wrap or clip (BUG9): use `LfActionRow`, and `LfAdaptiveRow` for a name beside an amount. Four or more options are chips or a picker, not a segmented control.
- Must work at font scale 2.0 and in RTL. Align with `LfTextAlign`, not `TextAlign.Start/End` (BUG61).
- Theme comes from `LfTheme`, never `isSystemInDarkTheme()`. Dates use `DisplayDates`, amounts `MoneyFormat`, typed numbers `TypedNumber`. Keep `MainActivity`'s custom recomposer (Animations: Off depends on it).
- Goldens: 1x and 2x, light and dark, RTL where direction matters, 1.15x where fit is tight. Review each diff.

### Charts and performance

- Hand-rolled Canvas `Lf*` charts in `:core:designsystem`; no chart library (ADR-0005). Data is pre-binned to pixel width; zoom or pan re-queries. Measure text in `drawWithCache` with equal keys. Give each segment semantics.
- Paging 3 for ledgers. In lists, no per-row painters or formatters. Fix unstable item types; list a type in `compose-stability.conf` only after checking it is deeply immutable.
- Fewer nodes is not proof of speed: measure first (a row rewrite was reverted for this). Startup or nav changes need a new baseline profile.

### Banned

| Never | Instead |
|---|---|
| `!!` outside tests | `requireNotNull(x) { "why" }` |
| `fallbackToDestructiveMigration()` | `Migration` + test |
| `GlobalScope`, hard-coded dispatchers | injected, structured |
| Toast | `LfFeedback` (the one snackbar) |
| Apache POI, chart libraries | fastexcel (ADR-0004), Canvas |
| Dynamic or inline dependency versions | `libs.versions.toml` |
| `allowBackup="true"` | `.lfbk` backups |
| A combined balance across books | two totals |
| Hand-drawn or other-family icons | `LfIcons` (Lucide) |

### Working agreement

- **Ask first** on schema shape, encryption, ledger semantics, danger zones and new dependencies. Put real spec gaps in SPEC §16; don't invent answers.
- State a plan and wait for a nod on multi-step work. Show a phone-width mockup before building a new screen, and each migration before writing it. Recommend one option.
- Branch from `main`; one PR per item; Conventional Commits (`db:` for schema); squash-merge. **Never push, open a PR or merge without being asked.**
- Update `SPEC.md`, `docs/V2-PLAN.md` and `TESTING.md` in the same commit as the behaviour. Architecture or dependency changes need an ADR first.
- **The repository is public.** Never commit secrets, receipts, real statements (`import-samples/` is untracked: keep it so) or personal data.
- Report honestly: say what was not run, and whether a gate was cached.
- **Done means:** the gate and guards pass, both flavours build, goldens reviewed, no new StrictMode or stability regressions, docs updated, and the change checked on the phone including force-stop and relaunch.

### Current state (verify before relying on it)

V2-1 to V2-6 are merged; V2-7 has goals, recurring, calculator and converter merged. Next: debts and loans (schema v17), then split expense. Loans wait for a real bank amortisation schedule from the owner; EMI rounds to the rupee, interest to the paisa half-up, and the last instalment absorbs the difference. The LedgerFlow PIN (app-lock screens only, own ADR) comes after V2-7. Next free numbers: ADR 0037, BUG93.
