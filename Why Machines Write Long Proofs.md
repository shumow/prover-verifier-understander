# Why Machines Write Long Proofs

*Second piece in the theory-metaphors series. Claim: complexity theory suggests that automated proof generation should produce a huge search output first and compression passes afterwards, because long proofs are computationally easy to find and short ones are hard. That raises the question of whether understanding is compression. The answer is: not exactly. Understanding is compression into reusable parts. Working draft.*

## Opening: Gödel's question

On 20 March 1956 Kurt Gödel wrote to John von Neumann with a question. How many steps does a machine need to decide whether a formula has a proof of length n? Gödel thought it quite possible the answer grows only linearly or quadratically. If so, he wrote, it would mean that "in spite of the undecidability of the Entscheidungsproblem, the mental work of a mathematician concerning Yes-or-No questions could be completely replaced by a machine." Von Neumann was dying of cancer and never replied.

This was P vs NP, about fifteen years before Cook and Levin. Seventy years later, machines do find proofs, but not the way Gödel imagined. They find correct proofs that run to millions of lines. This piece asks why.

## The setting: proofs as witnesses

- **Truth alone** is coNP-flavoured. For propositional logic the true sentences are the tautologies, which are coNP-complete. Falsehood has a short witness, a falsifying assignment, while truth has no obvious one.
- **Truth with a short proof** is NP. The language of pairs (φ, 1ⁿ) such that φ has a proof of at most n lines has the proof itself as a witness. This is Gödel's version, and for first-order logic it is NP-complete.
- Whether every truth has a short proof, meaning the two collapse, is NP vs coNP. We do not try to settle that here.

## The claim

It is computationally much easier to produce *some* proof than a *short* one. A system that searches hard, such as a frontier model pushed until something checks in Lean, will therefore tend to output very long proofs. Huge machine proofs are what the theory predicts, not an accident of current tools.

## Headline example: the Riemann hypothesis proof

The RH proof shrank by more than 200 times in five days, and that is the claim in miniature.

- **20 November 2026.** Levent Alpöge, working with an unreleased research version of Claude, released a Lean proof of RH (and GRH for Dirichlet L-functions) of about 17.4 million lines in roughly 175,000 files. The Lean and Mathlib communities stated they had full confidence it is correct ([Lean community blog](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)).
- **25 November 2026.** Luke Sernau and colleagues at Anthropic posted a rewrite proving the same results, RH and GRH for Dirichlet L-functions, in about 76,000 lines (compact edition) or 300,000 lines (readable edition) ([Rubinstein's summary](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)).
- Alpöge has said he expects the argument to be massively simplified further.

Search produced the monster first and compression came afterwards, as the theory predicts. The open question is whether the compact or readable edition has a larger model part, in the sense of sophistication, or whether it is the same noise packed more tightly. Comparing the lemmas the rewrite introduced with those in the original would be a direct test of the conjecture below.

## Evidence 1: automatability

A proof system is *automatable* if a proof can be found in time polynomial in the size of the shortest proof.

- Resolution is not automatable unless P = NP (Atserias and Müller, 2019). In fact it is NP-hard to tell apart formulas with polynomial-length refutations from those with no subexponential-length ones.
- Even approximating minimum proof length is NP-hard, and this holds for almost all natural proof systems, including resolution, Frege and extended Frege (Alekhnovich, Buss, Moran and Pitassi, 2001).

So any efficient search must, on some inputs, return proofs far longer than the best available. The long proofs come from search, not from the theorems themselves.

## Evidence 2: cut elimination

In proof theory a *cut* is, roughly, a lemma: an intermediate statement proved once and reused. Removing cuts can make a proof non-elementarily longer, a tower of exponentials (Statman, Orevkov, 1979).

Read the other way round, short proofs are short because they use good intermediate concepts. Finding a short proof means inventing the right lemmas, and that is very close to what we mean by understanding.

## What complexity theory suggests we should expect

Complexity theory suggests a natural shape for machine-assisted mathematics:

1. **Search** finds a correct proof cheaply, and it is long.
2. **Compression** passes shrink it, sometimes dramatically, as with the 200-fold RH rewrite.

This is an observation, not a forecast: the RH case is one instance that fits the shape. Nor is it a claim about who does each step. Both steps can be automated, and in the RH case both were done with Claude.

## Is understanding compression?

The tempting thesis is that understanding *is* compression: the short proof is the understood proof. That is not exactly right.

A zip file is compressed, and nobody understands it. Plain Kolmogorov-style compression lets a proof get shorter by any trick at all, including tricks that carry no meaning.

The better statement is that **understanding is compression into reusable parts**. The parts are lemmas, or cuts, that carry over to neighbouring problems. This matches "Prover, Verifier, Understander": what matters is not total length but the *model part* of the proof (its sophistication), and whether a fresh understander can pick up that model part and use it elsewhere (teachability).

**Refined conjecture.** Compression that introduces reusable lemmas correlates with understanding. Compression that only packs the same case analysis more tightly does not.

The RH rewrite is a direct test. Do the 76,000 lines introduce new lemmas that transfer to other problems, or are they the same 17.4 million lines packed more densely?

## Caveats

- Short is not the same as understandable. A clever short proof can be opaque, and a long one can be very clear. The conjecture is about correlation, not identity.
- The hardness results are worst-case and for specific proof systems. Real theorems in Lean may behave differently.
- Lean line counts are only a rough measure of proof length. They depend on formatting, tactic style and automation: a single tactic call can hide a large search, and generated code can be verbose. The 200-fold figure for the RH rewrite should be read as an order of magnitude, not a precise compression ratio.

## References

- K. Gödel, letter to J. von Neumann, Princeton, 20 March 1956. English translation: [The Gödel Letter](https://rjlipton.com/the-gdel-letter/) (also reproduced by Sipser, 1992, and Hartmanis, 1989).
- A. Atserias and M. Müller, [Automating Resolution is NP-Hard](https://dl.acm.org/doi/10.1145/3409472), FOCS 2019; Journal of the ACM. Preprint: [arXiv:1904.02991](https://arxiv.org/abs/1904.02991).
- M. Alekhnovich, S. Buss, S. Moran and T. Pitassi, [Minimum propositional proof length is NP-hard to linearly approximate](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/kproveApprox/jslnearfinal.pdf), Journal of Symbolic Logic 66 (2001), 171–191. Extended abstract in MFCS 1998.
- R. Statman, Lower bounds on Herbrand's theorem, Proceedings of the AMS 75 (1979).
- V. P. Orevkov, [Lower bounds for increasing complexity of derivations after cut elimination](https://link.springer.com/article/10.1007/BF01629444), Zapiski LOMI 88 (1979); English translation in Journal of Soviet Mathematics 20 (1982), 2337–2350. Statman and Orevkov proved the nonelementary bound independently.
