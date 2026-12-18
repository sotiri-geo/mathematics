# Lecture 1 · Sets, inclusion and power sets

Can we recover a set from its power set? We will first ask whether taking power sets preserves inclusion in both directions.

*Leave space under Theorem 1.6 and Corollary 1.7 for your proofs in Exercise 4.*

**Notation.** A, B and X are sets. Write ∀ for “for every”, ∃ for “there exists”, ⇒ for “implies” and ⇔ for “if and only if”. The symbol ∅ denotes the set with no elements.

**Notation (Negation).** The symbol ¬ means “not”. For any statement P, its negation ¬P is true exactly when P is false. Parentheses show which statement is being negated.

> ¬(x ∈ A) is written x ∉ A.
>
> ¬(A ⊆ B) is written A ⊈ B.

**Definition 1.1 (Membership and inclusion).** Write x ∈ A when x is an element of A. Write x ∉ A otherwise. A is a subset of B when every element of A belongs to B.

> A ⊆ B ⇔ ∀x (x ∈ A ⇒ x ∈ B).

**Proposition 1.2 (Equality criterion).** For all sets A and B,

> A = B ⇔ (A ⊆ B and B ⊆ A).

*Proof.* If A = B, every element of A belongs to B and conversely. Thus both inclusions hold by Definition 1.1.

Conversely, suppose A ⊆ B and B ⊆ A. By Definition 1.1, for every x we have x ∈ A if and only if x ∈ B. The sets therefore have exactly the same elements, so A = B by extensionality. □

**Definition 1.3 (Power set).** The power set of A is the set of all subsets of A.

> 𝒫(A) = {X ∣ X ⊆ A}. Equivalently, X ∈ 𝒫(A) ⇔ X ⊆ A.

*Example.* For A = {2, 3}, we have {2} ∈ 𝒫(A) but {2, 4} ∉ 𝒫(A), since 4 ∉ A.

**Definition 1.4 (Intersection and union).**

> x ∈ A ∩ B ⇔ x ∈ A and x ∈ B.  
> x ∈ A ∪ B ⇔ x ∈ A or x ∈ B (possibly both).

**Lemma 1.5 (Transitivity of inclusion).** If X ⊆ A and A ⊆ B, then X ⊆ B.

*Proof.* Let x ∈ X be arbitrary. Since X ⊆ A, we have x ∈ A. Since A ⊆ B, we have x ∈ B. Hence X ⊆ B. □

**Theorem 1.6 (Inclusion of power sets).** For all sets A and B,

> A ⊆ B ⇔ 𝒫(A) ⊆ 𝒫(B).

**Corollary 1.7 (Equality of power sets).** For all sets A and B, if 𝒫(A) = 𝒫(B), then A = B.

---

## Notebook · Problem sheet

Copy these questions onto a fresh page. Keep the reference page open as you work. Mark any line you want to discuss later.

1. **Membership.** Let S = {∅, {1}}. Decide each claim and justify it in words.  
   (a) ∅ ∈ S   (b) ∅ ⊆ S   (c) {1} ∈ S   (d) {1} ⊆ S.
2. **Negation.** Write A ⊈ B using ∃, ∈, ∉ and “and”. What would a witness look like? Explain why the proof of Lemma 1.5 still works when X = ∅.
3. **Inclusion in the plane.** Let U and V be sets of real ordered pairs (x, y). For U require x − 1 = 0. For V require x² − x = 0. Decide U ⊆ V and V ⊆ U separately. Give a proof or a counterexample for each. (Adapted from Hammack §1.3, exercises 15–16, p. 15.)
4. **Main proof.** Prove both directions of Theorem 1.6. Then use it to deduce Corollary 1.7.
5. **Explore.** Prove 𝒫(A ∩ B) = 𝒫(A) ∩ 𝒫(B). Replace both intersections by unions. Prove or disprove the new assertion. If it fails, which inclusion always holds?
6. **Optional challenge.** Characterise precisely the pairs A, B for which the union equality holds. Prove necessity and sufficiency.

## Further reading

Read Hammack §1.3, especially Example 1.6 on p. 14, and Definition 1.4 on p. 15. For the logic see §§2.3, 2.7 and 2.10 (pp. 42, 53 and 59). See §8.2, p. 159 for the proof technique.

## My notes

- The distinction I want to remember …
- An example I made up …
- My reverse implication …
- My corollary …
- My first attempt at the union problem …
- The line I was least sure of …
- After feedback, I changed … because …

**Next session, from memory.** Can two distinct sets have the same power set? Convince me without counting elements.
