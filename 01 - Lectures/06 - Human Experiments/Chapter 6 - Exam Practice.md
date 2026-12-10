# Chapter 6 — Exam Practice

Try answering before checking the answer key.

## Questions

1. A study evaluates whether developers make fewer errors when using a new code-review method. Should it use a human or technical experiment? Explain.
2. Give two strengths and two weaknesses of controlled experiments with human subjects.
3. List the five stages of the experimental process and give one activity in each.
4. Why should an experimental research question identify a measurable outcome?
5. A study compares productivity between CS and EE students. Identify a possible independent variable and dependent variable.
6. Explain the difference between H0 and H1.
7. Researchers divide participants into experience levels and randomly assign people from each level to both treatments. Which design principle is this?
8. Researchers ensure that two treatment groups have the same number of participants. Which principle?
9. Participants are assigned to groups based on the order in which they arrive at class. Is this randomization? Why or why not?
10. An experiment asks for volunteers on a mailing list and uses everyone who replies. What sampling method is used?
11. Explain a learning effect and an ordering effect.
12. Why is a pre-study conducted? Should its data normally be included in the main analysis?
13. Match each threat to validity:
   a. The statistical test's assumptions are violated.  
   b. A treatment group improves because it receives more practice, not because of the treatment.  
   c. Lines of code are used as a poor proxy for software quality.  
   d. Only students from one university participate, but conclusions are made about all professional developers.
14. Name two single-group threats to internal validity and two social threats.
15. Why should participants not be told the expected outcome before the experiment?
16. What are the possible consequences of removing an outlier?
17. Why must the statistical test fit the design and measurement scale?
18. In the lecture's PSP example, why can the study not establish the effect of PSP itself?
19. What did the reported ANOVA result (p = 0.72) indicate in the C-experience/fault-density analysis?
20. What should be included when packaging an experiment for replication?

## Answer key

1. **Human experiment**, because the outcome is developers' behavior/performance while applying a method. If the research instead measured the performance of a tool or computer artifact itself, it would be technical.
2. Strengths: quantify cause-effect relationships; allow statistical analysis; can be replicated with the same materials. Weaknesses: artificial setting; learning prevents straightforward same-subject replication; high effort.
3. Research question (define phenomenon and measurable outcome); planning (context, hypotheses, variables, subjects, design, instrumentation, validity); data collection (preparation, execution, validation); analysis (descriptive statistics and hypothesis tests); package (interpret, summarize, document and share).
4. Because an experiment needs observable evidence to compare treatments and test hypotheses; vague outcomes cannot be measured consistently.
5. Independent variable: study program (CS/EE). Dependent variable: productivity. In another question, C experience may be the independent variable and defect density the dependent variable.
6. H1 expresses the expected effect/outcome; H0 states that the expected effect/difference cannot be confirmed.
7. **Blocking**: create blocks by experience and distribute members of each block across treatments.
8. **Balancing**.
9. No. Arrival order may be influenced by other factors (e.g., timetable, distance, interest), so it is not random allocation.
10. Convenience sampling, because participants self-select from those available/willing.
11. Learning effect: task A teaches something that changes task B performance. Ordering effect: outcomes differ depending on the sequence of tasks/treatments.
12. To detect unclear instructions, missing information, tool issues, inadequate timing, and measurement problems before the main study. It is a trial run, not normally the main data collection.
13. a. Conclusion validity. b. Internal validity. c. Construct validity. d. External validity.
14. Single-group: learning, exhaustion, poor material/guidelines, mortality/dropout. Social: imitation, underdog behavior, demoralization, learning across groups.
15. Knowing the expected result may change participants' behavior and bias the outcome. They should receive appropriate information afterwards.
16. It may reveal an effect, create an artificial effect, or hide/weaken an effect. Removal must be justified and documented.
17. A mismatch can invalidate statistical conclusions; the test's assumptions must fit the design, scale, and distribution.
18. The study did not include treatments comparing PSP with non-PSP; therefore it cannot isolate PSP's effect.
19. It did not establish a statistically significant difference/relationship between C experience and faults per KLOC in that analysis.
20. Results, interpretation, what was and was not shown, validity threats, generalizability, and the materials/guidelines/instruments/analysis needed for validation and replication.
