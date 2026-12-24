# MIGRATION_MANIFEST.md - Claude Code to Google Antigravity

Audited 2026-12-24 at `main` @ `b544fed7`, on the owner's Windows machine.

**Result:** the project has almost no Claude Code configuration. The only live item is one permission rule (section 3). There are no project skills, commands, subagents, Claude hooks, JS workflows, output styles or MCP servers. The working knowledge was in `CLAUDE.md` and Claude's memory, and has already moved to `AGENTS.md`, `.agents/rules/` and `HANDOFF.md`.

| Scanned | Found |
|---|---|
| `.claude/skills/`, `commands/`, `agents/`, `rules/`, `hooks/` | none exist |
| `.claude/settings.json` | does not exist |
| `.claude/settings.local.json` | one permission rule; ignored by git, so not in a clone |
| `.claude/worktrees/*/.claude/` | two copies of the same settings file, nothing else |
| `workflows/*.js`, `output-styles/` (root and `.claude/`) | none exist |
| `.mcp.json` | does not exist |
| `~/.claude.json`, LedgerFlow entries | empty MCP and allowed-tool lists |
| `~/.claude/` user level | no skills, commands, agents, hooks, output styles or `CLAUDE.md`; `settings.json` holds model preferences only |
| Git history, all branches | none of these paths was ever committed |

---

## 1. Skills & Slash Commands

**None.** So nothing uses `$ARGUMENTS` or `$1`, and no `description` frontmatter is missing.

Skills seen in Claude sessions came from Claude Code itself or from plugins on the owner's Claude account. They are not project files, nothing in the repo refers to them, and they don't transfer.

If you want skills, these repeated procedures are the best candidates. Create each as `.agents/skills/<name>/SKILL.md`; Antigravity requires a `description`.

| Suggested skill | Procedure is in |
|---|---|
| `pre-push-gate` | `AGENTS.md` §2: full gate, then the guard scripts |
| `add-schema-version` | `HANDOFF.md` §5 step 7; `.agents/rules/danger-database.md` |
| `device-test-run` | `AGENTS.md` §3, Device testing; `TESTING.md` |

## 2. Subagents

**None.** There are no agent definitions, so no `Read`, `Edit`, `Bash` or `WebSearch` references need mapping. `AGENTS.md` and `.agents/rules/` don't name any Claude tool either.

## 3. Hooks, Permissions & Scripts (Manual Migration Needed)

### Claude hooks and JS workflows

**None.** No event triggers exist at project or user level.

### Permission rules: one

| | |
|---|---|
| Source | `.claude/settings.local.json`, `permissions.allow` |
| Rule | `Bash(git -C /d/LedgerFlow status --short)` |
| Trigger | the agent runs exactly that command in Git Bash; there is no wildcard |
| Behaviour | runs without asking; read-only |
| `deny` / `ask` rules | none |

**In Antigravity:** optional, since it only saves a prompt. The equivalent allow rule is `command(git -C /d/LedgerFlow status --short)`, set under Settings > Permissions. In PowerShell and Command Prompt, Antigravity turns off prefix matching and needs the exact command (or a full-line `regex:` rule), so a broad rule such as `command(git)` won't work as it does on Linux.

### Safeguards that were never enforced by configuration

These are written rules only. Claude followed them as instructions; no hook or permission blocked them, and none will in Antigravity unless you add one.

| Rule | Why |
|---|---|
| Never `adb uninstall`, or `pm clear` on `com.ledgerflow.debug` | destroys the owner's live data |
| No push, PR or merge without being asked | owner's working agreement |
| No `gradlew --stop` while another build runs | stops every build on the machine |
| Never `git add .` | `import-samples/` may hold real statements; the repo is public |

To enforce them, use Antigravity **Ask** or **Deny** rules, or a `PreToolUse` hook matching `run_command` in `.agents/hooks.json`. Deny beats Ask, and Ask beats Allow. Because of the exact-match behaviour above, test any rule in PowerShell before trusting it; a hook that inspects the whole command is likely to be more dependable.

### Git hooks and scripts (not Claude-specific)

| Item | Trigger | Action |
|---|---|---|
| `.git/hooks/post-checkout`, `post-commit`, `post-merge`, `pre-push` | the matching git event | standard Git LFS hooks. Not in a clone: run `git lfs install` |
| `scripts/guard-schema.sh`, `guard-version.sh`, `guard-corpus-order.sh`, `guard-workflows.sh`, `test-guard-version.sh` | run by hand before a push, and by the `guards` job in `.github/workflows/ci.yml` | work unchanged; need Git Bash, not WSL |

### Claude desktop app features with no file to migrate

- **Auto-fix pull requests:** the app woke Claude on CI failures, conflicts and review comments. In Antigravity, check CI yourself or ask the agent to.
- **Worktrees:** the app created them in `.claude/worktrees/`, ignored through `.git/info/exclude`. Nine remain from finished work.
- **Memory:** Claude's notes are outside the repo. The lasting parts are in `AGENTS.md`.

## 4. MCP Servers

**None configured for this project**, at project or user level. So there are no commands, transports, environment variables or `${VAR}` placeholders to carry over, and no secrets were found in the files scanned.

Connectors seen in Claude sessions belong to the owner's Claude account, not this project. Nothing in the repo depends on one. To add a server, use `.agents/mcp_config.json` for this workspace or `~/.gemini/config/mcp_config.json` for all projects, and keep secrets out of the workspace file because the repo is public.

GitHub access uses the `gh` command line, not MCP. It is signed in on this machine and keeps working.

---

## Checklist

- [ ] Confirm Antigravity lists `AGENTS.md` and all 12 rules (Settings > project > Customizations).
- [ ] Choose a permission preset for the project.
- [ ] Decide whether to enforce the safeguards in section 3, then test them in PowerShell.
- [ ] Optional: add the one allow rule and any skills from section 1.

Antigravity details are from its [permissions](https://antigravity.google/docs/permissions), [hooks](https://antigravity.google/docs/hooks), [skills](https://antigravity.google/docs/skills) and [MCP](https://antigravity.google/docs/mcp) docs, read on 2026-12-24. Nothing here has been tested in Antigravity.
