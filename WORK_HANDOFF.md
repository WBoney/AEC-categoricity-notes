# AEC Categoricity Reading Notes — Work Handoff

**Updated:** 2026-12-07 (America/Chicago). **Milestone:** reading through source Sections 5.2--5.4, incorporated at the maintainer's request on review branch `reading/sections-5-2-through-5-4`. This new change is for review; no merge has been requested.

## Current authoritative files and publication

- `notes/main.tex` and its inputs `notes/working-scheme.tex`, `notes/eligible-levels-and-initial-schemes.tex`, and `notes/appendix-working-scheme.tex` contain the mathematical notes on this review branch. The new input records source Sections 5.2--5.4. PR #17 introduced the alternate working-scheme definition and equivalence appendix; proof bodies are upright throughout.
- PR #13 adds the discussion of eventual reversal as a local substitute for homogeneity, with its cross-reference. It preserves the newer working-scheme material.
- PR #10 publishes the descriptive filename https://wboney.github.io/AEC-categoricity-notes/AEC-Categoricity-Notes.pdf while retaining https://wboney.github.io/AEC-categoricity-notes/main.pdf for compatibility. Both are copies of the same build.
- PR #16 added `sources/paper.pdf` and its provenance README to main. The manuscript is unchanged: Git blob `f743110d3c1faeca9a28b8f741e401cef319ca68`.
- `review/working-scheme-review.pdf` and `review/working-scheme-changes.md` remain historical review records for PR #17. Their 35-page pagination predates PR #13. Use the published main PDF for the current complete document.

At the November 12 main checkpoint, the integrated document compiled locally to 37 pages without warnings, missing citations/references, or overfull boxes. In that published version the alternate definition starts on p. 26, Appendix A on p. 32, and Theorem A.12 is on p. 36. These page numbers predate the new reading additions. The working-scheme inputs and archived manuscript were checked byte-for-byte unchanged during integration. GitHub Actions must also pass compilation and Pages deployment; recheck live status rather than treating this checkpoint as a permanent build assertion.

The maintainer explicitly authorized merging all remaining PRs for this consolidation. No blanket authorization for future mathematical edits or merges is implied. Future sessions should inspect live PRs and current main. Read `AGENTS.md` and the sources rather than relying on the older review snapshot.

Original upstream manuscript: https://github.com/openai/math/blob/main/preprints/Eventual-Categoricity-for-Abstract-Elementary-Classes-September-24-2026/paper.pdf . The repository's `sources/paper.pdf` is the identical primary source. Source Section 5 remains distinct from notes Section 4 and Appendix A.

## Current reading checkpoint: source Sections 5.2--5.4

Before this edit, live main was `068ba2d69ecc62bb39cc91ba0926856e66bea131`, no PRs were open, and main Actions run `43321273140` was successful. The published main PDF does not contain this review branch's additions until they are merged and deployed. The original manuscript's printed pp. 30--34 were read directly for this update.

- **Eligible levels:** function closure gives set-theoretic candidates; a theorem or an established supply hypothesis gives eligibility. Convention 5.3 assumes a fixed definable unbounded subclass closed under strictly increasing countable suprema. It survives finite threshold, bound-closure, and limit-point refinements. The construction accommodates a fixed set of definable bounds with set parameters, not an arbitrary proper class of functions. The G_j hierarchy and common majorant are announced here but constructed and verified in source Section 13.
- **Padded orders:** at eligible size mu, an order contains a copy of the ordinal mu; the copy need not be cofinal or convex. Lemma 5.4 proves actual eligibility of its presentation via directed unions of well-ordered subpresentations, along with designated order arrows and diagram naturality. This uses previously established chain closure and does not establish arbitrary-order eligibility.
- **Rich orders:** Lemma 5.5 provides a padded order of strong-limit size mu rich for each fixed eta < mu. It does not assert a single mu-saturated order, and the order construction itself does not need cf(mu)=omega. Eligibility of its presentation still requires an eligible mu.
- **Initial and named schemes:** Proposition 5.6 assembles Sections 2--4 into the one-vertex scheme of K-models with all strong embeddings. Refinement to Theorem 4.11 gives additional amalgamation properties, not extra working axioms. Proposition 5.7 preserves any working scheme upon naming a fixed bounded diagram; applied here, it still has one vertex. Naming an enumeration of a small model adds constants, not vertices. The threshold is uniform in the tuple length rather than the original witness level.
- **Exhaustion in these examples:** compatible matches give a structural map; nested strong images and AEC coherence/unions give a strong map. In the named expansion, the joint comparisons include the named tuple with its prescribed target values. The final union argument needs no extra diagram comparison once these hypotheses hold. The same argument works componentwise for several vertices, but extra geometric arrow conditions still require verification. This does not settle higher-level fullness in general.

**Next source passage:** Section 5.5, Proposition 5.8 (two routes to the diagram clause). Both routes take categorical systems as input; do not import reversal or system categoricity into a new category without its required proof. The earlier equivalence theorem and its scope restrictions are unchanged.

Local validation of this reading addition: the full document compiles to 41 pages with upright proof bodies, no LaTeX warnings, undefined citations/references, or overfull boxes. The local TeX installation needed temporary format and font-map caches; no build workaround was added to the repository. The review PR's Actions run is the authoritative CI check; main publication still requires a separately authorized merge and successful deployment.

## Mathematical decisions reflected in the notes

- Lifted automorphism comparison is primary: eligible common target, designated maps, structured automorphism. Its equivalence and full same-level orbit biconditional are axioms. It is proved to equal source D, so D is not a free choice once a package exists.
- Mixed downward closure, categoricity, uniform type bound, joint realization, term naturality, and factorization of mixed arrows are proved consequences. Condition (*) follows for any chosen common-target arrows.
- The generated AEC is the standard upward completion of the AEC in μ₀ with its designated arrows. Jarden–Shelah Definition 1.0.16 and Fact 1.0.18 cite Shelah II Lemma 1.23. This corrects the old handoff: the completion's AEC axioms are not all unresolved.
- Small designated subobjects form a μ₀⁺-directed cover of every eligible object. Original arrows belong to the completion. Equality of higher-level H with all generated strong embeddings remains unresolved; it is neither needed nor claimed in the equivalence.
- All fixed-level H_μ, together with order-presentation arrows, determine the mixed arrows. This is not a claim that H_{μ₀} alone recovers all higher H_μ.
- Exhaustion uses actual compatible bounded sorted matches. Vertex resolutions are additional nested strong-model witnesses **inside** the matched lists. Component strongness follows by AEC unions; a geometric condition still needs its own verification when proving exhaustion for a scheme.
- New proved observation: at cf(μ)=ω, every ordinal-indexed nested exhaustion by sets of size <μ has a countable cofinal subchain. The prior indexing concern is resolved in this scope, not for directed families or preliminary levels of other cofinalities.

## Equivalence theorem: precise scope and remaining questions

The appendix proves both directions for the same concrete sorted system code, vocabulary size ≤μ₀, μ₀≥LS(K), and the countable-cofinality exhaustion regime. The AEC-over convention preserves carriers, maps and unions, not just abstract faithfulness.

The diagram version presupposes internal structural embeddings. The source's potentially arbitrary specified maps require the explicitly described general system category. The source does not explicitly state all minimum-language bounds; restricting to a suitable tail changes preliminary levels and is not silently an exact equivalence there.

The finite-support recipe is not an all-order AEC blueprint. No skeleton is silently added to the structured automorphism language. Formal arbitrary-order structures need not belong to K^gen or be eligible. The other continuing themes are reversal beyond unbounded categoricity, placed diagrams and Galois types after selected-level amalgamation, multidimensional independence/excellence, and translation of the later geometry.

## Established organization of earlier reading

The notes were reorganized into a "types of types" discussion. Important comparisons include:
- Order skeleton/term records and their support patterns (`tp`, `tp^*` in the expanded ordered class).
- Automorphism-orbit types, including the EM-lifted variant, and source Theorem 3.5 on homogeneity of special orders.
- Arrow-type relations, eventual reversal (Theorem 3.11), stabilization, and canonical diagrams.
- Galois types and EM-lifted Galois types; comparison of automorphism, arrow and Galois types, and placed/natural diagrams. Distinguish equality, one-way implication and eventual equivalence.
- Locality/compactness-like consequences and later finite-system constructions.

The new focus is the abstract framework of source Section 5, not a new formalization of AECs in Lean. Other projects (e.g. Lean formalization of a compactness result) should not be folded into this reading project.

## Category-theoretic formulation of working systems

Fix an AEC `K` as a category of models with strong embeddings. Define `K^{*tau}` to have the same objects but all **structural tau-embeddings** as morphisms.

For a fixed finitely generated small category `I` (possibly infinitely many morphisms, at most countably many; not necessarily finitely presented), distinguish:

1. `Fun(I,K)`: internal maps are strong embeddings; natural transformations are componentwise strong.
2. `Diag_I(K)`: objects are functors `I -> K^{*tau}`; arrows are componentwise strong natural transformations.
3. `Fun(I,K^{*tau})`: internal maps and transformation components may be only structural embeddings.

We have `Fun(I,K) ⊆ Diag_I(K) ⊆ Fun(I,K^{*tau})`; the first inclusion is full and the second generally is not. The sorted diagram classes in (1) and (2) satisfy the ordinary AEC axioms using componentwise strong subfunctors. Their LS bound is at most `max(LS(K), |Mor(I)|, aleph_0)`, hence at most `LS(K)` for finitely generated `I`.

The source speaks of finite *systems* with specified internal maps and external componentwise strong arrows. It does not explicitly assert that every internal specified map is structural, so the functor formulation is a **reformulation with a scope caveat**, not an exact claim about the full generality of the manuscript. Later marked systems use strong internal maps.

A global class `Diag(K)` can be regarded as pairs `(I,D)` ranging over finitely generated shapes `I`; `mu-Diag(K)` selects those with every vertex sort of size `mu`. **A particular working scheme fixes the shape `I`**, so the working objects sit within one such fiber.

A many-sorted language `tau_I` has one sort for each **object of I** (not for the possibly overlapping image sets), a copy of `tau(K)` on each sort, and names for internal maps. Sorted tuples record their sort patterns.

For a fixed scheme, choose eligible cardinals `S`, classes `C_mu` of structured diagrams (possibly marked) at each `mu in S`, designated arrows, a finite-support term recipe `F`, and lifted automorphism comparisons on bounded sorted tuples. In the unmarked case `C` may be seen as a non-full subcategory of `Diag_I(K)`. For marked objects `(D,a)`, use the faithful forgetful functor `U:C -> Diag_I(K)`; it need not be injective on objects or full.

**Distinguish raw data from additional axioms.** The concrete `U`, finite-support recipe, and selected arrows are data; equivalence, the orbit axiom, and exhaustion must be established. See the new definition and appendix for the complete axioms.


## Publication workflow

Use the GitHub connector for writes, a topic branch, scoped commits, and a review PR. Do not merge until explicitly requested. Verify LaTeX CI. Only main pushes deploy the published PDF; PR artifacts are not durable main-PDF links. Update this handoff at each substantive milestone, preserving uncertainties rather than turning proposals into theorems.

November formatting checkpoint: proof bodies are upright throughout; removed 15 explicit italic overrides and rebuilt the historical review PDF successfully. That formatting change did not change mathematical content.

