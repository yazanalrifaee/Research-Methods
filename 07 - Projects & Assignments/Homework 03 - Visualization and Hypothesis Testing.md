# Homework 03 — Visualization and Hypothesis Testing

**Course:** Research Methods — Software Systems Engineering, University of Hildesheim  
**Source:** Homework-03.pdf (1 page)  
**Related lecture:** Chapter 3 — Statistics Basics  
**Related exercise:** Exercise 04 — Chapter 3 Statistics

## Task

The experiment compares two independent groups of Alzheimer’s patients:
- Group 1: visuals
- Group 2: visuals plus intense verbal rehearsal

Each subject is tested only once. The outcome is the number of words remembered.

The homework supplies these hypotheses:

\[
H_0: \mu_1=\mu_2
\]
There is no difference in the average number of remembered words.

\[
H_1: \mu_1\ne\mu_2
\]
The average number of remembered words differs between the techniques.

Because the alternative says “differs” without specifying a direction, this is a two-sided test. Because each subject belongs to only one group, this is an independent two-sample comparison.

# 1. Raw data

**Group 1 — visuals (n = 30):**

7, 5, 5, 3, 4, 7, 3, 6, 1, 2, 10, 9, 3, 10, 2, 8, 5, 5, 8, 1, 2, 5, 1, 12, 8, 4, 15, 5, 3, 4

**Group 2 — visuals + intense verbal rehearsal (n = 30):**

5, 3, 4, 4, 2, 3, 4, 5, 2, 5, 4, 7, 5, 4, 6, 7, 6, 2, 8, 7, 8, 8, 7, 9, 9, 5, 7, 8, 6, 6

# 2. Histograms

A histogram shows the frequency distribution of a numerical variable. Use the same bin edges for both groups to make their distributions comparable.

This solution uses bins of width 2 words with edges:
0.5, 2.5, 4.5, 6.5, 8.5, 10.5, 12.5, 14.5, 16.5.

These bins represent scores 1–2, 3–4, 5–6, 7–8, 9–10, 11–12, 13–14, and 15–16.

## Python code to generate both histograms

The tool is Python 3 with Matplotlib. The code creates side-by-side histograms with identical bins and a shared frequency axis.

~~~python
import matplotlib.pyplot as plt

group1 = [7,5,5,3,4,7,3,6,1,2,10,9,3,10,2,
          8,5,5,8,1,2,5,1,12,8,4,15,5,3,4]

group2 = [5,3,4,4,2,3,4,5,2,5,4,7,5,4,6,
          7,6,2,8,7,8,8,7,9,9,5,7,8,6,6]

bins = [0.5, 2.5, 4.5, 6.5, 8.5, 10.5, 12.5, 14.5, 16.5]

fig, axes = plt.subplots(1, 2, figsize=(11, 4), sharey=True)
axes[0].hist(group1, bins=bins, edgecolor="black")
axes[0].set_title("Group 1 — Visuals")
axes[0].set_xlabel("Words remembered")
axes[0].set_ylabel("Frequency")

axes[1].hist(group2, bins=bins, edgecolor="black")
axes[1].set_title("Group 2 — Visuals + verbal rehearsal")
axes[1].set_xlabel("Words remembered")

fig.tight_layout()
plt.show()
~~~

### Interpretation

- Both groups have most observations in the lower-to-middle part of the range.
- Group 1 has a wider spread and includes a high observation of 15.
- Group 2 ranges only from 2 to 9.
- Histograms describe the observations; they do not establish whether the difference between group means is statistically significant.

# 3. Box plot, whiskers and outliers

For reproducibility, quartiles below use NumPy's linear-interpolation convention (method="linear"). Other quartile conventions can give slightly different values, so the convention should be stated.

| Statistic | Group 1 | Group 2 |
|---|---:|---:|
| Minimum (Q0) | 1 | 2 |
| Q1 (25th percentile) | 3 | 4 |
| Median (Q2) | 5 | 5.5 |
| Q3 (75th percentile) | 7.75 | 7 |
| Maximum (Q4) | 15 | 9 |

## 3.1 Define whiskers and outliers using the 1.5 × IQR rule

\[
IQR=Q_3-Q_1
\]

\[
\text{Lower fence}=Q_1-1.5\times IQR
\]

\[
\text{Upper fence}=Q_3+1.5\times IQR
\]

Outliers are observations outside the fences. Whiskers extend to the most extreme observed values that remain within the fences.

### Group 1

\[
IQR_1=7.75-3=4.75
\]

\[
\text{Lower fence}_1=3-1.5(4.75)=-4.125
\]

\[
\text{Upper fence}_1=7.75+1.5(4.75)=14.875
\]

The minimum 1 is inside the fences. The maximum 15 is above 14.875.

- Whiskers: 1 to 12.
- Potential outlier: 15.

### Group 2

\[
IQR_2=7-4=3
\]

\[
\text{Lower fence}_2=4-1.5(3)=-0.5
\]

\[
\text{Upper fence}_2=7+1.5(3)=11.5
\]

Both the minimum 2 and maximum 9 are inside the fences.

- Whiskers: 2 to 9.
- Outliers: none.

## 3.2 Python code for the box plot

The following uses Matplotlib's standard 1.5 × IQR whisker rule.

~~~python
import matplotlib.pyplot as plt

group1 = [7,5,5,3,4,7,3,6,1,2,10,9,3,10,2,
          8,5,5,8,1,2,5,1,12,8,4,15,5,3,4]

group2 = [5,3,4,4,2,3,4,5,2,5,4,7,5,4,6,
          7,6,2,8,7,8,8,7,9,9,5,7,8,6,6]

plt.figure(figsize=(7, 5))
plt.boxplot([group1, group2],
            labels=["Group 1 — Visuals", "Group 2 — Visuals + rehearsal"],
            whis=1.5)
plt.ylabel("Words remembered")
plt.title("Remembered words by experimental group")
plt.show()
~~~

Note: plotting libraries can use their own quartile interpolation conventions. The explicit quartile table and fence calculations above state the convention used for this written solution.

# 4. Two-sample t-test at a 5% significance level

## 4.1 Descriptive values

| Quantity | Group 1 | Group 2 |
|---|---:|---:|
| Sample size (n) | 30 | 30 |
| Sum | 163 | 166 |
| Mean | 5.4333 | 5.5333 |
| Sample variance (s²) | 11.7023 | 4.2575 |
| Sample standard deviation (s) | 3.4209 | 2.0634 |

\[
\bar{x}_1=\frac{163}{30}=5.4333
\]

\[
\bar{x}_2=\frac{166}{30}=5.5333
\]

Observed difference:

\[
\bar{x}_1-\bar{x}_2=5.4333-5.5333=-0.1000
\]

## 4.2 Select the test

Use **Welch's independent two-sample t-test**. It compares two independent group means without requiring equal population variances. It matches the two-sided alternative hypothesis supplied in the homework.

Significance level:

\[
\alpha=0.05
\]

## 4.3 Calculate the t-statistic

Welch's t-statistic is:

\[
t=\frac{\bar{x}_1-\bar{x}_2}
{\sqrt{\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}}}
\]

Substitute the values:

\[
t=\frac{5.4333-5.5333}
{\sqrt{\frac{11.7023}{30}+\frac{4.2575}{30}}}
\]

\[
t=\frac{-0.1000}{0.72938}\approx -0.1371
\]

Welch–Satterthwaite degrees of freedom:

\[
df\approx47.63
\]

Two-sided p-value:

\[
p\approx0.8915
\]

## 4.4 Decision

\[
p=0.8915>\alpha=0.05
\]

Therefore, **fail to reject H0**.

There is insufficient statistical evidence at the 5% significance level to conclude that the population mean number of remembered words differs between the two techniques.

### Can H0 be accepted?

Strictly, a hypothesis test does not prove or accept H0. The correct conclusion is **fail to reject H0**. The data do not provide statistically significant evidence of a difference; this does not prove that the techniques are equivalent.

## 4.5 Reproduce the t-test using Python and SciPy

The homework allows the use of a tool if its name and function call are reported. This solution uses Python 3, NumPy, and SciPy.

~~~python
import numpy as np
from scipy import stats

group1 = [7,5,5,3,4,7,3,6,1,2,10,9,3,10,2,
          8,5,5,8,1,2,5,1,12,8,4,15,5,3,4]

group2 = [5,3,4,4,2,3,4,5,2,5,4,7,5,4,6,
          7,6,2,8,7,8,8,7,9,9,5,7,8,6,6]

result = stats.ttest_ind(group1, group2,
                         equal_var=False,
                         alternative="two-sided")

print("Group 1 mean:", np.mean(group1))
print("Group 2 mean:", np.mean(group2))
print("Group 1 sample SD:", np.std(group1, ddof=1))
print("Group 2 sample SD:", np.std(group2, ddof=1))
print("t-statistic:", result.statistic)
print("degrees of freedom:", result.df)
print("p-value:", result.pvalue)
~~~

Expected key output (rounding may vary):
- Group 1 mean: 5.4333
- Group 2 mean: 5.5333
- t-statistic: −0.1371
- degrees of freedom: 47.6347
- p-value: 0.8915

The argument equal_var=False selects Welch's test. alternative="two-sided" matches the homework's H1. ddof=1 calculates sample standard deviations.

# 5. Final answer table

| Sub-task | Result |
|---|---|
| 1. Histograms | Same bins for both groups; Group 1 has a wider spread and includes 15. |
| 2. Box plot | Group 1: whiskers 1–12, potential outlier 15. Group 2: whiskers 2–9, no outliers. |
| 3. Two-sample t-test | Welch t ≈ −0.1371, df ≈ 47.63, p ≈ 0.8915. |
| Decision at α = 0.05 | Fail to reject H0. No statistically significant difference is detected. |

# 6. Overall interpretation and limitations

The sample means are almost identical: Group 1 remembered an average of approximately 5.43 words, while Group 2 remembered approximately 5.53 words. Group 1 has greater variability and one potential high outlier under the 1.5 × IQR rule.

The two-sided Welch t-test gives a large p-value (approximately 0.8915), so the observed mean difference is not statistically significant at the 5% level. Based on this sample, the null hypothesis cannot be rejected.

This does **not** establish that the techniques are equally effective. Demonstrating equivalence would require an equivalence-testing design and a predefined margin for a practically meaningful difference.

Assumptions and limitations:
- The groups are independent because each subject is tested once and assigned to one group.
- Observations should be independent within and between groups.
- Welch's test does not require equal population variances.
- Group 1 has a high observation (15) and greater spread; this should be considered when interpreting the result.
- The homework does not specify whether assignment to groups was randomized, so do not claim that the experiment proves a causal effect.
- A non-significant result is not proof of no effect or equivalence.

# 7. Key concepts for the exam

1. Histograms show the distribution of one numerical variable.
2. Box plots summarize median, quartiles, spread, and potential outliers.
3. The 1.5 × IQR rule defines potential outliers; whiskers end at the most extreme non-outlier observations.
4. Independent groups call for an independent two-sample test, not a paired t-test.
5. The wording “differs” means a two-sided alternative hypothesis.
6. If p > α, fail to reject H0; do not say H0 has been proven or accepted.
7. Welch's t-test is appropriate when equal variances should not be assumed.
