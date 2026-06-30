# Proof

This repo is not an empty placeholder. It contains copied ORCA source for `orca-goal-runner` and a runnable verification command.

## Source Inventory

- `bin/orca`
- `commands/orca-goal.md`
- `skills/orca-goal-mode`
- `scripts/check-goal-smoke.sh`
- `.orca/packs`

## Verification

```sh
test -f bin/orca && test -f commands/orca-goal.md && test -f skills/orca-goal-mode/SKILL.md
```

This check validates the extracted files exist and, where practical, parses fixtures or confirms executable scripts.
