---
description: Restore full project context for a new session
---

## Step 0 — Session state

Before reading anything, establish where the repository stands:

1. `git branch --show-current` — identify the active branch
2. `git status` — check for uncommitted work
3. `git log --oneline -10` — see what recent sessions changed and decided

Keep the results for the session summary at the end. Work should be on `main`; alternative versions live in `variants/`, not on branches — flag any other branch.

## Core knowledge base

Read the following files in order. Do not skip any of them — every session starts from the same base regardless of task:

1. `CLAUDE.md` — project overview, arc structure, writing guidelines, character tracking rules, collaborative development rules, versions-and-variants model
2. `planning/outline.md` — full arc-by-arc outline, including the Arc 4 reveal structure and faction definitions, the assault scene, the unspoken goodbye window, and the active ending branch (Arc 6)
3. `planning/themes.md` — themes, tone, motifs, what to avoid
4. `planning/timeline.md` — in-story calendar anchored to Day 0 (June 24, 2024), the two-year cap
5. `planning/open-questions.md` — unresolved decisions AND the resolved-decisions log at the bottom (the log prevents re-litigating questions already closed by the user)
6. `planning/subplots.md` — subplot framework, ensemble tier structure, POV strategy, six confirmed subplots, dream thread documentation, arc-by-arc subplot load
7. `planning/naming-conventions.md` — how each member addresses Yooyeon; required before writing any dialogue addressed to Yooyeon/Alex
8. `planning/arc-01-morning-sequence.md` — scene-level working notes for Arc 1's opening sequence, with pending [WRITE] and [DECIDE] markers
9. `planning/research.md` — craft conventions (prose formatting: free indirect discourse default, italics reserved for raw thought flashes), reveal-mechanics research, disclosure-trigger analysis
10. `characters/alex.md` — protagonist profile, three-layer architecture, hormonal mismatch, emotional arc, forgiveness arc, current state
11. `characters/yooyeon.md` — Yooyeon's profile, dream-state characterization and her arc from pity to genuine help, her branch-specific role in the ending
12. `worldbuilding/au-rules.md` — swap rules, dream state mechanics, the return mechanism
13. `worldbuilding/triples-world.md` — Gravity system, unit lineups as of Day 0 (Glow active, Visionary Vision pending), AU relationship norms
14. `worldbuilding/hauses.md` — building layout, bedroom arrangements, pre/post-reveal faction-to-haus mapping, order of ally commitment
14b. `variants/README.md` — index of alternatives and layers that are not current

## Core member profiles

Always read these four. They anchor the reveal chain and the faction structure — every arc from the reveal onward runs through them:

15. `characters/members/s01-seoyeon.md` — structural leader; the unanswered confession to Yooyeon; told third; enemy-faction anchor
16. `characters/members/s07-nakyoung.md` — the sibling-wound connection; enemy faction with an unresolved Arc 5 trajectory
17. `characters/members/s11-kotone.md` — first discoverer; mimic-based attunement as the reference data for discovery; ally anchor
18. `characters/members/s16-mayu.md` — second to know; maternal care; the "I'll be responsible" stewardship

Do NOT read all 24 member files — pull additional members on demand when the session's task touches them. The tier structure in `planning/subplots.md` governs which members can carry subplot weight.

## Version and variant warnings

- **The current ending is Alex's sacrifice** — the mechanism is his own barrier, broken from the body's side in the final dream. The "Alex-Sacrifice — Current Version" sections in `outline.md`, `characters/yooyeon.md`, and `worldbuilding/au-rules.md` reflect this. It is a *Leaning* decision (see `open-questions.md`).
- **The Yooyeon-sacrifice version and its final-dream draft live in `variants/endings/yooyeon-sacrifice/`.** Do not treat them as the current final dream structure — the current beat structure lives in `outline.md` (Arc 6) and `characters/yooyeon.md`.
- **`variants/` is not current.** Alternatives and layers there (e.g., superpowers in `variants/layers/`) stay out of the current version unless the user explicitly promotes them — even if they would resolve an open question.

## After reading

Give the user a brief session summary covering:

- Branch, repo cleanliness, and what the last few commits show about where work left off
- Story position: planning phase vs. drafted chapters, and which arc has active scene-level work
- Pending decisions relevant to the current work: open [WRITE]/[DECIDE] markers and unresolved entries in `open-questions.md`
- Any contradictions or stale artifacts noticed between files during the read

Then ask the user what they'd like to work on.
