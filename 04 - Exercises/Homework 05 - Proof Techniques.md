# Homework 05 — Proof Techniques

**Course:** Research Methods — Software Systems Engineering  
**Source:** Homework-05.pdf (1 page)  
**Topics:** Direct method, proof by cases, induction, contrapositive method

The solutions below follow the exact tasks in the uploaded sheet. Explanations are included to make the reasoning clear and to highlight common exam mistakes.

---

## Task 1 — Direct Method: How to Read a Proof

**Question:** Find the error in this direct proof:

> If n is even, then 2ⁿ − 1 is not prime.

The proposed proof starts with n even, so n = 2k for some k ∈ ℕ, and then tries to factor 2ⁿ − 1.

### Correct algebra

Starting from n = 2k:

\[
\begin{aligned}
2^n-1
&=2^{2k}-1\\
&=(2^k)^2-1\\
&=(2^k-1)(2^k+1)
\end{aligned}
\]

The difference-of-squares factorization is correct only with **2ᵏ** in the factors. Writing (2k − 1)(2k + 1) is an algebraic error: the exponent cannot simply be dropped.

### A second issue: the claim has a counterexample

Even after correcting the factorization, the conclusion that the number is always composite does not follow for every even n.

For n = 2, we have k = 1:

\[
2^2-1=3
\]

The factorization becomes:

\[
(2^1-1)(2^1+1)=1\cdot3=3
\]

A factor of 1 does not make a number composite. Since 3 is prime, the original statement is false as written.

For even n ≥ 4 (so k ≥ 2), both 2ᵏ − 1 and 2ᵏ + 1 are greater than 1, so the factorization does show that 2ⁿ − 1 is composite.

**Answer:** The displayed factorization is wrong if it uses (2k − 1)(2k + 1); it should use (2ᵏ − 1)(2ᵏ + 1). In addition, the statement itself is false for n = 2, because 2² − 1 = 3 is prime. A corrected claim is: if n is even and n ≥ 4, then 2ⁿ − 1 is not prime.

---

## Task 2 — Proof by Cases

**Question:** Suppose a = bc for three real numbers a, b and c. Prove that if two of a, b and c are non-zero, then so is the third.

We consider all possible choices of which two numbers are non-zero.

**Case 1: a ≠ 0 and b ≠ 0.**

Since a = bc, divide both sides by b:

\[
c=\frac{a}{b}
\]

Because a and b are non-zero, c is non-zero.

**Case 2: a ≠ 0 and c ≠ 0.**

From a = bc, divide both sides by c:

\[
b=\frac{a}{c}
\]

Because a and c are non-zero, b is non-zero.

**Case 3: b ≠ 0 and c ≠ 0.**

Since a = bc and the product of two non-zero real numbers is non-zero:

\[
a=bc\ne0
\]

All three possible choices of two non-zero numbers have been covered. Therefore, whenever two of a, b and c are non-zero, the third is also non-zero. **Q.E.D.**

---

## Task 3 — Induction

**Question:** Prove by induction that

\[
\sum_{i=1}^{n}i^2=\frac{n(n+1)(2n+1)}{6}
\]

for all positive integers n.

### 1. Base case: n = 1

Left-hand side:

\[
\sum_{i=1}^{1}i^2=1^2=1
\]

Right-hand side:

\[
\frac{1(1+1)(2\cdot1+1)}{6}
=\frac{1\cdot2\cdot3}{6}=1
\]

Both sides are equal, so the statement holds for n = 1.

### 2. Induction hypothesis

Assume the statement holds for an arbitrary positive integer k:

\[
\sum_{i=1}^{k}i^2=\frac{k(k+1)(2k+1)}{6}
\]

### 3. Induction step: prove it for k + 1

We need to show:

\[
\sum_{i=1}^{k+1}i^2
=\frac{(k+1)(k+2)(2k+3)}{6}
\]

Start with the left-hand side and separate the final term:

\[
\begin{aligned}
\sum_{i=1}^{k+1}i^2
&=\sum_{i=1}^{k}i^2+(k+1)^2
\end{aligned}
\]

Apply the induction hypothesis:

\[
\begin{aligned}
&=\frac{k(k+1)(2k+1)}{6}+(k+1)^2\\
&=\frac{k(k+1)(2k+1)+6(k+1)^2}{6}\\
&=\frac{(k+1)[k(2k+1)+6(k+1)]}{6}\\
&=\frac{(k+1)(2k^2+7k+6)}{6}\\
&=\frac{(k+1)(k+2)(2k+3)}{6}
\end{aligned}
\]

This is exactly the required formula for k + 1.

### 4. Conclusion

The formula holds for n = 1, and if it holds for k, it also holds for k + 1. By mathematical induction:

\[
\boxed{\sum_{i=1}^{n}i^2=\frac{n(n+1)(2n+1)}{6}}
\]

for every positive integer n.

---

## Task 4 — Contrapositive Method

### 4.1 Irrational sum

**Question:** Suppose x and y are real numbers. Prove that if x + y is irrational, then x is irrational or y is irrational.

Let the original implication be:

\[
(x+y\text{ is irrational})\Rightarrow
(x\text{ is irrational}\lor y\text{ is irrational})
\]

**Contrapositive:** If x is not irrational and y is not irrational, then x + y is not irrational.

Since x and y are real numbers, “not irrational” means rational. Thus, we prove:

\[
(x\text{ is rational}\land y\text{ is rational})
\Rightarrow(x+y\text{ is rational})
\]

Assume x and y are rational. By the definition of rational numbers, there are integers a, b, c and d, with b ≠ 0 and d ≠ 0, such that:

\[
x=\frac{a}{b},\qquad y=\frac{c}{d}
\]

Then:

\[
\begin{aligned}
x+y
&=\frac{a}{b}+\frac{c}{d}\\
&=\frac{ad+bc}{bd}
\end{aligned}
\]

Because integers are closed under addition and multiplication, ad + bc and bd are integers. Also bd ≠ 0. Therefore x + y is rational.

The contrapositive is proved, so the original statement follows.

### 4.2 “If it isn’t hurting, it isn’t working.”

**Question:** What is wrong with the logic in this quote?

The quote can be represented as:

\[
\neg H\Rightarrow\neg W
\]

where:
- H = the policy is hurting the country.
- W = the policy is working.

Its logically equivalent contrapositive is:

\[
W\Rightarrow H
\]

So the statement claims that **if the policy is working, it must be hurting**.

The logical problem arises if this is used to argue that because the policy is hurting, it must therefore be working. That would be the converse:

\[
H\Rightarrow W
\]

The converse does not follow from the original implication. This is the fallacy of **affirming the consequent** (when expressed as “working implies hurting,” concluding “hurting implies working”).

A policy can hurt the country without working. Evidence of harm alone does not demonstrate that the policy is effective.

**Answer:** The quote treats harm as a necessary condition for success, but harm is not sufficient evidence of success. The fact that a policy hurts does not prove that it works.

---

## Quick revision: which technique is used?

| Task | Proof technique | Main move |
|---|---|---|
| 1 | Direct proof analysis | Check each algebraic step and test the claim |
| 2 | Proof by cases | Consider all three possible pairs of non-zero numbers |
| 3 | Mathematical induction | Base case, induction hypothesis, induction step |
| 4.1 | Contrapositive | Assume both numbers are rational and show their sum is rational |
| 4.2 | Logical implication analysis | Distinguish an implication from its converse |

## Common mistakes to avoid

- In Task 1, do not confuse 2ᵏ with 2k; the exponent matters. Also check whether the factors are both greater than 1 before claiming a number is composite.
- In Task 2, explicitly cover all three possible pairs.
- In Task 3, state the induction hypothesis and show exactly where it is used.
- In Task 4.1, the contrapositive assumes both x and y are rational, not merely one of them.
- In Task 4.2, do not infer that a policy works simply because it causes harm.
