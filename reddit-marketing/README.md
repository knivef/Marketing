# Reddit Marketing Skills

A brand and industry agnostic system of three chained skills for running Reddit
marketing, built around one shared contract.

## The system

| Skill | Produces | Consumes |
|-------|----------|----------|
| [`reddit-personas`](./reddit-personas) | Persona Set (customer personas as perspectives) | Project intake |
| [`reddit-research`](./reddit-research) | Research Brief (subreddit map, narratives, signals, GTM goals) | Persona Set |
| [`reddit-engage`](./reddit-engage) | Activity Queue (comments, posts, AMAs) | Research Brief + Persona Set |

Recommended order: **personas → research → engage**.

## The contract

[`reddit-skills-contract.md`](./reddit-skills-contract.md) defines the shared artifacts
(Persona Set, Research Brief, Activity Queue, Session Report) and the field names that
link them. Read it first; all three skills are built around it.

## Adaptive loop

Every skill ends each run by emitting a **Session Report**, appending it to a per-skill
`learnings.md`, and proposing `SKILL.md` edits for approval. The skills sharpen over
time instead of going stale. Edits are never auto-applied.

## Principles

- **Value first.** 90/10 rule: at most 1 in 10 actions is promotional.
- **No scraping.** Reddit recon is screenshot-based; `.json` reads only for light lookups.
- **Culture-aware.** Drafts match each subreddit's rules, tone, and risk level.

## Deferred (not yet built)

Storage wiring (e.g. Notion), account/identity management, and measurement tooling.

## Install

Each skill is a folder with a `SKILL.md`. Copy the three skill folders into your
skills directory.
