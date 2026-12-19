# Muse Skill: One-Liner Cull

**Tier: High** — a selection skill disguised as a writing skill. Anyone can generate one joke; this skill generates 20+ candidates across distinct angles, then culls them with a scored rubric down to the single strongest line, with the losers' scores shown so the choice is auditable.

## When to use it

- A bounty, contest, or post needs one funny line: an excuse, a caption, a roast, a tagline, a quote-post.
- Your first idea feels fine and you suspect it is also everyone's first idea.
- You need the line in your own voice, not a recycled meme format.
- A previous entry blended into a field of thousands and you want distinctiveness measured, not hoped for.

## What it does

1. Extracts the brief's hard constraints (topic, length, required words, tone limits).
2. Generates at least 20 candidates spread across named angles: literal, absurd escalation, deadpan understatement, role reversal, specific-detail, meta, and more.
3. Kills duplicates and near-duplicates of common formats before scoring.
4. Scores survivors on a rubric: surprise, specificity, brevity, voice, brief fit, and field distinctiveness.
5. Returns one winner, two runners-up, and the full scored table on request.

## Install as a Muse skill

Copy this folder into your Muse skills directory, keeping the folder name:

```text
~/workspace/custom-skills/muse-skill-one-liner-cull/
  SKILL.md
  README.md
  examples.md
  LICENSE
```

Muse reads `SKILL.md` frontmatter (`name` + `description`) to decide when the skill activates. Text only — no scripts, no dependencies.

## Use

Give the brief and any constraints, then ask:

> Funniest excuse for being late to work, one line, clean. Generate 20+, cull to one, show the rubric.

See `examples.md` for worked prompts and outputs.

## Guardrails

- Original lines only: no copied jokes, no lightly reworded famous bits.
- Clean by default; edgier only within the brief's stated limits, never punching at protected traits.
- No fake engagement, no vote manipulation, no duplicate entries — one strong line, submitted once.
- A rubric score is a selection aid, not a promise of winning or ranking.

## License

MIT, copyright 2026 Alkhasyyatulloh. See `LICENSE`.


## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!


When Muse installs this skill, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
