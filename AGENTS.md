# kaiser-soze

kaiser-soze is one Rust crate with one binary, `soze`: a local proxy that sits between a coding
agent and its model API, forwards every byte as it arrives, and taps a copy of the stream into
events. Each tool is an `Adapter`. Codex and Claude Code are implemented.

Before inspecting implementation or planning changes, read
[docs/objective.md](docs/objective.md); it defines the whole scope. Read
[docs/common-format.md](docs/common-format.md) when working with the event shape.

## Gate

After any repository change, run:

```
timeout 300 task check
```

It runs `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test` and the
wrapper and service shell tests, and names every failed check. Inspect the complete result, not
only a truncated tail. To test a single module, run `task test:unit -- <module>::`. A latent failure
the gate exposes gets fixed, even if unrelated.

## Rules

- **Never in the way.** Forwarding never waits on the tap. A slow or failing parser drops and
  counts; it never delays, alters or breaks the bytes the agent receives.
- **Tests first.** Write the failing test, then the code. Fixtures are synthetic, never captured
  real traffic. Each test follows Assemble, Act, Assert, with a comment describing the assertion.
  Unit and integration tests stay separate.
- **No log or error text in tests.** Assert on types, values and events, never on message strings.
  A failure is checked by its concrete error type; a test that cannot do that signals a refactor.
- **Data safety.**
  - Message content is stored in tap output but never printed in a terminal, chat log, test
    output or commit. Report counts and ids only.
  - Credential headers are redacted before anything is written.
  - Never open credential stores (`~/.codex/auth.json`, Cursor `ItemTable`, keychains).
  - Never write under agent folders (`~/.claude`, `~/.codex`, `~/.cursor`).
  - Never install the CA into a trust store. Agents get it through their own environment
    variables (`CODEX_CA_CERTIFICATE`, `NODE_EXTRA_CA_CERTS`).
- **Small code.** Functions with more than 3-4 arguments take a context struct. Delete dead code;
  a function only a test calls is dead, so delete both. Encapsulate state: global mutable state
  needs the user's confirmation. A "utility" module signals an undefined domain.
- **Verify agent output.** Validate and test it as if a new hire who has not read these rules wrote
  it.
- **Fix stale docs** when you find them during work.
- **Pinned dependencies.** Every version is exact (`=x.y.z`) and at least two weeks old. Prefer
  libraries that are actively maintained and have verifiable production users.
- **Bounded runs.** Wrap long commands in `timeout` (default 300 s, never above 600 s). A real
  agent run through the proxy uses a harmless prompt, at most 4 calls per task, and `</dev/null`.
  On a timeout, stop and report; do not retry bigger.
- **Disk.** Debug builds only. Delete scratch tap files and merged worktrees promptly.
- **Name what an id points at.** Follow every bead, PR or issue id (`#22`, `kaiser-soze-7ug`) with
  a few-word description in parentheses, for example `kaiser-soze-7ug (graph edges)`. The reader
  often does not remember the id, so it should say what the item is at a glance.

## Git and worktrees

The default branch is `main`. Forgejo `Laurel` is its local upstream and the default push
target; `origin` and the `gh` CLI remain GitHub. Fetch the target remote first: `git fetch
Laurel` for a Forgejo PR, or `git fetch origin` for a GitHub PR. Use that remote's main
as the lane base, not a possibly stale/ahead local main. Stop/report local main divergence.
For Forgejo, first push with `git push -u Laurel <branch>`. For GitHub, explicitly
`git push -u origin <branch>` and set `git config branch.<branch>.pushRemote origin` so
later plain pushes stay there. Existing GitHub branch push settings remain intact.
Only main is synchronized, with ordinary fast-forwards; never force to resolve divergence.
PR metadata is independent, so link a Forgejo PR in the coordinating GitHub issue.

Before the first edit, create a lane worktree from the repo root with
`git worktree add .claude/worktrees/<lane> -b worktree-<lane> <target-remote>/main`
(`Laurel` or `origin` as selected above), enter it, and confirm the
branch is `worktree-<lane>`. This setup is required even when commits or pushes are not authorized;
it does not authorize either. `.claude/worktrees/` is ignored by `.gitignore`.

Each commit message is one plain sentence, with no attribution lines. `CLAUDE.local.md` is never
committed.

Integrate by fetching and rebasing the lane onto the same target remote's `main`, running
the gate, and opening a pull request. Merge
only after all CI checks pass. Commit and code push require the user's request; report proposed
commands at handoff otherwise.

Beads data does not stay local, and syncing it needs no request. It lives on GitHub `origin`
(`refs/dolt/data`) and pushes automatically. Once per clone, run `bd bootstrap`,
`bd hooks install --beads` and `bd config set dolt.auto-push true`. Run `bd dolt pull` before
starting work and `bd dolt push` at handoff. The repository is public, so never put secrets,
private hosts or message content in issues or memories. This does not authorize code commits or
code pushes. This section overrides the generated Beads blocks below where they differ.

Use local independent reviews, not GitHub-triggered reviews. Never post `/review` or other bot
review commands, trigger review bots, or dispatch review workflows. Read existing automatic
CodeRabbit feedback without retriggering it; fix and resolve its findings when the user asks.

## Beads

For task tracking, persistent project memory, or implementation handoff, read
[the Beads skill](.agents/skills/beads/SKILL.md) and run `bd prime` first. The Git and worktrees
section above governs commit and sync authority.


<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:46cd31e7 -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/core-concepts/sync-concepts.md for details and anti-patterns.

## Agent Context Profiles

The managed Beads block is task-tracking guidance, not permission to override repository, user, or orchestrator instructions.

- **Conservative (default)**: Use `bd` for task tracking. Do not run git commits, git pushes, or Dolt remote sync unless explicitly asked. At handoff, report changed files, validation, and suggested next commands.
- **Minimal**: Keep tool instruction files as pointers to `bd prime`; use the same conservative git policy unless active instructions say otherwise.
- **Team-maintainer**: Only when the repository explicitly opts in, agents may close beads, run quality gates, commit, and push as part of session close. A current "do not commit" or "do not push" instruction still wins.

## Session Completion

This protocol applies when ending a Beads implementation workflow. It is subordinate to explicit user, repository, and orchestrator instructions.

1. **File issues for remaining work** - Create beads for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Handle git/sync by active profile**:
   ```bash
   # Conservative/minimal/default: report status and proposed commands; wait for approval.
   git status

   # Team-maintainer opt-in only, unless current instructions forbid it:
   git pull --rebase
   bd dolt push
   git push
   git status
   ```
5. **Hand off** - Summarize changes, validation, issue status, and any blocked sync/commit/push step

**Critical rules:**
- Explicit user or orchestrator instructions override this Beads block.
- Do not commit or push without clear authority from the active profile or the current user request.
- If a required sync or push is blocked, stop and report the exact command and error.
<!-- END BEADS INTEGRATION -->

<!-- BEGIN BEADS CODEX SETUP: generated by bd setup codex -->
## Beads Issue Tracker

Use Beads (`bd`) for durable task tracking in repositories that include it. Use the `beads` skill at `.agents/skills/beads/SKILL.md` (project install) or `~/.agents/skills/beads/SKILL.md` (global install) for Beads workflow guidance, then use the `bd` CLI for issue operations.

### Quick Reference

```bash
bd ready                # Find available work
bd show <id>            # View issue details
bd update <id> --claim  # Claim work
bd close <id>           # Complete work
bd prime                # Refresh Beads context
```

### Rules

- Use `bd` for all task tracking; do not create markdown TODO lists.
- Run `bd prime` when Beads context is missing or stale. Codex 0.129.0+ can load Beads context automatically through native hooks; use `/hooks` to inspect or toggle them.
- Keep persistent project memory in Beads via `bd remember`; do not create ad hoc memory files.

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/core-concepts/sync-concepts.md for details and anti-patterns.
<!-- END BEADS CODEX SETUP -->
