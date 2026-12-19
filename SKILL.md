---
name: muse-skill-one-liner-cull
description: Generate 20+ one-liner or comedy candidates across distinct angles, deduplicate common formats, and cull to one winner with a scored rubric. Use for funniest-line bounties, captions, excuses, roasts, taglines, and quote-posts.
---

# One-Liner Cull

## Purpose

In a field of hundreds or thousands of entries, the median joke is the first idea everyone had. This skill wins by volume plus selection: generate broadly across angles, then judge coldly with a rubric. The output is one line, but the work is the cull.

## When this skill activates

- The brief asks for one funny line, excuse, caption, roast, slogan, or quote-post.
- The user has a draft line and wants it beaten or validated against alternatives.
- A contest rewards a single short entry and distinctiveness matters.

## Workflow

### 1. Extract constraints

From the brief, list: topic, required words or mentions, length limit, tone (clean, dry, absurd), audience, and anything banned. If a required element exists (a hashtag, a mention, a code word), every candidate must carry it naturally — a line that forgets it scores zero on brief fit regardless of funniness.

### 2. Map the obvious

Write down the 3-5 first-idea jokes anyone would submit (traffic, alarm clock, dog, Monday). These are banned as-is; they may only return if twisted by a specific detail nobody else would add. Naming the obvious is what makes the rest of the field visible.

### 3. Generate 20+ candidates across angles

Produce at least 20, aiming for 24, spread across angles with at least two per angle:

- **Literal-honest**: the true, unglamorous reason, stated plainly.
- **Absurd escalation**: a small cause with a wildly disproportionate chain.
- **Deadpan understatement**: a catastrophe reported like a weather update.
- **Role reversal**: the object, pet, or boss is the one at fault.
- **Specific detail**: a concrete number, brand-free object, or timestamp that makes it feel witnessed.
- **Misdirection**: setup promises one genre, punchline lands in another.
- **Meta**: the line comments on the contest, the excuse genre, or itself.
- **Confession**: admitting a smaller, funnier fault to dodge the bigger one.

No polishing during generation. Quantity and spread first; two candidates from the same angle must differ in mechanism, not just wording.

### 4. Deduplicate and pre-kill

Remove: near-duplicates of each other, lines that need explanation, lines whose joke is a known meme template with nouns swapped, and lines that break a constraint. Target 10-14 survivors. Note each kill reason in one word (dupe, obvious, explains-itself, off-brief).

### 5. Score with the rubric

Score survivors 0-5 per criterion, weighted:

| Criterion | Weight | 5 looks like | 0-1 looks like |
| --- | --- | --- | --- |
| Surprise | 25% | Punchline not guessable from setup | Ending visible from word three |
| Specificity | 20% | A detail only this line has | Could be anyone's line |
| Brevity | 15% | Every word load-bearing | Throat-clearing, trailing clause |
| Brief fit | 20% | Topic and required elements land naturally | Required element bolted on |
| Voice | 10% | Sounds like a person, quotable | Generic AI-joke cadence |
| Distinctiveness | 10% | Unlikely in a 1,000-entry field | Top-5 obvious idea in disguise |

Compute weighted totals out of 100. Break ties toward specificity, then brevity.

### 6. Final polish of the winner only

Tighten the winning line: cut filler words, move the funniest word last, read it aloud mentally for rhythm. Re-check constraints after polishing. Do not polish runners-up; if polish breaks the winner, fall back to the unpolished version.

### 7. Deliver

Return the winner first, ready to paste. Then two runners-up with their scores, then the scored table of survivors if the user wants the audit trail (default: include a compact table). State plainly that the score ranks candidates against each other, not against the unknown field.

## Output format

```text
Winner: <the line>
Why it won: <one sentence citing the top rubric strengths>

Runners-up:
2. <line> — <score>
3. <line> — <score>

Cull table (survivors):
| Line | Surprise | Specificity | Brevity | Fit | Voice | Distinct | Total |
...
Killed before scoring: <count> (obvious xN, dupe xN, off-brief xN)
```

## Guardrails

- Original material only. Do not reproduce known jokes, catchphrases, or another entrant's line, even reworded.
- Humor targets situations and the speaker, not protected traits, named private individuals, or tragedies.
- One entry, submitted once, through legitimate channels. No fake engagement, no duplicate accounts, no coordinated voting.
- Never promise a win or rank; a strong cull improves odds, it does not settle them.
- Respect the brief's content limits even when a banned angle would score higher.


## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
