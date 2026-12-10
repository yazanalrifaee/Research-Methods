# Exercise 06 — Discussion and Solutions

**Course:** Research Methods — Software Systems Engineering  
**Date on slides:** 10 December 2026  
**Source:** Exercise-06-Slides.pdf (14 pages)

This file works through the questions shown in the slides. The slide deck gives the prompts but does not provide official answers. Validity classifications below are reasoned interpretations based on the Chapter 4 definitions; where a threat can affect more than one type, the primary classification and overlap are explained.

## Part 1 — Homework 4: Classification of Validity

The four validity questions appear on slides 3–6.

### 1. Common understanding among reviewers (slide 3)

**Scenario:** Reviewers might misunderstand search and analysis methods, potentially causing biased results. A review protocol was provided and discussed before the review to reduce bias.

**Best fit: Internal validity / researcher-related bias in the review process (with a possible conclusion-validity aspect).**

**Reasoning:** The concern is that the review process itself could introduce bias into the relationship between the review procedure and the findings. In a systematic literature review, inconsistent interpretation by reviewers can influence which studies are selected or how they are analyzed. The protocol and discussion are controls intended to make the process consistent and reduce researcher bias.

**Why not automatically construct validity?** The statement is mainly about reviewers applying the review process consistently, not about whether a particular concept was measured correctly. If the misunderstanding concerned the meaning or operationalization of a construct, construct validity could also be affected. The slide does not specify that narrower issue.

### 2. Incomplete descriptions in papers and inferred data (slide 4)

**Scenario:** Some papers do not describe approaches sufficiently or provide enough information for data extraction. Reviewers must infer information. They record what the study actually presents and discuss ambiguities to reduce inaccuracy.

**Best fit: Construct validity.**

**Reasoning:** The review extracts and records information intended to represent properties of the studied approaches. If the source papers do not report those properties clearly, reviewers may infer or misclassify what is being represented. This threatens the accuracy of the data and the link between the intended concept and the extracted observation.

**Mitigation shown:** Record information as reported, rather than inventing missing details, and discuss ambiguous cases among researchers.

### 3. Search restricted by publication year and selected venues (slide 5)

**Best fit: External validity (scope and generalizability of the review), with a search-completeness / selection-bias concern.**

**Reasoning:** Excluding papers before 2000 and searching only selected venues means the review may not cover the full body of relevant research. The resulting conclusions may therefore not generalize to all relevant work in the domain or to work published outside the selected period and venues.

The slide itself notes that the year restriction may affect completeness and that different venue rankings or quality indicators could produce a different set of venues.

### 4. Additional information not reported in studies (slide 6)

**Best fit: Construct validity / data-availability limitation.**

**Reasoning:** The reviewers would like to collect information such as scalability or model size, but the primary studies often do not report it. Guessing would create data that do not reliably represent the underlying properties. The issue is the quality and validity of the information used to represent those concepts.

**Important distinction:** This is not simply a reason to speculate or fill in missing values. If a property is not reported, it should be marked unavailable or excluded from that analysis rather than invented.

### Summary table

| Slide | Main issue | Primary classification | Main reason |
|---|---|---|---|
| 3 | Reviewers may misunderstand the protocol and introduce bias | Internal validity / reviewer bias | The review process may systematically influence its findings |
| 4 | Incomplete reporting requires inference during extraction | Construct validity | Extracted data may not accurately represent the intended information |
| 5 | Time and venue limits may omit relevant studies | External validity | The review's coverage and generalizability are limited |
| 6 | Desired properties are not reported in primary studies | Construct validity | The intended concepts cannot be reliably represented by unavailable data |

**Classification note:** These are reasoned classifications, not an answer key printed in the slides. In a written assignment, define the validity type first and explain the causal connection between the described threat and that type. Some review-process threats can overlap, so the explanation matters more than simply naming a category.

---

## Part 2 — Discussion on Chapter 5: Logical Reasoning

### Question 1 — Does verifying one derived statement validate the whole theory? (slide 9)

**Scenario:** A theoretical model about programming experience produces two statements:
- (a) More programming experience leads to higher productivity (lines of code per hour).
- (b) More programming experience leads to better code performance.

An experiment supports statement (a). The claim is then made that the theory is correct and statement (b) is also true.

**Answer: No, this conclusion is not justified.**

**Explanation:**
1. Logical reasoning can derive consequences from a theory, but those consequences depend on the theory's assumptions and structure.
2. An experiment that supports statement (a) provides empirical evidence for that particular prediction under the study's conditions and operational definitions.
3. It does not directly test statement (b), which concerns a different outcome: code performance.
4. One confirmed prediction does not prove that every other prediction of the theory is true, nor does it establish that the entire theory is correct.
5. Statement (b) needs its own appropriate empirical test. The theory may be supported by the result for (a), but it remains open to further testing and possible falsification.

**Key distinction:** A proof establishes what follows logically inside a theory. An experiment checks whether a prediction agrees with observations. Evidence for one prediction is not proof of every prediction.

### Question 2 — Negate the statement (slide 10)

Original statement:

> All students like research methods and don't want to fail the exam.

Let:
- L(x): student x likes Research Methods.
- F(x): student x wants to fail the exam.

The original is:

\[
\forall x\;(L(x)\land\neg F(x))
\]

Negate it using quantifier negation and De Morgan's law:

\[
\begin{aligned}
\neg\forall x\;(L(x)\land\neg F(x))
&\equiv\exists x\;\neg(L(x)\land\neg F(x))\\
&\equiv\exists x\;(\neg L(x)\lor F(x))
\end{aligned}
\]

**Answer in words:** There is at least one student who does not like Research Methods or wants to fail the exam (or both).

Notice that the negation is not “No students like Research Methods.” Only one counterexample is needed to disprove an “all students” statement.

### Question 3 — Implication truth table (slide 11)

Complete the columns A ⇒ B, ¬B ⇒ ¬A, ¬A ∨ B, and A ∧ ¬B.

| A | B | A ⇒ B | ¬B ⇒ ¬A | ¬A ∨ B | A ∧ ¬B |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 1 | 1 | 1 | 0 |
| 0 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 | 0 |

**What the table demonstrates:**
- A ⇒ B, ¬B ⇒ ¬A, and ¬A ∨ B have identical truth values. They are logically equivalent.
- A ∧ ¬B is the negation of A ⇒ B. It is true only when A is true and B is false.
- An implication is false only in the case where its premise is true and its conclusion is false.

### Question 4 — State the contrapositive (slide 12)

Original statement:

> If a student invests more study time or does additional research, then their grade improves and they learn more.

Define:
- P: the student invests more study time.
- Q: the student does additional research.
- R: the student's grade improves.
- S: the student learns more.

The statement has the form:

\[
(P\lor Q)\Rightarrow(R\land S)
\]

The contrapositive is:

\[
\neg(R\land S)\Rightarrow\neg(P\lor Q)
\]

Apply De Morgan's laws:

\[
(\neg R\lor\neg S)\Rightarrow(\neg P\land\neg Q)
\]

**Answer in words:** If the student's grade does not improve or they do not learn more (or both), then the student did not invest more study time and did not do additional research.

Be careful: the antecedent of the original uses OR, while the consequent uses AND. Negating them changes the connectives according to De Morgan's laws.

### Question 5 — Structural induction on a tree (slide 13)

**Given:**
- All leaf nodes are natural numbers.
- Every inner node is the product of its child nodes.

**Prove:** If there is at least one even leaf node, the root of the tree is even.

We use structural induction on the recursively constructed tree.

#### Base case: a tree consisting of one leaf

The root is the leaf itself. If there is at least one even leaf, this single leaf is even. Therefore, the root is even.

#### Induction hypothesis

Assume the property holds for each child subtree: if a child subtree contains at least one even leaf, then the value at that subtree's root is even.

#### Induction step

Consider an inner node whose child subtrees are T₁, T₂, ..., Tₙ. The value of the inner node is the product of the values at the roots of its child subtrees.

Assume the complete tree contains at least one even leaf. That leaf must belong to at least one child subtree, say Tᵢ.

By the induction hypothesis, the root value of Tᵢ is even.

The parent node's value is the product of all child-root values. Since one of those factors is even, the product is even.

Therefore, the root of the complete tree is even.

**Conclusion:** The property holds for a leaf and is preserved whenever an inner node is constructed from its child subtrees. By structural induction, if a tree contains at least one even leaf, its root is even.

**Useful mathematical fact:** The product of integers is even if at least one factor is even.

---

## What the next homework asks for (slide 14)

The next homework is to apply proof techniques:
1. Read a proof that uses the direct method.
2. Create a proof using proof by cases.
3. Create a proof using induction.
4. Create a proof using the contrapositive method.
5. Assess a logical statement.

The slide deck does not provide the actual statements or tasks for that homework; it only lists these activities.

## Revision checklist

- [ ] Explain why one confirmed prediction does not validate an entire theory.
- [ ] Negate a universally quantified statement containing AND.
- [ ] Fill out an implication truth table.
- [ ] Derive a contrapositive using De Morgan's laws.
- [ ] Write a structural induction proof for the even-leaf tree property.
- [ ] Distinguish direct proof, cases, contradiction, induction, and contrapositive.
