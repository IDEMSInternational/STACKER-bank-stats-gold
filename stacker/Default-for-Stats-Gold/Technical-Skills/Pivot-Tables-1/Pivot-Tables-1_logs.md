# Metadata — top/Default-for-Stats-Gold/Technical-Skills/Pivot-Tables-1.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "Stats Gold", a Moodle XML export of 2026-11-27.
- **Title:** Pivot Tables 1
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** The three inputs' model answers are now ta_1_shown, ta_2_shown, ta_3_shown (dispdp(ta_k, 2)), and the question's own test case enters them; the trees are unchanged.
- **Why:** decimalplaces() drops a trailing zero (38.60 becomes 38.6), so the answer shown as correct, and the own test case, got half marks from NumDecPlaces on every variant whose value ends in 0, as a student giving 38.6 would.
- **Checked:** STACKER's tools/check_open_bank.py before: a grading problem (the model answer gets 0.5 on prt3 on two of the variants checked); after: passes; one warning (no test case for the half-marks routes).

## Entry 3 — design-document link removed

- **Changed:** the design document's link in the question description removed (the line kept).
- **Why:** often a team's own document (Michele, 2026-11-27).

## Entry 4 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the random data drawn with Box-Muller, `m + s*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0))`, in place of `quantile_normal(rand(1.0), m, s)` (1 places): the same normal distribution
- **Why:** Maxima's quantile_normal fails to converge on some draws (bf-newton: failed to converge), the data is never built and the question breaks on that variant: on 4 of 20 seeds in a question of this bank; Box-Muller needs no inversion
- **Checked:** STACKER's tools/check_open_bank.py before: passes, with warnings; after: passes, with warnings.

## Entry 5 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 2 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
