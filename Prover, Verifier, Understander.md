# Prover, Verifier, Understander

*Verifying a proof is not understanding it. AI provers and machine verifiers now settle truth without transferring insight, so we add a third role, the understander, and define understanding as insight a simulator cannot fake. **Working draft.***

## Motivation

AI systems are now producing proofs, or claimed proofs, of major results: the Riemann hypothesis [S1–S5], a zero-free half-plane for the zeta function [S9–S11], Valiant's conjecture VP ≠ VNP [S12, S13], and claimed refutations of the exponential time hypothesis [S12, S13]. Humans are left asking what it all means. In at least one case, the human credited with the proof has said he does not yet fully understand it himself [S2, S3]. That raises a philosophical question: does a result count as "proved" in the human sense if no human understands the proof?

The question is older than AI. Tymoczko (1979) asked it of the four colour theorem, Thurston (1994) argued that the product of mathematics is human understanding and not a list of true statements, and Rav (1999) imagined an oracle that answers every yes/no question and concluded it would end mathematics, because proofs carry the methods. What is new is that the oracle now exists in rough form and its output is machine-checked.

The situation looks a lot like an interactive proof. The AI plays the prover and humans (plus proof assistants such as Lean) play the verifier. But humans want more than verification. We want to *understand*. This note sets out a third role, the **understander**.

## Background: interactive proofs

- **Prover P:** computationally unbounded. For the mapping below, read this as "effectively unbounded relative to the verifier".
- **Verifier V:** efficient (randomised, polynomial time) and outputs accept or reject.
- **Completeness:** true statements are accepted with high probability.
- **Soundness:** false statements are rejected with high probability, whatever a cheating prover does.
- **IP = PSPACE** (Shamir 1992): a weak verifier can be convinced of very hard truths through interaction.

The mapping: the AI is P, and Lean is an extremely reliable V.

Two cautions about the mapping.

**The real transcripts are not interactive.** A Lean proof is a single message checked deterministically, so the system in use is NP-style: a certificate and a checker. The interactive-proof frame is kept for two reasons. It supplies the simulation paradigm, which is what the definition of insight below is built on. And interaction returns in a different place: between the understander and the prover (see "Letting U ask questions").

**Soundness is a property of the system, not of a transcript.** A transcript is *accepted* or not. Where this note says a proof is "verified", it means V accepted it and V's soundness is trusted.

### What V does not check

V certifies that a formal statement follows from the axioms. It does not certify that the formal statement is the theorem people care about. The repository for the Claude-authored VP ≠ VNP proof reportedly says so directly: "Lean checks the proofs, but no machine checks that this file says what is claimed" [S12]. Reading a formal statement and confirming that it means what was intended is an act of understanding. So a small amount of understanding already sits inside the trusted base of verification, and the verifier and understander roles are not fully separable.

### The zero-knowledge observation

In a zero-knowledge proof, the verifier ends up convinced but learns nothing beyond the truth of the statement: an efficient simulator could have produced the transcript. A machine-checked proof that nobody understands looks similar from outside. Validity transfers, but insight does not.

The analogy needs care. Formally, a Lean proof is the *opposite* of zero-knowledge. It is the witness itself, no efficient simulator can produce it, and whoever holds it can do something new, namely exhibit the proof. What the incomprehensible proof shares with zero-knowledge is narrower: it is knowledge that is useless for a class of further tasks. The notion needed is therefore **zero-knowledge relative to a task distribution D and a class of bounded observers**. This is a relaxation. Zero-knowledge implies it, and the converse fails.

The graded precedent is **knowledge complexity** (Goldwasser, Micali and Rackoff 1989; Goldreich and Petrank 1999), which measures how much a transcript conveys instead of asking only whether it conveys anything.

The nearest notion on the prover's side is the **proof of knowledge**, which comes with a knowledge extractor. The extractor recovers the witness. Here U is handed the witness and wants something the witness does not obviously contain. The human wants to be an extractor, but for the explanation and not for the proof.

## The understander: a first formal pass

There are three parties:

- **P:** an unbounded prover.
- **V:** an efficient verifier that outputs accept or reject.
- **U:** an understander with an explicit resource budget. U sees the statement x and the transcript τ. Afterwards U is tested, *without access to P or to τ*, on a distribution **D** of neighbouring problems: variants of the theorem, generalisations, and questions like "why does this fail when you drop a hypothesis".

Three details make the test well defined.

- **Scoring is done by V.** U must output answers that V accepts, for example formal proofs or refutations of the neighbouring statements. This keeps the test efficient and objective.
- **D is hidden from P.** Otherwise P can append the answers to the transcript, and the test measures leakage.
- **U carries only what fits in its budget.** U keeps a state of bounded size from the interaction. It does not keep τ. For a proof of seventeen million lines, a human-scale U cannot even read τ, so its budget may be far below |τ|.

**Insight gain** is the difference between two success probabilities on D:

> Gain(τ; U, D) = Pr[U passes D after seeing (x, τ)] − Pr[U passes D after seeing (x, "x is true")]

The baseline subtracts out the value of knowing the theorem is true, since it can be used as a lemma. For a zero-knowledge protocol the baseline is the same thing as giving U a simulated transcript, because U can run the simulator itself, provided its budget covers the simulator's running time. This gives:

- **Perfect zero-knowledge:** insight gain exactly zero. U only observes, so honest-verifier zero-knowledge is enough.
- **Statistical zero-knowledge:** insight gain negligible.
- **Computational zero-knowledge:** insight gain negligible, provided the test is efficiently scorable. Scoring by V guarantees this.

Operationally, understanding means that after the interaction you can solve nearby problems without the prover.

### Relative to whom

Insight gain is a function of the triple (τ, U, D). It is not a property of the proof alone. A graduate student, a specialist and a machine will get different gains from the same transcript. So every claim should name a class 𝒰 of understanders: "τ is understandable by 𝒰 on D" means some U in 𝒰 achieves large gain.

This forces a choice the motivating question cannot avoid: may U be an AI? **Tentative position:** the framework is agnostic, and "humanly understood" and "machine-understood" are two instantiations of it. The motivating question is about the first. A machine understander that passes the test shows that the insight exists at the machine's budget. It does not put the insight in any human head. Teachability (below) is what links the two: a machine understander is useful to humans exactly when the explanation it writes fits a human budget. *(This position is a placeholder and should be argued or replaced.)*

### Completeness and soundness for U

V has completeness and soundness conditions. U needs analogues, and they depend on whether P is cooperative.

- **Understanding-completeness.** If an explanation with gain γ exists at U's budget, an honest prover acting as a teacher can produce a transcript from which U achieves gain close to γ.
- **Understanding-soundness.** No prover can make U pass as understanding when it does not. The test is behavioural, scored by V, taken without P, on a D hidden from P. This guards against leakage (answers embedded in τ) and against illusion (a persuasive transcript that transfers nothing).

Two consequences. First, gain does not require truth: an unsound heuristic can have high gain (see the taxonomy). Truth is V's job. Second, V's soundness gives U no protection against obfuscation. A prover can make a correct proof arbitrarily hard to understand and still pass V. Whether understanding can be made robust to an uncooperative prover is open.

### Letting U ask questions

In the pass above U is passive. A more faithful model lets U query P before the test, as a student questions a teacher. Understanding then becomes interactive learning, and the relevant theory is learning with queries (Angluin 1988) alongside interactive proofs. This is where IP-style interaction belongs in the framework. It is left for future work.

### Understanding as a pluggable module

The definition of understanding is a modular part of the framework. Each choice gives a different *understanding framework*, much as IP, MIP, PCPs and zero-knowledge are different proof frameworks over the same prover/verifier skeleton.

Candidate definitions:

1. **Fixed-distribution (baseline).** U is tested on a distribution D of neighbouring problems fixed in advance. It is simple, but it is sensitive to the choice of D.
2. **Robust.** U must show insight gain on every D in some class of distributions, which makes it harder to game with one lucky D.
3. **Adversarial examiner.** A challenger picks the hardest neighbouring questions adaptively, like an oral exam.
4. **Teachability (favoured).** After the interaction, U compresses what it learned into a short explanation E. U understands if E gives a *fresh* understander U′, who never sees P or the transcript, most of the insight gain. This rules out memorising the transcript, and it captures the human sense that you understand something when you can explain it.

### How short must E be? The insight profile

An earlier version of this note required |E| ≪ |π|, measuring the explanation against the proof. That fails in three ways.

- **Padding.** Adding junk to π makes any E short by comparison.
- **Short proofs.** A one-line proof that is all insight has E = π, and fails the test.
- **|π| is not stable.** The Lean proof of RH was reportedly about seventeen million lines on release and about seventy-six thousand in a rewrite days later [S1]. The length of a formal proof depends on the proof system, the library and the effort spent golfing it.

Measuring against the statement has its own problem: it turns into a classification of problems by complexity.

The fix is to stop normalising and keep the whole curve. Fix D and a class of understanders. For an explanation budget k and a time budget t for U′, define the **insight profile**:

> g_π(k, t) = the largest gain a fresh U′ with time budget t gets from an explanation E with |E| ≤ k, where E is computed efficiently from (x, π)

The profile is immune to padding, handles short proofs, and does not depend on |π|. It plays the role for understanding that Kolmogorov's structure function plays for data: a curve indexed by description budget, not a single number.

Requiring E to be *efficiently computed from π* is what makes the profile a property of the proof. Dropping that requirement gives a property of the statement:

> g_x(k, t) = the largest gain from any E with |E| ≤ k

The two differ, and the difference is useful. **An incomprehensible proof** has g_π near zero where g_x is large: insight exists, but cannot be extracted from this proof. **An incomprehensible theorem** has g_x near zero at every small k: there is nothing short to say. "Humanly understood" corresponds to large gain at small k *and* small t.

### A Kolmogorov reading: depth, not noise

An earlier version described the bulk of an incomprehensible proof as *noise*, with the explanation as the structured part. That is the wrong picture, for a concrete reason.

Take the Boolean Pythagorean triples certificate, about 200 TB (Heule, Kullmann and Marek 2016). It is the deterministic output of a short solver run on a short encoding. Its Kolmogorov complexity is tiny and it contains no randomness at all. More generally, the first valid proof of x in lexicographic order is computable from x, so its complexity is at most that of the statement plus a constant.

What such a proof has is **logical depth** (Bennett 1988): a short description, and a long computation to unfold it. Depth appears in the insight profile as dependence on t. The explanation "run this solver on this encoding" is short, and an understander with enough time can regenerate everything from it. An understander at human scale cannot, and for that understander nothing transfers.

So the bulk of a long proof comes in two kinds:

- **Shallow bulk:** bookkeeping that is cheap to regenerate from E. A formalisation of an already understood proof is mostly this.
- **Deep bulk:** content that is determined by a short description but costs a long computation to recover. A search certificate is mostly this.

Koppel's **sophistication** (Koppel 1987, 1988) is the nearest classical notion to "the structured part", and it is related to Kolmogorov's structure function (Vereshchagin and Vitányi 2004; Antunes and Fortnow 2009). It is not the right scalar here, for two reasons.

- **Unbounded sophistication collapses.** Because a proof is computable from its statement, the unbounded measure says almost nothing about proofs. Everything of interest is in the time-bounded setting, where the better-developed notion is computational depth (Antunes, Fortnow, van Melkebeek and Vinodchandran 2006).
- **It points the wrong way.** If E is the model part, sophistication is roughly |E|. Wanting E short and sophistication high is a contradiction. The quantity that matters is gain per bit of E at a given time budget, which is what the profile records.

Slogan, offered as a conjecture and not as a consequence: **understanding is the part of the proof that transfers**, a short E that makes neighbouring problems cheap. The incomprehensible case is a deep proof with no such shortcut.

One caution. Depth and sophistication are properties of π as a string. Insight gain is a property of what π lets a bounded U do on D. Nothing above proves the two are linked. A proof can be padded with deep or sophisticated material that is irrelevant to D. The Kolmogorov reading is an analogy that suggests where to look.

### Taxonomy

| Kind of argument | Verified by V? | Insight gain (vs baseline) | Where the bulk comes from | Teachable? |
| --- | --- | --- | --- | --- |
| Zero-knowledge proof | Yes | Zero (perfect ZK) or negligible | Not applicable: the transcript is simulatable | No |
| Search certificate, e.g. a huge SAT refutation | Yes | Low for a bounded U | Deep: short generating program, long computation | Only as "re-run the search" |
| Formalisation of an understood proof | Yes | High from E, about zero over the prior human proof | Shallow: bookkeeping around a known E | Yes, and E predates π |
| Bare finite witness or counterexample | Yes | Low to moderate | Varies with how structured the witness is | Sometimes |
| Good human proof | Yes once formalised; otherwise by referees | High | Mostly E | Yes |
| Heuristic explanation, no proof | No | Can be high | Not a proof | Yes, but unverified |

The link to the simulation paradigm: **understanding is exactly what a simulator cannot fake.**

### Open question: separation

Are there theorems that have short verifiable proofs where *every* short proof has small insight gain? That would turn "true but incomprehensible" into a theorem in its own right.

As first posed, the question is too cheap in both directions.

- **A cheap yes.** Let D be fresh random instances of a cryptographically hard problem, for example factoring new moduli. Under standard non-uniform hardness assumptions, no polynomial-size transcript helps on D, so every proof of anything has negligible gain. This is a separation, and it says nothing about understanding.
- **A cheap no.** For a single fixed theorem and a fixed finite D, a non-uniform U has the answers built in, with or without the transcript. Gain is zero by fiat, and "efficient" has no content for one instance.

A well-posed version needs three things.

- **Families.** Statements x_n and neighbourhoods D_n generated by a fixed efficient map, so that asymptotic resource bounds mean something. For a single theorem such as RH, the alternative is the explicit-reduction style Rogaway (2006) uses for a single fixed hash function, where a non-uniform adversary trivially exists but nobody knows it.
- **Non-triviality.** Gain on D_n must be achievable by *some* transcript. This excludes the cryptographic D.
- **A stated budget.** Explanation length k and time t, as in the profile.

**Conjecture (insight–length trade-off).** There are statement families with short verifiable proofs and non-trivial neighbourhoods such that every short proof has insight profile near zero at small k and t, while some much longer proof, or some explanation not efficiently extractable from any short proof, achieves large gain. In profile terms: g_π is near zero for every short π, and g_x is not.

The stronger form, an incomprehensible *theorem* with g_x near zero for a natural D, is the original question. It remains informal until "natural D" is defined.

**Candidates.** The Boolean Pythagorean triples problem is the strongest: no account of the result is known beyond the search. The four colour theorem and the Kepler conjecture are weaker candidates than they first appear. Their *strategies* are teachable (discharging and reducibility for four colours; Hales's programme for Kepler), and others have reproduced them from the explanation (Robertson, Sanders, Seymour and Thomas 1997; the Flyspeck project, Hales et al. 2017). What is unknown in each is whether the case check has a shortcut. They are deep in t, not empty in k.

**Barrier remark.** An earlier version invoked Chaitin's theorem: a formal system cannot prove that specific strings have complexity above a fixed bound. That barrier applies to unbounded Kolmogorov complexity. It does not apply to the time-bounded complexity used here, because "x has no description of length c that runs in time t" is a finite, decidable statement, and so provable, at a cost exponential in c.

The real obstacles are those of meta-complexity. Proving such bounds for families is tied to circuit lower bounds and runs into the natural proofs barrier (Razborov and Rudich 1997). Liu and Pass (2020) show that one-way functions exist if and only if time-bounded Kolmogorov complexity is hard on average, so if cryptography exists, certificates of incompressibility are expensive in general. And a claim that *no* efficient U′ gains from *any* short E is a lower bound against all efficient algorithms. Incomprehensibility would most plausibly be established the way cryptographic security is: by reduction from a hardness assumption.

## An empirical test

The definitions can be run today. Take V to be Lean and U to be a fixed model or a human cohort. For a theorem x with formal proof π, write a set D of formal neighbouring statements (drop a hypothesis, change a constant, generalise the setting) and keep it from whoever produced π. Measure the rate of V-accepted answers under four conditions:

1. the statement and the fact that it is true (baseline);
2. the full proof π;
3. an explanation E of length k, written by a U that saw π;
4. the same E given to a fresh U′.

Conditions 2 minus 1 is insight gain. Condition 3 across several k traces the profile. Condition 4 against 3 measures teachability.

Ready-made comparisons exist: the long and short Lean developments of RH together with any written guide, and the raw and human-digested versions of the unit distance disproof. The main threat to validity for a model U is contamination, since the proof or its explanation may be in the training data. D must be written fresh.

## Relation to prior work

- **Prover–verifier games in machine learning.** Anil et al. (2021) train a prover to give answers a weak verifier can check. Kirchner et al. (2024) train provers whose outputs are *legible* to weaker verifiers and to humans. Legibility there means checkability by a weak party. The understander asks for more: transfer to new problems after the prover has gone.
- **Knowledge complexity and proofs of knowledge.** Covered above. These quantify what a transcript conveys computationally. Insight gain is the same idea restricted to a task distribution.
- **Depth and sophistication.** Bennett, Koppel, Antunes and Fortnow, as above.
- **Philosophy of mathematical practice.** Tymoczko (1979) on surveyability, Thurston (1994) on understanding as the goal, Rav (1999) on proofs as carriers of method, and Kitcher (1981) on explanation as unification. Kitcher's account is close to teachability: an explanation is good when one short pattern covers many cases.

## Known weaknesses and future work

- **Choice of D.** D does a lot of the work. Choose it badly and you measure "memorised the trick" rather than understanding. Formal models never capture reality exactly; compare the random oracle model, which is false of real hash functions (Canetti, Goldreich and Halevi 2004) yet still useful for ruling out bad designs. For a first attempt the definition is good enough, because it already separates the zero-knowledge case. Refining D is left as future work.
- **Choice of U.** Gain is relative to a class of understanders, and the position on machine understanders above is a placeholder.
- **Single theorems.** Asymptotic definitions do not apply cleanly to one statement. The Rogaway-style treatment is sketched, not carried out.
- **No proved link to string measures.** The connection between insight gain and depth or sophistication is an analogy.
- **Uncooperative provers.** Understanding-soundness is stated informally, and nothing protects U from an obfuscating prover.
- **Passive U.** The interactive variant, where U queries P, is not developed.
- **Statement fidelity.** The understanding needed to confirm that a formal statement means what was intended is noted but not modelled.

## Examples

Factual details below are taken from the sources listed at the end. Most are press reports and have not been checked against the primary artefacts.

**The motivating case: the Riemann hypothesis.** On 20 November 2026 Levent Alpöge announced a proof of RH, extending to Dirichlet L-functions, found with Claude and released as a Lean development of about seventeen million lines [S1, S5]. Independent researchers report that it compiles [S4]. Alpöge has said publicly that the proof is not yet fully understood by its own author, and that the aim is to understand it, simplify it and write it up [S2, S3]. In this framework V has accepted, and the insight gain is unknown, possibly even to the co-author. A rewrite of about seventy-six thousand lines reportedly followed within days [S1], which shows how unstable |π| is as a yardstick. The open question is the shape of the insight profile: is there a short E that transfers at human scale, or is the proof deep with no shortcut? It is the cleanest real-world test of the separation question.

1. **Erdős unit distance: from transcript to explanation.** An OpenAI model disproved Erdős's 1946 conjecture that n points in the plane determine at most n^(1+o(1)) unit distances [S6]. The conjecture is asymptotic, so the disproof is not a finite witness that can be checked by measuring distances. It is an infinite family of configurations with at least n^(1+δ) unit distances, together with a proof of that count. External mathematicians checked it and published a human-written digest [S7], and the exponent was later made explicit. In this framework the digest is an E produced by understanders from the transcript, and the explicit exponent is a neighbouring problem solved without the prover. For contrast, a true bare witness is something like Lander and Parkin's 1966 counterexample to Euler's sum of powers conjecture, 27⁵ + 84⁵ + 110⁵ + 133⁵ = 144⁵. Verification is arithmetic, and the witness alone conveys almost nothing about why.
2. **Fermat's Last Theorem in Lean: understanding first, verification last.** Claude produced the first complete machine-checked proof, about thirteen million lines and the largest Lean proof so far [S8]. This reverses the RH situation. Human understanding already existed: the formalisation follows a simplified version of Wiles's proof due to Darmon, Diamond and Taylor, so the explanation E existed before the formal transcript. The Lean proof adds a new level of certainty but almost no insight gain over the existing literature. Its bulk is shallow. It shows that the verifier and understander roles can be filled at different times, by different artefacts.
3. **Quasi-Riemann bounds: understanding shown by extension.** A Lean-verified proof from OpenAI, dated 30 September 2026, showed that the zeta function has no zeros with real part above 7/8 [S9, S10]. By the functional equation, all nontrivial zeros then lie between 1/8 and 7/8. Improved bounds followed within about a week, reportedly including refinements by researchers outside OpenAI working from the released argument [S11]. This is not a multi-round interaction in the interactive-proof sense: each release is a separate theorem with its own certificate, not a round of one protocol. It is better read as the understander's test being run in public. Tightening the bound is a neighbouring problem, and whoever does it without the original prover has demonstrated insight gain. The differences between successive proofs also isolate which ideas carry the improvement.
4. **VP ≠ VNP: verified, but is it the right statement?** A Claude-authored paper claims Valiant's conjecture over every field, with a Lean formalisation that reportedly no human mathematician has yet reviewed [S12, S13]. The proofs check. Whether the formal definitions of VP and VNP are the ones a complexity theorist means is a separate question that Lean cannot answer. This is the statement-fidelity gap from "What V does not check": the first act of understanding is needed before verification means anything.

## Sources for recent results

Only S8 was read directly while preparing this draft. The others are cited from search summaries and should be checked before this note is circulated.

- **S1.** Alpöge/Claude proof of the generalised Riemann hypothesis, resource page. <https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/>
- **S2.** "Anthropic researcher says he and Claude proved the Riemann hypothesis", Phys.org. <https://phys.org/news/2026-11-anthropic-claude-math-greatest-riddle.html>
- **S3.** "Anthropic mathematician says he and Claude proved the Riemann hypothesis", The Next Web. <https://thenextweb.com/news/anthropic-alpoge-claude-riemann-hypothesis-proof-lean>
- **S4.** "AI may have solved math's greatest mystery. Can humans understand the answer?", Science. <https://www.science.org/content/article/ai-may-have-solved-math-s-greatest-mystery-can-humans-understand-answer>
- **S5.** "Mathematicians astounded by AI and human-written proofs of iconic Riemann hypothesis", Nature. <https://www.nature.com/articles/d41586-026-03812-7>
- **S6.** "Model disproves discrete geometry conjecture", OpenAI. <https://openai.com/index/model-disproves-discrete-geometry-conjecture/>
- **S7.** Paper on the unit distance disproof, arXiv:2605.20695. <https://arxiv.org/abs/2605.20695>. The human-written digest may instead be the "unit distance remarks" note linked from S6; confirm which.
- **S8.** "Formalizing Fermat's Last Theorem", Anthropic, 4 September 2026. <https://www.anthropic.com/research/formalizing-fermats-last-theorem>
- **S9.** "AI Proved the Quasi-Riemann Hypothesis. What Happens Now?", Quanta Magazine. <https://www.quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019/>
- **S10.** Independent re-run of the Lean check for the 7/8 result. <https://github.com/davegoldblatt/openai-zeta-proof-check>
- **S11.** B. Liu, "Improved zero-free half-planes for the quasi-Riemann hypothesis", arXiv:2610.12234. <https://arxiv.org/abs/2610.12234>
- **S12.** "Anthropic Posts Claude-Authored VP ≠ VNP Proof With Lean Formalization, Not Yet Human-Verified", CASRAI. <https://casrai.org/news/anthropic-claude-authored-vp-vnp-proof-unverified-lean-2026>
- **S13.** "Claude Claims Proof of Valiant's Conjecture: VP vs VNP", DataCamp. <https://www.datacamp.com/blog/claude-claims-proof-of-valiants-conjecture-vp-vs-vnp>

## References

- C. Anil, G. Zhang, Y. Wu, R. Grosse. "Learning to Give Checkable Answers with Prover-Verifier Games." arXiv:2108.12099, 2021.
- D. Angluin. "Queries and Concept Learning." *Machine Learning* 2, 1988.
- L. Antunes, L. Fortnow. "Sophistication Revisited." *Theory of Computing Systems* 45, 2009.
- L. Antunes, L. Fortnow, D. van Melkebeek, N. V. Vinodchandran. "Computational Depth: Concept and Applications." *Theoretical Computer Science* 354, 2006.
- C. H. Bennett. "Logical Depth and Physical Complexity." In *The Universal Turing Machine: A Half-Century Survey*, 1988.
- R. Canetti, O. Goldreich, S. Halevi. "The Random Oracle Methodology, Revisited." *Journal of the ACM* 51, 2004.
- O. Goldreich, E. Petrank. "Quantifying Knowledge Complexity." *Computational Complexity* 8, 1999.
- S. Goldwasser, S. Micali, C. Rackoff. "The Knowledge Complexity of Interactive Proof Systems." *SIAM Journal on Computing* 18, 1989.
- T. Hales et al. "A Formal Proof of the Kepler Conjecture." *Forum of Mathematics, Pi* 5, 2017.
- M. Heule, O. Kullmann, V. Marek. "Solving and Verifying the Boolean Pythagorean Triples Problem via Cube-and-Conquer." SAT 2016.
- J. H. Kirchner, Y. Chen, H. Edwards, J. Leike, N. McAleese, Y. Burda. "Prover-Verifier Games Improve Legibility of LLM Outputs." arXiv:2407.13692, 2024.
- P. Kitcher. "Explanatory Unification." *Philosophy of Science* 48, 1981.
- M. Koppel. "Complexity, Depth, and Sophistication." *Complex Systems* 1, 1987.
- M. Koppel. "Structure." In *The Universal Turing Machine: A Half-Century Survey*, 1988.
- L. J. Lander, T. R. Parkin. "Counterexample to Euler's Conjecture on Sums of Like Powers." *Bulletin of the AMS* 72, 1966.
- Y. Liu, R. Pass. "On One-way Functions and Kolmogorov Complexity." FOCS 2020.
- Y. Rav. "Why Do We Prove Theorems?" *Philosophia Mathematica* 7, 1999.
- A. Razborov, S. Rudich. "Natural Proofs." *Journal of Computer and System Sciences* 55, 1997.
- N. Robertson, D. Sanders, P. Seymour, R. Thomas. "The Four-Colour Theorem." *Journal of Combinatorial Theory, Series B* 70, 1997.
- P. Rogaway. "Formalizing Human Ignorance: Collision-Resistant Hashing without the Keys." Vietcrypt 2006.
- A. Shamir. "IP = PSPACE." *Journal of the ACM* 39, 1992.
- W. Thurston. "On Proof and Progress in Mathematics." *Bulletin of the AMS* 30, 1994.
- T. Tymoczko. "The Four-Color Problem and Its Philosophical Significance." *Journal of Philosophy* 76, 1979.
- N. Vereshchagin, P. Vitányi. "Kolmogorov's Structure Functions and Model Selection." *IEEE Transactions on Information Theory* 50, 2004.
