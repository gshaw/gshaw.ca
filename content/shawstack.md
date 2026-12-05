---
title: shawstack
description: Command reference for shawstack.
hide_header: true
hide_footer: true
---

<!-- cspell:ignore shawstack totry toship sarduty redline gpx sd eli5 -->

# shawstack

```text
issue → spec write → pr build → try → merge or ship
totry and toship run that whole line from one thread; fast skips issue and spec

Plan     issue, spec, next, redline
Build    totry, toship, pr, try
Review   vet
Land     rebase, merge, ship
```

## totry

Take an idea in this thread to a PR to try.

```text
totry              issue, spec, build, Sol's review, then run it to try
totry fast         no issue or spec: build from the idea's own words
totry fast: idea   fast, with the idea as written here
totry fast sarduty build in another repo: a new thread in its project runs it
totry 1131         start from that issue
totry help         this

Leaves the PR open. Next: toship 1131, or say what to change.
```

## toship

Take an idea in this thread to production.

```text
toship             issue, spec, build, Sol's review, then merge and release
toship fast        no issue or spec: build from the idea's own words
toship fast: idea  fast, with the idea as written here
toship fast sarduty build in another repo: a new thread in its project runs it
toship 1131        start from that issue
toship help        this

Asks you only when a step can't go on. Say "stop" in this thread to end it at the next step.
```

## issue

File a GitHub issue from a conversation, then show it.

```text
issue                  file from this thread, in this repo
issue sarduty          the same, filed in another of Gerry's repos
issue <thread link>    file from another T3 thread (add a repo name to file it elsewhere)
issue help             this

Files without asking, unless it finds one already filed. Wrong one? Say so and it's edited or deleted.
```

## spec

Write an issue's spec, reviewed by Sol, pinned on the issue.

```text
spec write 111          write it, have Sol review the draft, then post and pin it (another repo: spec write bunter 111)
spec write 111 quick    write it and pin it, no review
spec write 111: note    the next version, changed as the note says, reviewed the same way
spec review 111         review the pinned spec again: after a hand edit, a quick write, or another writer's spec
spec help               this
```

## pr

Build a PR from a spec, and review it with Sol.

```text
pr build 111         build issue 111 from its pinned spec, open the PR, and review it with Sol
pr build 111 quick   build it and open the PR, no review
pr build fast <file> build from a brief, no issue or spec (totry and toship's fast lane)
pr review 1126       Sol vets the PR each round and posts; this thread fixes and pushes (another repo: pr review sarduty 1126)
pr review            this thread's PR: after changes made outside a loop, a quick build, or a PR built another way
pr help              this

3 rounds at most, and a 4th that only checks round 3's fixes. Stops early on an approval, and stops for you on a finding that won't settle or a product choice.
```

## try

Run a PR exactly as built, and list what to click.

```text
try              this thread's PR
try 1126         that PR (another repo: try sarduty 1126)
try help         this

Never rebases or pushes. Says how far behind main it is; rebase 1126 brings it up.
```

## vet

Review a PR, post the verdict, fix what it finds.

```text
vet                    this thread's PR: only what changed since the last vet
vet 123                PR 123 (another repo: vet sarduty 123)
vet full               read the whole PR again
vet stack 123          the stack ending at 123, as one unit
fix                    every open finding but the Skips and Not a bug: one commit each, push, vet the new head
fix 1, 4               just those (fix 4: Y takes a Propose's other choice)
drop 4: reason         overrule a finding and recount the verdict
later 4                move a finding to a follow-up issue and recount
vet 123 dry            review in chat only; post nothing
vet 123 dry json f     the same, and write the result as JSON to f
post                   post the last dry vet (same head only)
vet help               this

Verdicts   ✅ Approved · ⚠️ Should fix · 🚨 Must fix

fix, drop and later read the PR's latest vet, so they work from any thread.
```

## rebase

Rebase a PR or its stack onto main, push, and wait for CI.

```text
rebase           this thread's PR, and the stack it's in
rebase 1126      that PR (another repo: rebase sarduty 1126)
rebase help      this

Asks you only for a conflict that needs a judgement call.
```

## merge

Rebase if behind, wait for CI, squash-merge, and watch main.

```text
merge              this thread's PR
merge 1126         that PR (another repo: merge sarduty 1126)
merge 1126 anyway  without vet's approval: a quick build, a revert
merge help         this

If the merge turns main red: rerun once, then revert and try one fix through Sol's review.
Asks you only when that runs out. Say "stop" in this thread to end it at the next step.
```

## ship

Merge, then release: a deploy on the web, a TestFlight build on iOS.

```text
ship               this thread's PR
ship 1126          that PR (another repo: ship sarduty 1126)
ship 1126 anyway   without vet's approval
ship main          release main as it is: an iOS build after a few merges, or a retry
ship help          this

A failure gets one retry, or a revert and one fix. Asks you only when that runs out.
Say "stop" in this thread to end it at the next step.
```

## next

```text
next                   plan for what's in flight and what to start
next widget            the same, focused (e.g. "just the PRs")
```

## redline

```text
redline <what>         mockups or design options, shown inline
redline 1126           marked screenshots for that issue or PR
```

## Everyday

```text
shawstack              this cheat sheet, in the thread
shawstack ship         one skill's commands
eli5                   say the last answer again, plainly
eli5 <what>            explain that plainly
max <request>          run this one turn at max effort
am                     pull forwarded mail into this repo's Inbox/
am send                send mail from the agent address
gpx-tour <trip>        walking-tour GPX from a trip plan, hours checked
sd-chores              three SAR Duty chore lines from today's merged PRs
sd-chores yesterday    or a date, e.g. 2026-10-26
```

`review-loop` and `to` are never typed: `spec review`, `pr review`, `totry` and `toship` run them.
