# Chapter 5 — Logical Reasoning: Quick Summary

## Big picture
Formal proofs derive conclusions **within a theory** from axioms, assumptions, and previously proven statements. A sound proof guarantees that the conclusion follows from those premises; it does not guarantee that the premises accurately describe reality. Experiments help build and evaluate theories, while formal reasoning derives predictions that can be tested.

## Key definitions
- **Proposition:** a formal statement that is either true or false.
- **Formal theory:** a set of formal statements.
- **Proof:** a sequence of justified steps deriving a statement from axioms, assumptions, preconditions, and prior results.

## Five proof techniques

| Technique | Core idea | Typical signal |
|---|---|---|
| Direct | Assume p; derive q; conclude p ⇒ q. | Straightforward derivation |
| Cases | Split into all possible cases; prove each. | Different conditions/branches |
| Contradiction | Assume the negation; derive an impossibility. | Direct proof is difficult |
| Induction | Prove base case and k ⇒ k+1. | Natural-number index or recursive structure |
| Contrapositive | Prove ¬B ⇒ ¬A instead of A ⇒ B. | Negated conclusion is easier to use |

## Essential formulas

\[
A\Rightarrow B\equiv\neg B\Rightarrow\neg A
\]

\[
\neg(A\Rightarrow B)=A\land\neg B
\]

\[
A\iff B=(A\Rightarrow B)\land(B\Rightarrow A)
\]

## Negation rules

| Statement | Negation |
|---|---|
| A or B | ¬A and ¬B |
| A and B | ¬A or ¬B |
| If A then B | A and ¬B |
| For all x, A(x) | There exists x with ¬A(x) |
| There exists x with A(x) | For all x, ¬A(x) |

## Induction checklist
1. Base case(s).
2. Assume property for arbitrary k (induction hypothesis).
3. Use that hypothesis to prove property for k+1 / next constructed object.
4. State the conclusion.

## Important distinctions
- **Proof by cases** must cover every possible case.
- **Contradiction** assumes A and ¬B together for an implication A ⇒ B, then derives an impossibility.
- **Contrapositive** assumes ¬B and proves ¬A; no contradiction is required.
- A non-significant/empirical result is not the same thing as a formal proof. Chapter 5 is about derivations within a theory.

## Lecture examples to recognize
- Odd integer squared is odd (direct proof).
- x ≤ |x| for all real x (cases x ≥ 0 and x < 0).
- No positive integers x,y satisfy x² − y² = 1 (contradiction).
- 6ⁿ − 1 divisible by 5 for all n ∈ ℕ₀ (induction).
- If x² is even, then x is even (contrapositive).
- A binary tree with b leaves has b−1 inner nodes (structural induction).
