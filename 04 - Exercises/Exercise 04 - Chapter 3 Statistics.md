# Exercise 04 — Chapter 3: Statistics

**Course:** Research Methods — Software Systems Engineering, University of Hildesheim  
**Exercise date:** 26.11.2026  
**Source:** Exercise-04-Slides.pdf (10 slides)  
**Related lecture:** Chapter 3 — Statistics Basics

This exercise revisits data visualization and hypothesis testing. It also introduces Homework 3, which uses the Alzheimer’s-patient memory data from Homework 2.

# 1. Visualizing the experience/performance data (slide 4)

The exercise reuses the data from the previous week. Runtime is measured in milliseconds, with seven runs for each participant.

| Years of experience | Runtime measurements (ms) |
|---:|---|
| 7 | 1077, 1065, 1139, 1121, 1140, 1074, 1124 |
| 3 | 586, 544, 565, 594, 563, 607, 590 |
| 1 | 1217, 1180, 1173, 1225, 1238, 1214, 1187 |
| 7 | 530, 453, 508, 490, 472, 504, 572 |
| 2 | 582, 650, 599, 580, 613, 628, 649 |

## Appropriate visualizations

**Best first choice: scatter plot.**
- X-axis: years of programming experience.
- Y-axis: runtime in milliseconds.
- Each point can represent one run, or each participant can be represented by their mean/median runtime with an indication of within-participant variation.
- Lower runtime means faster execution.

A scatter plot is appropriate because we want to inspect the relationship between two quantitative variables. A box plot grouped by experience can also help compare runtime distributions, but note that the two participants with seven years of experience have very different runtimes.

**Important interpretation:** The two seven-year participants have substantially different runtime ranges. This warns us not to conclude that years of experience alone explain runtime. Participant characteristics, implementation choices, task differences, or other factors may matter.

# 2. Choosing the right visualization (slide 5)

The slide gives paired observations:

| X | 5 | 1 | 4 | 3 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|
| Y | 4 | 8 | 6 | 6 | 4 | 2 |

The correct choice is **B — the scatter plot**.

Why?
- Each X value is paired with the Y value directly below it.
- A scatter plot preserves the pairs: (5,4), (1,8), (4,6), (3,6), (7,4), (8,2).
- It reveals the relationship/pattern between two numerical variables.
- Chart A is a grouped bar chart indexed by row number; it does not communicate the X–Y relationship as clearly and can imply that X and Y are two separate series.

The points show a generally negative relationship: larger X values tend to be associated with smaller Y values.

# 3. Identifying misleading visualizations (slide 6)

The data are:

4.54, 5.05, 5.20, 5.25, 5.26, 5.39, 5.59, 5.68, 5.90, 5.94

The intended display is a box-and-whisker plot that accurately represents the data, including the low value 4.54.

Using the common median-of-halves convention:
- Minimum (Q0): 4.54
- First quartile (Q1): (5.05 + 5.20) / 2 = 5.125
- Median (Q2): (5.26 + 5.39) / 2 = 5.325
- Third quartile (Q3): (5.59 + 5.68) / 2 = 5.635
- Maximum (Q4): 5.94

**Best matching option: C.** It shows the full lower whisker reaching the minimum and the box/median in the positions consistent with the data. Option A marks 4.54 as a separate outlier and omits it from the whisker; the slide provides no outlier rule that justifies doing so. Options B and D place the quartile boundaries at positions that do not match the median-of-halves quartiles above.

**Quartile-convention note:** Different software/textbooks use different quartile interpolation methods. State the convention used when reporting exact quartiles. The key visual point here is not to hide or misclassify the 4.54 observation without a justified outlier rule.

# 4. Defining hypotheses (slide 7)

Scenario from the slide:

> Experienced programmers may write more performant programs. The research question asks whether implementations written by programmers with longer working experience exhibit better performance. Runtime of solutions to programming tasks will be measured.

Let:
- (\mu_E) = mean runtime for the experienced-programmer group.
- (\mu_L) = mean runtime for the less-experienced-programmer group.

Since **lower runtime means better performance**, the directional hypotheses are:

**Null hypothesis (H0):**
\[
H_0: \mu_E \geq \mu_L
\]
Experienced programmers do not have a lower mean runtime than less-experienced programmers.

**Alternative hypothesis (H1):**
\[
H_1: \mu_E < \mu_L
\]
Experienced programmers have a lower mean runtime (better performance).

Some introductory treatments express the null as equality, (H_0: \mu_E = \mu_L), against the directional alternative. The important point is to define the direction correctly: better performance means **less** runtime, not more.

# 5. Error types: alpha, beta, p-value and power (slide 8)

The slide gives these hypotheses:

- (H_0): There is no difference in memory consumption between Java and C++ programs.
- (H_1): Java programs have higher memory consumption than C++ programs.

In this scenario:

## Alpha (α) — Type I error probability
Alpha is the chosen significance level: the probability of rejecting H0 when H0 is actually true.

Here, it is the risk of concluding that Java programs consume more memory than C++ programs when in reality there is no such difference (under the null hypothesis).

## Beta (β) — Type II error probability
Beta is the probability of failing to reject H0 when the alternative is true.

Here, it is the risk of not detecting that Java programs really do consume more memory than C++ programs.

## Power (1 − β)
Power is the probability of correctly rejecting H0 when the alternative is true.

Here, it is the probability that the study detects the higher memory consumption of Java programs when that difference really exists.

Higher power means a lower probability of a Type II error, for the specified effect and assumptions.

## p-value
The p-value is the probability, assuming H0 is true, of obtaining a result at least as extreme as the one observed in the direction specified by H1.

Here, it measures how surprising the observed evidence of higher Java memory consumption (or an even stronger difference) would be if there were truly no difference.

**Important:** The p-value is not the probability that H0 is true, and it is not the probability that the result happened “by chance.” Compare it with the chosen α to make a test decision.

# 6. Next homework announced (slide 10)

The next homework uses the same Alzheimer’s-patient memory experiment data as Homework 2. It asks for:
1. Visualizations: a histogram and a box-and-whisker plot.
2. Application of a t-test.

This connects descriptive statistics and visualization to inferential statistics and hypothesis testing.

# 7. Quick answer key

| Slide | Question | Answer |
|---|---|---|
| 4 | Appropriate visualization for experience and runtime | Scatter plot; optionally show repeated runs/participant summaries |
| 5 | Prefer visualization A or B for paired X/Y values? | **B — scatter plot** |
| 6 | Which box plot fits the listed values? | **C**, using the median-of-halves quartile convention and retaining the minimum as a whisker endpoint |
| 7 | Define H0 and H1 for experience vs. runtime | H0: experienced mean runtime is not lower; H1: experienced mean runtime is lower |
| 8 | Explain α | Type I error probability |
| 8 | Explain β | Type II error probability |
| 8 | Explain p-value | Probability, assuming H0, of observing evidence at least as extreme as the result |
| 8 | Explain power | 1 − β; probability of detecting the effect when H1 is true |

# 8. Key takeaways

- Use a scatter plot to visualize the relationship between two paired numerical variables.
- Use histograms to inspect the distribution of one numerical variable and box plots to summarize its center, spread, and potential outliers.
- Do not label or remove outliers without a justified rule.
- When the outcome is runtime, lower values indicate better performance.
- Define the direction of H1 from the research question and the meaning of the measurement.
- α is the Type I error probability; β is the Type II error probability; power is 1 − β.
- The p-value is calculated under the assumption that H0 is true; it is not the probability that H0 itself is true.
