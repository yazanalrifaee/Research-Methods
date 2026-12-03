# Exercise 05 — Discussion on Chapter 4: Threats to Validity

**Course:** Research Methods — Software Systems Engineering, University of Hildesheim  
**Date on slides:** 03.12.2026  
**Slides:** Exercise-05-Slides.pdf (11 pages)  
**Related lecture:** Chapter 4 — Threats to Validity

This exercise discusses Chapter 4 and uses the running hypothesis:

> Experienced programmers write more performant code.

The answers below follow the exercise slides. Where a scenario can reasonably affect more than one validity type, the answer explains the primary classification and the additional consideration.

# 1. Theory and observation (slide 4)

The diagram separates theoretical constructs from their empirical operationalization.

| Diagram element | Meaning in this example |
|---|---|
| Cause construct | Programming experience / expertise |
| Effect construct | Code performance |
| Cause-effect construct | The theoretical claim that greater programming experience leads to better-performing code |
| Treatment (independent variable) | The operational grouping or measured level of programmer experience (e.g. experienced vs. inexperienced) |
| Outcome (dependent variable) | The measured performance of the code produced (e.g. execution runtime) |
| Treatment-outcome construct | The experimentally observed relationship between the experience measure/group and the code-performance measure |
| Experiment objective | Investigate whether experienced programmers produce more performant code |

**Important distinction:** Cause and effect constructs are theoretical concepts. Treatment and outcome are the observable operationalizations used in the experiment. The experiment operation connects the theoretical claim to observable data.

# 2. Possible threats to validity (slide 5)

For the hypothesis that experienced programmers write more performant code, several threats are possible.

## Conclusion validity
- **Low statistical power:** Too few participants or observations may make a real difference difficult to detect.
- **Reliability of measures:** Runtime measurements may fluctuate between executions or be affected by measurement noise.
- **Random heterogeneity of subjects:** Participants may differ in ways that add variability and make the statistical relationship harder to detect.
- **Statistical assumptions:** The selected test may be inappropriate if its assumptions are violated.

## Internal validity
- **Selection:** Experienced and inexperienced groups may differ in more than programming experience (e.g. education, language familiarity, or task familiarity).
- **Ambiguity about direction of causal influence:** An observed association does not establish that experience causes performance; other factors may explain both.
- **Instrumentation:** Different machines, compilers, settings, or measurement tools may influence runtime.
- **Inconsistent experimental conditions:** Groups may receive different assistance or instructions.

## Construct validity
- **Inadequate operationalization of experience:** Years of programming may not accurately represent expertise.
- **Mono-operation bias:** One programming task may not represent programming performance generally.
- **Mono-method bias:** Measuring only runtime may not capture all aspects of code performance or quality.
- **Confounding constructs and levels:** A simple experienced/inexperienced distinction may hide important differences in the actual level and kind of experience.

## External validity
- **Interaction of selection and treatment:** Student participants may not represent professional developers.
- **Interaction of setting and treatment:** An artificial programming task may not represent industrial development.
- **Interaction of history and treatment:** Results may depend on the programming languages, tools, hardware, or practices used at the time.

These are plausible threats to investigate, not proof that every threat occurred in the study.

# 3. Classify the validity scenarios (slides 6–9)

## Slide 6 — Fourth-year software engineering students

**Scenario:** The experiment was conducted with fourth-year software engineering students. They are not industry professionals, although past studies suggest that results from students can often transfer to real-world scenarios.

**Primary answer: External validity.**

The concern is whether results obtained from students generalize to professional developers. This is related to **interaction of selection and treatment**: the sample may differ from the target population.

The reference to past studies is an argument supporting possible generalization, but it does not automatically eliminate the threat.

## Slide 7 — Eleven performance measurements and the median

**Scenario:** Performance measurements are prone to random fluctuations. Each measurement was repeated 11 times, and the median was used for further analysis.

**Answer: Conclusion validity.**

Repeated measurements and using the median help reduce the influence of random fluctuations on the measured result. This supports more reliable statistical conclusions about the relationship between experience and performance.

## Slide 8 — Helping inexperienced programmers

**Scenario:** Very inexperienced programmers asked many questions about the programming task. The researchers answered their questions so they could continue implementing their solutions.

**Primary answer: Internal validity.**

The inexperienced participants received additional assistance. Assistance may influence the outcome independently of experience, making it a potential confounding factor. The observed performance difference may therefore not be attributable solely to programming experience.

**Additional consideration:** If the amount of assistance differs substantially between participants, treatment implementation may also be inconsistent, which can threaten conclusion validity (reliability of treatment implementation).

## Slide 9 — Removing an outlier caused by memory swapping

**Scenario:** One solution required so much main memory that the operating system started swapping to disk. This produced a much higher runtime, so the solution was removed as an outlier.

**Primary answer: Conclusion validity.**

The exclusion changes the data used in the statistical analysis and therefore can affect the conclusion. The researchers should explain the exclusion rule and apply it consistently, rather than remove a result merely because it is inconvenient.

**Additional consideration:** If the intended outcome is real-world execution performance, memory pressure and swapping may be part of the performance being studied. Removing the observation is defensible only if the researchers justify that it represents an unintended environmental disturbance or a measurement condition outside the defined experiment. The decision should be reported transparently.

# 4. Quick answer key (slides 6–9)

| Slide | Scenario | Main validity type | Reason |
|---|---|---|---|
| 6 | Fourth-year students instead of industry professionals | **External** | Generalization to professional developers |
| 7 | Repeat measurements 11 times and use median | **Conclusion** | Reduces random fluctuations in measurements |
| 8 | Extra assistance to inexperienced programmers | **Internal** | Assistance may confound the causal effect of experience |
| 9 | Remove runtime outlier caused by swapping | **Conclusion** | Data exclusion can affect statistical conclusions |

Remember: a scenario may involve more than one threat. The table gives the most direct classification expected from the slide discussion.

# 5. Next homework announced (slide 11)

The next homework will provide an excerpt from a research paper. The tasks are:
1. Understand the threats-to-validity discussion in the paper.
2. Classify which types of validity are discussed.

## Suggested approach for that homework

For each statement in the paper:
1. Identify what the authors did or what limitation they mention.
2. Ask whether it concerns statistical evidence, causal attribution, operationalization of constructs, or generalization.
3. Assign the corresponding validity type:
   - Statistical relationship → **Conclusion validity**
   - Causal interpretation → **Internal validity**
   - Representation of theoretical concepts → **Construct validity**
   - Generalization beyond the study → **External validity**
4. Explain the reason in one or two sentences.
5. If a statement reasonably concerns two types, identify the primary one and explain the secondary concern.

# 6. Key takeaways

- Theory describes the relationship between abstract cause and effect constructs; observation uses treatment and outcome variables.
- Student participants raise an external-validity question about generalizing to professionals.
- Repeating noisy performance measurements and using a median supports conclusion validity.
- Giving one group extra assistance can introduce a confounding factor and threaten internal validity.
- Removing outliers must be justified and transparently reported because it can change statistical conclusions.
- Classify a threat by asking exactly which part of the inference it puts at risk.
