# Packaging: why one plugin, and how to split it later

## Current shape

`sdlc-standards` is a Claude Code plugin marketplace hosting a single plugin, `sdlc`.

```
sdlc-standards/
├── .claude-plugin/
│   └── marketplace.json      # catalog: lists the plugins in this repo
└── plugins/
    └── sdlc/
        ├── .claude-plugin/
        │   └── plugin.json   # the plugin's own manifest
        ├── hooks/
        │   ├── hooks.json                # SessionStart + PreToolUse wiring
        │   └── check-docs-before-pr.mjs  # PreToolUse: blocks direct PR
        │                                 # creation when the diff skips the gate
        ├── scripts/
        │   └── ensure-installed.sh  # vendorable self-heal, see below
        ├── templates/
        │   └── pull_request_template.md  # vendorable, see documentation.md#the-pr-template
        ├── standards/        # layer 1 — principles prose
        └── skills/           # layer 2 — executable, stack-specific
```

The `SessionStart` hook globs `standards/*.md` rather than naming files, so a new topic
file ships by being added to the directory — there is no second place to remember to
edit. Files are concatenated in filename order; each carries its own `#` heading, so
order is presentation only. Keep each file single-topic and small, for the same reason
the standard asks projects to: focused context is what an AI assistant reads well.

The `PreToolUse` hook is a third thing again — not prose, not a skill, but a **backstop**.
`create-pr` is how a session is meant to satisfy the docs-before-PR gate, but a skill is
advisory: nothing stops a session from calling a PR-creation tool directly instead of
routing through it, which is exactly what happened in carpooled on 2026-08-21 (twice, in
the same session, on the same PR). The hook doesn't care which path was taken — it checks
the outcome, whether the diff going into the PR touches `docs/` or `README.md`, and blocks
the call if not. See [Enforcement](#enforcement-the-pretooluse-docs-before-pr-gate) below
for exactly what it covers and how to loosen it. Fails open whenever it can't be sure (no
`docs/` directory, not a git repo, no determinable base branch) — a false block teaches a
session to route around the hook, which is worse than an occasional miss.

`skills/` ships `new-branch` and `create-pr`, generalized from a real adopter's local
implementation (see the sdlc-standards README's audit 3) rather than designed from scratch.
`create-pr` detects whether `gh` is on `PATH` and falls back to a GitHub MCP tool
(`mcp__github__create_pull_request`) when it isn't — some Claude Code environments (the
web, other remote sessions) have no `gh` CLI at all.

`skills/` also ships `ship`, which chains the other two with a code review, a fix round and a
merge on green CI. It sets `disable-model-invocation: true`, so it runs only when a user types
`/sdlc:ship` and never starts on its own.
It runs its orchestration on `sonnet` and delegates code mapping, implementation slices and
mechanical fixes to cheaper-model subagents, in parallel where the work is independent.

A consuming project opts in with two keys in `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "sdlc-standards": {
      "source": { "source": "github", "repo": "fsamuels/sdlc-standards" }
    }
  },
  "enabledPlugins": { "sdlc@sdlc-standards": true }
}
```

Nothing is copied into the project. Skills resolve as `/sdlc:<name>`, and the
standards prose arrives via the `SessionStart` hook.

**One plugin is the right call while there is one stack and one author.** Every
consuming project wants all of it, so splitting would add manifests and version
numbers to maintain without giving anyone a choice they'd actually exercise.

## Known gap: intermittent auto-install failure

Observed in carpooled on a fresh Claude Code Web / remote session: the project's
`.claude/settings.json` declared `extraKnownMarketplaces` + `enabledPlugins` correctly, but
neither synced — `claude plugin list` showed nothing installed and `claude plugin
marketplace list` showed no marketplaces configured, until installed by hand:

```bash
claude plugin marketplace add fsamuels/sdlc-standards
claude plugin install sdlc@sdlc-standards
```

A second fresh session on the same project, same settings, loaded correctly with no manual
step. **This is intermittent, not deterministic** — it will pass a one-off test and then
fail in the field, which is worse than a failure that's always reproducible. Root cause not
found yet; treat this as a durable mitigation, not a fix.

**This failure is also silent — no error, nothing to notice — which is what makes it
worse than merely intermittent.** [carpooled#116](https://github.com/packagedeallabs-ship-it/carpooled/pull/116),
a legitimate code change, merged with zero files touched under `docs/` or `README.md` — the
docs-before-PR `PreToolUse` hook simply wasn't there to block it, because the plugin
silently wasn't installed in that session. Nobody noticed until an unrelated PR
(carpooled#118, opened independently to fix the same underlying gap) surfaced it weeks
later. **This is why vendoring the self-heal script is step 1 of every adoption as of
2026-09-06, not an optional step 7 added reactively after a project happens to hit the
failure** — there is no reliable way to detect this failure without the hook already in
place, so waiting for a visible symptom means some window of undetected exposure by
design.

**Mitigation: a self-healing `SessionStart` hook in the consuming project.** This has to
live in the *consuming project's own* `.claude/settings.json`, not in this plugin's
`hooks/hooks.json` — the whole failure mode is that the plugin isn't installed yet, so a
hook shipped inside it can't run early enough to fix it. Vendor a copy of
[`plugins/sdlc/scripts/ensure-installed.sh`](../plugins/sdlc/scripts/ensure-installed.sh)
into the consuming project (e.g. as `scripts/ensure-sdlc-plugin.sh`) rather than hand-rolling
one — the same reasoning as vendoring `check-links.mjs` in `standards/documentation.md`:
it's ~40 dependency-free lines, and a shared package would be overkill for something that
has to run before any plugin is available to provide it.

Wire it into the consuming project's `.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash \"${CLAUDE_PROJECT_DIR}\"/scripts/ensure-sdlc-plugin.sh"
          }
        ]
      }
    ]
  }
}
```

The script is a no-op (exits immediately, no output) when the plugin is already installed,
so it's safe to run on every session start. When it isn't, it adds the marketplace and
installs the plugin, logging what it did to stderr. See
[`docs/upgrading.md`](upgrading.md) for the full self-contained prompt to add this to an
existing project.

**A plugin the hook just installed isn't necessarily usable in that same session.**
Verified 2026-09-06: skills are enumerated at session start, so a plugin installed mid-session
by this hook does not make its skills invocable until either a fresh session starts, or
`/reload-plugins` is run in the current one — the script's own output says so. Don't assume
`/sdlc:create-pr` is available just because the hook reported a successful install; check for
the skill (or run `/reload-plugins`) before relying on it in the same session.

## Enforcement: the PreToolUse docs-before-PR gate

[`plugins/sdlc/hooks/check-docs-before-pr.mjs`](../plugins/sdlc/hooks/check-docs-before-pr.mjs),
wired into `hooks.json` under two `PreToolUse` matchers, blocks a session from opening a PR
by a path that skips `/sdlc:create-pr` entirely:

- **`matcher: "Bash"`** — inspects the command; only acts when it matches `gh pr create`.
- **`matcher: "mcp__.*create_pull_request.*"`** — catches the MCP-only path (no `gh` CLI),
  e.g. `mcp__github__create_pull_request`.

**What it actually checks is the diff, not which path was used.** If the diff going into
the PR touches nothing under `docs/` or the root `README.md`, and the PR body/description
carries no `## Docs updated` heading containing "None needed", the call is denied with a
`hookSpecificOutput: { permissionDecision: "deny", permissionDecisionReason: "…" }` pointing
at `/sdlc:create-pr`. This is why it doesn't block `create-pr`'s own final step: by the time
that step runs, the diff already contains whatever doc updates the skill's earlier steps
made (or the skill's own PR body already states "None needed").

**Fails open, always,** when it can't be sure: no `docs/` directory in the repo (standard
not structurally adopted there), not a git repo, no determinable base branch (`origin/main`
or `origin/master`), or nothing in the diff yet. A project without `docs/` is entirely
unaffected by this hook.

**If it's ever too aggressive for a project's workflow** — a legitimate PR pattern this
gate keeps catching by mistake — the fix belongs in the script's fail-open conditions or the
override phrase convention, not in disabling the hook per project. Open the disagreement
here (see [the standard's own guidance on this](../README.md#applying-this-to-a-project))
rather than carrying a local override; a hook that a project routes around silently is worse
than one that's occasionally wrong in a visible, fixable way.

## Enforcement: the PreToolUse worktree requirement

[`plugins/sdlc/hooks/require-worktree.mjs`](../plugins/sdlc/hooks/require-worktree.mjs), wired
into `hooks.json` under one `PreToolUse` matcher (`Edit|Write|NotebookEdit|MultiEdit|Bash`),
denies work in a repo's *primary* checkout, per
[`core.md`](../plugins/sdlc/standards/core.md#local-sessions-one-worktree-each).

- **File edits:** the target path's repo is checked, not the session's cwd, so editing a file
  in a sibling worktree by absolute path from the primary checkout is allowed, and files
  outside any repo (memory files, scratch directories) are untouched.
- **Bash:** only `git` commands that change the working tree or index (`commit`, `add`,
  `switch`, `checkout`, `merge`, `rebase`, `reset`, `stash`, …). Read-only git, `fetch`, `push`,
  `branch` and `git worktree …` pass, because creating the worktree must be possible from the
  primary checkout.
- **Keeping main current:** `git switch main|master` and `git pull --ff-only [origin main|master]`
  pass, in exactly those forms, for `/sdlc:sync-main`.
- **Primary vs linked:** `git rev-parse --git-dir` equals `--git-common-dir` only in the
  primary checkout.
- **Fails open** when it can't be sure: not a git repo, a path outside a repo, a remote session
  (`CLAUDE_CODE_REMOTE` set), a command containing `cd` or `git -C` (the real target isn't the
  cwd), or `SDLC_ALLOW_PRIMARY_CHECKOUT=1`. A command like `cd ../wt && git commit` is therefore
  allowed even when the cwd is the primary checkout, which makes this a backstop for the common
  mistake rather than a security boundary.
- **Unverified assumption:** `CLAUDE_CODE_REMOTE` as the remote-session signal is from memory,
  not tested against a web session. If remote sessions get blocked, that's the first thing to
  check.

## Versioning

The plugin is versioned `MAJOR.MINOR.PATCH` in
[`plugin.json`](../plugins/sdlc/.claude-plugin/plugin.json), the only place the number lives.
The bump is decided by **adopter impact**: what a consuming project's agents will now do
differently, or what its maintainers may need to act on. Not by diff size, and not by how
much of the repo the PR touched.

| Bump | When | Examples |
| --- | --- | --- |
| **Minor** | The change adds or alters behavior, a rule, a script, a skill or skill step, a hook, or a stated requirement — anything an adopter might need to adopt, vendor, or react to. Also new guidance in `standards/`, since it is injected into every adopter's sessions. | 0.7.0 `/sdlc:ship`; 0.8.0 subagent delegation; ID-collision stopgap (new rule, new script, new CI requirement); worktree rule in `core.md` |
| **Patch** | The change fixes wording, a typo, a link, or an example, or repairs behavior to match what was already documented. Nothing an adopter does should change. | Correcting a broken anchor; fixing a skill step that contradicted its own description; README-only clarifications |
| **Major** | A change that breaks adopters who did nothing wrong: removing or renaming a skill, a standards file, or a hook, or changing a rule so existing compliant projects now fail it. | None yet; the plugin is `0.x`, so breaking changes are called out in the CHANGELOG entry until 1.0 |

Working rules:

- **Bump in the PR that makes the change**, and add the CHANGELOG entry under the same
  version. A PR that changes only files outside the shipped plugin (`docs/`, `README.md`,
  `CONSUMERS.md`) doesn't bump at all unless it changes a rule adopters follow.
- **When in doubt, go up.** An under-bump hides a change adopters needed to see; an over-bump
  costs one line in a changelog.
- **Concurrent PRs.** Two open PRs will often claim the same next number. Whichever merges
  second renumbers its own version and CHANGELOG heading when it syncs `origin/main`. A
  released number is never reused or edited, in the same spirit as the ID rule in
  `documentation.md`.
- **History isn't rewritten.** Releases before this policy keep the numbers they were given;
  0.8.1 and 0.8.2 would have been minors under it.

## When to split, and how

The marketplace catalog can list several plugins from this same repo — each entry
just points at a different `./plugins/<name>` directory. Splitting is a change to
`marketplace.json` plus moving directories; it does not require a new repo.

The cost is real and worth naming up front: each additional plugin is its own
manifest, its own `version` field to bump, and one more line in every consuming
project's `enabledPlugins`. A rename of a plugin breaks the `enabledPlugins` key
in every project that references it.

### Option A — split by layer

`sdlc-standards` (prose + hook) and `sdlc-workflow` (skills + enforcement hooks).

Split here when a project wants the principles without the tooling — most likely
when a repo is on a stack the skills don't understand, so `/sdlc:create-pr`'s
lint/typecheck/build assumptions don't hold, but the branch and documentation
rules still should. This is the two-layer model expressed as packaging.

### Option B — split by stack profile

`sdlc-core` plus per-stack profiles: `sdlc-ts-supabase`, `sdlc-python`, and so on.

Split here when a second stack arrives and the concrete commands diverge — the
moment a skill needs `if TypeScript … else …` branching inside it is the signal.
Until then a profile plugin would have exactly one member and no siblings to be
chosen against.

### Option C — split by audience

A public plugin and a private one, if any part of the standard ever becomes
client- or employer-specific.

Note that private marketplace repos require git credential setup on every machine
and in CI, which the current public repo avoids entirely. Don't take this on
without a concrete reason.

## Deciding

Prefer one plugin until a split resolves a problem you've actually hit. The
trigger for each option above is written as an observable event, not a
prediction — wait for the event.
