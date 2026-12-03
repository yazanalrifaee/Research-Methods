# Lecture 03 — Statistics Basics

**Lecturer:** Holger Eichelberger, Software Systems Engineering, University of Hildesheim  
**Source material:** RM-ch3-Statistics.pdf and transcripts RM-ch3.1–3.4  
**Course:** Research Methods

> This note follows the lecture's structure and terminology. It focuses on applying statistics in research, not proving statistical theory.

## 1. Why statistics in research?

The lecture presents statistical methods as tools to:
- summarize measured findings;
- present findings visually;
- identify outliers and understand whether data reduction is justified;
- check data validity and detect measurement/data problems;
- identify and validate relationships or correlations;
- test hypotheses;
- support systematic generalization of findings.

Statistics helps move from collected measurements to conclusions whose uncertainty and reliability can be assessed.

## 2. Basic terms

### Population
A **population** is the set of similar items or events of interest for a particular question or experiment. It may be very large or potentially infinite.

Example from the lecture:
- Population: all fifth-grade pupils in Lower Saxony.

### Sample
A **sample** is a subset of the population used in statistical analysis to represent it.

Example:
- Sample: 150 fifth-grade pupils selected from Lower Saxony.

If the sample is chosen properly, characteristics of the population can be estimated from the sample. The selection matters: selecting pupils from only one class in Hildesheim may not represent all fifth-grade pupils in Lower Saxony. Sampling bias can undermine generalization.

### Descriptive statistics
Descriptive statistics summarize findings about a sample or population. Examples include the mean and standard deviation. They help communicate the data and understand its characteristics before applying further analyses.

### Inferential statistics
Inferential statistics draw conclusions beyond the observed sample. The lecture includes hypothesis testing, estimation, correlation, and forecasting as examples. Conclusions from samples involve uncertainty.

### Random / stochastic variable
A **random (stochastic) variable** is a variable quantity whose possible values depend in a random manner on outcomes of events. For example, the amount of memory installed in a computer is fixed under a given configuration, whereas the number of input events processed in a time interval can fluctuate with workload.

## 3. Descriptive statistics

Descriptive statistics serve two purposes:
1. Present a concise description of the sample to readers.
2. Help researchers understand the data before choosing inferential methods.

They can reveal concentration, spread, unusual observations, and potential violations of assumptions. The lecture emphasizes that outliers may be informative rather than automatically removable.

The lecture groups descriptive measures into:

- **Central tendency:** Where is the midpoint or typical value?
- **Dispersion:** How concentrated or spread out are the values?
- **Dependency:** How strongly are two stochastic variables related?

### 3.1 Scale types restrict valid statistics

The lecture's slide 9 table links scale types to suitable statistics:

| Scale | Central tendency | Dispersion | Dependency / correlation examples |
|---|---|---|---|
| Nominal | Mode | Frequency | Phi, rank-biserial, point-biserial |
| Ordinal | Median, percentile | Interval of variation | Spearman, Kendall |
| Interval | Arithmetic mean | Standard deviation, variance, range | Pearson |
| Ratio | Geometric mean | Coefficient of variation | (Ratio-level measures permit the lower-scale measures too) |

**Rule from the lecture:** statistics suitable for a lower scale can also be used for a more powerful scale, but not vice versa. For example, mode is usable for all scale types, while arithmetic mean requires at least interval-scale data.

This is why numeric labels alone do not justify arithmetic operations.

### 3.2 Central tendency

Central tendency describes a typical or central value.

**Arithmetic mean**

For (n) observations:
[
\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i
]

Example from the lecture: (x=(1,1,2,4)), so the arithmetic mean is (2).

Use it for interval and ratio data. It is sensitive to extreme values.

**Geometric mean**

[
G=\left(\prod_{i=1}^{n}x_i\right)^{1/n}
]

The lecture states it is defined only when all observations are positive (non-negative but not zero, as presented in the slide). It is appropriate for ratio-scale quantities and is less sensitive to large values than the arithmetic mean.

For (x=(1,1,2,4)), the lecture gives a geometric mean of approximately 1.681.

**Median**

The median is the middle value after sorting observations.
- For an odd number of observations, take the middle observation.
- For an even number, the lecture notes that averaging the two middle values requires an interval-scale assumption. For lower scales, one cannot simply average category values; report the central category or use a suitable percentile convention.

Median is suitable for ordinal, interval, and ratio data and is less sensitive to outliers than the mean.

**Percentiles and quartiles**
- The (p)-th percentile is a value at or below which approximately (p)% of observations lie.
- The median is the 50th percentile.
- The first quartile is the 25th percentile.
- The third quartile is the 75th percentile.

**Mode**
The mode is the most frequently occurring value/category. It is the central-tendency measure available for nominal data. A distribution can have more than one mode (multimodal).

**Shape and central measures**
The lecture notes that symmetry can be explored by comparing mean, median, and mode. In a symmetric distribution these measures may coincide; differences between them can indicate skewness/asymmetry. This is a useful indication, not a universal proof of distribution shape.

### 3.3 Dispersion

Dispersion describes how spread out observations are.

**Variance**

The variance is based on squared deviations from the mean. For a sample, the commonly used unbiased sample variance is:
[
s^2=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2
]

The lecture explains why dividing by (n-1), rather than (n), is used for an unbiased estimate of population variance. Squaring means the unit is squared.

**Standard deviation**
[
s=\sqrt{s^2}
]
It is the square root of variance and returns dispersion to the original unit of measurement.

**Range**
The range is maximum minus minimum. It is easy to understand but depends only on the two extreme observations.

**Coefficient of variation**
[
CV=\frac{s}{\bar{x}}
]
Often expressed as a percentage. It describes standard deviation relative to the mean and is meaningful for ratio-scale data with a meaningful positive mean.

**Interquartile range (IQR)**
[
IQR=Q_3-Q_1
]
It describes the spread of the middle 50% of observations and is less affected by extreme values than the range.

### 3.4 Dependency and correlation

Dependency measures how two stochastic variables are related.

**Covariance** indicates whether two variables tend to vary together. Its magnitude depends on the units of the variables.

**Pearson correlation coefficient**
[
r=\frac{\operatorname{cov}(X,Y)}{s_Xs_Y}
]
- Ranges from -1 to +1.
- +1: perfect positive linear relationship.
- -1: perfect negative linear relationship.
- 0: no linear correlation.

The lecture warns: zero Pearson correlation does **not** prove independence. A strong nonlinear relationship can exist even when Pearson correlation is zero. Pearson is intended for suitable interval/ratio data and the lecture discusses its use with normally distributed samples.

**Spearman rank-order correlation**
- Converts observations to ranks and calculates association between the ranks.
- Suitable for ordinal data and more general than Pearson with respect to distribution assumptions.
- Measures monotonic association, not necessarily a linear relationship.

**Kendall correlation**
The lecture discusses rank-based dependency measures and agreement/disagreement approaches, including Kendall. It is suitable for ordinal/ranked data.

**Nominal association**
For nominal variables, use association measures based on category agreements/disagreements (the slide lists Phi, rank-biserial, and point-biserial for particular variable configurations). Do not assign arbitrary numbers to categories and then interpret Pearson correlation as if the numbers had magnitude.

**Correlation is not causation.** A relationship between two measured variables does not establish that one causes the other.

### 3.5 Summarizing results

The lecture's example table reports mean response time, a confidence interval, and standard deviation for different configurations. It illustrates why a report should not rely on a mean alone:
- mean describes central tendency;
- standard deviation describes dispersion;
- confidence interval communicates uncertainty about an estimated parameter.

The lecture recommends considering confidence intervals for random/non-deterministic measurements and cautions that arithmetic means should be used only when their semantics are meaningful. It also mentions the harmonic mean for derived rates.

## 4. Distributions

A **distribution** describes the probabilities or frequencies of possible outcomes of a random variable. Distributions may be:
- discrete or continuous;
- univariate (one variable) or multivariate (several variables).

Some statistical methods are independent of a particular distribution; others require assumptions such as normality. Applying a method when its distributional assumptions do not hold can produce misleading conclusions.

### 4.1 Normal distribution

The normal distribution is a continuous, bell-shaped, symmetric distribution characterized by its mean and variance.
- The standard normal distribution has mean 0 and variance 1.
- The lecture also mentions the log-normal distribution, where the logarithm of the variable is normally distributed.

The lecture notes that averages of sufficiently many independent random variables can become approximately normally distributed under suitable conditions (central-limit-type reasoning).

**Do not assume collected data are normally distributed.** Check the data first. The lecture shows:
- histograms as a visual inspection;
- Q–Q (quantile–quantile) plots, where points closer to the reference line indicate a distribution more consistent with normality.

Normalization/transformation may be considered when required, but it changes the original data distribution and can itself affect interpretation.

### 4.2 Pareto distribution

The Pareto distribution is a heavy-tailed, power-law distribution for positive values. It differs substantially from the normal distribution; its mean and variance behavior depends on its parameters. A normality-dependent statistical method may not be suitable for Pareto-distributed data.

### 4.3 Continuous uniform distribution

A continuous uniform distribution assumes values are equally likely over a bounded interval ([a,b]). Its density is constant within that interval and zero outside it.

The lecture also illustrates a bounded/step-like measurement pattern (for example, a system remaining at a level during an interval and then returning to a baseline) to emphasize that real data can have shapes unlike a normal distribution.

## 5. Graphical visualization

The lecture gives two reasons to visualize data:
1. Communicate results clearly in papers and presentations.
2. Explore and debug data before applying statistical methods.

Visualization can reveal missing values, strange patterns, outliers, and data-processing errors that are hard to notice from code or summary numbers alone.

### 5.1 Scatterplot
- Displays paired observations of two variables as points.
- Helps inspect dependency, spread, clusters, and outliers.
- Always label both axes, include units, and explain whether larger values are better or worse.

### 5.2 Histogram
- Displays the frequency or relative frequency of values in bins for one variable.
- Helps inspect distribution shape, concentration, skewness, and possible normality.
- Bin choices affect appearance, so interpret carefully.

### 5.3 Box-and-whisker plot
The lecture describes:
- median as the line inside the box;
- first and third quartiles as the box boundaries;
- whiskers as lower/upper limits, whose exact definition must be stated;
- individual points beyond whiskers as potential outliers.

The box summarizes the middle 50% of observations. Box plots help compare spread and skewness, but do not show every detail of the distribution. Different conventions exist for whiskers and outlier marking; explain the convention used.

### 5.4 Violin plot
A violin plot combines a box-plot-like summary with a density representation. It shows where observations are concentrated and can reveal multimodal shapes that a simple box plot may hide.

### 5.5 Error bars and confidence intervals
Repeated measurements vary. Figures can show error bars or confidence intervals to communicate this variability/uncertainty. A figure must explain what the bars represent (e.g., standard deviation, standard error, or confidence interval); otherwise readers cannot interpret them correctly.

**Visualization checklist**
- Label axes and units.
- State what “better” or “worse” means, if relevant.
- Explain error bars/whiskers and the summary statistic.
- Choose a plot suitable for the variable(s) and scale.
- Inspect plots before statistical testing.
- Do not remove outliers automatically.

## 6. Hypothesis testing

Hypothesis testing uses sample measurements to assess competing statements about a population or process.

### 6.1 Null and alternative hypotheses

- **Null hypothesis ((H_0)):** typically states no difference/no effect or the baseline situation.
- **Alternative hypothesis ((H_1)):** states the expected research effect or difference.

Hypotheses should:
- be declarative and testable;
- state a relationship between variables;
- reflect the research question/theory;
- be concise and specific.

The lecture's workflow connects research question → operationalization (e.g., GQM) → study design/experiment → hypotheses → data collection → statistical analysis.

### 6.2 One-sided and two-sided hypotheses

- **One-sided:** specifies a direction, e.g. method A produces a higher value than method B.
- **Two-sided:** tests for a difference in either direction, without specifying which is higher.

Choose the direction before examining results. The formulation determines the statistical test's critical region.

### 6.3 Significance level, critical region, and p-value

The **significance level α** is chosen before analysis. It defines the tolerated probability of a Type I error under the null hypothesis.

The **critical region** is the set of test-statistic values for which (H_0) is rejected. For a one-sided test, the region is in one tail; for a two-sided test, it is split between both tails.

The **p-value** is the probability, assuming (H_0) is true, of obtaining a test result at least as extreme as the observed result. A result is statistically significant at level α when (p \leq \alpha).

Do not interpret the p-value as:
- the probability that (H_0) is true;
- the probability that the result happened “by chance” in an unconditional sense;
- the size or practical importance of an effect.

If a result is not significant, we **fail to reject (H_0)**. This does not prove (H_0) is true.

### 6.4 Type I and Type II errors

| Reality / decision | Reject (H_0) | Do not reject (H_0) |
|---|---|---|
| (H_0) is true | Type I error (α) | Correct decision |
| (H_0) is false | Correct detection (power = (1-β)) | Type II error (β) |

- **Type I error (α):** reject a true null hypothesis (false positive).
- **Type II error (β):** fail to reject a false null hypothesis (false negative).
- **Power ((1-β)):** probability of rejecting (H_0) when it is false.

The lecture notes that larger samples can reduce Type II error / improve power, all else being equal.

### 6.5 Parametric and non-parametric tests

**Parametric tests**
- Depend on a model with distributional assumptions, often normality.
- The lecture presents the t-test and ANOVA as examples.
- Check prerequisites before applying them.

**Non-parametric tests**
- Make fewer or different distributional assumptions.
- Examples discussed include rank-based tests such as Mann–Whitney and Kruskal–Wallis.
- The lecture notes that parametric tests often have greater power when their assumptions are met; non-parametric tests are useful when those assumptions are not suitable.

The choice is not “parametric is always better” or “non-parametric is always safer.” Select based on scale type, design, assumptions, and desired power.

### 6.6 t-test

The lecture presents the t-test as a parametric method for comparing means of two samples.

For two independent, normally distributed samples, the null hypothesis is that their population means are equal:
[
H_0: \mu_X=\mu_Y
]

The test statistic compares the observed difference in sample means with its estimated standard error. A sufficiently extreme test statistic (relative to the t-distribution and chosen significance level) leads to rejection of (H_0).

There are variants for different designs, including independent and paired/dependent samples. Choose the variant that matches whether observations are independent or paired.

### 6.7 ANOVA

**ANOVA (analysis of variance)** compares means across multiple groups. The lecture focuses on one-way ANOVA and also mentions two-way ANOVA when there is more than one factor.

- (H_0): all group means are equal.
- (H_1): at least one group mean differs.

ANOVA compares variation between groups with variation within groups using an F-statistic. Under (H_0), the F-statistic is expected to be near 1; a sufficiently large value supports rejecting (H_0).

The lecture identifies assumptions including normally distributed samples and homogeneous (approximately equal) variances. It mentions the Levene test as a way to assess variance homogeneity.

ANOVA tells us that some group difference exists; further analysis is needed to identify which groups differ.

### 6.8 Selecting a test

The lecture's decision tree considers:
- how many groups/variables are compared;
- whether observations are independent or repeated/paired;
- whether one or multiple factors are involved;
- whether parametric assumptions are satisfied.

Typical choices described:
- Two independent groups: independent-samples t-test (if assumptions are met).
- Two paired/dependent measurements: paired t-test (if assumptions are met).
- More than two independent groups: one-way ANOVA (if assumptions are met).
- More than two repeated measurements: repeated-measures ANOVA variant.
- More than one factor: two-way ANOVA.
- If assumptions are not met, consider an appropriate non-parametric alternative, such as Mann–Whitney or Kruskal–Wallis depending on the design.

Always confirm the actual study design and assumptions rather than choosing a test from group count alone.

### 6.9 Reliability

The lecture introduces several forms of reliability:

- **Test–retest reliability:** repeat the same measurement/experiment after an interval and examine consistency.
- **Parallel-forms reliability:** use equivalent forms of a test/measurement and examine whether they produce consistent results.
- **Internal consistency reliability:** assess whether items in a test measure the same underlying construct.
- **Inter-rater reliability:** assess agreement between different raters/observers.

These are often assessed with correlations or other agreement measures. The appropriate measure depends on the data and design.

### 6.10 Criticism and careful use of p-values

The lecture warns against treating the p-value as a magical indicator of research quality. It discusses:
- **p-hacking / p-dredging:** repeatedly changing analyses, choices, or experiments until a desired p-value is obtained;
- the risk of finding patterns that are not reliable;
- the importance of transparency and reporting analysis decisions;
- alternatives or complements such as confidence intervals and effect sizes;
- pre-registration as a way to state hypotheses and analysis plans before seeing results.

Statistical significance is not the same as practical importance or reliability.

## 7. Practical tools

The lecture mentions R as an open-source statistical tool with broad capabilities, including handling large datasets. The main lesson is to understand the data and method rather than blindly trusting software output.

## 8. Chapter 3 — essential takeaways

1. A sample is used to infer characteristics of a population; representativeness matters.
2. Descriptive statistics summarize observed data; inferential statistics support conclusions beyond the sample.
3. Scale type restricts which statistics are meaningful.
4. Central tendency, dispersion, and dependency answer different questions.
5. Check distributions and assumptions before selecting statistical tests.
6. Visualize data before analysis to discover errors, outliers, and patterns.
7. Hypothesis tests compare (H_0) and (H_1) using a preselected significance level.
8. A non-significant result does not prove the null hypothesis.
9. Understand Type I error, Type II error, and power.
10. Choose tests based on scale, distributional assumptions, and experimental design.
11. Reliability concerns consistency of measurements.
12. A p-value alone does not establish practical importance or research quality.

## Quick glossary

| Term | Meaning |
|---|---|
| Population | Entire set of items/events of interest |
| Sample | Subset used for analysis |
| Descriptive statistics | Summarize the observed sample |
| Inferential statistics | Draw conclusions beyond the sample |
| Stochastic variable | Variable whose values depend on random outcomes |
| Central tendency | Typical/middle value |
| Dispersion | Spread of values |
| Dependency | Relationship between variables |
| Outlier | Observation unusually far from the rest under a chosen criterion |
| Distribution | Probabilities/frequencies of possible values |
| (H_0) | Null hypothesis |
| (H_1) | Alternative hypothesis |
| α | Significance level / Type I error probability |
| β | Type II error probability |
| Power | (1-β) |
| p-value | Probability under (H_0) of a result at least as extreme as observed |
| Parametric test | Test based on distribution/model assumptions |
| Non-parametric test | Test with fewer/different distribution assumptions |
