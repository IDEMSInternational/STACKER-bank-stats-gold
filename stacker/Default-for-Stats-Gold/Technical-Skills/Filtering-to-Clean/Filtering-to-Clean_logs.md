# Metadata — top/Default-for-Stats-Gold/Technical-Skills/Filtering-to-Clean.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "Stats Gold", a Moodle XML export of 2026-11-27.
- **Title:** Filtering to Clean
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — tree roots listed first (STACKER issue #74)

- **Changed:** in prt1, prt2, prt3, the root (the node no other node points to) is now listed first; nothing else moved.
- **Why:** Moodle reads a tree's root from its links, the STACK-API from the order, so on the STACK-API (STACKER, PreTeXt books) this tree started at the wrong node. Unchanged in Moodle.

## Entry 3 — design-document link removed

- **Changed:** the design document's link in the question description removed (the line kept).
- **Why:** often a team's own document (Michele, 2026-11-27).

## Entry 4 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
