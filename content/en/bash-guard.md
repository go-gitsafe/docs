---
title: "The Bash guard"
weight: 40
---

# The Bash guard {#the-bash-guard}

`guard-bash` reads a command line before it runs and answers `allow` or `deny`.
A harness that runs shell commands on an operator's behalf calls it first, which
makes it the most exercised command in the module: on a machine that has it
wired in, every Bash call goes through it.

It is a guard on what a command *does*, not on who runs it. The rules exist
because a written instruction is not a control — someone has to remember it at
the moment they are busy doing something else.

## A refusal names what to do instead

A rule here is not finished when it can say no. Every refusal names the program
that does the same job properly: a GitHub write that must go through its own
fleet command is refused *and told which one*, and a command line that records a
status in a file is refused with the program that reports that status honestly.

A guard that only forbids teaches nothing and gets worked around. One that
names the replacement moves the work onto the tool that cannot get it wrong.

### The advice has a cost, so it is measured

Since **v0.84.0** a refusal names the *corrected command*, not just the
program, and `guardscan refusals` measures what a refusal really costs. Over
168 hours of transcripts it counted 14092 refused Bash calls, 2589 of them
followed by another refusal. The largest rule, the pipeline (4945 refusals,
1144 retried), had advised `cmd > /tmp/out.txt 2>&1` and then "read it": `/tmp`
is refused by the volatile-directory rule, and "then read it" on the same line is
refused by the read-back rule. The advice produced the next refusal.

Now `x | head -N` or `x | tail -N` gets the exact `brief -n N [--head] -- x`
line, any other pipeline is told to write to a durable file and read it on the
**next** call, and the read-back refusal prints a corrected line that is itself
asserted not to be refused. No rule was relaxed: only messages changed. A
transcript root that cannot be read is an error, never "no refusals".

## An escape where the form is sometimes right

Most rules carry one, as a single variable in front of one command:

```
GITSAFE_ALLOW_<RULE>=1 <the command>
```

It covers that command and nothing after it. The variable exists where the
refused shape is sometimes legitimate — a throwaway repository under a volatile
path, a backport deliberately started from an older base.

Some rules have none, deliberately. The rule added in **v0.61.0** for a
background command line that records its status in its output and exits with the
status of the trailing `echo` refuses with no variable at all: the correct form
already exists as a program, so an escape would only reopen the defect it was
written for. Where the right way is already one command away, "allow it anyway"
is not a missing feature.

### A message file in a shared scratchpad {#msgfile}

The `msgfile` rule (**v0.95.0**) has no variable either. Parallel agents of one
session share a scratchpad directory. One wrote a commit message there, another
ran `git commit -F` on the same file name, and the wrong text reached a public
pull request. Nothing failed, so nothing looked wrong.

The rule covers the options that read a message from a file, in `git` (`commit`,
`tag`, `merge`, `notes`, `commit-tree`) and in the fleet tools that write to
GitHub (`--body-file`, `--notes-file` and the like). It asks for three things:

- **The right place.** A file directly in the root of a scratchpad is refused.
  Write it under your own clone's `.git/`, or in a subdirectory only you use.
- **An absolute, literal path.** A relative path, `~` or `$VAR` is refused, not
  resolved.
- **A plain command.** Behind a wrapper, or in a shell string, a function or a
  subshell, a command that reads a message file is refused.

```
git commit -F /path/to/clone/.git/MSG     allowed
git commit -F msg.txt                     refused: relative path
timeout 60 git commit -F /path/to/MSG     refused: behind a wrapper
timeout 60 git commit -m "fix the test"   allowed: no file is read
```

It prevents accidents; it does not stop someone who wants to get round it. The
README lists what it does not follow.

## Judged against labelled command lines, not against opinion

Two commands keep the guard honest, and both work on real command lines rather
than on examples invented to pass:

- `hookcheck` replays a corpus of labelled command lines — each one marked
  `allow` or `deny` — through the guard and reports how many it answers wrongly,
  in both directions. A false refusal counts exactly as much as a miss, because
  a guard that refuses correct work is one people route around.
- `guardscan --rule <name>` replays a single rule over a body of command lines,
  which is how a new rule's over-refusals are measured **before** it lands
  rather than discovered afterwards.

A rule that reads shell text is also asked of the shells themselves: the oracle
runs `bash`, `dash` and `zsh`, so what a grammar permits and what a production
shell actually runs cannot quietly diverge. A runner missing one of those shells
fails the oracle by name instead of reading as a pass.

## Why this page does not list the rules

For the same reason the API is not copied here: a hand-kept list of a moving
thing becomes a second copy to go stale, and the first thing anyone would notice
is that it disagrees with the tool.

The [`gitsafe` README](https://github.com/go-gitsafe/gitsafe#guard-bash-and-why-a-written-rule-was-not-enough)
has one section per rule, each with the measurement that caused it — the command
line that was really typed, what it really did, and what now refuses it.
