# Chapter 5 — Exam Practice

Try answering before opening the solutions.

## Questions

1. What is the difference between the theory level and the empirical/observation level in this chapter?
2. Why can a logically sound proof still lead to a conclusion that does not describe reality?
3. Define proposition, formal theory, and proof.
4. Describe the steps of a direct proof for p ⇒ q.
5. What must be demonstrated to prove A iff B?
6. What does it mean for a proof by cases to be exhaustive?
7. State the five steps of a proof by contradiction.
8. Give the negation of:
   - A or B
   - A and B
   - A ⇒ B
   - For all x, A(x)
   - There exists x such that A(x)
9. Explain the base case, induction hypothesis, and induction step.
10. When is general/structural induction appropriate?
11. State the contrapositive of A ⇒ B.
12. Explain the difference between contradiction and contrapositive.
13. Which technique would you consider for each statement?
   - A statement about every natural number n.
   - A property that depends on whether an integer is even or odd.
   - An implication whose negated conclusion makes the premise easier to rule out.
   - A claim whose negation leads to an impossible result.
14. Reproduce the lecture's direct proof that the square of an odd integer is odd.
15. Prove by cases that x ≤ |x| for every real x.
16. Prove by induction that 6ⁿ−1 is divisible by 5 for all n∈ℕ₀.
17. Explain the structural induction proof that a binary tree with b leaves has b−1 inner nodes.
18. Prove by contrapositive that if x² is even, then x is even.

---

## Answer key

### 1.
Experimentation uses observations to construct and evaluate theories at the empirical level. Formal reasoning derives consequences within the theory level. Derived predictions can then be checked through further experiments.

### 2.
The proof guarantees that the conclusion follows from its premises. If the premises/axioms do not adequately represent reality, the conclusion may not describe reality either.

### 3.
A proposition is a statement that is either true or false. A formal theory is a set of formal statements. A proof is a sequence of justified derivation steps from axioms, assumptions, preconditions, and prior results.

### 4.
Assume p. Use definitions and established facts to derive q. Conclude p ⇒ q.

### 5.
Both directions: A ⇒ B and B ⇒ A.

### 6.
The cases cover every possibility in the domain, with no omitted case. The statement must be proved separately in every case.

### 7.
Assume the statement is false; write its negation; derive consequences; identify and state a contradiction; conclude the original statement is true.

### 8.
- ¬(A∨B) = ¬A∧¬B
- ¬(A∧B) = ¬A∨¬B
- ¬(A⇒B) = A∧¬B
- ¬(∀x A(x)) = ∃x ¬A(x)
- ¬(∃x A(x)) = ∀x ¬A(x)

### 9.
Base case: prove the first instance. Induction hypothesis: assume S(k) for an arbitrary k. Induction step: use that assumption to prove S(k+1).

### 10.
For recursively defined structures, such as trees or programs, where objects are constructed from base objects and recursive construction rules. There may be multiple base cases and multiple induction steps.

### 11.
¬B ⇒ ¬A.

### 12.
Contradiction assumes A and ¬B together and derives an impossibility. Contrapositive assumes ¬B and directly proves ¬A.

### 13.
- Natural-number indexed statement: induction.
- Even/odd alternatives: proof by cases.
- Negated conclusion helps establish negated premise: contrapositive.
- Negation yields impossibility: contradiction.

### 14.
If m is odd, m=2r+1 for some integer r. Then m²=(2r+1)²=4r²+4r+1=2(2r²+2r)+1, which is odd.

### 15.
Case x≥0: |x|=x, so x≤|x|. Case x<0: |x|=−x and −x>x, so x≤|x|. The cases are exhaustive.

### 16.
Base: n=0 gives 6⁰−1=0, divisible by 5. Assume 6ᵏ−1=5m. Then 6ᵏ⁺¹−1=6·6ᵏ−1=6(5m+1)−1=30m+5=5(6m+1), divisible by 5. Therefore it holds for all n∈ℕ₀.

### 17.
Base tree: one leaf, zero inner nodes, so inner=leaves−1. Assume the property for left and right subtrees L and R. Joining them adds one inner node: inner(B)=inner(L)+inner(R)+1=(leaves(L)−1)+(leaves(R)−1)+1=leaves(B)−1.

### 18.
Contrapositive: if x is odd, then x² is odd. Write x=2k+1. Then x²=4k²+4k+1=2(2k²+2k)+1, which is odd. Thus the contrapositive, and hence the original implication, holds.

---

## Common exam mistakes

- Treating a proof as evidence that assumptions are true in reality.
- Proving only one direction of an iff statement.
- Forgetting to cover every case.
- Negating an implication incorrectly: its negation is A and not B.
- Starting induction without proving the base case.
- Failing to identify where the induction hypothesis is used.
- Confusing contradiction with contrapositive.
