# Metadata — top/Default-for-Stats-Gold/Technical-Skills/Appending-Data.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "Stats Gold", a Moodle XML export of 2026-11-27.
- **Title:** Appending Data
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** The four images in the feedback have alt text, written from the feedback around each (the images themselves were not looked at).
- **Why:** STACK refuses a question with an image without alt text (its validation stops the tests), and a screen reader says nothing for it.
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks (images without an alt tag); after: clean.

## Entry 3 — its copies removed (STACKER issue #74)

- **Changed:** nothing in this question. Its copies, the same text, variables and grading, were removed:
  - stats-probability: `STACK-for-Statistics-and-Probability/5-Appending-Data` (its test cases, variants, inputs or feedback differed)
- **Why:** one copy of each question in the banks STACKER reads (Michele, 2026-11-28). This one was kept: in the index, its check level, then its fixes, tests and variants (tools/community_duplicates.py).

## Entry 4 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
