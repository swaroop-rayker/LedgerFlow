---
trigger: model_decision
description: "Gradle commands, install and test traps, poisoned build cache (CLAUDE.md 4). Read before building, testing, installing or debugging a build failure."
---

## 4. Commands (Windows / PowerShell)

```powershell
.\gradlew assembleSmsFullDebug            # build debug APK
.\gradlew installSmsFullDebug             # install to connected device
.\gradlew testSmsFullDebugUnitTest        # unit tests
.\gradlew connectedSmsFullDebugAndroidTest # instrumented tests (device required)
.\gradlew :core:database:connectedSmsFullDebugAndroidTest  # migration tests specifically
.\gradlew verifyRoborazziSmsFullDebug     # screenshot diff check -- exactly what CI's `screenshot` job runs
.\gradlew recordRoborazziSmsFullDebug     # re-record goldens. REVIEW the diff first; never re-record blind (§12)
                                          # Comparison tolerates Windows-vs-Linux anti-aliasing only
                                          # (LfScreenshotOptions, maxDistance 0.055, BUG33). Never raise it
                                          # to make a diff pass: a real change is a distance near 1.
.\gradlew detekt lintSmsFullDebug         # static analysis
.\gradlew bannedApiCheck                  # `!!` / cacheDir bans (Laws 5 & 7)
.\gradlew moduleDependencyRuleCheck       # §3's module dependency rule
.\gradlew assembleSmsFullRelease "-Pledgerflow.enableComposeCompilerReports=true"
                                          # Compose stability report -> <module>/build/compose_compiler/
                                          # (quote the -P: PowerShell splits it at the dot otherwise)
.\gradlew restrictedPermissionCheck       # pins the EXACT permission set per source set (D-04, Law 6)
.\gradlew :benchmark:connectedSmsFullBenchmarkAndroidTest  # macrobenchmark (phone attached, untouched)
.\gradlew generateBaselineProfile         # regenerate app/src/main/baseline-prof.txt; review the diff
                                          # Both run against com.ledgerflow.bench: the `benchmark` build
                                          # type, release code, seeded by a src/benchmark-only activity
                                          # with a throwaway vault. Never your real install.
.\gradlew assemblePlaySafeDebug           # Play-eligible flavour (no RECEIVE_SMS)
.\gradlew preMergeCheck                   # everything the CI gate runs — builds BOTH flavours
```

**Both flavours must build and pass tests on every PR.** `playSafe` is not a "later" deliverable; it's the Play-eligible build and it ships the same notification ingest path.

**Never run `adb uninstall`** during development — it destroys test data and masks BUG1. Use `installSmsFullDebug` (install-over-install) so you're continuously testing the upgrade path.

**`connectedAndroidTest` uninstalls both APKs when it finishes**, which is the same destruction arriving through a task you *do* have to run — it takes the app's vault with it, and the symptom on next launch is a Recovery screen, not an obvious "tests wiped your data". `gradle.properties` sets `android.injected.androidTest.leaveApksInstalledAfterRun=true` to stop it. Don't remove that line. Separately, instrumented tests must open their **own** database via `VaultSession`'s injected name and never the app's — sharing one file across test methods also surfaces as `NeedsRecovery`.

Debug builds use `applicationIdSuffix ".debug"` and coexist with release installs. This is deliberate. Don't remove it.

**A build failure naming `internal` symbols in files you never touched is a
poisoned build cache, not your code.** Seen for real: `preMergeCheck` reported
dozens of `Unresolved reference 'CsvWriter'` errors in `CsvMoneyTest.kt` — a
file untouched for weeks — for **`playSafe` only**, while `smsFull` was
entirely green. The actual cause was one line 250 lines earlier in the log:

```
e: Incremental compilation failed: The following FqNames can't be derived from
   DirtyData.dirtyLookupSymbols: com.ledgerflow.core.data.vault.VaultSession
```

That left a bad cache entry for `:core:data:compilePlaySafeDebugKotlin`, which
every later run then restored **`FROM-CACHE`** — so the compiled main output was
missing a newly added class, and because `CsvWriter`/`CsvTables` are `internal`
the test compilation's friend-path resolution collapsed and reported every use
as unresolved.

**`--rerun-tasks` does not fix it**: the task re-runs and is then satisfied from
the cache anyway. The fix is `--no-build-cache --rerun-tasks`. Before debugging
files you did not edit, search the log for the *first* `^e: ` line, and confirm
the baseline with `git stash push -u` — if the stashed tree is also green or
UP-TO-DATE, the cache is what changed, not the code.
