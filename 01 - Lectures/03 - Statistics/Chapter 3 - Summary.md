# Chapter 3 — Statistics Basics: Summary

## Purpose of statistics in research
Statistics help researchers summarize findings, visualize data, identify outliers and data problems, investigate relationships, test hypotheses, and generalize findings.

## Basic terminology
- **Population:** all items/events of interest for a research question.
- **Sample:** subset of the population used for analysis; it must be selected carefully to avoid bias.
- **Descriptive statistics:** summarize observed data.
- **Inferential statistics:** use sample data to draw conclusions about a wider population.
- **Stochastic variable:** quantity whose possible values depend on random outcomes.

## Descriptive statistics
Three groups:
1. **Central tendency:** typical value — mode, median, arithmetic mean, geometric mean.
2. **Dispersion:** spread — frequency, range, variance, standard deviation, IQR, coefficient of variation.
3. **Dependency:** relationship between variables — Pearson, Spearman, Kendall and nominal association measures.

Scale type controls which statistics are valid:
- Nominal: mode, frequency.
- Ordinal: median, percentiles, rank-based association.
- Interval: arithmetic mean, variance, standard deviation, range, Pearson (with assumptions).
- Ratio: all lower-scale operations plus geometric mean and coefficient of variation.

## Distributions and visualization
A distribution describes possible values and their probabilities/frequencies. The lecture discusses normal, log-normal, Pareto, and continuous uniform distributions. Do not assume normality: inspect histograms and Q–Q plots.

Visualizations:
- Scatterplot: two variables, dependency, spread, outliers.
- Histogram: one variable's frequency distribution.
- Box plot: median, quartiles, whiskers, potential outliers.
- Violin plot: distribution density plus summary.
- Error bars/confidence intervals: communicate variability or uncertainty; always define what they represent.

Visualize data before testing to find missing values, errors, unusual patterns, and outliers. Do not remove outliers automatically.

## Hypothesis testing
- (H_0): no effect/no difference or baseline.
- (H_1): expected effect/difference.
- One-sided hypothesis specifies direction; two-sided tests either direction.
- Choose significance level α before analysis.
- Reject (H_0) if the test statistic falls in the critical region (or p-value ≤ α).
- p-value: probability under (H_0) of observing a result at least as extreme as the one obtained.
- A non-significant result means fail to reject (H_0), not prove it true.

Errors:
- Type I (α): reject a true (H_0).
- Type II (β): fail to reject a false (H_0).
- Power = (1-β).

Tests discussed:
- t-test: compare two means (independent or paired variants).
- ANOVA: compare means across multiple groups; one-way or two-way depending on factors.
- Non-parametric alternatives such as Mann–Whitney and Kruskal–Wallis are useful when parametric assumptions are unsuitable.

Reliability:
- Test–retest
- Parallel forms
- Internal consistency
- Inter-rater

Avoid p-hacking. Report analysis transparently and consider confidence intervals, effect sizes, and pre-registration.

## Most important exam message
**Choose statistics based on scale type, distribution, and study design.** Never apply a test just because software offers it.