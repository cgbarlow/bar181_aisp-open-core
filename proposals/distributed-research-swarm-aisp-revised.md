# Distributed Autonomous Research Swarm — AISP-Revised Plan

A review of the original swarm recommendation against the capabilities in this repository (AISP 5.1 Platinum, `AI_GUIDE.md`), followed by a revised architecture and plan.

**Verdict up front:** AISP does not change the core recommendation — formal mathematics in Lean 4, with the kernel as the sole truth oracle, remains correct. What AISP changes is the *coordination layer*. It directly patches the two weakest points the original plan itself identified (statement fidelity and coordination among untrusted, heterogeneous agents), and it supplies a concrete mechanism for the "self-sharpening pool" the plan asserted but never specified. AISP adds this at near-zero infrastructure cost, which preserves the plan's minimal-infrastructure criterion.

---

## 1. What AISP actually provides (capability inventory)

From `AI_GUIDE.md`, the guides, the formal paper, and the published tooling:

| Capability | What it is | Relevance to the swarm |
|---|---|---|
| **Σ₅₁₂ symbolic notation + deterministic grammar** | 512 fixed symbols of formal logic/type theory; every well-formed doc parses to a unique AST; claimed ambiguity <2% vs 40–65% for prose | All coordination artifacts (goals, claims, decompositions) become machine-parseable and drift-free |
| **`aisp-validator` / `aisp-converter`** (npm + Rust) | Deterministic validation in <1–10 ms, no LLM in the loop; tier grading (`--min-tier gold`) | A second CI gate that runs in milliseconds — fits "infrastructure is git plus a local verifier" |
| **Block structure + evidence blocks** (⟦Ω⟧⟦Σ⟧⟦Γ⟧⟦Λ⟧⟦Χ⟧⟦Ε⟧) | Self-certifying documents carrying their own quality metrics | Goal records and protocol contracts that certify their own well-formedness |
| **Agent enforcement + anti-drift rules** | `∀agent: task∈{spec,instruct,coordinate} ⇒ output(AISP)`; symbols never change meaning; drift ⇒ reparse original | The swarm contract: heterogeneous agents can't gradually reinterpret the protocol |
| **Pocket architecture (𝕃₁)** | Content-addressed knowledge units: `ℋ.id ≡ SHA256(𝒩)`; tamper ⇒ unreachable; membrane metadata (affinity, confidence, tags, use count) | A lemma-library index that is tamper-evident and carries routing metadata without touching soundness |
| **Hebbian learning** | Success +1 / failure −10 affinity; below τ_v ⇒ skip; stale (τ_s) ⇒ evict | A principled queue-prioritization and stale-claim-expiry mechanism |
| **Ghost-intent beam search (𝕃₂)** | `ψ_g ≡ ψ_* ⊖ ψ_have`; viability: no matching pockets ⇒ prune; risk gate | Formalizes "prefer goals near already-proved lemmas" and decomposition-toward-the-library |
| **Binding function Δ⊗λ** | `Post(A) ⊆ Pre(B) ⇒ zero-cost bind` | Typed dependency edges between sub-lemmas in decomposition records |
| **Error algebra** | Typed errors with recovery (`ε_sig ⇒ quarantine`, `ε_dead ⇒ bridge`) | Defined failure handling for malformed or tampered contributions |
| **Cross-model alignment evidence** | 98% semantic alignment across Claude/GPT-4 from one spec; head-to-head tests | Exactly the "rag-tag, heterogeneous contributors" scenario |
| **Six communication modalities** (paper §6) | Instruction, coordination, memory, reasoning, contract, self-modification | The swarm uses five of the six directly |

## 2. What AISP is **not** (honest boundary)

This must be stated plainly because it bounds the revision:

- **AISP is not a truth verifier.** The ⟦Ε⟧ evidence block, δ density score, and ◊ tier certify *well-formedness and semantic density*, not mathematical truth. A Platinum-tier AISP document can assert a false theorem. The original plan's gating criterion — "self-verifying in software" — is still carried **entirely by the Lean kernel**. Nothing in this revision moves correctness-checking off the kernel.
- **AISP does not execute.** It is a communication protocol (the paper is explicit: "it does not execute"). The agent loop, CI, and build remain shell + git + `lake`.
- **The tier score is a lint, not a merit function.** δ measures symbol density and could be gamed; it must never gate *mathematical* content, only the hygiene of *coordination* artifacts.
- **Evidence numbers are the project's own.** The <2% ambiguity, 97x pipeline, and 80% coordination-error-reduction figures come from the AISP evidence set. Treat them as directional; the swarm itself becomes an independent test of them (see §7, Metrics).

## 3. Review: where the original plan is strong, weak, and where AISP lands

The original plan's architecture (kernel = coordinator, repo = source of truth, claims via git, decompose on failure) survives review intact. Its two self-identified weaknesses are precisely where AISP is strongest:

### 3.1 Statement fidelity — the plan's "one genuine soundness gap"

The original plan: *"The kernel verifies the proof, not that your Lean statement faithfully captures the intended English. Autoformalised statements are the one place a light peer or human check adds real value."*

AISP shrinks this gap. Theorem statements are natively AISP-shaped (`∀ε>0 ∃δ>0: …` — the Σ₅₁₂ alphabet is drawn from the same distribution as Lean/Coq/arXiv notation, per paper §1.2). That enables a **dual-translation fidelity gate**:

1. Two independent agents each translate the English statement → AISP.
2. Normalize and diff the two AISP statements. AISP's deterministic grammar makes this diff far more meaningful than diffing prose paraphrases.
3. **Match** ⇒ the canonical AISP statement becomes the bridge artifact; one agent lowers it to Lean. **Mismatch** ⇒ flag for the (rare) human/peer check.
4. Optional third check: back-translate the final Lean statement → AISP and diff against the canonical.

Human attention is now spent *only on flagged disagreements* instead of sampling everything — the gap stays human-checked where it matters but becomes mostly automatic.

### 3.2 Coordination drift across an untrusted, heterogeneous swarm

The original plan hand-waves coordination semantics ("light metadata: status, source, difficulty"). With prose metadata and a rag-tag swarm of different models and versions, the paper's translation-tax argument applies directly: per-hop ambiguity of 40–65% compounding over every claim/release/decompose cycle. The plan's own 10-step workflow is exactly the pipeline shape where AISP's compounding numbers (59% → 95% per-step) bite hardest.

Revision: every coordination artifact — the protocol contract, goal records, claim files, decomposition records — is an AISP document, validated deterministically in CI in milliseconds. Anti-drift rules mean "claimed", "blocked", "expired" cannot mutate meaning across agents.

### 3.3 The "compounding pool" gets a mechanism

The original plan asserts the queue "reshapes toward what the swarm can make progress on" but supplies no mechanism beyond decomposition. AISP's cognition layer supplies one, off the shelf:

- **Affinity scoring:** each merged lemma ⇒ +1 affinity on the goal pattern and decomposition that produced it; each failed attempt ⇒ −10. Goals whose decompositions keep failing fall below τ_v and are skipped (re-queued for re-decomposition rather than burning agent budget).
- **Ghost-intent selection:** an agent picks goals where `ψ_g = ψ_* ⊖ ψ_have` is small — i.e., the gap between the target and the already-merged library is coverable. Goals with no nearby lemmas are pruned/deprioritized (viability rule), which is the plan's "prefer goals matching already-imported lemmas" made precise.
- **Stale-claim expiry:** the τ_s staleness rule is the plan's "stale claims expire by timestamp", already specified.

### 3.4 Library integrity for zero-trust contributors

The Lean kernel guarantees a merged proof is *true*. It does not guarantee that the artifact an agent later *fetches* is the artifact that was verified, nor does it carry usage metadata. Pocket-style content addressing complements the kernel: each library entry's id = SHA256 of its canonical statement; tamper ⇒ id mismatch ⇒ unreachable (`ε_sig ⇒ quarantine`). Membrane metadata (tags, use count, affinity) powers retrieval and prioritization without ever being trusted for correctness.

## 4. Revised architecture

Core principle, amended: **the Lean kernel verifies content; AISP disambiguates coordination; the repository remains the single source of truth.** Still no central scoring service, no queue server, no per-unit human review.

```mermaid
flowchart TD
    A[Shared git repo: Lean project + AISP goal records + pocket index] -->|pull| B[Agent loads swarm/protocol.aisp + AI_GUIDE.md]
    B --> C[Select goal: ghost-intent + affinity score over index]
    C --> D[Claim: push claims/&lt;goal&gt;.aisp — first push wins, TTL]
    D --> E{Phase}
    E -->|Autoformalise| F[English → AISP statement ×2 independent agents]
    F --> G{AISP diff}
    G -->|mismatch| H[Flag for fidelity review]
    G -->|match| I[Lower canonical AISP → Lean statement]
    E -->|Prove| J[Write proof against existing Lean goal]
    I --> J
    J --> K[lake build locally — kernel verifies]
    K -->|fails| L[Decomposition record in AISP: sub-lemmas + Δ⊗λ dependency edges; release claim; affinity −10]
    L --> A
    K -->|compiles| M[Commit on branch, open PR]
    M --> N[CI Gate A: lake build, no sorry/admit, axiom policy]
    M --> O[CI Gate B: aisp-validator on goals/claims/decompositions/index; claim freshness]
    N -->|green| P[Merge; pocket index updated: SHA256 id, tags, use count; affinity +1]
    O -->|green| P
    P --> A
```

### Components (changes from original in bold)

1. **Shared goal repo (git)** — Lean project with mathlib, plus:
   - `goals/<id>.aisp` + `goals/<id>.lean` — **statement and metadata as a paired record**: the AISP file carries the formal statement, status, source, difficulty, and dependency edges (`Post(A) ⊆ Pre(B)` form); the Lean file carries the statement with `sorry`.
   - `backlog/` — natural-language theorems awaiting formalisation (Phase 1 input).
   - `claims/<goal-id>.<agent-id>.aisp` — **claim as a tiny AISP doc** with timestamp and TTL. First push wins, unchanged.
   - `library/index/<sha256>.aisp` — **pocket-style entry per merged lemma**: content-addressed id, tags, use count, affinity. Regenerated/validated by CI; advisory only, never load-bearing for soundness.
   - `swarm/protocol.aisp` — **the swarm contract**: the agent loop, claim semantics, TTL, attempt/token budgets, decomposition rules, and CI policy as one ~Gold-tier AISP document. Every agent loads `AI_GUIDE.md` (~19 KB, paper §3.2) plus this file at session start.
2. **Agent loop (per researcher)** — unchanged shape (shell loop, Claude headless), but all spec/coordinate outputs are AISP per the enforcement rule; goal selection uses the affinity + ghost-intent score over the index.
3. **Verification gates (CI)** — now two-tier:
   - **Gate A (soundness — unchanged, non-negotiable):** full `lake build`; reject `sorry`/`admit`; reject new or non-standard axioms; report axiom footprint per proof. The kernel is the only correctness oracle.
   - **Gate B (coordination hygiene — new):** `aisp-validator validate --min-tier silver` over `goals/`, `claims/`, decomposition records, and index entries; claim-freshness check; schema check on dependency edges. Gate B keeps the *queue* clean; it can never admit anything into the *library*.
4. **Coordination** — claims-via-repo, unchanged mechanically; semantics now written once in `swarm/protocol.aisp` instead of living in each agent's prompt.
5. **Compounding mechanism** — decomposition on failure, unchanged, **plus** affinity updates (+1 merge / −10 failed attempt), τ_v skip for repeatedly failing patterns, τ_s expiry for stale claims, ghost-intent goal selection.

## 5. Method (per-cycle workflow, revised)

1. **Pull** latest repo state.
2. **Select** a goal: rank unclaimed goals by affinity and ghost-intent coverage against the library index (smallest viable gap first).
3. **Claim** atomically (push `claims/<goal>.<agent>.aisp`; rejected push ⇒ pick another).
4. **Formalise** (Phase 1): translate English → AISP. A second independent agent does the same; diff; on mismatch, flag and stop; on match, lower the canonical AISP statement → Lean.
5. **Prove**: iterate locally against the compiler within fixed attempt/token budget.
6. **Verify**: `lake build`; proceed only on clean kernel pass, no escape hatches.
7. **Check in**: branch + PR; CI runs Gate A and Gate B.
8. **On failure**: commit a decomposition record in AISP (sub-lemma statements + Δ⊗λ dependency edges) so the attempt still feeds the pool; release claim; affinity −10 on the failed pattern.
9. **Repeat.**

## 6. Phasing (revised — adds a Phase 0)

- **Phase 0 — coordination skeleton, no Lean (≈1–2 weeks).** Stand up the repo with `swarm/protocol.aisp`, goal records, claims, and Gate B only. Run 2 agents doing English → AISP translation only. Measure: claim-collision rate, validator pass rate, AISP-diff false-positive rate on deliberately identical inputs. This shakes out the cheapest loop first and de-risks the AISP toolchain before any Lean toolchain cost.
- **Phase 1 — autoformalisation with the fidelity gate.** 20–50 known-true theorems in `backlog/`; 3–5 agents; dual-translation gate on; Gate A live. Measure merge rate, collision rate, fidelity-flag rate.
- **Phase 2 — open lemmas and target decomposition.** Point the swarm at a chosen unformalised result; enable affinity-weighted queue and ghost-intent selection; drive by decomposition.

## 7. Soundness and metrics

**Non-negotiables (unchanged):** no `sorry`/`admit`/new axioms past Gate A; axiom footprint reported; the kernel is the only truth oracle. **Amended:** statement fidelity is now dual-translation + AISP diff with human review *only on flagged mismatches*; never confuse a ◊ tier with mathematical correctness.

**Metrics** (extends the original merge/collision pair):

| Metric | Tests |
|---|---|
| Merge rate, collision rate | Loop health (original) |
| Fidelity-flag rate + flag precision | Whether the AISP dual-translation gate earns its keep |
| Coordination-error rate (malformed claims, double-claims, misparsed goals, protocol violations) | AISP's ↓80% coordination-error claim, on a real workload |
| AISP-diff false-positive rate | Whether statement normalization is good enough to keep flags rare |

The third row matters beyond the swarm: the swarm doubles as an independent, adversarial-ish benchmark for AISP's coordination claims — a publishable side result for the AISP project either way.

## 8. Risks and mitigations specific to the AISP layer

- **AISP equivalence diffing is not a solved deterministic problem.** Two correct translations can differ in variable names and symbol choices. Mitigate: normalize (α-rename, canonical symbol table from Σ₅₁₂) before diffing; flag-don't-block; track false-positive rate (Phase 0 metric). If flags exceed ~20% on identical-meaning pairs, drop the dual-translation gate to a single translation + Lean back-translation check.
- **Two-hop translation (English → AISP → Lean) can introduce its own errors.** Mitigate: keep the back-translation check (Lean → AISP, diff vs canonical); the kernel still catches everything except statement-meaning drift, which is what the gate exists for.
- **`English-wrapped AISP` failure mode (paper F_wrap, §9.3).** Agents may emit prose-shaped strings inside AISP blocks, inheriting English ambiguity. Mitigate: Gate B tier threshold plus a lint for quoted-string density in `goals/` records.
- **Tier gaming.** δ measures density, not merit. Mitigate: Gate B applies only to coordination artifacts and is a floor (Silver), not a ranking; mathematical merit is never scored by tier.
- **Toolchain bus-factor.** `aisp-validator`/`aisp` are young packages. Mitigate: pin versions; Gate B is advisory-blocking for the queue only, so a validator outage degrades hygiene, not soundness.

## 9. Suggested first milestone (revised)

Run **Phase 0** end-to-end: repo with `swarm/protocol.aisp` (validated ≥ Gold), ten backlog statements, claims-via-repo, Gate B in CI, two agents doing claim → translate → diff → check-in for a fixed budget. Success criteria: zero protocol-meaning disputes between agents, claim-collision handling works, AISP-diff false-positive rate measured and <20%. Then proceed to the original milestone (Phase 1 with 20–50 theorems, 3–5 agents, Gate A live) with the fidelity gate enabled.

**Optional stretch (dogfooding):** seed the Phase 1 backlog with AISP's own ⟦Θ⟧ theorems (T₁–T₁₅ in `AI_GUIDE.md` — beam-search termination, density monotonicity, tamper-evidence, adjunction laws). Machine-verifying the protocol's own theorem set in Lean benefits both projects and is exactly the right difficulty band for early autoformalisation.

## 10. What deliberately did not change

- **Lean 4 + mathlib as the domain and the kernel as the verifier** — AISP offers nothing that competes with the kernel, and the gating criterion (exact, cheap, local self-verification) is still satisfied by Lean alone.
- **Git as queue, coordinator, and source of truth** — AISP documents are plain UTF-8 text files; they ride in the same repo. No database, no queue server, no central judge.
- **The ranked comparison** (formal maths > algorithm discovery > OSS improvement > wet-lab domains) — AISP is domain-neutral coordination machinery; it would help options 2 and 3 equally and does not reorder the table.
- **The honest caveat on benefit** — formal mathematics remains an enabling public good rather than a direct-welfare moonshot; adding AISP changes the plumbing, not the payoff.
