# Chapter 3 — Exam Practice

Try answering before revealing the suggested answer.

## Concept questions

### 1. Distinguish population and sample.
**Suggested answer:** Population is the full set of items/events of interest. A sample is a subset used for statistical analysis. Generalizing from a sample requires suitable selection and representativeness.

### 2. Why should descriptive statistics be examined before inferential statistics?
**Suggested answer:** They help understand the data, identify concentration, outliers, unusual patterns, and possible violations of assumptions required by later tests.

### 3. Which statistics are suitable for nominal, ordinal, interval, and ratio scales?
**Suggested answer:** Nominal: mode/frequency. Ordinal: median/percentiles and rank-based association. Interval: arithmetic mean, variance, standard deviation, range and Pearson under assumptions. Ratio: these lower-scale measures plus geometric mean and coefficient of variation.

### 4. Explain the difference between variance and standard deviation.
**Suggested answer:** Variance is based on squared deviations from the mean and therefore has squared units. Standard deviation is its square root and returns to the original unit.

### 5. Why does Pearson correlation equal to zero not prove there is no relationship?
**Suggested answer:** Pearson measures linear association. A strong nonlinear relationship can exist with zero linear correlation.

### 6. When would Spearman be preferable to Pearson?
**Suggested answer:** When variables are ordinal/ranked or when a rank-based monotonic association is more appropriate than Pearson's linear association assumptions.

### 7. Why should researchers inspect a histogram or Q–Q plot?
**Suggested answer:** To assess distribution shape and normality assumptions before applying methods that depend on a particular distribution.

### 8. What is the difference between a histogram and a scatterplot?
**Suggested answer:** A histogram describes the distribution of one variable; a scatterplot displays paired observations of two variables.

### 9. What information does a box plot show?
**Suggested answer:** Median, first and third quartiles, spread via whiskers, and potential outliers. The whisker convention should be stated.

### 10. Why is it wrong to say p=0.03 means there is a 3% probability that H0 is true?
**Suggested answer:** The p-value is calculated assuming H0 is true and describes the probability of observing a result at least as extreme as the one obtained. It is not the probability that H0 is true.

## Hypothesis testing

### 11. Formulate H0 and H1 for the claim that a new method reduces task completion time.
**Suggested answer:** Let μ_new and μ_old be population mean completion times. One-sided: H0: μ_new ≥ μ_old; H1: μ_new < μ_old. The direction must be chosen before examining the results.

### 12. What is the difference between Type I and Type II errors?
**Suggested answer:** Type I rejects a true null hypothesis; Type II fails to reject a false null hypothesis.

### 13. What is power?
**Suggested answer:** Power is 1−β, the probability of detecting an effect by rejecting H0 when H0 is false.

### 14. A test returns p=0.08 and alpha=0.05. What is the conclusion?
**Suggested answer:** Fail to reject H0 at the 5% significance level. This does not prove H0; the evidence is insufficient to reject it under the chosen threshold.

### 15. Why choose one-sided or two-sided hypotheses before analysis?
**Suggested answer:** The hypothesis determines the critical region and statistical procedure. Choosing direction after seeing results inflates the risk of misleading conclusions.

## Test selection scenarios

### 16. Compare the average response time of two independent groups, with suitable normality assumptions.
**Suggested answer:** An independent-samples t-test.

### 17. Compare before-and-after measurements from the same participants.
**Suggested answer:** A paired/dependent-samples t-test, if its assumptions are appropriate.

### 18. Compare average results across four independent groups.
**Suggested answer:** One-way ANOVA if assumptions are met; otherwise consider an appropriate non-parametric alternative such as Kruskal–Wallis.

### 19. What does a significant ANOVA result tell you?
**Suggested answer:** At least one group mean differs. It does not by itself identify which groups differ.

### 20. Name four forms of reliability discussed in the lecture.
**Suggested answer:** Test–retest, parallel forms, internal consistency, and inter-rater reliability.

## Applied reasoning

### 21. A researcher removes an extreme measurement because it makes the mean look unusual. Is this justified?
**Suggested answer:** Not automatically. Investigate whether it is a measurement/data error or a genuine observation. Outliers may be scientifically interesting. Report and justify any exclusion.

### 22. A paper reports only a mean response time. What else could help readers understand the measurements?
**Suggested answer:** Standard deviation or another dispersion measure, sample size, and a confidence interval. A visualization can also show the distribution and outliers.

### 23. A researcher tests many hypotheses and reports only the significant one. What is the concern?
**Suggested answer:** p-hacking / selective reporting increases the chance of false-positive findings. Pre-registration and transparent reporting help reduce this risk.

### 24. A significant difference is found, but it is tiny. Is it important?
**Suggested answer:** Statistical significance is not practical importance. Report effect size and confidence intervals and interpret the magnitude in context.

## Final self-check
- [ ] I can distinguish population, sample, descriptive, and inferential statistics.
- [ ] I can choose descriptive measures based on scale type.
- [ ] I can explain mean, median, mode, variance, standard deviation, IQR, and coefficient of variation.
- [ ] I can distinguish Pearson, Spearman, and nominal association measures.
- [ ] I can interpret normality checks, distributions, and plots.
- [ ] I can formulate H0/H1 and distinguish one-/two-sided tests.
- [ ] I understand alpha, p-value, Type I/II errors, and power.
- [ ] I can select between t-test and ANOVA for common designs.
- [ ] I can explain reliability and p-hacking.