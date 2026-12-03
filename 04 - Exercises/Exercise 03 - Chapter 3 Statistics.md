# Exercise 03 — Chapter 3: Statistics

**Source:** Exercise-03-Slides.pdf (6 slides)  
**Related lecture:** Chapter 3 — Statistics Basics  
**Lecturer on exercise slides:** Adam Krafczyk, M. Sc.

This document provides worked answers and explains the reasoning using the concepts from Chapter 3. The descriptive-statistics calculations below are calculated from the seven benchmark runs shown on slide 5.

---

## 1. Populations, samples, and variables

### Exercise scenario (slide 4)

> “I suspect that experienced programmers write more performant code. To test that theory, I plan to conduct a study where I let my coworkers solve a programming exercise. I then run a performance benchmark on all solutions.”

**Question:** What are the population, sample, and variables?

### Suggested answer

**Population:** All programmers to whom the researcher wants to generalize the claim. Depending on the intended scope, this could be all professional programmers, or a more narrowly defined population such as programmers with comparable skills and working contexts.

**Sample:** The researcher's coworkers who participate in the study and provide a solution to the programming exercise.

**Variables:**
1. **Programming experience** — measured in years.
2. **Solution performance** — measured by the benchmark, here runtime in milliseconds.

Potential additional variables worth controlling or recording:
- programming language and compiler/runtime version;
- hardware and benchmark environment;
- familiarity with the task;
- code quality or implementation approach.

These additional factors can affect runtime, so they may confound the relationship between experience and performance.

### Important interpretation

The study investigates whether experience is associated with performance. It does not automatically show that experience causes faster code. Also, coworkers may not be a representative sample of all programmers, which limits generalization.

---

## 2. Descriptive statistics

### Exercise data (slide 5)

Each row contains one participant's years of experience and seven benchmark runtime measurements:

| Experience (years) | Runtime measurements (ms) |
|---:|---|
| 7 | 1077, 1065, 1139, 1121, 1140, 1074, 1124 |
| 3 | 586, 544, 565, 594, 563, 607, 590 |
| 1 | 1217, 1180, 1173, 1225, 1238, 1214, 1187 |
| 7 | 530, 453, 508, 490, 472, 504, 572 |
| 2 | 582, 650, 599, 580, 613, 628, 649 |

**Task:** Use appropriate descriptive statistics on this data.

### 2.1 Identify the variables and scales

| Variable | Type | Scale | Explanation |
|---|---|---|---|
| Years of programming experience | Quantitative | Ratio | Has a meaningful zero; 4 years is twice 2 years |
| Runtime (milliseconds) | Quantitative | Ratio | Has a meaningful zero; ratios of durations are meaningful |

The runtime is measured repeatedly seven times for each participant/solution. The repeated runs help characterize benchmark variability.

### 2.2 Which descriptive statistics are appropriate?

Since both variables are ratio-scale, we can use:
- arithmetic mean and median for central tendency;
- minimum, maximum, and range for spread;
- sample standard deviation to describe variation between repeated runs.

The mean and standard deviation are useful summaries, but the median and range also help show whether a few unusually high or low measurements influence the mean.

### 2.3 Calculations by participant

For each participant, calculate:
- **Mean:** sum of the seven runtimes divided by 7.
- **Median:** middle value after sorting the seven runtimes.
- **Sample standard deviation:** spread of the repeated measurements around the mean, using (n-1) in the denominator.
- **Range:** maximum minus minimum.

| Experience (years) | Mean runtime (ms) | Median (ms) | Sample SD (ms) | Min–max (ms) | Range (ms) |
|---:|---:|---:|---:|---:|---:|
| 7 (participant 1) | 1105.71 | 1121 | 32.50 | 1065–1140 | 75 |
| 3 | 578.43 | 586 | 21.81 | 544–607 | 63 |
| 1 | 1204.86 | 1214 | 24.79 | 1173–1238 | 65 |
| 7 (participant 2) | 504.14 | 504 | 39.02 | 453–572 | 119 |
| 2 | 614.43 | 613 | 29.22 | 580–650 | 70 |

*Values are rounded to two decimal places where appropriate. Standard deviation is the sample standard deviation across the seven runs.*

### 2.4 Interpretation

- The fastest average runtime is participant 2 with 7 years of experience: about **504.14 ms**.
- The other participant with 7 years of experience has an average runtime of about **1105.71 ms**, much slower.
- The participant with 1 year of experience has the slowest average runtime: about **1204.86 ms**.
- The participant with 3 years of experience averages about **578.43 ms**, faster than the first 7-year participant.
- The 7-year participant with the fastest average has the largest range (119 ms), so their repeated benchmark results vary more in absolute terms.

### 2.5 What can we conclude?

The data do **not** show a simple relationship in which more experience always means faster code:
- Two participants have the same experience (7 years) but very different runtimes.
- The participant with 3 years of experience is faster than one participant with 7 years.
- There are only five participants, so the sample is extremely small.

A cautious conclusion is:

> In this small sample, runtime varies substantially between participants, and years of experience alone do not consistently explain the observed performance. More participants and control of other factors would be needed to investigate the relationship reliably.

Do not claim that experience has no effect; the sample is too small to support that conclusion.

### 2.6 Why not combine all 35 benchmark runs as independent observations?

The seven measurements in each row are repeated runs of the same solution. They are not 35 independent programmers or 35 independent solutions. Treating them as independent observations would create pseudo-replication and exaggerate the amount of independent evidence.

A sensible first analysis is to summarize the seven runs for each participant/solution, then compare the five participant-level summaries. For a stronger inferential analysis, collect data from more participants and use a design/model that accounts for repeated measurements.

---

## 3. Statistics in papers — evaluating the “beauty” excerpt

### Exercise scenario (slide 6)

The fictional paper asks software engineering students to rate architecture diagrams:
- “beautiful” or “not beautiful”;
- an exclamation mark indicates a strong opinion;
- the responses are represented by values 1 to 4.

The excerpt claims:
- the median across all architectures is around 2.5, therefore there is no such thing as objective beauty;
- the standard deviation is 1.74, showing that software engineers strongly disagree about architectural beauty.

**Question:** What do you say about this excerpt?

### Suggested critique

The conclusion is not adequately supported. There are several measurement and interpretation problems.

#### Problem 1 — The response scale is ordinal, not interval

The responses encode ordered categories:
- not beautiful;
- strongly not beautiful;
- beautiful;
- strongly beautiful (depending on the coding used).

The exact coding should be specified, but the important point is that these are categories with an order. The distance between category 1 and 2 is not necessarily equal to the distance between 2 and 3.

Therefore, the scale is at least ordinal. Assigning numbers 1–4 does not make it interval-scale.

#### Problem 2 — Standard deviation is not justified for ordinal responses

Standard deviation uses numerical distances from the mean. Those distances are not meaningful for a purely ordinal scale.

Consequently, reporting a standard deviation of 1.74 as evidence of disagreement is not justified without a defensible interval-scale assumption.

For ordinal data, more suitable summaries include:
- frequency counts and percentages for each response category;
- median or mode, with care about how the median is defined for an even number of observations;
- ordinal/rank-based measures of association or agreement where appropriate.

#### Problem 3 — A median of 2.5 is questionable

A value of 2.5 lies between coded response categories. For ordinal data, averaging the two middle category codes is not generally meaningful because the spacing between categories is unknown.

The paper should report the central category/categories or a clearly defined ordinal percentile convention rather than treating 2.5 as a meaningful halfway point.

#### Problem 4 — Disagreement does not prove that objective beauty does not exist

Even if participants disagree, this does not establish that objective beauty is impossible. Disagreement could result from:
- different experience or preferences;
- ambiguous wording of “beauty”;
- unclear rating instructions;
- differences in familiarity with architecture;
- variation in how participants interpret the diagrams.

The data can support a statement about the responses of this sample, not a universal philosophical conclusion about objective beauty.

#### Problem 5 — The sample and study design are not described sufficiently

We would need to know:
- how many students participated;
- how they were selected;
- whether they rated all diagrams;
- whether diagrams were presented consistently;
- whether ratings were independent;
- whether the same participants rated multiple diagrams.

Without these details, it is difficult to assess representativeness and reliability.

#### Problem 6 — The analysis should distinguish diagrams and raters

Combining all ratings across all diagrams may hide important differences. Some diagrams may receive consistent ratings while others divide opinion.

The paper should examine the response distribution for each diagram and consider inter-rater agreement or another suitable ordinal agreement measure.

### A stronger conclusion

A defensible conclusion would be:

> The collected student ratings show how this particular sample perceived the architecture diagrams. Because the responses are ordinal, frequencies, percentages, and suitable ordinal summaries should be reported. The observed disagreement may indicate variation in subjective judgments, but it does not establish that objective architectural beauty does not exist.

---

## 4. Key Chapter 3 concepts used in this exercise

| Exercise part | Chapter 3 concept |
|---|---|
| Population and sample | Population, sample, generalization, sampling bias |
| Experience and runtime | Variables and ratio scale |
| Seven benchmark runs | Descriptive statistics and repeated measurements |
| Mean and median | Central tendency |
| Standard deviation and range | Dispersion |
| Comparing participants | Interpretation of descriptive summaries |
| Beauty ratings | Ordinal scale and valid statistical operations |
| Critique of paper | Construct validity, measurement validity, and overgeneralization |

## 5. Quick questions to test understanding

1. Why are years of experience and runtime ratio-scale variables?
2. Why do we calculate standard deviation across the seven benchmark runs?
3. Why should the 35 runtime measurements not be treated as 35 independent programmers?
4. What does it mean when two participants with the same experience have very different runtimes?
5. Why is standard deviation inappropriate for a purely ordinal beauty rating?
6. Why does disagreement among students not prove that objective beauty does not exist?
7. What additional information would you need before generalizing the study results to all programmers?

## Final takeaway

Exercise 3 applies Chapter 3 in three ways:
1. Identify the population, sample, and variables in a research scenario.
2. Select and calculate descriptive statistics that fit the measurement scales.
3. Critically evaluate statistical claims in a paper, especially when ordinal responses are treated as interval data or when conclusions go beyond what the sample supports.
