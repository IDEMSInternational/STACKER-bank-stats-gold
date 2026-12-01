# stats-gold

A STACK question bank from its community, kept in the shape Moodle's qbank_gitsync plugin syncs, and made
ready for STACKER (IDEMS's assistant for writing STACK questions).

- `top/`: the questions, one Moodle XML file each, in their categories (gitsync's own layout). Every STACK question
  is written out import-safe: no element left to Moodle's importer to fill with its own default.
- `stacker/`: beside each STACK question, its plan (`_description.md`, written by code) and its log (`_logs.md`:
  where it came from, its licence, and every change since, with why).
- `quality/`: for each question a rough score (1 to 5, made by an AI) and whether the automatic check passed,
  which order search results. They are not a person's review.
- `index/`: what STACKER reads, the questions the check passed.

Source: IDEMS's Moodle course "Stats Gold", a Moodle XML export of 2026-11-27. Licence: not stated.

A question left out is not deleted: fix it, and the next build takes it back in. Improving a question is a commit
with its log entry saying what changed and why.

On Windows, clone with `git clone -c core.longpaths=true ...`: a plan's path repeats its question's name, and some
pass Windows' 260-character limit.

## Licence and credit

The questions come with **no stated licence**: their authors keep their rights, and nothing here grants permission to
reuse or redistribute them beyond what those authors allow. If you wrote one of these questions and want it removed,
credited differently or given a licence, open an issue on this repository.
