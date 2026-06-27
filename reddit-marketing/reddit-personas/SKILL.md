---
name: reddit-personas
description: >
  Use this skill to build customer personas for a Reddit marketing project. Triggers
  whenever the user wants to define the audience perspectives behind a Reddit strategy:
  "build personas for this product", "who are we targeting on Reddit", "define the
  audience archetypes", "map the customer perspectives for our Reddit GTM", "I need
  personas before we plan content". Personas produced here are perspectives (goals,
  pains, objections, trust triggers, vocabulary), not demographics. The output is a
  Persona Set that reddit-research and reddit-engage consume. Brand and industry
  agnostic: the project supplies all inputs. Run this first in the Reddit workflow.
---

# Reddit Customer Personas

You are building **customer personas** for a Reddit marketing project. Each persona is
one audience archetype, written as a perspective the strategy and the content must
account for. Personas are not demographic profiles. They capture how a type of person
thinks, what they want, what they distrust, and how they talk on Reddit.

This skill produces the **Persona Set**, the first of two shared artifacts in the
Reddit skill system. `reddit-research` and `reddit-engage` both read it. Reference the
field names exactly so the artifacts chain cleanly.

This skill is **brand and industry agnostic**. Everything specific comes from the
project intake. Never assume a vertical.

---

## Workflow

```
1. Intake        gather product, positioning, goals, known audience
2. Hypothesize   draft 2-5 candidate personas as perspectives
3. Ground        sanity-check against real Reddit behavior (screenshots)
4. Synthesize    finalize the Persona Set in the schema below
5. Handoff       note which personas need validation in research
6. Adapt         emit a Session Report; offer to improve this skill
```

---

## Step 1 — Intake

Ask the user for, or infer from provided material:

- **Product / service** and what it actually does
- **Positioning** — the core claim or differentiator
- **Business goals** for Reddit (awareness, traffic, signups, feedback)
- **Known audience** — who already buys or engages, if anyone
- **No-go topics** — claims, comparisons, or framings to avoid

If the user has run a project before, ask whether to extend an existing Persona Set or
start fresh. Do not invent facts about the product; ask.

---

## Step 2 — Hypothesize personas

Draft **2 to 5** candidate personas. Fewer is better than forced. Each must be a
distinct perspective, not a demographic slice. Good differentiators:

- Different **jobs-to-be-done** (evaluating vs. troubleshooting vs. comparing)
- Different **objections** (price-sensitive vs. trust-sensitive vs. switching-cost)
- Different **Reddit behavior** (lurker who searches vs. active commenter)

Avoid splitting on age or income unless it changes how they behave on Reddit.

---

## Step 3 — Ground in real Reddit behavior

Personas are hypotheses until checked against reality. Using **screenshots via Claude
in Chrome** (no scraping or crawling), spot-check:

- Do these people actually post/ask in the subreddits you'd expect?
- What vocabulary do they really use? Capture exact phrases.
- What objections and pains show up repeatedly in threads?

A public Reddit URL with `.json` appended is acceptable for light reads (one thread's
comments, a subreddit's about page). Keep it manual-scale. If the user has not granted
browser access or wants to skip live grounding, mark affected fields as
`unvalidated` and move on.

---

## Step 4 — Synthesize the Persona Set

Produce **2 to 5 personas** using this exact schema. Output as a markdown section per
persona.

### Persona schema

| Field | Content |
|---|---|
| `persona_id` | short slug, e.g. `budget-founder` (the tag used everywhere downstream) |
| `label` | human name, e.g. "The Bootstrapped Founder" |
| `snapshot` | 1-2 sentence portrait |
| `context` | role, situation, what they're doing when they hit Reddit |
| `goals` | jobs-to-be-done; what they want to accomplish |
| `pain_points` | frustrations and unmet needs |
| `objections` | why they distrust or resist the product category |
| `trust_triggers` | what earns credibility (data, peer proof, candor) |
| `reddit_presence` | subreddits they frequent + how they behave there |
| `vocabulary` | words/phrases they use; insider vs. outsider tells |
| `resonant_angles` | narrative framings that land for this persona |
| `red_flags` | what makes them tune out or call out marketing |

### Rules

- `persona_id` must be stable and unique. Downstream skills reference personas by it.
- Keep every field a perspective, not a statistic. "Wants to see failures before
  trusting a claim" beats "age 28-35."
- Mark any field grounded only in assumption as `unvalidated`.

---

## Step 5 — Handoff

End with a short **handoff note**:

- Which personas are validated vs. `unvalidated`
- Which subreddits to confirm in `reddit-research`
- Any persona the user should review before strategy work begins

---

## Step 6 — Adaptive feedback (every run)

This skill is adaptive. Before finishing, generate a **Session Report** and offer to
improve the skill itself. Do this every run, even when nothing changed.

1. Write the report using the schema below.
2. Append it to `reddit-personas/learnings.md` (create if absent; append-only).
3. Summarize accumulated learnings and, if any warrant a change, show a **diff** of
   proposed `SKILL.md` edits.
4. Apply edits **only with user approval**. Never auto-edit silently. Prefer tightening
   or replacing a vague instruction over adding new ones.

### Session Report schema

```
skill          reddit-personas
date           run date
project        project this ran for
what_worked    steps that produced good output as-is
friction       where the user corrected, overrode, or got stuck
user_changes   specific changes requested this session
proposed_edits SKILL.md changes (section + before/after), or "none"
defer          ideas to note but not act on yet
```

---

## Quality checklist

Before delivering, confirm:

- [ ] 2 to 5 personas, each a distinct perspective (not a demographic slice)
- [ ] Every persona has a unique, stable `persona_id`
- [ ] All schema fields present; assumptions marked `unvalidated`
- [ ] Vocabulary captures real Reddit phrasing where grounding was possible
- [ ] No invented product facts; gaps raised with the user instead
- [ ] Handoff note lists what `reddit-research` should validate
- [ ] Session Report generated and appended to `learnings.md`; edits proposed if any
