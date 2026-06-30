# ORCA Goal Runner

Bounded /goal loops, packs, readiness scoring, progress, and handoff state.

This repo is one standalone tool extracted from [ORCA](https://github.com/henryvn27/orca-framework). ORCA should reference and install this tool; it should not keep this tool bundled forever.

## What It Provides

- `goal-loop`
- `loop-packs`
- `readiness-score`

## Install

```sh
git clone https://github.com/henryvn27/orca-goal-runner.git
cd orca-goal-runner
```

## Verify

```sh
test -f bin/orca && test -f commands/orca-goal.md && test -f skills/orca-goal-mode/SKILL.md
```

## ORCA Catalog

Machine-readable metadata lives in [orca-tool.json](orca-tool.json).

## Source

Initial extraction paths from ORCA:

- `bin/orca`
- `commands/orca-goal.md`
- `skills/orca-goal-mode`
- `scripts/check-goal-smoke.sh`
- `.orca/packs`

## Proof

See [PROOF.md](PROOF.md).

## Progress HTML

This repo has a root [progress.html](progress.html) status surface.

Agent rule: if `progress.html` exists, update it after meaningful lifecycle changes and before final response. Keep the current goal, Do next, progress bar, latest update, slice/chunk states, timestamps, next actions, and verification evidence current. Do not install hooks, watchers, daemons, or wrappers.
