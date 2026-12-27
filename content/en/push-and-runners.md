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

## Pushing the id of an unpublished security advisory

Since **v0.89.0**, `git-pre-push-guard` refuses a push to a public GitHub
repository when the pushed text carries the id of a GitHub security advisory
(`GHSA-…`) that is not published. The id of a draft advisory is embargoed:
writing it in a commit message, a file, a tag, a path or a branch name would
leak it. The guard reads the commits the remote does not hold yet, in their
messages, diffs, tags, trees, paths and ref names (deleted refs too). A push to
a private repository is not judged.

An id passes when it reads as **published**, by any of these, asked in this
order:

- **The pushed repository's own advisory.** `GET /repos/{owner}/{repo}/security-advisories/{id}`
  answers with that id and a `published_at` that is set.
- **GitHub's global advisory database.** `GET /advisories/{id}` answers 200,
  and, since **v0.99.1**, its body names that id and carries a `published_at`.
  A 200 without both (another id, no `published_at`, a body that is not JSON)
  is unread: the id is refused, and the last two sources are not asked.
- **A repository cited by its advisory URL** (since **v0.93.0**). When the
  pushed text cites the advisory as
  `https://github.com/<owner>/<repo>/security/advisories/GHSA-…`, the guard
  asks that repository for the advisory, and it counts when the answer names
  the id with a `published_at`. So an advisory published in another
  organisation can be cited.
- **The same organisation's advisories** (since **v0.92.0**). The organisation's
  list of repository advisories holds the id with a `published_at`, so an
  advisory published in a sibling repository passes. Only organisation owners
  and security managers can read that list; anyone else gets 403 or 404, and
  the push stays refused.

Everywhere, a `published_at` counts only when it is an RFC 3339 date-time, as
GitHub's schemas type it (since **v0.99.1**); a blank or any other text is no
evidence.

The last two are asked only after a **clean 404** from the global database.
Any other failure there (401, 403, rate limit, timeout) refuses the id without
asking them.

An answer the guard cannot read never counts as published: a 401, 403 or 404, a
rate limit, a timeout, a body over 8 MiB, an unreadable body, or the 30-second
deadline or the 10-request bound being reached. After an unread answer from the
pushed repository, the guard still asks the global database. An unread cited
repository does not stop the others from being asked. The push is refused if no
source shows the id as published. A draft advisory looks like a 404 to this
check, so it is refused too. A bare id with no URL is judged only against the
pushed repository, the global database and the organisation.

Other cases are refused as well. Two of them apply to a private repository
too: git cannot read what is being pushed, or a GitHub remote's path does not
read as `owner/repo`. Also refused: more than 20 distinct ids in one push, and
a repository whose visibility cannot be read (it is treated as public). A
remote reached through an ssh-config alias that is not spelled `github.com-…`
cannot be told from another host, so that push is not judged at all.

### When a push is refused

The message lists the commit and the place for each id (for a file, a line of
the commit's diff), never the id itself. The refusal for more than 20 ids
gives only its reason. There are three ways out:

- **Take the id out of every commit of the push.** Amend the commit, or rebase
  if it is an older one, then push again. A new commit that removes the id is
  not enough: the commit that introduced it is pushed too, so the same refusal
  comes back. It is not a false alarm, even though the id is no longer in your
  files. The override would publish the id, still in the history.
- **Publish the advisory first**, then push again.
- **Cite the advisory by its full URL** when it is already published in another
  organisation: `https://github.com/<owner>/<repo>/security/advisories/GHSA-…`.
  It passes when the global database answers a clean 404 and that repository
  answers with the id and a `published_at`. After a rate limit or a timeout,
  push again later.

The refusal also prints the single-command override that the project README
documents; use it only when the id is deliberately in the push.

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
