Restore full context for this project session. `CLAUDE.md` is already loaded — don't re-read it.

First, check where the repository stands:

- `git status` and `git branch -a` — current branch, uncommitted work, open branches
- `git log --oneline main..HEAD` — what this branch has that `main` doesn't (if not on `main`)
- `git log --oneline -10` — most recent session's work

Then read these files in order. Some only exist on certain branches; if one is missing, note it rather than stopping.

1. `planning/outline.md` — full arc-by-arc outline, including the ending version on this branch
2. `planning/themes.md` — themes, tone, motifs, what to avoid
3. `planning/timeline.md` — in-story timeline and Day 0 context
4. `planning/open-questions.md` — unresolved story decisions, character questions, and plot flows
5. `planning/subplots.md` — confirmed subplots, dream thread documentation, ensemble tiers, arc load
6. `planning/naming-conventions.md` — how each member addresses Yooyeon/Alex
7. `planning/arc-01-morning-sequence.md` — Arc 1 morning beat plan
8. `planning/research.md` — writing tips, K-pop industry notes, prose conventions, references
9. `characters/alex.md` — protagonist profile and current state
10. `characters/yooyeon.md` — Yooyeon's profile and current state
11. `worldbuilding/au-rules.md` — swap mechanics and AU rules
12. `worldbuilding/triples-world.md` — group context, units, story-period setting
13. `worldbuilding/hauses.md` — haus structure, floor assignments, pre/post-reveal faction mapping

Don't read all 24 member files, or everything in `drafts/`, unless the current task needs them — read them on demand. List `drafts/` so you know what exists.

After reading, give the user a brief session summary covering:
- Where the story currently stands (last arc worked on, last scene written if any)
- Which ending version this branch carries
- Current state of planning documents (what's well developed, what has a TO CONTINUE note)
- Open branches, unmerged work, and anything uncommitted
- What was flagged to continue next session

Then ask the user what they'd like to work on.
