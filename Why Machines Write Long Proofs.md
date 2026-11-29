# Why Machines Write Long Proofs

*Second piece in the theory-metaphors series. Claim: a powerful prover, whether a brilliant human or a frontier model, tends to find a long proof first and shorter ones afterwards, because there is a trade-off between how quickly a proof is found and how short it is. Complexity theory gives reasons to expect that trade-off. That raises the question of whether understanding is compression. The answer is: not exactly. Understanding is compression into reusable parts. Working draft.*

## Opening: Gödel's question

On 20 March 1956 Kurt Gödel wrote to John von Neumann with a question. How many steps does a machine need to decide whether a formula has a proof of length n? Gödel thought it quite possible the answer grows only linearly or quadratically. If so, he wrote, it would mean that "in spite of the undecidability of the Entscheidungsproblem, the mental work of a mathematician concerning Yes-or-No questions could be completely replaced by a machine." Von Neumann was dying of cancer and never replied.

This was P vs NP, about fifteen years before Cook and Levin. Seventy years later, machines do find proofs, but not the way Gödel imagined. They find correct proofs that run to millions of lines. This piece asks why.

## The setting: proofs as witnesses

Two logics appear in this piece, and each statement below says which one it is about. *Propositional* logic has only true-or-false variables. *First-order* logic adds quantifiers, and is the logic Gödel asked about.

- **Truth alone** is coNP-flavoured. In propositional logic the true sentences are the tautologies, which are coNP-complete. Falsehood has a short witness, a falsifying assignment, while truth has no obvious one.
- **Truth with a short proof** is NP. The language of pairs (φ, 1ⁿ) such that φ has a proof of at most n symbols has the proof itself as a witness. This is Gödel's version. He asked it about first-order logic, where it is NP-complete. Length has to be counted in symbols, as Gödel did: counted in lines, the first-order problem is undecidable (Buss, 1991).
- Whether every propositional truth has a short proof, meaning the two collapse, is NP vs coNP. We do not try to settle that here. First-order logic has no such question. Its truths are undecidable, so no computable bound on proof length exists.

## The claim

There is a trade-off between how quickly a proof is found and how short it is. Producing *some* proof can be mechanical. Producing a *short* one takes invention. A prover that searches hard and stops at the first proof that checks, such as a frontier model pushed until something compiles in Lean, will therefore tend to stop at a long one.

This is not special to machines. A brilliant human working at the limit of what they can do is in the same position: the first proof is usually long, and shorter ones come later. The prime number theorem was proved in 1896, and the four-page proof many people now learn is Newman's, from 1980. Huge first proofs are what we should expect from any powerful prover, not an accident of current tools.

## Headline example: the Riemann hypothesis proof

The RH proof shrank by more than 200 times in five days, and that is the claim in miniature.

- **20 November 2026.** Levent Alpöge, working with an unreleased research version of Claude, released a Lean proof of RH (and GRH for Dirichlet L-functions) of about 17.4 million lines in roughly 175,000 files. The Lean and Mathlib communities stated they had full confidence it is correct ([Lean community blog](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)).
- **25 November 2026.** Luke Sernau and colleagues at Anthropic posted a rewrite proving the same results, RH and GRH for Dirichlet L-functions, in about 76,000 lines (compact edition) or 300,000 lines (readable edition) ([Rubinstein's summary](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)).
- Alpöge has said he expects the argument to be massively simplified further.

Search produced the monster first and compression came afterwards, which is the shape the trade-off leads us to expect.

The two editions of the rewrite already separate length from understanding. The compact edition is written for brevity. The readable edition is about four times longer, and it is the one that comes with a reading order and a glossary. Within the rewrite, then, the shorter proof is the harder one to read.

The open question is what the compression removed. Did the rewrite only strip out repetition, or did it also find better lemmas? The section on understanding below makes that question precise.

## Evidence 1: the trade-off between search time and proof length

A proof system is *automatable* if a proof can be found in time polynomial in the size of the shortest proof. The results in this section are about propositional proof systems.

- Even approximating minimum proof length is NP-hard, and this holds for almost all natural proof systems, including resolution, Frege and extended Frege (Alekhnovich, Buss, Moran and Pitassi, 2001). So unless P = NP, no efficient search returns proofs close to the shortest.
- Resolution is not automatable unless P = NP (Atserias and Müller, 2019). In fact it is NP-hard to tell apart formulas with polynomial-length refutations from those with no subexponential-length ones.

These results give a trade-off, not a rule that the output must be long. A search with unlimited time can try every candidate in order of length and return the shortest proof. It is just exponentially slow. A search that has to finish quickly must, on some inputs, settle for a proof far longer than the best available.

The other half of the trade-off is that long proofs can be easy to find. A truth table is a proof of a propositional tautology. It is exponentially long, and writing it down takes no search at all. More generally, a proof that uses no lemmas is built only from pieces of the statement being proved, so the search never has to invent anything. Such proofs are mechanical to look for and, as the next section shows, they can be enormous.

So the length comes from the search, not from the theorem.

## Evidence 2: cut elimination

In proof theory a *cut* is, roughly, a lemma: an intermediate statement proved once and reused. A proof with no cuts is *cut-free*. Removing cuts makes a proof longer. In propositional logic the blow-up can be exponential. In first-order logic it can be non-elementary, a tower of exponentials (Statman, Orevkov, 1979).

Read the other way round, short proofs are short because they use good intermediate concepts. A cut-free proof uses only pieces of the statement it proves (the subformula property). A lemma can be any statement at all, so somebody has to think of it. This is the link to Evidence 1: the proofs that are mechanical to find are the long ones, and shortening them takes invention.

A frontier model is not a cut-free prover. It states lemmas of its own. The point carries over in a weaker form: the lemmas that would shorten a proof most are the hardest to find, so the first proof that checks is built from whichever lemmas turned up first.

Finding a short proof means inventing the right lemmas, and that is very close to what we mean by understanding.

## What the trade-off leads us to expect

The trade-off suggests a natural shape for the work of any powerful prover, human or machine:

1. **Search** finds a correct proof, and it is long.
2. **Compression** passes shrink it, sometimes dramatically, as with the 200-fold RH rewrite.

This is a way of reading what is going on, not a scientific prediction. The RH case is one instance that fits the shape, and the history of human mathematics has many more. Nor is it a claim about who does each step. Both steps can be automated, and in the RH case both were done with Claude.

## Is understanding compression?

The tempting thesis is that understanding *is* compression: the short proof is the understood proof. That is not exactly right.

Zip a proof and it gets shorter, but nobody understands it any better. Zip removes repetition and adds no ideas. None of its output means anything on its own or carries over to another problem.

The extreme case makes the same point. With no limit on time, any proof compresses to its statement plus the instruction "run the search again". That is the simulator from "Prover, Verifier, Understander": the most compression possible, and no insight at all.

### Three parts of a proof

"Prover, Verifier, Understander" split a proof into a model part and noise. The RH rewrite shows that this split needs a third part. Noise cannot be compressed, by definition, yet the proof shrank about 200-fold. Most of the original was therefore neither model nor noise. A proof has three parts:

- **Model.** The reusable ideas: lemmas that carry over to neighbouring problems.
- **Redundancy.** Repetition that a compression pass can remove without any new idea, such as duplicated lemmas, verbose generated code and steps proved again in place.
- **Irreducible residue.** Case analysis and bookkeeping that no pass can shrink. This is what the first piece called noise.

Zip removes redundancy and leaves the other two parts alone. Understanding is about the model part.

### Compression into reusable parts

The better statement is that **understanding is compression into reusable parts**. The parts are lemmas, or cuts, that carry over to neighbouring problems. One way to make "reusable" precise: a part is reusable if it shortens the proofs of neighbouring theorems, not just this one. This matches "Prover, Verifier, Understander": what matters is not total length but the *model part* of the proof (its sophistication), and whether a fresh understander can pick up that model part and use it elsewhere (teachability).

**Refined conjecture.** Compression that enlarges the model part, by introducing reusable lemmas, correlates with understanding. Compression that only removes redundancy does not.

The RH rewrite is a direct test. Did the rewrite remove redundancy from the 17.4 million lines, or do the 76,000 lines also contain new lemmas that transfer to other problems? Line counts cannot answer that. Better measures are how many of the compact edition's lemmas are new, how often each is reused, and whether the time Lean takes to check the proof fell along with the line count.

## Caveats

- Short is not the same as understandable. A clever short proof can be opaque, and a long one can be very clear. The two editions of the RH rewrite are an example. The conjecture is about correlation, not identity.
- The hardness results are worst-case, and they are for propositional proof systems far weaker than Lean. For resolution they rest only on P ≠ NP. For the stronger systems, Frege and extended Frege, non-automatability is known only under cryptographic assumptions (Krajíček and Pudlák, 1998; Bonet, Pitassi and Raz, 2000). We know of no result of this kind for a system as strong as Lean, and worst-case hardness says nothing about the particular theorems mathematicians care about. The trade-off is offered as a guide to what is going on, not as a theorem about Lean.
- Lean line counts are only a rough measure of proof length. They depend on formatting, tactic style and automation: a single tactic call can hide a large search, and generated code can be verbose. The 200-fold figure for the RH rewrite should be read as an order of magnitude, not a precise compression ratio.

## References

- K. Gödel, letter to J. von Neumann, Princeton, 20 March 1956. English translation: [The Gödel Letter](https://rjlipton.com/the-gdel-letter/) (also reproduced by Sipser, 1992, and Hartmanis, 1989).
- A. Atserias and M. Müller, [Automating Resolution is NP-Hard](https://dl.acm.org/doi/10.1145/3409472), FOCS 2019; Journal of the ACM. Preprint: [arXiv:1904.02991](https://arxiv.org/abs/1904.02991).
- M. Alekhnovich, S. Buss, S. Moran and T. Pitassi, [Minimum propositional proof length is NP-hard to linearly approximate](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/kproveApprox/jslnearfinal.pdf), Journal of Symbolic Logic 66 (2001), 171–191. Extended abstract in MFCS 1998.
- S. Buss, [The undecidability of k-provability](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/kprove/index.html), Annals of Pure and Applied Logic 53 (1991), 75–102.
- J. Krajíček and P. Pudlák, Some consequences of cryptographical conjectures for S¹₂ and EF, Information and Computation 140 (1998), 82–94.
- M. L. Bonet, T. Pitassi and R. Raz, [On interpolation and automatization for Frege systems](https://epubs.siam.org/doi/10.1137/S0097539798353230), SIAM Journal on Computing 29 (2000), 1939–1967.
- D. J. Newman, Simple analytic proof of the prime number theorem, American Mathematical Monthly 87 (1980), 693–696.
- R. Statman, Lower bounds on Herbrand's theorem, Proceedings of the AMS 75 (1979).
- V. P. Orevkov, [Lower bounds for increasing complexity of derivations after cut elimination](https://link.springer.com/article/10.1007/BF01629444), Zapiski LOMI 88 (1979); English translation in Journal of Soviet Mathematics 20 (1982), 2337–2350. Statman and Orevkov proved the nonelementary bound independently.
