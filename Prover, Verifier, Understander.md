# Prover, Verifier, Understander

*Verifying a proof is not understanding it. AI provers and machine verifiers now settle truth without transferring insight, so we add a third role, the understander, and define understanding as insight a simulator cannot fake. **Working draft.***

## Motivation

AI systems are now producing proofs, or claimed proofs, of major results: the Riemann hypothesis, and, by various reports, results bearing on ETH and on VP vs VNP (sources to be added). Humans are left asking what it all means. In at least one case, the human credited with the proof has said he does not fully understand it himself. That raises a philosophical question: does a result count as "proved" in the human sense if no human understands the proof?

The situation looks a lot like an interactive proof. The AI plays the prover and humans (plus proof assistants such as Lean) play the verifier. But humans want more than verification. We want to *understand*. This note sets out a third role, the **understander**.

## Background: interactive proofs

- **Prover P:** -effectively- computationally unbounded.
- **Verifier V:** efficient (randomised, polynomial time) and outputs accept or reject.
- **Completeness:** true statements are accepted with high probability.
- **Soundness:** false statements are rejected with high probability, whatever a cheating prover does.
- **IP = PSPACE:** a weak verifier can be convinced of very hard truths through interaction.

The mapping: the AI is P, and Lean is an extremely reliable V.

### The zero-knowledge observation

In a zero-knowledge proof, the verifier ends up convinced but learns nothing beyond the truth of the statement: an efficient simulator could have produced the transcript. A machine-checked proof that nobody understands is, in practice, *accidentally zero-knowledge*. Validity transfers, but insight does not.

The nearest existing notion is the **proof of knowledge**, which comes with a knowledge extractor. In our setting the roles flip, and the human wants to *be* the extractor.

## The understander: a first formal pass

There are three parties:

- **P:** an unbounded prover.
- **V:** an efficient verifier that outputs accept or reject.
- **U:** an efficient understander. U sees the transcript. Afterwards U is tested, *without access to P*, on a distribution **D** of neighbouring problems: variants of the theorem, generalisations, and questions like "why does this fail when you drop a hypothesis".

**Insight gain** is the improvement in U's performance on D with the transcript, compared with U given only a simulated transcript, meaning just the bare fact that the theorem holds. That baseline subtracts out the value of knowing the theorem is true (it can be used as a lemma), so a zero-knowledge proof gets exactly zero insight gain, not roughly zero.

Operationally, understanding means that after the interaction you can solve nearby problems without the prover.

### Understanding as a pluggable module

The definition of understanding is a modular part of the framework. Each choice gives a different *understanding framework*, much as IP, MIP, PCPs and zero-knowledge are different proof frameworks over the same prover/verifier skeleton.

Candidate definitions:

1. **Fixed-distribution (baseline).** U is tested on a distribution D of neighbouring problems fixed in advance. It is simple, but it is sensitive to the choice of D.
2. **Robust.** U must show insight gain on every D in some class of distributions, which makes it harder to game with one lucky D.
3. **Adversarial examiner.** A challenger picks the hardest neighbouring questions adaptively, like an oral exam.
4. **Teachability (favoured).** After the interaction, U compresses what it learned into a short explanation E. U understands if E gives a *fresh* understander U′, who never sees P or the transcript, most of the insight gain. This rules out memorising the transcript, and it captures the human sense that you understand something when you can explain it.

Open parameters for teachability: how short E must be, relative to the proof and to the statement, and how much of the gain must transfer.

**Length is measured relative to the proof, not the statement.** Measuring it against the statement would collapse into a classification of problems by their complexity. Measured against the proof, |E| ≪ |π|.

**A Kolmogorov reading.** Because U′ is efficient, the right measure is resource-bounded (time-bounded) Kolmogorov complexity. The closest existing notion is Koppel's *sophistication*, from the Kolmogorov structure function. It splits a string into a model part (structure) and a noise part (incidental data given the model). Applied to a proof π, the explanation E is the model and the rest is case analysis and bookkeeping.

Slogan: **understanding is the structured part of the proof.** This predicts that a huge machine-checked proof can have low sophistication, being mostly noise with little model, which is exactly the incomprehensible case.

### Taxonomy

| Kind of argument | Soundness | Insight gain (vs simulator) | Sophistication of proof | Teachable? |
| --- | --- | --- | --- | --- |
| Zero-knowledge proof | Yes | Exactly zero, by definition | Irrelevant: a simulatable transcript has no model part to extract | No |
| Huge machine-checked case analysis | Yes | Low | Low: mostly noise | No |
| Bare witness or counterexample | Yes | Low to moderate | Varies with how structured the witness is | Sometimes |
| Good human proof | Yes | High | High: a clear model part | Yes |
| Heuristic explanation, no proof | No | Can be high | Not a proof | Yes, but unsound |

The link to the simulation paradigm: **understanding is exactly what a simulator cannot fake.**

### Open question: separation

Are there theorems that have short verifiable proofs where *every* short proof has small insight gain? That would turn "true but incomprehensible" into a theorem in its own right.

**Sharpened, in sophistication terms (conjecture).** There are true statements with short verifiable proofs such that every short proof has low sophistication. Each proof is almost entirely noise, so no short explanation transfers meaningful insight gain to a fresh understander.

**Candidates.** The four colour theorem, the Kepler conjecture, and the Boolean Pythagorean triples problem (a SAT certificate of about 200 TB). For each, the known proofs appear to be essentially irreducible case analysis.

**Barrier remark.** Proving that a statement has *no* understandable proof looks like a Chaitin-style barrier: a formal system cannot prove that specific strings have complexity above a fixed bound. Incomprehensibility may therefore only be provable conditionally, or relative to an oracle.

## Known weaknesses and future work

- **Choice of D.** D does a lot of the work. Choose it badly and you measure "memorised the trick" rather than understanding. Formal models never capture reality exactly; compare the random oracle model, which is false of real hash functions yet still useful for ruling out bad designs. For a first attempt the definition is good enough, because it already separates the zero-knowledge case. Refining D is left as future work.

## Examples

**The motivating case: the Riemann hypothesis.** Levent Alpöge has said he believes that, working with Claude, he found a proof of RH. He has also said he does not fully understand the proof himself. In this framework that is a high-soundness transcript, pending independent checking, whose insight gain is unknown, possibly even to its co-author. The open question is whether the proof has a short teachable explanation E, a model part, or whether it is mostly noise. It is the cleanest real-world test of the separation question.

1. **Erdős unit distance counterexample: the bare-witness case.** An AI found a counterexample to Erdős's 1946 conjecture. This is an NP-style witness, so verification is trivial: check the distances. Soundness is complete, but insight gain against the simulator may be small, because knowing *that* a counterexample exists is most of what the transcript conveys. The understander's job is to find the model part: is the construction an instance of a family, and does it generalise? If it does, the witness has high sophistication and is teachable. If it is a one-off found by search, it is mostly noise.
2. **Fermat's Last Theorem in Lean: understanding first, verification last.** Claude produced the first fully machine-checked proof, reportedly the longest formal proof yet. This reverses the RH situation. Human understanding already existed thanks to Wiles, so the explanation E existed before the formal transcript. The Lean proof adds soundness at a new level of certainty but almost no insight gain over Wiles. It shows that the verifier and understander roles can be filled at different times, by different artefacts.
3. **Quasi-Riemann bounds: a multi-round interaction.** A Lean-verified proof bounded the nontrivial zeros between 1/8 and 7/8, and an improved version followed about a week later. This looks like the prover tightening its claim over rounds. Each round is separately verified, and the understander can watch *which* ideas carry the improvement. The sequence of transcripts may have more insight gain than any one of them, since the differences between rounds isolate the model part.
