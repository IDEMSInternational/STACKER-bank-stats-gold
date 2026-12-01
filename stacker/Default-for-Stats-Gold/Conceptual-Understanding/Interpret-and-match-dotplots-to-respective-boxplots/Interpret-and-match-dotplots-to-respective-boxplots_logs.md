# Metadata — top/Default-for-Stats-Gold/Conceptual-Understanding/Interpret-and-match-dotplots-to-respective-boxplots.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "Stats Gold", a Moodle XML export of 2026-11-27.
- **Title:** Interpret and match dotplots to respective boxplots
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the random data drawn with Box-Muller, `m + s*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0))`, in place of `quantile_normal(rand(1.0), m, s)` (3 places): the same normal distribution
- **Why:** Maxima's quantile_normal fails to converge on some draws (bf-newton: failed to converge), the data is never built and the question breaks on that variant: on 4 of 20 seeds in a question of this bank; Box-Muller needs no inversion
- **Checked:** STACKER's tools/check_open_bank.py before: clean; after: clean.

## Entry 3 — its copies removed (STACKER issue #74)

- **Changed:** nothing in this question. Its copies, the same text, variables and grading, were removed:
  - stats-probability: `STACK-for-Statistics-and-Probability/Interpret-and-match-dotplots-to-respective-boxplots` (the same file)
  - stats-probability: `STACK-for-Statistics-and-Probability/1-2-2-Match-boxplots-to-dotplots` (its test cases, variants, inputs or feedback differed)
- **Why:** one copy of each question in the banks STACKER reads (Michele, 2026-11-28). This one was kept: in the index, its check level, then its fixes, tests and variants (tools/community_duplicates.py).

## Entry 4 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 5 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
