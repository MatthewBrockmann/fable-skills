# The Commission Prompt

The five ready-made skills cover the jobs most builders share. This prompt writes the ones only you have — your voice, your formats, the weekly job specific to your work. Run it with the smartest model you can reach, about any job you've repeated more than twice.

Paste this into Claude Code (or a Claude chat with your project connected):

```
I want you to write a skill — a manual a future session can follow to do one
of my repeated jobs exactly the way I want it done.

The job: [describe it in one or two sentences — e.g. "turn my rough call
notes into the client summary format I send every Friday"]

Work like this:

1. Interview me about the job, one question at a time, up to 8 questions:
   when it comes up, what I start with, what the finished thing looks like,
   what a bad version gets wrong, and any examples I can show you. If I have
   examples in this project, read them — the difference between my good and
   bad examples is the standard you're writing down.

2. If possible, do the job once, live, and let me correct you. My
   corrections are the most valuable material you'll get — each one becomes
   a rule.

3. Then write the skill as .claude/skills/<short-kebab-name>/SKILL.md, in
   this structure:
   - Frontmatter: a name, and a description that starts with what the skill
     does, then lists the trigger phrases — the natural sentences I'd say
     when I want this job done (not commands, sentences).
   - When it triggers.
   - The one rule: the single principle that, if followed, makes the output
     right even in cases you didn't anticipate.
   - The method: the stages in order, specific enough that a model that has
     never met me can follow them.
   - The standards: what good looks like, as checkable statements — never
     "make it high quality", always the specific things that make it mine.
   - The output: exactly what I get, in what format, where it goes.
   - The honest limits: when this skill should NOT be trusted, and what
     kinds of cases need a smarter model or a human call. Be genuinely
     honest here — a manual that knows its limits is worth ten that don't.

4. Show me the skill before saving it, and tell me what you deliberately
   left out and why. Then save it and give me one example sentence that
   would trigger it.

Rules for writing it: be specific, never vague. Capture how I do the job,
not how the job is generally done — the generic version is what I'd get
without a skill. Keep it under 150 lines; every line has to earn its place.
```

Two habits that make commissioned skills good:

- **Commission at the moment of success.** The best time is right after the model has just done the job exactly how you wanted — "that was perfect, save this as a skill before we lose it." All the corrections are still in the conversation; the skill inherits them for free.
- **Prune like a garden.** When a skill gets something wrong twice, open the file and add the rule. When a step turns out to be unnecessary, delete it. A skill is a living manual, not a monument.
