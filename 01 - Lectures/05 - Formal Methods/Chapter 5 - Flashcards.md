# Chapter 5 — Flashcards

## Foundations
**Q:** What is the purpose of formal proof techniques in this chapter?  
**A:** To derive correct conclusions within a theory using mathematics and formal logic.

**Q:** What is a proposition?  
**A:** A formal statement that is either true or false.

**Q:** What is a formal theory?  
**A:** A set of formal statements, usually about a related field or set of concepts.

**Q:** What is a proof?  
**A:** A sequence of justified steps deriving a statement from axioms, assumptions, preconditions, and previously proven statements.

**Q:** Does a sound proof guarantee that its conclusion is true in reality?  
**A:** It guarantees the conclusion follows from the assumptions. Whether those assumptions accurately describe reality must still be evaluated.

**Q:** How do experimentation and formal reasoning relate?  
**A:** Experiments construct/evaluate theories from observations; formal reasoning derives consequences and predictions within those theories, which can guide further experiments.

## Proof techniques
**Q:** What are the five techniques in Chapter 5?  
**A:** Direct method, proof by cases, contradiction, induction, and contrapositive.

**Q:** How does a direct proof of p ⇒ q work?  
**A:** Assume p, use definitions and established facts, derive q.

**Q:** What does A iff B require?  
**A:** Both directions: A ⇒ B and B ⇒ A.

**Q:** What is proof by cases also called in the lecture?  
**A:** Exhaustion, because all possible cases must be covered.

**Q:** What makes a proof by cases invalid?  
**A:** Omitting a possible case or failing to prove the statement in one of the cases.

**Q:** What is the core idea of contradiction?  
**A:** Assume the negation of the statement and derive an impossibility.

**Q:** What is the negation of A ⇒ B?  
**A:** A ∧ ¬B.

**Q:** What is the negation of “for all x, A(x)”?  
**A:** “There exists x such that not A(x).”

**Q:** What are the two parts of natural induction?  
**A:** Base case and induction step (assume S(k), prove S(k+1)).

**Q:** What is the induction hypothesis?  
**A:** The assumption that the statement holds for an arbitrary k, used to prove it for k+1.

**Q:** When is structural/general induction useful?  
**A:** For recursively defined structures, potentially with multiple base cases and construction rules.

**Q:** What is the contrapositive of A ⇒ B?  
**A:** ¬B ⇒ ¬A.

**Q:** Why does proving the contrapositive prove the original implication?  
**A:** They are logically equivalent.

**Q:** How does contradiction differ from contrapositive?  
**A:** Contradiction assumes A and ¬B and derives an impossibility; contrapositive assumes ¬B and proves ¬A.

## Lecture examples
**Q:** How do we show the square of an odd integer is odd?  
**A:** Write m=2r+1 and derive m²=2(2r²+2r)+1.

**Q:** What cases prove x ≤ |x|?  
**A:** x≥0, where |x|=x; and x<0, where |x|=−x>x.

**Q:** What divisibility statement is proved by induction?  
**A:** 6ⁿ−1 is divisible by 5 for all n∈ℕ₀.

**Q:** What property of binary trees is proved by structural induction?  
**A:** A binary tree with b leaves has b−1 inner nodes.

**Q:** What does the contrapositive proof of “x² even ⇒ x even” establish?  
**A:** If x is odd, then x² is odd.
