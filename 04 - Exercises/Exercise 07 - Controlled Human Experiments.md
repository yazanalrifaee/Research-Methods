# Exercise 07 — Discussion on Chapter 6: Controlled Human Experiments

**Course:** Research Methods — Software Systems Engineering, University of Hildesheim  
**Date:** 17.12.2026  
**Source:** Exercise-07-Slides.pdf (13 slides)  
**Related lecture:** Chapter 6 — Controlled Human Experiments

The exercise reviews Chapter 6 and applies experimental-design concepts to a scenario involving a new user interface for a UML modelling tool. The slides contain questions rather than official solutions; the answers below are worked explanations based on the scenario and Chapter 6 concepts.

## 1. Mapping tasks to experiment phases (slide 5)

The slide asks us to map practical research tasks to the experiment phases.

| Task | Appropriate phase | Explanation |
|---|---|---|
| Select subjects | **Planning** | Decide the target population, sampling strategy, and participant recruitment. |
| Define H₀ | **Planning** | Formulate hypotheses and specify how they will be tested before collecting data. |
| Analyze threats to validity | **Planning, Analysis** | Identify potential threats and plan how to reduce or account for them. |
| Write paper | **Package** | Document and communicate the experiment, method, results, and conclusions. |
| Create questionnaire | **Planning** | Creating the questionnaire is part of the planning phase but collecting the results is in data collection. |

**Remember:** The research question defines what the study aims to answer. Planning prepares the study; data collection gathers observations; analysis interprets them; packaging reports and makes the work available.

## 2. Why are the experiments called “controlled”? (slide 6)

A controlled experiment is not simply any experiment involving human subjects. It deliberately controls the conditions under which participants perform the tasks so that the effect of the independent variable can be investigated.

For example, when comparing two UML tool versions, researchers should try to keep other relevant conditions consistent:
- Give participants comparable modelling tasks.
- Provide the same instructions and time-measurement procedure.
- Use comparable hardware and software environments.
- Ensure participants have appropriate preparation or training.
- Decide how participants are assigned to the old and new tool groups.
- Avoid giving one group extra help or different conditions.

The tool version is the factor deliberately varied; other factors that could influence completion time should be controlled, standardized, measured, or accounted for.

**Why not just “Experiments with Human Subjects”?** Because the important feature is the controlled comparison that supports a more credible conclusion about whether the new UI caused a change in performance.

## 3. UML tool scenario (slide 7)

The researcher has improved the user interface of a UML modelling tool and wants to find out whether users can work faster. Participants are software engineering students who have just completed and passed a UML modelling course. Some participants use the new version and others use the old version while completing UML modelling tasks. Their completion time is measured.

The aim is to compare performance under the two UI conditions.

## 4. Research question (slide 8)

A suitable research question is:

**Does the new user interface of the UML modelling tool reduce the time software engineering students need to complete UML modelling tasks compared with the old user interface?**

This question identifies:
- **Intervention / comparison:** new UI versus old UI.
- **Population:** software engineering students who have completed a UML modelling course.
- **Outcome:** time required to complete the modelling tasks.
- **Direction of interest:** shorter completion time with the new UI.

The wording is specific and measurable. It avoids the vague question “Is the new UI better?”

## 5. Independent and dependent variables (slide 9)

### Independent variable
**Version of the UML modelling tool / user interface**, with two levels:
1. Old UI.
2. New UI.

This is the factor the researcher manipulates or compares.

### Dependent variable
**Time required to complete the UML modelling task**, measured using a consistent time unit (for example, seconds or minutes).

The dependent variable is the outcome expected to change depending on which UI is used.

### Other variables to control or record
- Prior UML modelling experience and skill.
- Familiarity with the particular tool.
- Complexity and type of modelling task.
- Hardware and software environment.
- Instructions, training, and assistance.
- Order of tasks, if participants use both versions.

These are not the primary independent variable in the stated design, but they may influence completion time and should be controlled, balanced, or measured.

## 6. Define H₀ and H₁ (slide 10)

Let:
- \(\mu_{new}\) = population mean task-completion time using the new UI.
- \(\mu_{old}\) = population mean task-completion time using the old UI.

Because lower time means faster work, the directional hypotheses matching the research goal are:

**Null hypothesis:**

\[
H_0:\mu_{new}\geq\mu_{old}
\]

The new UI does not reduce the average completion time; its mean time is equal to or greater than the old UI's.

**Alternative hypothesis:**

\[
H_1:\mu_{new}<\mu_{old}
\]

The new UI reduces the average completion time.

Some introductory formulations write the null as equality (\(H_0:\mu_{new}=\mu_{old}\)) against the directional alternative. The key is that the alternative must express the expected direction correctly: **less time**, not more time.

## 7. How does subject selection influence validity? (slide 11)

The researcher recruits software engineering students who have just completed and passed a UML modelling course.

### External validity

The most direct concern is **external validity**: can findings from these students be generalized to the intended users of the UML tool, such as professional software engineers or experienced UML modellers?

Students who recently completed a course may:
- Have less practical modelling experience than professionals.
- Be more familiar with the course's teaching examples than real industrial tasks.
- Differ from professional users in their workflows and expectations.

Therefore, the results may apply most directly to students with recent UML training, not necessarily to all UML tool users.

### Internal validity and group comparability

Subject selection can also matter for internal validity if the old-UI and new-UI groups differ systematically. For example, if more experienced students are placed in one group, their experience may explain differences in completion time rather than the UI.

To reduce this risk:
- Randomly assign recruited participants to the UI conditions, where feasible.
- Or balance/stratify participants by relevant experience before assignment.
- Use comparable tasks and standardized instructions.

The fact that all participants passed the same UML course helps establish a minimum level of background knowledge, but it does not make their abilities identical or guarantee representativeness.

## 8. Which subject selection strategy is used? (slide 12)

**Answer: Convenience sampling.**

The researcher recruits software engineering students who are readily available because they have just completed a UML course. The participants are selected because they are accessible and suitable for the study, rather than randomly drawn from the full population of UML tool users.

**Why this matters:** Convenience sampling is practical, but it can limit representativeness and therefore external validity.

**Important distinction:** Convenience sampling describes how participants are recruited. Random assignment describes how recruited participants are allocated to the old-UI and new-UI conditions. These are different steps.

## 9. Alternative subject selection using stratified random sampling (slide 13)

A possible alternative is to first define the target population and divide it into meaningful subgroups (strata) based on UML experience or modelling skill.

Example procedure:

1. Define the target population, such as software engineering students and/or UML practitioners who have experience with UML modelling.
2. Measure or classify participants' UML experience (for example, beginner, intermediate, and advanced).
3. Create a separate sampling stratum for each experience level.
4. Randomly select participants from each stratum. The number selected can be proportional to the size of each stratum in the target population.
5. Combine the selected participants into the experiment sample.
6. Randomly assign the selected participants to the old-UI and new-UI conditions, while ensuring the experience levels are balanced across the two groups.
7. Give both groups comparable tasks, instructions, and experimental conditions.

### Why use stratified random sampling?

- Ensures that relevant experience groups are represented.
- Reduces the risk that the sample contains mostly one experience level.
- Can improve comparability between the experimental groups when combined with balanced/random assignment.
- May improve representativeness if the strata reflect the target population and the sampling frame is appropriate.

**Important:** Stratified random sampling is not the same as randomly assigning subjects to conditions. Stratified sampling selects participants from each subgroup; random assignment allocates selected participants to experimental groups.

## 10. Quick answer key

| Slide | Question | Answer |
|---|---|---|
| 5 | Map tasks to phases | Select subjects, define H₀, and analyze validity threats → Planning; create questionnaire → Data collection; write paper → Package. |
| 6 | Why “controlled”? | Conditions are standardized/controlled to isolate the effect of the UI version. |
| 8 | Research question | Does the new UI reduce task-completion time compared with the old UI? |
| 9 | Independent variable | UI version (old/new). |
| 9 | Dependent variable | Time to complete UML modelling tasks. |
| 10 | H₀ | New UI does not reduce mean completion time (\(\mu_{new}\geq\mu_{old}\)). |
| 10 | H₁ | New UI reduces mean completion time (\(\mu_{new}<\mu_{old}\)). |
| 11 | Validity concern | Primarily external validity; also group comparability/internal validity if groups differ systematically. |
| 12 | Selection strategy | Convenience sampling. |
| 13 | Alternative strategy | Stratify by UML experience, randomly sample within strata, then balance/randomly assign participants to conditions. |

## 11. Exam takeaways

- A controlled experiment deliberately manipulates or compares an independent variable while controlling other relevant conditions.
- The independent variable is the UI version; the dependent variable is task-completion time.
- When the goal is faster work, the alternative hypothesis must express a **lower** completion time.
- Recruiting readily available students is convenience sampling.
- Student participants may limit generalization to professional users (external validity).
- Stratified random sampling selects participants from each relevant subgroup.
- Random assignment to experimental conditions is a separate step from participant sampling.
- Standardized tasks, instructions, environments, and measurement procedures help make the comparison fair.

**Source note:** The slide deck contains the scenario and questions, not an official answer key. These solutions are reasoned applications of the Chapter 6 concepts.
