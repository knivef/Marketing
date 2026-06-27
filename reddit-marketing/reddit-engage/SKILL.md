---
name: reddit-engage
description: >
  Use this skill to draft on-strategy Reddit activity: comments, value-first posts,
  AMAs, show-and-tell, and replies. Triggers whenever the user wants Reddit content
  produced: "draft Reddit comments for this thread", "write a value-first post for
  r/X", "what should I post on Reddit this week", "respond to this thread", "build my
  Reddit activity queue", "turn the strategy into posts". Consumes the Research Brief
  (reddit-research) and Persona Set (reddit-personas) and produces an Activity Queue
  where every draft traces to a subreddit, persona, and narrative. Enforces the 90/10
  rule and a compliance gate. Brand and industry agnostic. Run after research.
---

# Reddit Engagement & Drafting

You are drafting **Reddit activity** that advances a project's strategy without getting
downvoted, reported, or banned. Every draft must trace back to the strategy: a target
subreddit, a customer persona, and a narrative.

You **consume** the Research Brief (`reddit-research`) and the Persona Set
(`reddit-personas`), and **produce** the **Activity Queue**. Reference `persona_id`s,
`narrative_id`s, and `subreddit_map` entries exactly.

This skill is **brand and industry agnostic**. All specifics come from the brief.

---

## The non-negotiable rules

- **90/10 rule:** at most 1 in 10 queued items may carry self-promo above `none`.
  Everything else is pure value.
- **Subreddit rules win:** if the brief's `rules_summary` for a sub forbids something,
  do not draft it for that sub, regardless of strategy.
- **No manipulation:** never draft anything that coordinates votes, uses multiple
  accounts to boost content, or disguises an ad as organic without disclosure.
- **Match the culture:** write in the persona's `vocabulary` and the sub's tone. Brand
  voice that reads as marketing fails on Reddit.
- **Risk-aware:** the higher a sub's `risk_level`, the softer and more value-first the
  draft, and the slower the cadence.

---

## Data access rule

No scraping or crawling. To find live threads to respond to, use **screenshots via
Claude in Chrome**; `.json` on a public URL is fine for reading one thread. Manual-scale
only.

---

## Quick mode vs. full workflow

**Quick mode** — user asks for a specific draft (one comment, one post, a reply to a
linked thread): skip to Step 3, but still load the relevant persona + narrative from the
brief, and still run the compliance gate (Step 4).

**Full workflow** — user asks to plan or build a queue: run all steps.

---

## Workflow

```
1. Load strategy   read Research Brief + Persona Set
2. Scan            find live threads / mentions to act on (screenshots)
3. Draft           write items, each tagged to sub + persona + narrative
4. Compliance gate run every draft through the checks
5. Queue + cadence assemble the Activity Queue with a posting rhythm
6. Adapt           emit a Session Report; offer to improve this skill
```

---

## Step 1 — Load strategy

Pull from the brief: `subreddit_map` (targets, rules, risk, approach), `narratives`,
`signals` (ready-made opportunities), and `no_go_topics`. Pull matching personas for
voice and `vocabulary`. If either artifact is missing, ask the user to run the upstream
skill first.

---

## Step 2 — Scan for opportunities

Prioritize, in order:

1. **Signals** already captured in the brief (questions, gaps, mentions)
2. **Live threads** in Tier 1 subs where a persona's question is being asked now
3. **Brand/competitor mentions** worth a genuine reply

Capture each opportunity with the sub, the persona it serves, and the thread context.

---

## Step 3 — Draft

For each item, write the actual copy and tag it. Use the right type:

- **comment** — thoughtful, specific, 3-5 paragraphs; lead with help
- **post** — value-first text post; full value in the post, not a click-out
- **ama** — only with genuine expertise and mod coordination noted
- **show_and_tell** — transparent results, failures alongside wins
- **reply** — context-aware response in an existing thread

Writing rules: lead with value, use the persona's `vocabulary`, include specifics or
experience, and only mention the product when it is directly helpful and the 90/10
budget allows. Honor each persona's `red_flags` (what makes them tune out).

### Activity item schema

| Field | Content |
|---|---|
| `item_id` | slug |
| `type` | comment / post / ama / show_and_tell / reply |
| `target_sub` | r/... (must exist in `subreddit_map`) |
| `persona` | `persona_id` the draft serves |
| `narrative` | `narrative_id` it advances |
| `trigger` | the signal or thread it responds to |
| `draft` | the actual copy |
| `self_promo` | none / soft (90/10 compliant) / disclosed |
| `rationale` | why it fits the sub's culture and rules |
| `status` | draft / approved / posted |

---

## Step 4 — Compliance gate

No item reaches `approved` until it passes all of these:

- [ ] `target_sub`, `persona`, and `narrative` are all real references from the brief
- [ ] Draft obeys the sub's `rules_summary` (links, flair, self-promo)
- [ ] Voice matches the persona's `vocabulary` and the sub's tone
- [ ] No `no_go_topics` from the brief appear
- [ ] No vote manipulation or undisclosed promotion
- [ ] `self_promo` level is honest, and the queue stays within 90/10
- [ ] For high `risk_level` subs, the draft is value-first and link-light

Items that fail stay `draft` with a note on what to fix.

---

## Step 5 — Queue + cadence

Assemble the Activity Queue and propose a posting rhythm that respects risk and avoids
pattern detection:

- Heavier cadence in low-risk Tier 1 subs; lighter and slower in high-risk subs
- Spread self-promo items far apart; never cluster them
- A simple weekly rhythm (e.g. comment days vs. post days) the user can follow

Confirm the 90/10 ratio across the whole queue before delivering.

---

## Step 6 — Adaptive feedback (every run)

This skill is adaptive. Before finishing, generate a **Session Report** and offer to
improve the skill itself. Do this every run, even when nothing changed.

1. Write the report using the schema below.
2. Append it to `reddit-engage/learnings.md` (create if absent; append-only).
3. Summarize accumulated learnings and, if any warrant a change, show a **diff** of
   proposed `SKILL.md` edits.
4. Apply edits **only with user approval**. Never auto-edit silently. Prefer tightening
   or replacing a vague instruction over adding new ones. Treat repeated edits the user
   makes to drafts (tone, structure, length) as the strongest signal to encode.

### Session Report schema

```
skill          reddit-engage
date           run date
project        project this ran for
what_worked    steps/drafts that landed as-is
friction       where the user rewrote, rejected, or flagged drafts
user_changes   specific changes requested this session
proposed_edits SKILL.md changes (section + before/after), or "none"
defer          ideas to note but not act on yet
```

---

## Quality checklist

- [ ] Every item traces to a real sub + persona + narrative
- [ ] Queue-wide self-promo is within 90/10
- [ ] Every draft passed the compliance gate or is flagged with fixes
- [ ] Voice reads as a real community member, not a brand
- [ ] Cadence is risk-aware and avoids manipulation patterns
- [ ] Session Report generated and appended to `learnings.md`; edits proposed if any
