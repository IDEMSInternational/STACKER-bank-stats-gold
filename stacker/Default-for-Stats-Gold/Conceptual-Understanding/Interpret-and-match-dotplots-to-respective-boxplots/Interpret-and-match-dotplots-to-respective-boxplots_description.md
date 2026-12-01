GOAL: The student matches four stacked dot plots to their box plots by reading each one's shape: symmetric, bimodal, right-skewed or left-skewed.
DESCRIPTION: The student sees four stacked dot plots labelled D1 to D4 in one graph and four box plots labelled A to D in another (both JSXGraph). For each dot plot they choose the matching box plot letter from a dropdown. Four parts.
STRUCTURE: Four independent dropdowns on one screen, each with its own tree (`prt1` to `prt4`).
RANDOMIZATION: `dat_min` is an integer from 100 to 200 and `dat_max` 30 to 50 above it; each set has `n` values, an integer from 60 to 100. The four sets are a normal sample, a bimodal sample (two normals four standard deviations apart), a gamma sample with shape 2 and scale 20 (right-skewed) and a reflected gamma (left-skewed). All are rescaled to run from `dat_min` to `dat_max`, rounded and placed in bins of width 1. The order of the dot plots and the order of the box plots are shuffled independently (`randdumlist1`, `randdumlist2`), and the right letter for each dot plot (`ta1_c` to `ta4_c`) is worked out from the two shuffles.
ANSWER TESTS: Each dropdown must be the letter of the box plot built from the same data set, an exact match.
FEEDBACK: Each part only scores 1 or 0, with no specific message. The general feedback gives hints rather than the answers: the median splits the data in half, skewed sets have the median far to one side, find the quartiles, and think about how a bimodal box plot differs from a normal one.
KEYWORDS: dot plots, box plots, median, quartiles, skewness, bimodal distributions, match dot plot box plot skew bimodal quartiles shape

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
