GOAL: The student estimates the standard deviation of roughly normal data by eye from a dot plot.
DESCRIPTION: The student sees a stacked dot plot (crosses drawn with JSXGraph) of the heights in cm of 60 to 100 adults in a village, and types one number, the estimated standard deviation in cm, into a numerical box. One part.
STRUCTURE: A single part marked by `prt1`.
RANDOMIZATION: `mean1` is an integer from 100 to 200, `sd1` an integer from 5 to 9, and the sample size `ds1` an integer from 60 to 100. The heights are drawn from a normal distribution with that mean and standard deviation (Box-Muller from `rand(1.0)`), rounded to whole cm and sorted. `aa` and `bb` are drawn but never used. The axes are sized from the data, with a minimum height of 15 crosses.
ANSWER TESTS: The key is `m1`, Maxima's `std` of the drawn heights (the population form, dividing by n), shown as `mr1` to 1 decimal place. A relative tolerance of 10% earns full marks; within 25% earns 0.5.
FEEDBACK: Within 10%: "Well done". Within 10% to 25%: 0.5 and encouragement to try again for 10%. Further off: 0 and a "not close enough" message. The general feedback gives rules of thumb (mean ± s covers about two thirds of the crosses, mean ± 2s about 95%, the range is usually 5 to 6 s), states the actual mean and standard deviation of the data, and links to an external resource on estimating standard deviation.
KEYWORDS: standard deviation, normal distribution, mean, spread, dot plots, estimate standard deviation spread dot plot heights normal

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
