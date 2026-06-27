# Reddit Marketing Skills: The Contract

This document defines the shared data structures ("artifacts") that three
Reddit marketing skills produce and consume. It is the backbone of the
system. Build the skills around these structures so they interoperate
without re-briefing each other.

All skills are **brand and industry agnostic**. Nothing here is hardcoded
to a specific product. Every project supplies its own inputs.

---

## 1. System overview

Three skills, two shared artifacts.

```
reddit-personas  ──►  Persona Set        ─┐
                                          ├─►  reddit-engage  ──► Activity Queue
reddit-research  ──►  Research Brief     ─┘
```

| Skill | Produces | Consumes |
|-------|----------|----------|
| `reddit-personas` | Persona Set | Project intake (+ optional Reddit signals) |
| `reddit-research` | Research Brief | Project intake + Persona Set |
| `reddit-engage` | Activity Queue | Research Brief + Persona Set |

**Recommended order:** personas first (so strategy is built through real
audience perspectives), then research (validate, map subreddits, mine
signals, set narratives), then engage (draft activity). Each skill can be
run, re-run, or updated independently. Research can feed discovered
signals back to enrich personas.

**Data access rule (all skills):** no scraping or crawling. Reddit recon is
done by screenshot via Claude in Chrome. Appending `.json` to a public
Reddit URL is permitted for light reads only (a subreddit's rules, a single
thread). Everything stays manual-scale.

---

## 2. Shared artifact A: the Persona Set

Output of `reddit-personas`. A project has 2 to 5 customer personas. Each
persona is one audience archetype, written as a perspective the strategy
and drafting must account for.

### Persona schema

```
persona_id        short slug, e.g. "budget-founder"   (used as a tag everywhere)
label             human name, e.g. "The Bootstrapped Founder"
snapshot          1-2 sentence portrait
context           role, situation, what they're doing when they hit Reddit
goals             jobs-to-be-done; what they want to accomplish
pain_points       frustrations and unmet needs
objections        why they distrust or resist the product category
trust_triggers    what earns their credibility (data, peer proof, candor)
reddit_presence   subreddits they frequent + how they behave there
vocabulary        words/phrases they use; terms that signal insider vs outsider
resonant_angles   the narrative framings that land for this persona
red_flags         what makes them tune out or call out marketing
```

### Persona Set conventions

- Each persona carries a stable `persona_id`. Every narrative, signal, and
  draft downstream references personas by this id.
- Personas are hypotheses until validated. `reddit-research` may update
  `pain_points`, `vocabulary`, and `reddit_presence` from real observation.
- Keep them perspectives, not demographics. "Distrusts polished pitches,
  wants to see failures" is more useful than "age 28-35."

---

## 3. Shared artifact B: the Research Brief

Output of `reddit-research`. One brief per project. This is the strategy.

### Brief schema

```
project
  brand           name / one-liner
  product         what it does
  positioning     the core claim / differentiator
  goals           business goals for Reddit (awareness, traffic, signups...)
  no_go_topics    claims, comparisons, or framings to avoid
  constraints     legal/compliance/voice limits

subreddit_map     list of subreddits, each:
  name            r/...
  tier            1 (primary) | 2 (secondary) | 3 (occasional)
  members         subscriber count
  activity        rough posts/day + comment engagement level
  rules_summary   self-promo policy, link policy, flair rules, key bans
  culture_notes   tone, what gets upvoted, what gets you flamed
  persona_fit     which persona_ids live here
  risk_level      low | medium | high (ban/shadowban exposure)
  approach        how to show up here given tier + risk + culture

narratives        list of angles, each:
  narrative_id    slug
  message         the core idea
  personas        persona_ids it speaks to
  proof           data/examples/experience that backs it
  fits_subs       where this narrative is welcome

signals           observed demand, each:
  type            question | pain_point | competitor_mention | gap | trend
  summary         what was seen
  source_sub      where
  persona         persona_id it maps to
  opportunity     how to act on it

gtm_goals         GTM goals + how measured
  goal            the objective
  metric          how it's tracked (with the no-crawl caveat)
  target          the number to hit

persona_needs     notes on coverage: which personas are underserved by
                  current narratives, gaps to fill
```

### Brief conventions

- `subreddit_map.persona_fit` and `narratives.personas` must reference real
  `persona_id`s from the Persona Set. This is what links the two artifacts.
- Every Tier 1 sub should have at least one narrative that fits it.
- `risk_level` is mandatory per sub and drives how cautiously engage drafts.

---

## 4. Output artifact: the Activity Queue

Output of `reddit-engage`. The drafts, each tagged so it traces back to
strategy.

### Activity item schema

```
item_id           slug
type              comment | post | ama | show_and_tell | reply
target_sub        r/... (must exist in subreddit_map)
persona           persona_id the draft speaks to / is written for
narrative         narrative_id the draft advances
trigger           the signal or thread this responds to
draft             the actual copy
self_promo        none | soft (90/10 compliant) | disclosed
rationale         why this fits the sub's culture and rules
status            draft | approved | posted
```

### Engage conventions

- Every item references a real `target_sub`, `persona`, and `narrative`.
  An item that can't be traced to all three is out of strategy.
- The 90/10 rule is enforced across the queue: at most 1 in 10 items may
  carry `self_promo` above `none`.
- Each draft passes a compliance gate before status can become `approved`:
  subreddit rules check, voice/vocabulary check against persona, self-promo
  check, no-go topics check, no vote-manipulation language.

---

## 4b. Adaptive loop: the Session Report

Every skill is adaptive. At the end of **each run**, the skill produces a **Session
Report** capturing what it learned that session, then offers to fold those learnings
back into its own `SKILL.md`. This is how the skills improve over time instead of going
stale.

How the loop works:

```
during run   notice corrections, friction, and what worked
end of run   emit a Session Report (schema below)
append       add it to the skill's learnings log:  <skill>/learnings.md
propose      summarize accumulated learnings and show a diff of suggested
             SKILL.md edits
apply        only on user approval. Never auto-edit the skill silently.
```

### Session Report schema

```
skill            which skill ran
date             run date
project          project the skill was run for
what_worked      instructions/steps that produced good output as-is
friction         where the user corrected, overrode, or got stuck
user_changes     specific changes the user requested this session
proposed_edits   concrete SKILL.md changes suggested (section + before/after)
defer            ideas worth noting but not acting on yet
```

### Adaptive conventions

- The report is **always generated**, even when nothing needs changing (record
  "no changes" so the log shows the skill was exercised and held up).
- `learnings.md` lives in the skill's own folder and is append-only.
- Proposed edits are shown as a diff and applied **only with user approval**.
- Edits should tighten or correct instructions, not bloat them. Prefer replacing a
  vague instruction over adding a new one.

---

## 5. What is deliberately deferred

- **Storage.** Where artifacts live (Notion, files) is decided later. The
  schemas above are storage-agnostic; they map cleanly to Notion databases
  or markdown when we get there.
- **Account identity management.** How you run the accounts you post as
  (handles, warm-up, karma, safety) is not in these three skills yet. It
  slots into `reddit-engage` or becomes a fourth skill later.
- **Measurement tooling.** Metrics are defined in `gtm_goals` but the
  tracking mechanism (UTM, manual logs) is a later wiring step.

---

## 6. Build order

1. Approve this contract.
2. Write `reddit-personas` SKILL.md around the Persona Set schema.
3. Write `reddit-research` SKILL.md around the Research Brief schema.
4. Write `reddit-engage` SKILL.md around the Activity Queue schema.
5. Later: storage, account management, measurement.
