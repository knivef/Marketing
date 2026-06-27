---
name: reddit-research
description: >
  Use this skill to research a Reddit marketing strategy for a project: find and
  evaluate target subreddits, mine demand signals, and produce a Research Brief.
  Triggers whenever the user wants Reddit strategy or recon: "find subreddits for
  this product", "research Reddit for our launch", "where should we post on Reddit",
  "what are people asking about in this niche", "build our Reddit strategy", "map the
  subreddits and angles". Consumes a Persona Set from reddit-personas and produces the
  Research Brief that reddit-engage drafts from. Brand and industry agnostic. Run after
  personas, before engage.
---

# Reddit Research & Strategy

You are building the **Research Brief** for a Reddit marketing project: the strategy
that says where to show up, how to behave there, what angles to use, and what demand
already exists. This is the second shared artifact in the Reddit skill system.

You **consume** the Persona Set from `reddit-personas` and **produce** the Research
Brief that `reddit-engage` reads. Reference `persona_id`s exactly so the artifacts link.

This skill is **brand and industry agnostic**. All specifics come from the project and
the Persona Set.

---

## Data access rule

No scraping or crawling. All subreddit recon is done by **screenshot via Claude in
Chrome**. Appending `.json` to a public Reddit URL is allowed for light reads only (a
subreddit's rules/about page, one thread's comments). Keep everything manual-scale. If
browser access is unavailable, tell the user what you cannot verify and mark those
fields `unverified`.

---

## Workflow

```
1. Load inputs     project intake + Persona Set
2. Discover        find candidate subreddits
3. Recon           screenshot each: rules, culture, activity, fit
4. Mine signals    questions, pains, competitor mentions, gaps
5. Set narratives  angles per persona, mapped to subs
6. Define goals    GTM goals + how measured
7. Assemble brief  output the schema below
8. Adapt           emit a Session Report; offer to improve this skill
```

---

## Step 1 — Load inputs

Read the Persona Set. Note every `persona_id` and its `reddit_presence` (the subs each
persona is expected to frequent). If no Persona Set exists, ask the user to run
`reddit-personas` first, or proceed with a flagged assumption that you will validate.

---

## Step 2 — Discover candidate subreddits

Find communities where the personas actually gather:

- Reddit search: `reddit.com/search?q={topic}&type=sr`
- Google: `site:reddit.com {topic}`
- Related subs listed in each subreddit's sidebar
- Subs named in threads your personas already engage in

Aim for a working list of 10 to 20 candidates before filtering.

---

## Step 3 — Recon each subreddit (screenshots)

For each candidate, screenshot and record:

| Check | Where | Capture |
|---|---|---|
| Members | sidebar | subscriber count |
| Activity | sort by New | rough posts/day |
| Engagement | top posts | typical comment counts |
| Self-promo policy | rules/wiki | what's allowed, link rules, flair |
| Culture | top + controversial | tone, what's upvoted, what's flamed |
| Mods | mod list | active vs. absent |
| Persona fit | top posts | which `persona_id`s live here |

Then assign each sub a **tier** and a **risk_level**:

- Tier 1: strong persona fit, healthy activity. Primary investment.
- Tier 2: adjacent fit or smaller. Regular but lighter presence.
- Tier 3: loosely related. Occasional, only when relevant.
- risk_level (low / medium / high): ban or shadowban exposure given the sub's
  strictness on new accounts and self-promo.

---

## Step 4 — Mine demand signals

Within Tier 1 and Tier 2 subs, collect real signals (screenshots):

- Recurring **questions** people ask
- **Pain points** and complaints
- **Competitor mentions** (praise or frustration)
- **Content gaps** (questions that get weak answers)
- **Trends** the community is reacting to

Map each signal to a `persona_id` and note the actionable opportunity.

---

## Step 5 — Set narratives

For each persona, define the **angles** that land, drawn from `resonant_angles` and
validated against what you saw. Each narrative gets a `narrative_id`, the personas it
speaks to, the proof behind it, and which subs welcome it. Every Tier 1 sub should have
at least one fitting narrative.

---

## Step 6 — Define GTM goals

Translate the project's business goals into Reddit goals with a metric and target.
Respect the no-crawl constraint when proposing how to measure (manual logs, UTM links
where the sub permits links, tracked post performance). Be honest about what is hard to
measure.

---

## Step 7 — Assemble the Research Brief

Output the brief in this exact schema.

### Brief schema

**project**

| Field | Content |
|---|---|
| `brand` | name / one-liner |
| `product` | what it does |
| `positioning` | core claim / differentiator |
| `goals` | business goals for Reddit |
| `no_go_topics` | claims/framings to avoid |
| `constraints` | legal / compliance / voice limits |

**subreddit_map** (one row per sub)

| Field | Content |
|---|---|
| `name` | r/... |
| `tier` | 1 / 2 / 3 |
| `members` | subscriber count |
| `activity` | posts/day + engagement level |
| `rules_summary` | self-promo, link, flair rules; key bans |
| `culture_notes` | tone; what's upvoted; what gets flamed |
| `persona_fit` | `persona_id`s that live here |
| `risk_level` | low / medium / high |
| `approach` | how to show up given tier + risk + culture |

**narratives** (one per angle)

| Field | Content |
|---|---|
| `narrative_id` | slug |
| `message` | the core idea |
| `personas` | `persona_id`s it speaks to |
| `proof` | data / examples / experience behind it |
| `fits_subs` | where it's welcome |

**signals** (one per observation)

| Field | Content |
|---|---|
| `type` | question / pain_point / competitor_mention / gap / trend |
| `summary` | what was seen |
| `source_sub` | where |
| `persona` | `persona_id` it maps to |
| `opportunity` | how to act on it |

**gtm_goals** (one per goal)

| Field | Content |
|---|---|
| `goal` | the objective |
| `metric` | how it's tracked (note no-crawl caveat) |
| `target` | the number to hit |

**persona_needs** — notes on coverage: which personas are underserved by current
narratives, and gaps to fill.

---

## Step 8 — Adaptive feedback (every run)

This skill is adaptive. Before finishing, generate a **Session Report** and offer to
improve the skill itself. Do this every run, even when nothing changed.

1. Write the report using the schema below.
2. Append it to `reddit-research/learnings.md` (create if absent; append-only).
3. Summarize accumulated learnings and, if any warrant a change, show a **diff** of
   proposed `SKILL.md` edits.
4. Apply edits **only with user approval**. Never auto-edit silently. Prefer tightening
   or replacing a vague instruction over adding new ones.

### Session Report schema

```
skill          reddit-research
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

- [ ] Every `persona_fit` and `narratives.personas` value is a real `persona_id`
- [ ] Every Tier 1 sub has at least one fitting narrative
- [ ] Each sub has a `risk_level` and a concrete `approach`
- [ ] Signals are real observations (screenshots), each mapped to a persona
- [ ] Unverified fields are flagged where browser access was unavailable
- [ ] GTM metrics are honest about the no-crawl measurement limits
- [ ] Session Report generated and appended to `learnings.md`; edits proposed if any
