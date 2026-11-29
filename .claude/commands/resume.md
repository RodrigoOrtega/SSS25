Restore full context for this project session. `CLAUDE.md` is already loaded — don't re-read it.

First, check where the repository stands:

- `git status` — uncommitted work
- `git branch -a` — work should be on `main`; flag any other branch (it may hold work that never landed)
- `git log --oneline -10` — what recent sessions changed and decided

Then read these files in order. If one is missing, note it rather than stopping.

1. `planning/outline.md` — full arc-by-arc outline, including the current ending version
2. `planning/themes.md` — themes, tone, motifs, what to avoid
3. `planning/timeline.md` — in-story timeline and Day 0 context
4. `planning/open-questions.md` — Open, Leaning, and Resolved decisions (the Leaning section says what the current version is built on but isn't committed)
5. `planning/subplots.md` — confirmed subplots, dream thread documentation, ensemble tiers, arc load
6. `planning/naming-conventions.md` — how each member addresses Yooyeon/Alex
7. `planning/arc-01-morning-sequence.md` — Arc 1 morning beat plan
8. `planning/research.md` — writing tips, K-pop industry notes, prose conventions, references
9. `characters/alex.md` — protagonist profile and current state
10. `characters/yooyeon.md` — Yooyeon's profile and current state
11. `worldbuilding/au-rules.md` — swap mechanics and AU rules
12. `worldbuilding/triples-world.md` — group context, units, story-period setting
13. `worldbuilding/hauses.md` — haus structure, floor assignments, pre/post-reveal faction mapping
14. `variants/README.md` — index of alternatives and layers that are *not* current

Don't read all 24 member files, the variant folders themselves, or everything in `drafts/`, unless the current task needs them — read them on demand. List `drafts/` so you know what exists.

After reading, give the user a brief session summary covering:
- Where the story currently stands (last arc worked on, last scene written if any)
- What the current version is built on that's still *Leaning*, and which variants exist and their status
- Current state of planning documents (what's well developed, what has a TO CONTINUE note)
- Anything uncommitted or on a stray branch
- What was flagged to continue next session, and any contradictions you noticed between files

Then ask the user what they'd like to work on.
