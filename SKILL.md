---
name: diagnosis-writeup
description: Use when writing up a finished investigation for people who have already guessed at the cause — an incident thread, a postmortem, a bug RCA, a "why did X happen" reply, a regression report. Symptoms: someone in the thread has already named a suspect, or blamed the platform; the real cause has more than one necessary part; you are about to type "Root cause:" followed by a single thing.
---

# Diagnosis Writeup

## Overview

Five beats, in order. Measured against a no-guidance control, models already produce three of
them unprompted. **This skill exists for the two they drop** — and dropping them is a correctness
failure, not a style one.

## The contract

Your writeup has these five parts, in this order:

1. **Gist** — the verdict, one or two sentences. If the thread already has a suspect, name what it
   is *not* here.
2. **The interaction** — how the parts compounded. Required whenever the cause has more than one leg.
3. **Facts** — what you observed. One bullet per independently checkable claim.
4. **Myths** — one bullet per wrong theory alive in the room, each opening `Not "…"`.
5. **Fix** — the actions. Include "no action needed" for anyone the investigation cleared.

Beats 1, 3 and 5 you will write anyway. Spend your attention on 2 and 4.

## Beat 2 — The interaction

**The necessity test:** for each part of the cause, ask *"if I remove this one, does the bug go
away?"* If the answer is yes for more than one part, you have a **conjunction**, not a root cause.

When you have a conjunction, write the interaction beat and **do not use the phrase "root cause"** —
there isn't one. State that each leg is necessary and none is sufficient.

This matters because collapsing a conjunction is not a harmless simplification. Promoting one leg
to "the cause" leaves the others needing an explanation, and the explanation gets invented. Measured
in baseline testing, 2 of 4 writeups fabricated a causal mechanism for the demoted leg — turning a
necessary condition into a frequency multiplier, and inventing per-run randomness that no evidence
supported. Both read as confident and both were wrong.

## Beat 4 — Myths

A reader arrives holding a theory. If your refutation is a bullet inside "what I checked", they have
to find their own theory in a methods list — and they will keep the theory.

Give each live wrong theory its own bullet, in its own section, phrased as the reader holds it:

```
Myths
• Not "CI is just unreliable lately" — the provider status page was clean all week, and the same
  job is 20/20 green on the other runner architecture.
• Not the snapshot test added on Tuesday — reverted it with the failing arch still forced:
  5/20 green, unchanged.
```

Sources of live theories: what people actually said in the thread, the obvious-but-wrong single
cause, and the theory *you* held before the evidence turned. Include a myth only if someone
plausibly believes it — an invented myth is padding.

Name the theory, not the person who holds it. "Not the snapshot test" lands; "not Dana's snapshot
test" makes a colleague the subject of a public correction.

## Quick reference

| Beat | Required when | Failure if dropped |
|---|---|---|
| Gist | always | verdict buried under methodology |
| The interaction | cause has 2+ necessary legs | conjunction collapses; mechanism gets invented |
| Facts | always | assertion without evidence |
| Myths | any wrong theory is live | reader keeps their theory |
| Fix | always | diagnosis with no landing |

## Common mistakes

- **"Root cause:" on a conjunction.** Run the necessity test first.
- **Myths that nobody holds.** Refute live theories, not strawmen.
- **Refutations hidden in the evidence list.** They need their own section to land.
- **Correcting your own earlier post inside the beats.** State the mechanism as it is; the arc should
  read forward, not narrate your revisions.

## When NOT to use

- Nobody has speculated — no live theory means no Myths beat, and it's just a report.
- Single-leg cause with no thread history — say it in a sentence.
- The investigation isn't finished. This is a reporting format, not a thinking one.

## Related

- [supercomment](https://github.com/evnchn-agentic/supercomment) — for GitHub specifically: this
  skill sets the argument, that one sets the folding and evidence density. They compose.
- [chengyu-lost-sheep-repair-fence](https://github.com/evnchn-agentic/chengyu-skills/tree/main/chengyu-lost-sheep-repair-fence)
  — the Fix beat should fix the cause, not only the damage.
