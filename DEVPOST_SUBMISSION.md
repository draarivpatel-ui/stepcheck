# StepCheck Devpost submission

## Tagline

A local exact-arithmetic proof checker that makes beginning algebra derivations inspectable one checked step at a time.

## Live demo

[Open the live demo](https://aariv.xyz/stepcheck/)

## What judges should notice

- Fifteen curated challenges guide a learner from two-step equations through roots, absolute value, factoring, and a careful quadratic-formula derivation.
- Every accepted move names the rule that licenses it; rejected moves receive a precise explanation or deterministic diagnostic counterexample.
- The engine uses exact rational arithmetic and bounded symbolic polynomials rather than floating-point guesses.
- The application is a zero-dependency static page: no account, API, analytics, external library, or server-side computation is required.
- The Rule Book is self-checking on page load, so the documentation is executable evidence rather than static prose.

## 60-second judge demo script

1. **0 to 8 seconds:** Open the live demo. Point to the challenge rail and the progress line reading `0 of 15 complete`, then click `A two step equation`.
2. **8 to 16 seconds:** The panel shows `Given: 2x + 3 = 11` and `Prove: x = 4`. Click `Hint` once to show the documented guidance, then click it again to close it.
3. **16 to 30 seconds:** Type `2x = 8` in `Your step` and click `Add step`. The feedback starts with `Holds by`, and the ladder entry receives a rule citation.
4. **30 to 40 seconds:** Type `x = 4` and click `Add step`. `Proof complete.` appears, the detail says the ladder reaches the target in 2 checked steps, and the rail progress changes to `1`.
5. **40 to 48 seconds:** Click `Undo` to show that a step can be withdrawn, then click `Reset` to return to the given equation while staying in the same challenge.
6. **48 to 60 seconds:** Scroll to `Rule Book` and open any rule card. Point out the worked example and the line beginning `Engine check: accepted`, then close by noting that all computation stays in browser memory.

## Evidence and limits

The repository documents an offline suite of 142 tests, including seeded exact linear cases, all challenge paths, all fourteen rule-book entries, parser limits, retained domains, and renderer escaping. Those are bounded software checks, not evidence of classroom outcomes or a complete computer algebra system. The README lists the grammar, symbolic, numeric, and resource limits plainly.

## AI assistance disclosure

This is AI-assisted software. AI tools assisted with drafting, implementation, and review. Aariv Patel directed the design, checked the outputs, and remains responsible for the repository. Automated checks do not establish human authorship, classroom outcomes, contest eligibility, deployment or rewards. The project predates any newly selected build window and must be disclosed as pre-existing where required.
