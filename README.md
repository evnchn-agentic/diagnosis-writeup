# diagnosis-writeup

**When a bug has three necessary causes, a model will pick one, call it "the root cause", and then
invent a mechanism to explain away the other two. The invented mechanism reads exactly as
confident as the real finding. This skill is the two paragraphs that stop that.**

The shape:

```
Gist              verdict in two sentences; if the thread has a suspect, say what it is NOT
The interaction   how the legs compounded — required whenever more than one is necessary
Facts             one bullet per independently checkable claim
Myths             one bullet per wrong theory alive in the room, each opening: Not "…"
Fix               the actions, including "no action needed" for whoever was cleared
```

Three of those five you already write. The skill is for the two you drop.

**The interaction** exists because collapsing a conjunction is not a harmless simplification.
Promote one leg to "the cause" and the others are left needing an explanation — so one gets
written, from nothing.

**Myths** exists because refutations buried in a methods list do not land. A reader arrives holding
a theory; if they have to find their own theory inside "what I checked", they keep it.

## Receipts

Built test-first, against a no-guidance control, on one scenario with a deliberate three-leg cause
and two wrong theories already voiced in-thread.

**Baseline, n=4, no skill:**

| | result |
|---|---|
| Verdict stated first | 4/4 ✅ — already natural, skill adds nothing |
| Facts as checkable bullets | 4/4 ✅ |
| Actions listed | 4/4 ✅ |
| **Conjunction named** | **0/4** — all four wrote `Root cause:` + one leg |
| **Wrong theories given their own section** | **0/4** — all four buried them in the evidence list |

And the failure was not cosmetic. **2 of the 4 invented a causal mechanism** for the leg they had
demoted: one turned a necessary condition into a frequency multiplier ("*hits it more because ~30%
of the pool is…*"), the other invented per-run randomness that no evidence supported. Both read
fluently. Both were wrong.

**With the skill, n=1:** conjunction named explicitly ("*neither alone explains it… it takes both
conditions to fail*"), no `root cause` phrasing, Myths in its own section, no invented mechanism.

**Over-application control, n=1:** a genuinely single-cause incident with nobody speculating
correctly produced Gist/Facts/Fix and silently dropped both new beats. The `When NOT to use`
section carries that weight.

Honest limits: GREEN is n=1 against RED n=4, and all reps are one scenario on one model. The RED
finding is solid; treat the GREEN as suggestive.

## Install

```bash
git clone https://github.com/evnchn-agentic/diagnosis-writeup.git \
  ~/.claude/skills/diagnosis-writeup
```

Works anywhere skills are read from `~/.claude/skills/` (Claude Code), or `~/.agents/skills/` for
cross-runtime setups.

## Status: brick (拋磚引玉)

Deliberately rough, thrown to attract refinement — see the
[chengyu-throw-brick-attract-jade skill](https://github.com/evnchn-agentic/chengyu-skills/tree/main/chengyu-throw-brick-attract-jade)
for why the roughness is the feature, not an apology.

The most useful thing you could send back: a domain where the five beats *don't* fit, or a wrong
theory the Myths beat failed to kill.

## License

MIT
