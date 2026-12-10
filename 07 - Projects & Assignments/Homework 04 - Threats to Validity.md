# Homework 04 — Threats to Validity in a Systematic Literature Review

**Course:** Research Methods — Software Systems Engineering, University of Hildesheim  
**Source:** Homework-04.pdf (1 page)  
**Related lecture:** Chapter 4 — Threats to Validity  
**Paper discussed:** Galster et al. (2014), “Variability in Software Systems—A Systematic Literature Review,” *IEEE Transactions on Software Engineering*, 40(3), 282–306.

## Task

Read the threats-to-validity discussion from the paper and identify the types of validity being discussed. Explain why each threat belongs to a particular type.

## Important note on applying the four validity types

The paper reports threats in a **systematic literature review (SLR)**, not a controlled experiment. Therefore, some examples do not fit the four experimental validity categories perfectly. The classifications below use the closest Chapter 4 category and explain the connection. Some threats affect more than one type.

# 1. Reviewers may not share a common understanding of the search and analysis methods

**What the paper says:** The review process assumed that all reviewers understood the search and analysis methods in the same way. Misunderstandings could cause biased results. The researchers mitigated this by providing the review protocol to all reviewers and discussing it before the review began.

**Main classification: Conclusion validity.**

Conclusion validity concerns whether the conclusions drawn from the collected evidence are trustworthy. If reviewers interpret the search or analysis procedure differently, they may select, classify, or interpret studies inconsistently. This can introduce bias into the evidence synthesis and affect the review's final conclusions.

The shared protocol and discussion are mitigation measures: they help reviewers apply the same procedure and reduce inconsistent decisions.

**Additional connection: Construct validity.** If reviewers interpret concepts or categories differently, they may not be identifying and classifying the intended concepts consistently. This affects the link between the concepts being studied and the information extracted from papers.

# 2. Some papers do not describe their approaches sufficiently, so reviewers infer information during data extraction

**What the paper says:** Some primary studies did not provide enough information to collect data exactly as specified in the review protocol. Reviewers therefore had to infer certain information. To reduce inaccuracy, they recorded data as presented in the studies and discussed ambiguities among researchers.

**Main classification: Construct validity.**

Construct validity asks whether the observations and measurements adequately represent the concepts being investigated. In an SLR, the review protocol defines what information should be extracted from primary studies. If the primary papers do not describe their approaches clearly, reviewers may infer or misinterpret the information. The extracted data may then fail to represent the intended concepts accurately.

For example, if a paper describes an approach vaguely, reviewers may incorrectly classify its characteristics or capabilities. Recording what the study actually reports and discussing ambiguities reduces the risk of imposing unsupported interpretations.

**Additional connection: Conclusion validity.** Inaccurate extracted data can flow into the synthesis and lead to incorrect conclusions. The immediate problem, however, is the accuracy of the operationalized/extracted information, which is why construct validity is the closest primary classification.

# 3. The search was limited to publications from 2000 onward and to selected venues based on ARC ranking and H-index

**What the paper says:** Starting the search in 2000 may make the review incomplete because it excludes earlier research. The authors justify the decision by citing a previous study that found very few relevant product-line variability papers before 2000. They also selected venues using the Australian Research Council ranking and H-index, while acknowledging that different rankings or quality indicators could produce a different set of venues.

**Main classification: External validity.**

External validity concerns whether findings can be generalized beyond the particular scope of a study. By restricting publication years and venues, the review covers only a defined subset of the available literature. Relevant work outside that time period or in excluded venues may be missing.

Consequently, the review's findings may not fully represent the entire research field. Different search boundaries could produce a different set of primary studies and potentially different conclusions.

**Additional connection: Conclusion validity.** If important papers are omitted, the evidence base used to reach the review's conclusions may be incomplete or unbalanced. The main concern raised by the stated time and venue restrictions is nevertheless the scope and representativeness of the literature covered.

# 4. The reviewers could have collected additional information, such as scalability or model size, but this information was often not reported

**What the paper says:** Additional information could have been collected, for example the scalability of approaches or the size of models used. However, primary studies often did not report these details, so collecting them would require speculation.

**Main classification: Construct validity.**

The review aims to characterize approaches using particular properties. If relevant characteristics such as scalability or model size are not reported, the review cannot reliably operationalize or measure those aspects across the included studies.

The authors avoid guessing because speculative values would not be valid observations of the intended constructs. This is a limitation in how completely the review can represent and compare the characteristics of the approaches.

**Additional connection: Conclusion validity.** The absence of this information limits which comparisons and conclusions the review can support. The authors' decision not to speculate protects the trustworthiness of the conclusions, but it also means that the review cannot answer questions requiring those missing data.

# 5. Summary table

| Paragraph | Main validity type | Reason |
|---|---|---|
| 1. Reviewers may misunderstand the review method | **Conclusion validity** | Inconsistent application and interpretation can bias the evidence synthesis and its conclusions. |
| 2. Reviewers infer missing information during extraction | **Construct validity** | Extracted information may not accurately represent the concepts or characteristics being studied. |
| 3. Search restricted by year and venue | **External validity** | The included literature may not represent the full research field; findings are limited by the review's scope. |
| 4. Additional characteristics are not reported | **Construct validity** | The review cannot reliably measure/represent characteristics such as scalability or model size without reported evidence. |

# 6. Overall conclusion

The paper discusses several threats that affect the trustworthiness and scope of its systematic literature review:

- **Conclusion validity:** reviewer inconsistency or biased analysis can affect the conclusions drawn from the included studies.
- **Construct validity:** ambiguous or missing information can make it difficult to extract and represent the intended concepts accurately.
- **External validity:** restrictions on publication years and venues limit the literature covered and therefore the scope to which findings can be generalized.
- **Internal validity:** the excerpt does not explicitly discuss a classic experimental causal-inference threat. The review is a synthesis of existing studies, so internal validity in the experimental sense is not the most direct classification for these four paragraphs.

The authors describe mitigation measures rather than claiming that all threats have been eliminated: they share and discuss a review protocol, record information as reported, resolve ambiguity collaboratively, justify search boundaries, and avoid speculative data extraction.

## Exam technique

When classifying a validity threat, identify exactly what part of the inference is at risk:

1. **Statistical evidence / reliability of the synthesis:** conclusion validity.
2. **Whether extracted information represents the intended concepts:** construct validity.
3. **Whether a causal interpretation is justified:** internal validity.
4. **Whether findings generalize beyond the study's scope:** external validity.

For an SLR, explain the adaptation carefully: search boundaries primarily affect the coverage and representativeness of the literature, while data extraction affects how accurately the review represents the concepts in primary studies.

## Reference

M. Galster, D. Weyns, D. Tofan, B. Michalik, and P. Avgeriou. “Variability in Software Systems—A Systematic Literature Review.” *IEEE Transactions on Software Engineering*, 40(3), 282–306, 2014.
