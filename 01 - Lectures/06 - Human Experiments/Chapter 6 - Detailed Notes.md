# Chapter 6 — Controlled Experiments (with Human Subjects)

**Course:** Research Methods — Software Systems Engineering, University of Hildesheim  
**Source material:** RM-ch6-HumanExperiments.pdf and transcripts RM-ch6.1 through RM-ch6.5.

## 1. Purpose and scope

Controlled experiments with human subjects are used when the research question concerns the effects of methods, approaches, techniques, or technologies as applied by people. The objective is to analyze **measurable effects in human application**.

Examples of outcomes involving people include productivity, number of errors, creativity, or how developers perform when using a particular method or tool. The focus remains on people even if technology is part of the experiment.

A technical experiment instead investigates artifacts, such as computers, components, or programs. The decisive distinction is the **subject of evaluation**:
- Human experiment: properties of methods or techniques as applied by humans.
- Technical experiment: properties of technical artifacts themselves.

Human experiments must account for individual backgrounds, learning effects, exhaustion, and other human factors.

## 2. Boundaries: where human experiments fit

The lecture positions controlled human experiments along several dimensions:

- **Artificial vs. natural setting:** controlled experiments tend toward an artificial or laboratory setting. Results directly describe that setting; transferring them to natural settings is an external-validity concern.
- **Replicability:** experiments are generally replicable when materials and procedures are documented, but exact replication with the same people is limited by learning and other human changes.
- **Formal vs. empirical:** human experiments are empirical. They collect evidence through observation rather than deriving results only formally.
- **Technology vs. people:** people are the central subject.

The diagram on slide 2 places human experiments toward the artificial, empirical, people-oriented side, with only partial replicability. Technical experiments can often repeat measurements many times; human experiments usually have fewer possible measurements, which matters for statistics.

### Choosing a research strategy

The lecture's strategy table (slide 5) compares:
- **Experiment:** typically answers how/why questions; requires control over behavioral events; focuses on contemporary events.
- **Survey:** typically answers who/what/where/how many or how much; does not require control over behavioral events; focuses on contemporary events.
- **Archival analysis:** typically answers who/what/where/how many or how much; no behavioral control; may or may not concern contemporary events.
- **History:** typically answers how/why; no behavioral control; does not focus on contemporary events.
- **Case study:** typically answers how/why; no behavioral control; focuses on contemporary events.

The lecture's example asks how data-science methods are used in industrial practice: who uses them and what benefits occur. A controlled experiment is not the best fit because its artificial setting does not show how people naturally use methods in industry. A technical experiment is also not appropriate merely because tools are involved. A case study or another field-oriented approach is more suitable for observing industrial practice.

The diagram on slide 4 relates methods to the degree of effect on work and number of measurements: human experiments have relatively high effect on work and fewer measurements than technical experiments; field studies have lower intervention and can cover many measurements.

## 3. When to use human experiments

**Strengths**
- Quantification of cause-effect relationships.
- Statistical analysis and conclusions are possible.
- Replication is possible using the same material and procedures.

**Weaknesses**
- Laboratory settings can be artificial and change behavior.
- Replication with the same subjects may not be possible because of learning effects.
- Measurement and execution control require substantial effort.
- Conducting a good experiment can take weeks or months.

Controlled experiments are worth considering when a research question concerns people and the effect can be measured, provided the context permits experimentation and the effort is feasible.

## 4. Classification of experiments

### By how variables are handled
- **Controlled experiments:** researchers explicitly vary influencing variables/treatments. The lecture distinguishes positive control and negative control (placebo).
- **Natural experiments / quasi-experiments:** conditions arise naturally; researchers observe outcomes without the same degree of control.
- **Field experiments:** conducted in real settings, such as a company changing a method and recording productivity or defects. Many factors remain uncontrolled.

### By subjects
- **Single-group experiments**
- **Multi-group experiments**, possibly including a control group.
- **Technical experiments**, involving machines, are treated separately.

A control group helps estimate what happens without the treatment or with an alternative treatment.

## 5. Planning and execution: five stages

The process diagram on slide 10 and the transcripts identify five stages:

1. Research question
2. Planning
3. Data collection (execution)
4. Analysis
5. Package (packaging and reporting)

The process is not perfectly linear. Planning is iterative, and the research question and design may need refinement in light of one another.

### 5.1 Research question

A good research question is:
- Precise and explicit.
- Clear about the phenomenon under study.
- Clear about context and assumptions.
- For a controlled experiment, expressible as a difference between treatments.
- Based on outcomes that are measurable and observable.

For example, “Does a method improve productivity?” needs clarification: productivity of whom, in which context, measured how, and what size of improvement counts?

The research question should identify the subjects, expected outcome, and how the outcome will be measured. A preliminary design may reveal that the question needs refinement.

### 5.2 Planning

Planning is the most complex stage. It includes:
- Select context.
- Formulate hypotheses.
- Select variables.
- Select subjects.
- Design the experiment.
- Plan instrumentation and measurement.
- Check validity and detail threats.

Planning also anticipates possible outcomes and problems. It is an iterative “dry run” of the experiment on paper.

#### Context selection

Possible choices include:
- Students vs. professionals.
- Toy problems vs. real problems.

Selection criteria include:
- Availability and number of subjects.
- Amount of variation needed to evaluate treatments.
- Relative importance of internal and external validity.

There are trade-offs. Students may be easier to recruit in sufficient numbers and may support a more controlled study, but results may generalize less well to professional developers. Real problems are more realistic but may be too large or complex for a time-boxed experiment.

**Internal validity:** whether the experiment analyzes what it claims to analyze.  
**External validity:** whether results can be transferred to the external world.

#### Hypothesis formulation

Translate the research question into statistical hypotheses:
- **Alternative hypothesis (H1):** codifies the expected outcome.
- **Null hypothesis (H0):** states that the expected effect/difference cannot be confirmed (often no difference or no relationship).

One-sided and two-sided hypotheses are different and must match both the research question and the statistical analysis.

Example from the lecture:
- H0: no difference in productivity between Computer Science (CS) and Electrical Engineering (EE) students.
- H1: there is a difference in productivity between CS and EE students.
- H0: prior C knowledge has no impact on fault density.
- H1: fault density changes with C experience.

#### Variable selection

- **Independent variables:** aspects that are varied or treated as explanatory factors. Running example: study program and C experience.
- **Dependent variables:** outcomes that may depend on the treatment. Running example: productivity and fault density.

Other potentially influential factors include time of day, competence, and subject background. They may need to be controlled, balanced, blocked, or acknowledged.

#### Subject selection and sampling

The lecture names:
- **Random sampling:** subjects are selected randomly from the target population.
- **Stratified random sampling:** the population is divided into relevant strata and random samples are selected in proportions reflecting the population.
- **Convenience sampling:** subjects who are readily available are used.

Convenience sampling is common but is not fully representative. The running example uses students enrolled in a PSP course, a convenience sample rather than a random sample of all CS/EE students or software developers.

Important considerations:
- Unequal distributions of relevant variables across groups can endanger validity.
- Sample size affects generalizability and the statistical power of tests.
- A power analysis should be considered early to estimate how many subjects are needed.
- Recruitment and subject-selection criteria may be necessary.
- Signed informed consent may be needed.

An open call on a mailing list, followed by using whoever volunteers, is convenience sampling because participants self-select.

#### Experiment design

The design specifies how treatments are applied: to which groups, in what order, and with which material.

Account for:
- **Learning effects:** doing task A first may teach a subject something that changes performance on task B.
- **Ordering effects:** outcomes may differ depending on the order in which tasks or treatments occur.

For multi-task experiments, counterbalancing or reversing task order can help address order-related effects.

**Design principles**
- **Randomization:** randomly allocate subjects/objects to treatments and/or randomize test order. This supports assumptions about independent random observations. Randomization alone does not guarantee identical distributions across groups.
- **Blocking:** group subjects with the same value of a potentially influential variable (e.g., experience) into blocks, then randomly assign subjects from each block to treatments. This helps make the distribution of that variable similar across treatments. Blocking many variables requires large samples.
- **Balancing:** ensure groups or blocks have the same number of members.

Classroom arrival example from transcript 6.4: assigning the first half of students arriving to one group and the second half to another is **not randomization**; arrival order may relate to other factors. It is not blocking. It does produce equal group sizes, so it is balancing at a crude level. Better random allocation would give each participant a random number and assign based on that.

**Standard designs**
- One factor with two or more treatments: one independent variable is varied across treatment levels.
- Two-factor design: two independent variables are varied; if each has two treatments (A1/A2 and B1/B2), there are four treatment combinations/cells.

#### Instrumentation

Instrumentation is the material and mechanism used to apply treatments and measure outcomes: tasks, programs, guidelines, questionnaires, forms, tools, and measurement procedures. The running example uses 10 programming tasks, coding standards, and a line-counting standard to make measurements more comparable.

A measurement definition must be clear. In the example:
- Productivity = KLOC / development time (as defined in the slides).
- Defect density = faults / KLOC.

The lecture cautions that comparing lines of code per time does not necessarily mean comparing how quickly the same problem was solved: different people may produce different amounts of code for a task.

#### Validity checks and threats

Validity should be considered during planning, not only after results are available. The four familiar categories are:

1. **Conclusion validity:** are the statistical conclusions justified? Threats include violated statistical assumptions, inappropriate tests for the scale/distribution, p-hacking or fishing for significant results, small samples/low power, and noise that obscures a real effect.
2. **Internal validity:** is the observed outcome actually caused by the treatment, rather than another factor?
   - Single-group threats: learning, exhaustion, poor material/guidelines, mortality/dropout.
   - Multiple-group threats: single-group influences affect treatment groups differently and create an apparent treatment effect.
   - Social threats: learning across groups, imitation, underdog behavior, demoralization.
3. **Construct validity:** do we measure what we intend to measure; is the observation a good representation of the theoretical construct?
   - Design threats: unclear theory, insufficient or inappropriate measures, unrecognized treatment interactions.
   - Social threats: subjects guess the hypothesis, evaluation apprehension, experimenter bias.
4. **External validity:** can findings be generalized beyond the study?
   - Unrepresentative subjects, materials or setting; history/context effects.

The lecture's planning example considers whether homework data could be faked or incorrect (a concern for conclusion validity), whether the measures represent productivity/defects (construct validity), and whether PSP-course students at one university represent other students or professionals (external validity).

### 5.3 Data collection / execution

Data collection has three parts:

**Preparation**
- Run a pre-study with one or two subjects to identify unclear instructions, broken sequences, insufficient time, missing information, tool problems, and whether the data can answer the research question.
- The pre-study is for finding problems, not for collecting the final study data.
- Ethics committee approval may be required.
- Explain the experiment and obtain informed consent.
- Avoid telling participants the expected outcome before the experiment, because this can influence behavior; explain the study appropriately afterwards.

**Execution**
- Set up a comparable environment: workspace, computers, tools, forms, and other conditions.
- Assign subjects to groups (using the planned randomization/blocking/balancing).
- Conduct the experiment according to the guidelines and treatment plan.

**Data validation**
- Check that forms are complete and data are meaningful, correct, and genuinely part of the experiment.
- In the running example, six students' data were excluded as invalid or questionable because forms were incomplete, assignments/course timing differed, or backgrounds differed in ways that made their data incomparable.

### 5.4 Analysis

The lecture describes two broad activities:

**Descriptive statistics**
- Check plausibility and whether anything unexpected happened.
- Check whether participant distribution matches expectations.
- Inspect distributions and outliers.
- Consider data-set reduction carefully.

**Hypothesis testing**
- Test H0/H1 using statistical tests appropriate to the experimental design, measurement scales, and data distribution.
- Consider confidence/significance and the extent to which results can be generalized.

The running example uses C-experience categories and fault density (faults/KLOC). A very high value (398.1) was identified as an extreme outlier relative to the group; another high value (145) was debated but retained. Removing one extreme observation reduced the standard deviation substantially. The lecturer stresses that outlier removal must be justified and not aggressive.

Outlier removal can:
- Reveal an effect that was previously obscured.
- Create an apparent effect that is not genuinely present.
- Remove or weaken an effect that was previously observable.

Therefore, decisions about outliers can change conclusions and must be documented and justified.

The statistical test must fit the design and data. The lecture's overview relates parametric/non-parametric tests to experimental designs. In the running example, there are four experience categories (one factor with more than two treatments), so ANOVA is used. The reported p-value is 0.72, so no statistically significant difference in fault density by C experience is established in that analysis. Small category sizes are noted as a limitation; combining groups also did not establish a significant difference.

### 5.5 Packaging

Packaging communicates:
- What was found.
- What was not shown.
- The answer to the original research question.
- The limitations and threats to validity.
- How far results can be generalized.

Document materials, guidelines, instruments, and analysis so others can validate and replicate the experiment. The lecture mentions external repositories such as Zenodo for archiving replication materials.

Running-example outcomes:
- CS students were significantly more productive than EE students (a result from the study).
- No statistically significant relationship between C experience and faults/KLOC was found in the reported analysis.
- The latter result may motivate further experiments and investigation of additional factors.

## 6. Running example: PSP course

The lecture uses experiments from a Personal Software Process (PSP) course:
- PSP is an individual process for systematic software development, including measurement, estimation, planning, tracking, and reuse of individual experience.
- Participants completed 10 programming tasks.
- Coding and line-counting standards were used.
- Outcomes included productivity and defect density.
- Students came from CS and EE graduate programs.
- The study took place in a classroom/course context over 14 weeks.
- The experiment did **not** compare PSP against non-PSP. Therefore, it cannot support conclusions about the effect of PSP itself.
- It examined differences associated with study program and C programming experience.

## 7. High-value distinctions for revision

| Concepts | Difference |
|---|---|
| Human vs. technical experiment | People applying methods vs. technical artifacts |
| Controlled vs. natural/quasi vs. field experiment | Explicit treatment control vs. observation of naturally occurring conditions vs. real-world setting with less control |
| Randomization vs. blocking vs. balancing | Random allocation; distribute members of each similar-variable block across treatments; equal group sizes |
| Independent vs. dependent variable | Explanatory/treatment factor vs. measured outcome |
| H0 vs. H1 | No expected effect/difference vs. expected effect/difference |
| Internal vs. external validity | Causal interpretation within the study vs. generalization beyond the study |
| Construct vs. conclusion validity | Measuring the intended construct vs. drawing statistically justified conclusions |
| Pre-study vs. main experiment | Find procedural problems vs. collect the study data |
| Descriptive statistics vs. hypothesis testing | Understand/check the data vs. evaluate hypotheses |

## 8. Source-faithfulness notes

These notes follow the lecture slides and transcripts. Where the lecture gives a running-example result, it is reported as the lecture's result, not as a universal claim. The lecture does not provide every statistical-test formula or a full ethics protocol; those details are not expanded here.
