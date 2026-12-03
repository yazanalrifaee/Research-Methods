# Lecture 04 — Threats to Validity

**Lecturer:** Prof. Dr. Klaus Schmid  
**Course:** Research Methods — Software Systems Engineering, University of Hildesheim  
**Source material:** RM-ch4-Threats to validity.pdf and transcripts RM-ch4.1, RM-ch4.2, RM-ch4.3.

> These notes follow the lecture's structure and terminology. The slides provide a map of important threats, not an exhaustive treatment of every threat.

# 1. Overview

## 1.1 What is validity?

The lecture defines **validity of research** as:
- The degree to which a research study measures what it intends to measure.
- Whether the conclusions may be wrong — the relationship between conclusions and reality.
- The quality of different parts of the research methodology.

A **validity threat** is a specific way in which a study might be wrong.

A **validity analysis** identifies possible threats and discusses and decides how to address them.

Validity is not an all-or-nothing property. Empirical work is always an approximation; it is not possible to be perfectly right about everything. The important task is to understand the limits of the conclusions.

## 1.2 Why analyze validity?

Validity analysis is fundamental to the credibility or believability of research findings. Ask:
- Did we ask an appropriate research question?
- Did we translate it correctly into an empirical study?
- Does the study answer the research question in a manner free from bias?
- How likely is it that an error was made?

A good study must discuss the limits of its own conclusions rather than simply claim that its results are correct.

## 1.3 Bias

The lecture describes **bias** as a systematic error: a tendency to produce results that depart systematically from the “true” results. It also describes biases as systematic problems in human information processing.

Examples named in the slides:
- Confirmation bias
- Belief bias
- Groupthink / bandwagon bias
- Anchoring bias
- Selection bias
- Clustering illusion and reporting bias
- Observer expectancy effect
- Illusion of validity

The lecture notes that many categories of bias have been described and that research methods aim to help avoid bias, create systems that reduce/minimize it, and document decisions so others can identify possible bias.

### Hawthorne effect

The lecture highlights the **Hawthorne effect**: people may temporarily increase their productivity because they know they are being observed or studied, not necessarily because the new method itself is better.

If an experiment introduces a new work method and participants know their work is being measured, they may put in extra effort for a limited time. The researcher might wrongly attribute the increased productivity to the method.

The slide also mentions a **Secondary Observer Effect**: decisions made by researchers during data analysis, data handling, and other steps can affect the final results.

### Survivor bias

The slide illustrates survivor bias with the well-known aircraft example:
- Researchers inspect bullet holes on aircraft that returned.
- The visible damage is concentrated in some areas.
- It would be a mistake to armor only the areas with many visible bullet holes.
- The planes that were hit in critical areas and did not return are missing from the observed data.
- The missing observations change the apparent pattern.

The lesson: data may represent only the cases that survived or remained observable. The unobserved cases can be exactly the cases needed to draw the correct conclusion.

### Bias vs. threats to validity

**Bias can lead to threats to validity, but not every threat to validity is based on bias.** Some threats arise from random error, statistical assumptions, measurement problems, or study design rather than a human cognitive bias.

# 2. Classification of validity

The lecture distinguishes four types of validity. Its central diagram (slides 11–12) connects the theoretical world with the empirical/observational world:

- **Theory:** cause construct → effect construct.
- **Observation:** treatment (independent variable) → outcome (dependent variable).

The four validity questions concern different links in this chain.

## 2.1 The four types at a glance

| Type | Main question |
|---|---|
| Conclusion validity | Is there a statistical relationship between treatment and outcome in this study? |
| Internal validity | Is the relationship between treatment and outcome causal? |
| Construct validity | Do the treatment and outcome represent the theoretical cause and effect constructs? |
| External validity | Can the causal relationship between the constructs be generalized beyond this study? |

A useful way to remember the order:
1. Is there a relationship?
2. Is it causal?
3. Did we measure/operationalize the intended concepts?
4. Does it generalize?

## 2.2 Conclusion validity

**Definition:** Whether the conclusion drawn about the relationship between treatment and outcome is supported statistically by the data.

Question: *In this study, is there a statistical relationship between the two variables?*

The lecture describes threats to conclusion validity as issues affecting the ability to draw the correct conclusion about the relationship between treatment and outcome. They include choices of statistical tests, sample sizes, and care in implementing and measuring an experiment.

### Threats listed in the lecture

1. **Low statistical power**
   - Statistical power is a test's ability to reveal a true pattern in the data.
   - Low power creates a higher risk of an erroneous conclusion.
   - Example: sample sizes used to draw the conclusion are too small.

2. **Violated assumptions of statistical tests**
   - Every analysis relies on assumptions.
   - Violating them can lead to wrong conclusions.
   - Example from the slide: an analysis assumes normally distributed data, but the data do not follow that distribution.

3. **Fishing and the error rate**
   - Repeatedly searching analyses or data for a significant result can increase the error rate.
   - Related to the p-hacking / fishing concept introduced in Chapter 3.

4. **Reliability of measures**
   - Unreliable measurements introduce noise or inconsistency into the observed results.

5. **Reliability of treatment implementation**
   - The treatment must be implemented consistently and as intended across the experiment.

6. **Random irrelevancies in the experimental setting**
   - Irrelevant random conditions in the environment can affect measurements and add noise.

7. **Random heterogeneity of subjects**
   - Uncontrolled differences among participants can increase variability and make a relationship harder to detect.

**Connection to Chapter 3:** Statistical power, sample size, statistical assumptions, and appropriate tests are all relevant. Conclusion validity asks whether the statistical evidence supports the conclusion.

## 2.3 Internal validity

**Definition:** Whether there is a causal relationship between the treatment and the outcome.

Question: *Assuming there is a relationship in this study, is it actually causal?*

A statistical relationship alone does not establish causation. A third variable may cause both observed variables, or the direction of influence may be unclear.

### Threats listed in the lecture

The slides list:
- History
- Maturation
- Testing
- Instrumentation
- Statistical regression
- Selection
- Mortality
- Ambiguity about direction of causal influence
- Interactions with selection
- Diffusion or imitation of treatments
- Compensatory equalization of treatments
- Compensatory rivalry
- Resentful demoralization

The lecture provides specific explanations for some of these:

**Instrumentation**
- Effects caused by artifacts used to execute the experiment.
- Example: data collection forms or the document used in a software inspection experiment may influence the result.

**Ambiguity about direction of causal influence**
- It may be unclear whether A causes B, B causes A, or a third factor X causes both.
- Example: if program complexity correlates with error rate, does complexity cause errors, do errors lead to greater measured complexity, or does the complexity of the underlying problem cause both?

The other items are important threat categories named in the slide overview. The lecture's overview does not provide a detailed definition for every item, so these notes retain the names rather than inventing lecture-specific explanations.

## 2.4 Construct validity

**Definition:** Whether the experiment setting and measurements adequately represent the theoretical constructs under study.

Question: *Assuming a causal relationship exists in this study, does the treatment represent the intended cause construct and does the outcome represent the intended effect construct?*

A theoretical construct is abstract. An empirical study must operationalize it into a treatment and an observable outcome. Construct validity asks whether that translation is adequate.

### Threats listed in the lecture

1. **Inadequate preoperational explication of constructs**
2. **Mono-operation bias**
3. **Mono-method bias**
4. **Confounding constructs and levels of constructs**
5. **Interaction of different treatments**
6. **Interaction of testing and treatment**
7. **Restricted generalizability across constructs**
8. **Hypothesis guessing**
9. **Evaluation apprehension**
10. **Experimenter expectancies**

The lecture gives a specific explanation for **confounding constructs and levels of constructs**:
- The effect of whether a construct is present can be confused with the effect of its level.
- Example: the presence or absence of prior knowledge in a programming language may not explain the result; differences may instead depend on whether participants have 1, 3, or 5 years of experience with the language.

The key question is whether the operational treatment and outcome truly represent the abstract theoretical concepts. The lecture does not elaborate every listed threat in detail.

## 2.5 External validity

**Definition:** Whether a causal relationship between the theoretical cause and effect constructs can be generalized beyond the scope of the study.

Question: *Assuming a causal relationship exists in this study, can we generalize the effect beyond the experiment?*

External validity matters because researchers are usually interested not only in what happened in one experiment, but also in what may happen in other cases and future situations.

The lecture uses the physical experiment example:
- Dropping a stone in an atmosphere may show a particular acceleration.
- The observed behavior may differ without an atmosphere.
- We cannot automatically assume that the same result applies to feathers, people, insects, or every other object.

### Three broad risks highlighted in the slides

- Wrong or unrepresentative participants.
- Wrong or unrepresentative environment/material.
- Timing that affects the results.

### Threats listed in the lecture

1. **Interaction of selection and treatment**
   - The subject population is not representative of the population to which we want to generalize.
   - Example: an inspection experiment includes only programmers, although programmers, testers, and system engineers generally participate in inspections.

2. **Interaction of setting and treatment**
   - The experimental setting or material is not representative of the setting to which we want to generalize.
   - Example: using old-fashioned tools in an experiment when up-to-date tools are common in industry.

3. **Interaction of history and treatment**
   - The timing or historical context of the experiment may affect whether its results generalize to other times or contexts.
   - This is named in the slide's threat list.

# 3. Relationships among validity types

## 3.1 Internal validity and conclusion validity

Both concern drawing correct conclusions about covariation and a treatment's effect. However, the lecture emphasizes a distinction:

| Internal validity | Conclusion validity |
|---|---|
| Concerns sources of **systematic bias** | Concerns sources of **random error** and appropriate statistical methods |
| Asks whether the relationship is causal | Asks whether the statistical relationship is supported |
| A causal interpretation problem | A statistical evidence problem |

A study may show a statistically significant relationship but still have poor internal validity if another factor explains the relationship.

## 3.2 Construct validity and external validity

Both concern the contingencies on which a causal relationship depends.

Difference highlighted by the lecture:
- **External validity:** often concerns generalizing to specific target populations that have a grounded existence and can be identified.
- **Construct validity:** it can be more difficult to specify which particular theoretical construct a concrete operationalization represents.

## 3.3 Trade-offs and priorities

The lecture emphasizes that increasing one kind of validity may decrease another. There is no way to maximize every type simultaneously in every experiment.

**Example: undergraduate students in an inspection experiment**
- Using undergraduates may reduce heterogeneity within the group.
- It may also make treatment implementation more consistent.
- This can support higher conclusion validity.
- But results may not generalize as clearly to graduate students or professional developers, reducing external validity.

### Priority depends on the purpose

The lecture gives these priority orders:

| Purpose | Priority order |
|---|---|
| Theory testing | Internal → Construct → Conclusion → External |
| Applied testing | Internal → External → Construct → Conclusion |

The point is not that one fixed order is always correct. Different purposes call for different priorities.

### A program of studies

The lecturer notes that validity trade-offs can be handled across a longer experimental program:
- Early studies may focus on whether a theory is correct.
- Theory-testing experiments can prioritize internal and construct validity.
- Later applied testing can focus more on external validity.

A complete body of evidence does not necessarily have to depend on a single experiment.

# 4. Exercises embedded in the lecture

## Exercise A — What is bias, validity, and their relationship?

- **Bias:** a problem in human information processing that leads to incorrect results with a systematic tendency.
- **Validity:** describes to what degree we can trust a scientific study and its results.
- **Relationship:** biases may lead to threats to validity, though not every threat to validity is due to bias.

## Exercise B — External vs. construct validity

- **External validity:** whether results can be generalized beyond the study to the rest of the world.
- **Construct validity:** whether the treatment and outcome in the specific experiment truly represent the theoretical cause and effect constructs.

## Exercise C — Which validity may be negatively influenced when students are used instead of developers?

**Answer: External validity.**

The participants may not represent the professional developers to whom the results are intended to generalize.

## Exercise D — Which types of validity are impacted by statistical issues?

**Answer: Conclusion validity.**

The slide asks this as a multiple-answer question, but the direct category for statistical issues such as sample size, statistical power, and assumptions of tests is conclusion validity.

# 5. Practical validity analysis

When writing the validity discussion for an empirical study:

1. State the study's research question, treatment, outcome, and target constructs.
2. Consider the four validity types separately.
3. Identify plausible threats relevant to the actual study; do not copy every threat category indiscriminately.
4. Explain how each threat could affect the result or interpretation.
5. Explain what the researchers did to reduce or address it.
6. State what limitations remain and how they restrict the conclusions.

The lecture's final message is important: the existence of threats does not automatically make a study bad. Threats will always exist. A trustworthy study identifies them, explains how they were handled, and documents remaining limitations. A claim that all threats have been eliminated should be treated with skepticism.

# 6. Essential takeaways

1. Validity concerns whether a study measures what it intends and whether its conclusions reflect reality.
2. A validity threat is a specific way a study may be wrong.
3. Validity analysis is fundamental to empirical research.
4. Bias is systematic error; bias can cause validity threats, but not all threats are bias.
5. Conclusion validity asks whether the statistical relationship is supported.
6. Internal validity asks whether the relationship is causal.
7. Construct validity asks whether the empirical treatment and outcome represent the intended theoretical constructs.
8. External validity asks whether the causal result generalizes beyond the experiment.
9. Internal validity is especially concerned with systematic bias; conclusion validity with random error and statistical methods.
10. Increasing one type of validity may reduce another; priorities depend on study purpose.
11. Validity analysis should transparently document threats, mitigation, and remaining limitations.

# Quick glossary

| Term | Meaning |
|---|---|
| Validity | Degree to which a study measures what it intends and supports trustworthy conclusions |
| Validity threat | Specific way in which a study may be wrong |
| Validity analysis | Identification, discussion, and handling of possible threats |
| Bias | Systematic error / tendency to depart from true results |
| Hawthorne effect | People change behavior/productivity because they know they are observed |
| Survivor bias | Conclusions based only on observed survivors, excluding failed/non-surviving cases |
| Conclusion validity | Statistical relationship between treatment and outcome |
| Internal validity | Causal relationship between treatment and outcome |
| Construct validity | Adequacy of the link between theory and empirical operationalization |
| External validity | Generalization of the causal relationship beyond the study |
| Statistical power | Ability of a statistical test to reveal a true pattern |
| Operationalization | Translation of abstract constructs into observable treatment and outcome |

# Source coverage note

The slide deck (34 pages) and three transcripts cover the overview, four validity types, threat lists, examples, and relationships. The lecture explicitly says the chapter is a map rather than a complete catalogue. Some threats appear only as names in the slides; this note does not add unsupported lecture-specific definitions for them.
