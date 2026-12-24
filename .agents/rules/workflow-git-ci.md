---
trigger: model_decision
description: "Feature loop, when to ask, git hygiene, CI traps, guards, definition of done (CLAUDE.md 6, 10, 11, 12). Read before starting a feature, committing, pushing, or calling work done."
---

## 6. Adding a Feature (the standard loop)

1. Read the relevant `SPEC.md` section. If it's ambiguous, **ask** — don't infer.
2. If the change alters architecture or a dependency, write an ADR in `docs/adr/` first.
3. `:core:model` → `:core:domain` (interface + use case) → `:core:data` (impl) → `:core:database` (if schema) → `:feature:x` (UI).
4. Schema change? → new `Migration` class + `MigrationTest` + regenerated schema JSON, in the same commit.
5. Write tests **alongside** the code, not after. Parser/OCR work adds golden fixtures to `testdata/`.
6. Run `.\gradlew preMergeCheck` locally before declaring done.
7. Update `SPEC.md` if behaviour diverged from the spec. **The spec is not allowed to go stale.**

---

## 10. Communication Protocol

- **Ask before assuming** on: schema shape, encryption behaviour, ledger semantics, anything in §7 Danger Zones.
- **Propose, don't unilaterally adopt**, any new dependency. Justify size, maintenance status, and why the platform SDK isn't enough.
- Multi-step work: state the plan, get a nod, then execute. Don't generate 15 files off one ambiguous sentence.
- When you hit a genuine spec gap, add it to `SPEC.md` §16 Open Questions rather than inventing an answer.
- Flag it loudly when a requested change would violate one of the Seven Laws. Don't quietly work around them.

---

## 11. Git & CI/CD

**Repo hygiene rules that are not negotiable:**

- **Never commit** `keystore.properties`, `local.properties`, `*.jks`, or any secret. The `guards` job greps for them and fails the build. If one lands in history, the key must be rotated — and rotating the release key orphans every existing install.
- **Never edit a committed Room schema JSON.** They are append-only. `scripts/guard-schema.sh` fails the PR. Bump the DB version and add a new one.
- **Never bump `versionCode` downward or sideways.** `scripts/guard-version.sh` compares against the last release tag.
- **Never add `continue-on-error` to the `instrumented` job.** It runs the migration chain and the backup round-trip. Making it advisory turns the durability guarantees in `SPEC.md` §7 into decoration. If it's flaky, fix the flake.
- Conventional Commits (`feat:`, `fix:`, `perf:`, `db:`, `chore:`). `db:` signals a schema-touching PR and triggers closer review. Release notes are generated from these.
- Squash-merge only. `main` stays linear and always releasable.

**Windows → Linux CI traps (you're on Win11, every runner is Linux):**

| Trap | Guard |
|---|---|
| CRLF endings breaking parser fixtures | `.gitattributes` (`* text=auto eol=lf`, `testdata/** -text`). Run `git config --global core.autocrlf false`. |
| `gradlew` losing its exec bit | `git update-index --chmod=+x gradlew`, committed once |
| Case-only filename collisions (fine on Windows, fatal on Linux) | `guards` job runs `git ls-files \| tr A-Z a-z \| sort \| uniq -d` |
| 260-char path limit | `git config --global core.longpaths true` |

**`bash` on this box is not Git Bash — check before you trust it.** On a stock Windows 11, `bash` resolves to `C:\Windows\System32\bash.exe`, which is the **WSL** launcher. WSL is a different Linux, with a different `git`, a different view of the filesystem (`/mnt/d/...`), and a very good chance of a `detected dubious ownership` failure against a repo owned by the Windows user. The guard scripts assume Git Bash.

Verify with `(Get-Command bash).Source`. If it points at System32 or WindowsApps, put Git Bash's `bin` ahead of it on PATH (`<git-install-root>\bin`; on this machine `D:\Software\Git\bin`) or call it explicitly.

**Before pushing**, run the guards locally — they're seconds, and they save a round-trip:
```powershell
& "$((Get-Item (Get-Command git).Source).Directory.Parent.FullName)\bin\bash.exe" scripts/guard-schema.sh
```
```powershell
& "$((Get-Item (Get-Command git).Source).Directory.Parent.FullName)\bin\bash.exe" scripts/guard-version.sh
```
```powershell
& "$((Get-Item (Get-Command git).Source).Directory.Parent.FullName)\bin\bash.exe" scripts/guard-workflows.sh
```
```powershell
.\gradlew preMergeCheck
```

**`guard-workflows.sh` is the one that cannot be left to CI** (BUG32). GitHub
doesn't report a workflow it can't parse as a parse error. Instead every push
produces a run that "fails" in zero seconds with **no jobs**, which looks like
ordinary red CI. That is how CI ran nothing from 2026-09-08 to 2026-09-23. A
check inside `ci.yml` can't see `ci.yml` break, so it has to run here, before
the push. When you read a CI run, look at its jobs, not only its colour: a run
whose `run_started_at` equals its `updated_at` never started.

**What CI cannot catch.** Automation stops at real-device behaviour. `TESTING.md` still runs before every release, specifically for BUG2 (OTA/OS-update survival — no runner simulates a kernel update), BUG1 (install-over-install across signing configs), OEM battery-killer behaviour on `NotificationIngestService`, and the 60fps *feel* that Macrobenchmark numbers only approximate. Benchmarks run on a **self-hosted runner** — your Win11 box with the phone attached — because emulator frame timings are noise.

**When a real bank SMS or UPI notification fails to parse**, it becomes a permanent golden fixture in `testdata/`. The corpus only grows.

---

## 12. Definition of Done

A change is done when **all** of these are true:

- [ ] Builds clean: `.\gradlew preMergeCheck`
- [ ] Unit tests added/updated and passing
- [ ] Migration test added if the schema changed
- [ ] Backup→restore round-trip still green
- [ ] Screenshot diffs reviewed (not blindly re-recorded)
- [ ] Previews render at fontScale 2.0 and in RTL without overlap
- [ ] No new StrictMode violations in debug
- [ ] No Compose stability regressions in the compiler report
- [ ] `SPEC.md` updated if behaviour changed
- [ ] `scripts/guard-schema.sh`, `scripts/guard-version.sh` and `scripts/guard-workflows.sh` pass locally
- [ ] Both flavours (`smsFull`, `playSafe`) build
- [ ] Manually verified on the physical device — including a force-stop → relaunch cycle
