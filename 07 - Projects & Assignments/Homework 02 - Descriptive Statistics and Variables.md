# Homework 02 — Descriptive Statistics, Population, Sample and Variables

**Course:** Research Methods — Software Systems Engineering, University of Hildesheim  
**Source:** Homework-02.pdf  
**Related lecture:** Chapter 3 — Statistics Basics

These are suggested solutions with explicit calculation conventions. For Task 1, the standard deviation is the **sample standard deviation** (denominator n−1). Quartiles use NumPy's default linear interpolation method (Type 7). Other quartile conventions can give slightly different values, so the convention must be stated.

# Task 1 — Descriptive Statistics

## 1. Understand the experiment

The study compares two techniques intended to help Alzheimer’s patients remember the order of daily tasks:
- **Group 1:** visuals
- **Group 2:** visuals plus intense verbal rehearsal

Each subject is tested only once. The outcome is the **number of words remembered**. There are 30 observations in each group.

## 2. Descriptive statistics overview

| Statistic | Group 1: visuals | Group 2: visuals + rehearsal |
|---|---:|---:|
| Number of observations (n) | 30 | 30 |
| Sum | 163 | 166 |
| Mean | **5.4333** | **5.5333** |
| Median (Q2) | **5.00** | **5.50** |
| Sample standard deviation (s) | **3.4209** | **2.0634** |
| Q0 (minimum) | **1** | **2** |
| Q1 (25th percentile) | **3** | **4** |
| Q2 (50th percentile) | **5** | **5.5** |
| Q3 (75th percentile) | **7.75** | **7** |
| Q4 (maximum) | **15** | **9** |

### Initial interpretation
- The group means are very close: approximately 5.43 versus 5.53 words.
- Group 2 has a slightly higher median (5.5 versus 5).
- Group 1 has considerably greater variability (sample SD ≈ 3.42 versus 2.06).
- Group 1 includes a high value of 15, while Group 2's maximum is 9.
- These descriptive statistics alone do not establish that one technique is more effective. Inferential analysis and consideration of study design would be needed.

## 3. Detailed calculations

### 3.1 Mean

The arithmetic mean is:

\[
\bar{x}=\frac{\sum_{i=1}^{n}x_i}{n}
\]

Both groups contain n = 30 observations.

**Group 1:**
\[
\bar{x}_1=\frac{163}{30}=5.4333
\]

**Group 2:**
\[
\bar{x}_2=\frac{166}{30}=5.5333
\]

### 3.2 Median

First, sort the observations. With 30 values, the median is the average of the 15th and 16th sorted values.

**Group 1 (sorted):**

1, 1, 1, 2, 2, 2, 3, 3, 3, 3, 4, 4, 4, 5, **5, 5**, 5, 5, 6, 7, 7, 8, 8, 8, 9, 10, 10, 12, 15

\[
Q2_1=\frac{5+5}{2}=5
\]

**Group 2 (sorted):**

2, 2, 2, 3, 3, 4, 4, 4, 4, 4, 5, 5, 5, 5, **5, 6**, 6, 6, 6, 7, 7, 7, 7, 7, 8, 8, 8, 8, 9, 9

\[
Q2_2=\frac{5+6}{2}=5.5
\]

### 3.3 Sample standard deviation

The sample standard deviation measures spread around the sample mean:

\[
s=\sqrt{\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1}}
\]

We use n−1 = 29 in the denominator because these are sample observations and we calculate the sample standard deviation.

**Group 1:**

\[
\sum x_i=163,\quad \sum x_i^2=1255
\]

Using the computational identity:

\[
\sum(x_i-\bar{x})^2=\sum x_i^2-\frac{(\sum x_i)^2}{n}
\]

\[
=1255-\frac{163^2}{30}=369.3667
\]

\[
s_1=\sqrt{\frac{369.3667}{29}}\approx\boxed{3.4209}
\]

**Group 2:**

\[
\sum x_i=166,\quad \sum x_i^2=1008
\]

\[
\sum(x_i-\bar{x})^2=1008-\frac{166^2}{30}=89.8667
\]

\[
s_2=\sqrt{\frac{89.8667}{29}}\approx\boxed{2.0634}
\]

Interpretation: Group 1's remembered-word counts are more spread out around their mean than Group 2's.

### 3.4 Quartiles Q0–Q4

For this solution:
- Q0 = minimum
- Q1 = 25th percentile
- Q2 = median (50th percentile)
- Q3 = 75th percentile
- Q4 = maximum

The 25th and 75th percentiles use **linear interpolation** (NumPy's default method="linear", also known as the common Type 7 convention). This matters: other quartile conventions can produce a different Q3 for Group 1.

**Group 1:** Q0 = 1, Q1 = 3, Q2 = 5, Q3 = 7.75, Q4 = 15.

**Group 2:** Q0 = 2, Q1 = 4, Q2 = 5.5, Q3 = 7, Q4 = 9.

### 3.5 Tool used and reproducibility

The calculations can be reproduced with **Python 3 and NumPy**:

~~~python
import numpy as np

group1 = [7,5,5,3,4,7,3,6,1,2,10,9,3,10,2,
          8,5,5,8,1,2,5,1,12,8,4,15,5,3,4]

group2 = [5,3,4,4,2,3,4,5,2,5,4,7,5,4,6,
          7,6,2,8,7,8,8,7,9,9,5,7,8,6,6]

for group in [group1, group2]:
    print("n:", len(group))
    print("mean:", np.mean(group))
    print("median:", np.median(group))
    print("sample SD:", np.std(group, ddof=1))
    print("Q0-Q4:", np.quantile(group, [0, .25, .5, .75, 1],
                                method="linear"))
~~~

- np.mean() calculates the arithmetic mean.
- np.median() calculates the median.
- np.std(group, ddof=1) calculates the **sample** standard deviation. The ddof=1 setting is important; the default ddof=0 calculates population standard deviation.
- np.quantile(..., method="linear") calculates Q0 through Q4 using linear interpolation.

## 4. What can we conclude?

Descriptively, Group 2 has a marginally higher average and median number of remembered words, and its results are less dispersed. Group 1 has greater variability and includes the largest observed score.

However, the difference in means is small, and descriptive statistics alone do not show whether the difference is statistically significant or caused by the technique. The assignment says each subject is tested once and assigned to one of two groups; the groups are independent in the described design. A suitable inferential comparison would require checking assumptions and selecting an appropriate test. The homework asks for descriptive statistics, so no significance claim should be made from these summaries alone.

# Task 2 — Population, Sample, Variables

## Scenario

A development team has created a web application for tracking daily tasks and improving productivity. Before launch, it surveys different groups of potential users to assess satisfaction.

### Population

The **population** is all potential users whom the team wants the results to represent — the target group of people who could use the web application.

The population should be defined more precisely by the team (for example, intended user type, region, or eligibility criteria). The homework does not specify those boundaries.

### Sample

The **sample** is the subset of potential users who actually take part in the survey and provide responses.

The sample should represent the target population as well as possible. If only one narrow group responds, the results may not generalize to all potential users.

### Independent variable(s)

The scenario says feedback is gathered from different groups of potential users, but it does not explicitly define which group characteristics are recorded. Possible independent/grouping variables could include:
- user group or user type;
- age group;
- prior experience with task-management applications;
- frequency of using similar applications.

These are examples, not variables explicitly specified in the homework. The exact independent variables depend on which characteristics the team collects and compares.

### Dependent variable

The **dependent variable** is user satisfaction with the new web application, as measured by the survey (for example, a satisfaction rating or score).

If the survey includes multiple satisfaction questions, the team should define whether the outcome is each individual item or a combined satisfaction score.

### Summary

| Element | Answer |
|---|---|
| Population | All potential users in the application's intended target population |
| Sample | Potential users who actually take part in the survey |
| Independent variable(s) | User group / user characteristics used to compare satisfaction (must be specified and collected) |
| Dependent variable | User satisfaction with the web application |

## Key takeaways

- A population is the full target group; a sample is the subset observed.
- Mean and median describe central tendency; standard deviation describes dispersion.
- Always state whether standard deviation is calculated for a sample or a whole population.
- Quartile values depend on the convention/software method, so document it.
- Descriptive statistics describe observed data; they do not by themselves establish statistical significance or causality.
- Independent variables are potential explanatory/grouping variables; the dependent variable is the outcome being assessed.
