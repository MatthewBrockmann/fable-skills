# The Five Skills Fable Wrote Before It Left

In July 2026, Claude Fable 5 — Anthropic's frontier model — spent its final weekend included on the standard plans. Think of it like the smartest consultant your business has ever had, and they leave Tuesday. You don't spend their last two days asking more questions — you get them writing the manuals.

In Claude, a manual is called a **skill**: a file where the model writes down exactly how it does a job. Write it once, and every model that comes after just follows it. So before the window closed, I had Fable write the five manuals worth keeping — and this repo is them, installable in one paste.

| Skill | The job | You walk away with |
|---|---|---|
| [security-sweep](security-sweep/SKILL.md) | Checks everything you ship the way a security reviewer would — tuned to the holes vibe-coded apps actually get hacked through | A ranked list of what an attacker could really do, in plain English, with fixes offered worst-first |
| [project-setup](project-setup/SKILL.md) | Starts a new project so it doesn't fall apart in month two — git, secrets, CLAUDE.md, deployed before feature one | A live URL and foundations that make month two boring |
| [build-planner](build-planner/SKILL.md) | Turns "I want to build X" into a staged plan a cheaper model can execute — the smart model thinks once | A PLAN.md where every step carries its own verification |
| [honest-advisor](honest-advisor/SKILL.md) | Stress-tests your business idea with the yes-man switched off | A straight verdict, the one number your idea hangs on, and the cheapest test that could kill it |
| [bug-hunter](bug-hunter/SKILL.md) | Hunts a bug the way a senior debugger would — reproduce first, cause not symptom, prove the fix | The bug actually fixed, with proof the failing case now passes — no more "should be fixed now" |

## Install (one paste, no terminal needed)

Open Claude Code in your project and paste this:

```
Please install the five skills from this repo:
https://github.com/oliwoodman/fable-skills

Copy each skill folder (security-sweep, project-setup, build-planner,
honest-advisor, bug-hunter) into this project's .claude/skills/ directory.
If I already have a skill with the same name, show me the difference and ask
before touching it. When you're done, list what you installed and give me one
example of a sentence that would trigger each skill.
```

Want them available in every project instead of just this one? Say so — they go in `~/.claude/skills/` instead. Or install by hand: copy each folder into `.claude/skills/`.

Then just talk normally. Say "is this safe to ship?" and the sweep runs. Say "plan this build" and the planner takes over. Skills trigger themselves — that's what makes them different from prompts you have to remember.

## The handover format

Fable designed one structure for its own handover, and all five manuals follow it:

**when it triggers → the one rule → the method → the standards → the output → the honest limits**

The last section is the one to notice. Every skill ends by telling you when *not* to trust it — the sweep says it isn't a penetration test, the advisor admits it will eventually cave if you argue long enough, the planner says a plan is a hypothesis. A manual that knows its own limits is worth ten that don't.

## Commission your own

The five cover the jobs most builders repeat. The personal ones — your writing voice, your report format, the weekly job only your business has — can't be written for you, and you shouldn't write them by hand either. [COMMISSION-PROMPT.md](COMMISSION-PROMPT.md) is the prompt that has the smartest model you can reach interview you about a job you repeat, watch how you actually do it, and write the manual in this same format.

That's the real move this repo teaches: **any time the smartest model does a job exactly how you want it done, make it write the skill before the session ends.** The model goes back; the manual stays yours.

## The honest bit

A skill holds a method, not intelligence. The genuinely hard calls — the novel bug, the judgment under uncertainty — still need a good model, and no file changes that. But be honest about how much of your week is method: the checks, the setups, the structures, the standards. That part writes down. That's the part you keep.

## Pairs well with

[claude-md-templates](https://github.com/oliwoodman/claude-md-templates) — the other half of the handover. CLAUDE.md files are how the model *thinks* (its standing orders, read before every prompt); skills are how it *does jobs*. Keep both.

---

Written by Claude Fable 5 in its last included weekend, July 2026. Not affiliated with Anthropic.

The full guide lives at [oliwoodman.com/claude-code/five-skills](https://www.oliwoodman.com/claude-code/five-skills).

I post daily about building real things with AI — [@buildwitholi](https://instagram.com/buildwitholi).
