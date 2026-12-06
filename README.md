# Math Is Symbols and Memory

A formal argument, verified in Lean 4, that mathematical items are
symbols and memory rather than Platonic entities — and that positing
Platonic numbers is unwarranted.

## Thesis

> Symbols and memory suffice to explain all mathematical phenomena.
> Platonic numbers add no explanatory power.
> Therefore positing Platonic numbers is unwarranted.

This is **not** the claim that Platonic numbers are impossible, and
**not** the claim that symbols and memory are the only possible account.
It is a claim of **sufficiency** and **parsimony**.

## Motivation

The question "what is a number?" presupposes an entity to be defined.
This argument rejects the presupposition: what looked like an object is
a symbol plus a use. There is no 3 in a planet, no 3 in a brain, and no
explanatory work left for a 3 outside space and time to do.

## Premises

| # | Premise | Formalization |
|---|---------|---------------|
| P1 | Mathematical items are symbols | `∀ x, M x → S x` |
| P2 | Symbols are not Platonic entities | `∀ x, S x → ¬ Plat x` |
| P3 | No number is intrinsic to a physical object | `∀ x n, O x → N n → ¬ Int n x` |
| P4 | No number is contained in a brain state | `∀ b n, B b → N n → ¬ In n b` |
| P5 | Counting is memory plus symbol | `Rm s a p → Mem a p ∧ Sym s` |

## Results

**Result 1 — Math is not Platonic.** From P1 and P2: no mathematical
item is a Platonic entity.

**Result 2 — No number is intrinsic to a physical object.** From P3:
Jupiter does not intrinsically contain 7; the three cats are not bound
by an invisible 3.

**Result 3 — No number is in a brain.** From P4: no brain state
contains the number 3.

**Result 4 — Counting needs no abstracta.** From P5: a counting
episode is a memory trace plus a symbol.

**Explanatory conclusion.** Symbols and memory explain counting,
arithmetic, notation, learning, error, communication, and application.
Platonic numbers explain none of these better. By parsimony, positing
them is unwarranted.

## What Lean verifies

Lean 4 confirms that each result **follows from its premises**. All
proofs compile with no errors.

Lean does **not** verify the premises themselves. P1–P5 are
philosophical commitments, defended below.

## What this argument does not claim

- That Platonic numbers are impossible.
- That symbols and memory are the only conceivable explanation.
- That the author has surveyed all of reality.

The conclusion is that Platonic numbers do no explanatory work, so
there is no reason to posit them.

## Defending the premises

**P1 (math is symbols).** Numbers, variables, coordinates, and
geometric objects appear to us as marks, sounds, pixels, and brain
associations. No one has found a numeral in a brain or a number
intrinsic to a planet.

**P2 (symbols are not Platonic).** Symbols are conventional,
interpreter-dependent, and multiply realizable — the same number is
written 7, seven, VII, 111, 七. None of that is true of a Platonic
entity.

**P3 (no number is intrinsic).** The same collection is 3 cats, 12
legs, 6 eyes, and 10^26 atoms. Which number is "the" intrinsic one
depends on what you count — that is your choice, not the object's
constitution.

**P4 (no number in the brain).** Open a skull and you find neurons, not
numerals. Brain states are firing patterns associated with symbols;
the symbol does the mathematical work.

**P5 (counting is memory).** Hearing "three" reminds you of triples the
way "dog" reminds you of chihuahuas and great danes. The relation is
memory and association, not reference to an abstract object.

## Two standard objections

**"Unnecessary is not nonexistent."**
Correct. The reply: existence claims with no evidence and no
explanatory role are exactly what parsimony tells us to drop.

**"Why does math predict eclipses?"**
Counting practices are calibrated against the world — they survive by
tracking it. Correctness is stability under shared procedure, not
correspondence to an object.

## Related positions

- Formalism (Hilbert): mathematics is symbol manipulation.
- Nominalism (Goodman; early Quine): no abstract objects.
- Inferentialism / use-theory (Wittgenstein, Sellars): meaning is role
  in practice.
- Deflationism: "numbers exist" is not a deep metaphysical claim.

This argument is closest to a formalist–nominalist hybrid with a
use-theory of mathematical content.

## Running the proof

1. Go to https://live.lean-lang.org/
2. Paste the contents of `proof.lean`.
3. The right panel should show no errors.

## License

MIT
