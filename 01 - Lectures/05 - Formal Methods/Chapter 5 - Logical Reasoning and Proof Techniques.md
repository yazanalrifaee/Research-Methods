# Chapter 5 — Logical Reasoning and Proof Techniques

**Course:** Research Methods — Software Systems Engineering, University of Hildesheim  
**Lecture:** Research Methods — Logical Reasoning (Proof Techniques), 27 May 2020  
**Sources:** RM-ch5-Formal Methods.pdf and transcripts RM-ch5.1 through RM-ch5.5.

## 1. What this chapter is about

This chapter introduces logical reasoning and formal approaches: techniques based on mathematics and formal logic that help derive correct conclusions within a theory or model.

A formal proof establishes that a conclusion follows from assumptions. The crucial qualification is that the assumptions must be adequate. A logically sound derivation from assumptions that do not correspond to reality can still produce conclusions that do not describe reality correctly.

### Relationship between theory and observation

The lecture distinguishes two levels:

- **Observation / empirical level:** experimentation uses observations to construct or evaluate theories.
- **Theory level:** formal reasoning derives consequences within the theory.

The lecture's diagram on slide 5 shows cause and effect constructs at the theory level, connected to treatment and outcome at the observation level. Experiments help establish or evaluate the relationship; formal reasoning derives further predictions from it. Those predictions can become goals for further experiments and possible falsification.

### Benefits and weaknesses

**Benefits**
- Provability: a sound proof guarantees the conclusion follows from the assumptions.
- Can apply to universally quantified statements, such as statements about every element in a domain.
- Derivations can provide a better basis for further empirical work by suggesting consequences to test.

**Weaknesses**
- Proofs and automated reasoning may be computationally expensive.
- It can be difficult to create a sufficiently clear and powerful logical basis that corresponds to reality.
- Derived assumptions and predictions ultimately still need evaluation against reality.

The lecturer also notes that attempting formalization can be valuable even if a full formal method is not ultimately applied, because it clarifies the underlying theory.

## 2. Formal statements, theories and proofs

- A **formal statement** or **proposition** is a sentence that is either true or false.
- A **formal theory** consists of a number of such statements, generally relating to a common set of concepts.
- A **proof** derives the correctness of a formal statement from axioms (assumptions) and previously proven statements.

A proof consists of a sequence of steps. Each step must follow from the axioms, previously proven statements, and the preconditions of the statement. The sequence ends with the theorem's conclusion.

Axioms are assumptions; they are not necessarily statements that have themselves been proven within the theory. They may be adopted as assumptions or supported by evidence.

## 3. Direct method

The direct method proves an implication:

\[
p \Rightarrow q
\]

Procedure:
1. Assume that p is true.
2. Use p, relevant definitions, axioms, and previously established facts.
3. Derive q.
4. Conclude that p implies q.

### Example: the square of an odd integer is odd

Let m be an integer. If m is odd, then m² is odd.

If m is odd, there is an integer r such that:

\[
m=2r+1
\]

Then:

\[
\begin{aligned}
m^2&=(2r+1)^2\\
&=4r^2+4r+1\\
&=2(2r^2+2r)+1
\end{aligned}
\]

Since 2r² + 2r is an integer, m² has the form 2k + 1 and is therefore odd.

### If and only if (iff) proofs

A statement A if and only if B means that A and B are equivalent. It requires proving both directions:

\[
A\iff B \quad\text{means}\quad (B\Rightarrow A)\land(A\Rightarrow B)
\]

- “A if B” means B implies A.
- “A only if B” means A implies B.
- The second direction can equivalently be proved by its contrapositive: not B implies not A.

The lecture's example is: for an integer a, a is not divisible by 3 if and only if a² − 1 is divisible by 3. The proof is split into two directions. It uses a² − 1 = (a + 1)(a − 1), and for the second direction writes a = 3q + r with r in {0,1,2}; non-divisibility excludes r = 0, leaving r = 1 or r = 2.

## 4. Proof by cases (exhaustion)

Sometimes a proof is easier when the problem is divided into cases with different assumptions.

Procedure:
1. Identify all possible cases.
2. Make sure the cases are exhaustive: no possibility may be omitted.
3. Prove the required statement separately in every case.
4. Conclude that it holds in all cases.

Any proof technique can be used inside an individual case. Proof by cases can be combined with direct proof, contradiction, induction, and other methods.

### Example: for every real number x, x ≤ |x|

There are two exhaustive cases.

**Case 1: x ≥ 0**

Then |x| = x, so x ≤ |x| holds with equality.

**Case 2: x < 0**

Then |x| = −x. Since −x is positive and x is negative, −x > x. Therefore x ≤ |x|.

Since the cases x ≥ 0 and x < 0 cover all real numbers, the statement is proved. The lecture calls this method **exhaustion** because all possibilities are covered.

### Lecture's program example

The transcript also discusses a program that changes x depending on x modulo 2. The remainder is either 0 (even) or 1 (odd). To prove that a positive initial x increases:
- Odd case: the program sets x′ = x + 1, hence x′ > x.
- Even case: the program sets x′ = 2x. Since x > 0, 2x = x + x > x.

Both cases establish the required property.

## 5. Proof by contradiction

The method assumes the negation of the statement to be proved and derives something impossible or false. Once a contradiction is obtained, the original statement follows.

### How to write a contradiction proof

1. State that the statement is assumed to be false.
2. Write the negation explicitly.
3. Derive consequences of that negation until a contradiction is found.
4. State the contradiction.
5. Conclude that the original statement is true.

The lecture suggests trying a direct proof first; if that does not work, considering what happens if the statement is false can lead to a contradiction proof. Other proof techniques can be used within the derivation.

### Example from the lecture

Claim: there are no positive integers x and y, with x,y > 0, such that:

\[
x^2-y^2=1
\]

Assume the negation: such positive integers exist. Factor:

\[
(x+y)(x-y)=1
\]

Both factors are integers. The integer factor pairs of 1 are (1,1) and (−1,−1).

- If x + y = 1 and x − y = 1, solving gives x = 1 and y = 0, contradicting y > 0.
- If x + y = −1 and x − y = −1, solving gives x = −1 and y = 0, again contradicting x,y > 0.

Both possibilities contradict the assumption that x and y are positive. Therefore the negation is false and the original claim holds.

### Common logical negations

| Statement | Negation |
|---|---|
| A or B | not A and not B |
| A and B | not A or not B |
| If A, then B | A and not B |
| For all x, A(x) | There exists x such that not A(x) |
| There exists x such that A(x) | For every x, not A(x) |

The implication rule is especially important: the negation of A ⇒ B is A ∧ ¬B.

## 6. Induction

Induction is a proof technique based on the **domino principle**. If the first domino falls and every domino falling causes the next one to fall, all dominoes in the sequence fall.

For a statement S(k) over natural numbers, natural induction has two essential parts:

1. **Base case:** establish S(0) (or the correct starting value for the domain).
2. **Induction step:** assume S(k) for an arbitrary k (the induction hypothesis) and prove S(k + 1).

Then S(k) holds for all natural numbers in the stated range.

### Example from the lecture: divisibility by 5

The lecture proves that 6ⁿ − 1 is divisible by 5 for all n ∈ ℕ₀.

**Base case, n = 0:**

\[
6^0-1=1-1=0
\]

Zero is divisible by 5.

**Induction hypothesis:** assume for some k ∈ ℕ₀ that:

\[
6^k-1=5m
\]

for some integer m.

**Induction step:**

\[
\begin{aligned}
6^{k+1}-1
&=6\cdot 6^k-1\\
&=6(5m+1)-1\\
&=30m+6-1\\
&=5(6m+1)
\end{aligned}
\]

This is divisible by 5, so the statement holds for k + 1. Together with the base case, the principle of induction proves the statement for all n ∈ ℕ₀.

### When to use induction

- **Natural induction:** a statement indexed by natural numbers is a strong indication that induction may be suitable.
- **General/structural induction:** use it for recursively defined structures, potentially with multiple base cases and multiple construction/induction steps. The lecture mentions programs and data structures as examples of recursively defined objects.

### General induction procedure

1. Announce that induction is being used.
2. Prove all initial/base cases.
3. State the induction hypothesis for an arbitrary element or substructure.
4. Prove the property for the next/larger constructed object, explicitly showing where the hypothesis is used.
5. State the conclusion.

For general induction there may be several base cases and several induction steps.

### Example: binary trees

The lecture asks to prove that every binary tree with b leaves has b − 1 inner nodes.

A binary tree is recursively built either as:
- a leaf; or
- an inner node combining a left binary tree L and a right binary tree R.

**Base case:** a tree consisting of one leaf has zero inner nodes, so 0 = 1 − 1.

**Induction hypothesis:** assume the property holds for L and R:

\[
inner(L)=leaves(L)-1
\]

\[
inner(R)=leaves(R)-1
\]

**Induction step:** form B by joining L and R under a new inner node.

\[
\begin{aligned}
inner(B)
&=inner(L)+inner(R)+1\\
&=(leaves(L)-1)+(leaves(R)-1)+1\\
&=leaves(L)+leaves(R)-1\\
&=leaves(B)-1
\end{aligned}
\]

Thus the property is preserved by the recursive construction. This is structural induction over the tree's construction (the transcript describes it as induction over the number of leaves).

## 7. Contrapositive method

For an implication:

\[
A\Rightarrow B
\]

its contrapositive is:

\[
\neg B\Rightarrow\neg A
\]

These two statements are logically equivalent. Therefore, proving the contrapositive proves the original implication.

### Example from the lecture

Prove: if x² is even, then x is even.

Contrapositive: if x is not even (that is, x is odd), then x² is not even (odd).

If x is odd, then for some integer k:

\[
x=2k+1
\]

Then:

\[
\begin{aligned}
x^2&=(2k+1)^2\\
&=4k^2+4k+1\\
&=2(2k^2+2k)+1
\end{aligned}
\]

This has the form 2r + 1, so x² is odd. The contrapositive is proved, and hence the original implication is true.

### Contradiction versus contrapositive

These methods are different:

- **Contradiction:** assume A and not B together (the negation of A ⇒ B), then derive an impossibility.
- **Contrapositive:** assume not B and directly prove not A.

The contrapositive does not require deriving a contradiction; it proves an equivalent implication.

## 8. Choosing a proof technique

| Situation / statement shape | Technique |
|---|---|
| Want to prove p ⇒ q and q follows naturally from p | Direct method |
| The domain splits naturally into exhaustive alternatives | Proof by cases |
| Direct derivation is difficult; negating the claim leads to an impossibility | Contradiction |
| Statement is indexed by natural numbers or concerns recursively defined structures | Induction |
| Proving A ⇒ B is difficult, but ¬B makes ¬A easier to establish | Contrapositive |

These are guides, not rigid rules. The lecture emphasizes that techniques can be combined.

## 9. Chapter takeaway

Formal reasoning provides rigorous derivations inside a theory. The validity of the derivation depends on the assumptions used, and predictions derived from the theory must still be evaluated against observations.

The five proof techniques covered are:
- Direct method: derive the conclusion from the premise.
- Proof by cases: split into exhaustive cases and prove each.
- Contradiction: refute the negation of the statement.
- Induction: prove a base case and show the property carries forward.
- Contrapositive: prove A ⇒ B by proving ¬B ⇒ ¬A.

**Source note:** These notes follow the Chapter 5 slides and the five uploaded lecture transcripts. The worked examples are the examples presented in those materials.
