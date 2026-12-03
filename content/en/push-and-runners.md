---
title: "Push gate and runners"
weight: 50
---

# Push gate and runners {#push-gate-and-runners}

## The pre-push hook asks the budget gate

Since **v0.85.0**, `git-pre-push-guard` runs `budgetgate pre-push <remote> <url>`
with the same refs on standard input as git gave the hook; a non-zero exit
refuses the push. The waiver `BUDGETGATE_SKIP=<reason>` (three or more
non-blank characters) is judged by `budgetgate` itself: the guard only passes
the environment on. A `budgetgate` that is missing or not executable refuses the
push, because the gate fails closed.

Two ways around the hook are closed in `gitpush`: it refuses `--no-verify`, and
it refuses any `core.hooksPath` (global, local, or the effective value, unset
included) other than `~/.config/git/hooks`. `hookcheck` probes the guard with a
stub `budgetgate` and flags a hook copy older than this change as STALE.

## Removing an offline runner through the API

Since **v0.86.0**, `ghrunner remove --org O --id N [--name X]` deletes an
offline runner registration with no `--host` and no ssh. It is for the case
where the machine is already gone (a GARM-managed VM was deleted) and GitHub
keeps the entry.

- It reads the runner first and refuses, sending no `DELETE`, when the runner is
  not found, cannot be read, has another id, is not `offline`, is `busy`, or its
  name differs from `--name`.
- It then deletes (204), reads again and requires a 404.
- The token comes from `~/.github-token` only.
- `gh api -X DELETE orgs/O/actions/runners/N` is refused by the Bash guard,
  which names `ghrunner remove`.
