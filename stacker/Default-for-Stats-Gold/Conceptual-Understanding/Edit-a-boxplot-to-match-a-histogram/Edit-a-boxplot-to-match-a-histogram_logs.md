# Metadata — top/Default-for-Stats-Gold/Conceptual-Understanding/Edit-a-boxplot-to-match-a-histogram.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "Stats Gold", a Moodle XML export of 2026-11-27.
- **Title:** Edit a boxplot to match a histogram
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the random data drawn with Box-Muller, `m + s*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0))`, in place of `quantile_normal(rand(1.0), m, s)` (1 places): the same normal distribution
- **Why:** Maxima's quantile_normal fails to converge on some draws (bf-newton: failed to converge), the data is never built and the question breaks on that variant: on 4 of 20 seeds in a question of this bank; Box-Muller needs no inversion
- **Checked:** STACKER's tools/check_open_bank.py before: unchecked (the engine did not answer); after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
