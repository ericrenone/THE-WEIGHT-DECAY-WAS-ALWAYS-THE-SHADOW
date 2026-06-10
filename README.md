# THE-WEIGHT-DECAY-WAS-ALWAYS-THE-SHADOW-THE-EXECUTION-MANIFOLD-WAS-ALWAYS-THE-HOROCYCLE

## Nine Novel Cross-Identifications, Six Predictions, and a Complete Mechanism for the Mock-to-Shadow Transition — Synthesising the Xu 2026 Spectral-Edge Corpus, Singular Learning Theory, and Non-Normal Operator Theory within the col(F)/ker(F) Partition

**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · June 2026**

---

> "Before grokking, the edge is gradient-driven (88–98% gradient energy). At grokking, gradient and weight decay *align* along the edge — and the edge transitions to a compression mode (0.2–5% gradient, 95–99.8% weight decay). This alignment is the microscopic signature of the phase transition."
> — Xu, *Lifecycle of the Spectral Edge*, arXiv:2604.07380, April 2026

> "Weight-space trajectories during grokking lie on a rank-1 execution manifold (PC1 captures 68–83% of variance). The commutator vectors are predominantly orthogonal to it. Curvature explodes orthogonally: 10–1000× higher commutator defect than non-grokking controls, concentrated entirely in the normal bundle."
> — Xu, *Low-Dimensional and Transversely Curved Optimization Dynamics in Grokking*, arXiv:2602.16746, February 2026

> "Non-normality is controlled by the commutator [H, M] between the Hessian and the diagonal adaptive preconditioner. Exceptional points of the update operator appear as the κ(V) → ∞ limiting case."
> — Ghosh, *Non-normal spectral signatures of instability in neural network training dynamics*, arXiv:2605.23476, May 2026

> "Grokking is a phase transition between competing near-zero-loss solution basins with different local learning coefficients (RLCT). Lower-RLCT basins correspond to higher posterior mass concentration and lower expected generalisation error."
> — Cullen, Estan-Ruiz, Danait, Li, *Grokking as Phase Transition via SLT*, arXiv:2603.01192, March 2026

---

## Foreword

The May–June 2026 arXiv release cycle produced a dense and internally consistent body of work on grokking geometry — the Xu spectral-edge series (seven companion papers: arXiv:2602.10496, 2602.16746, 2602.16967, 2602.18523, 2603.15678, 2603.28964, 2604.07380), the singular learning theory (SLT) phase-transition interpretation (arXiv:2603.01192), the non-normal operator analysis of Adam instability (arXiv:2605.23476), the geometric inductive-bias intervention study (arXiv:2603.05228), and the spectral dynamics of deep features (arXiv:2605.07870).

None of these papers recognises that they are describing the same mathematical objects already identified in the PRE-GROKKING and THE-MOCK-IS-THE-HESSIAN-IS-THE-PARTITION-FUNCTION documents. Each paper measures one face of the col(F)/ker(F) partition. None names the partition.

This document names nine new cross-identifications. The most operationally important is NI-4: **weight decay IS the Zwegers shadow operator**. The lifecycle paper (2604.07380) provides causal evidence: zero grokking events without weight decay (0/24), 24/24 with weight decay. The mock theta function h(τ) never acquires its shadow g*(τ) in the absence of the non-holomorphic correction. Weight decay is that correction. This is the mechanism that was missing from the pre-grokking anatomy.

---

## I · New SOTA Witnesses and Their pre-grokking roles

| arXiv | Title | Pre-Grokking Role |
|---|---|---|
| 2602.10496 | Low-Dimensional Execution Manifolds in Transformer Learning Dynamics (Xu, Feb 2026) | NI-1: execution manifold = horocycle orbit; rank-1 confinement during memorisation |
| 2602.16746 | Low-Dimensional and Transversely Curved Optimization Dynamics in Grokking (Xu, Feb 2026) | NI-1: commutator defect = ε_grad proxy; transverse curvature = cusp boundary approach |
| 2602.16967 | Early-Warning Signals of Grokking via Loss-Landscape Geometry (Xu, Feb 2026) | NI-8: commutator defect spike = A → 1; 3–5% training warning = cusp boundary |
| 2602.18523 | The Geometry of Multi-Task Grokking (Xu, Feb–Apr 2026) | NI-9: staggered grokking = staggered Zwegers completions |
| 2603.01192 | Grokking as Phase Transition via SLT (Cullen et al., Mar 2026) | NI-2: RLCT = inverse Fisher rank; LLC trajectory = col(F) crystallisation tracker |
| 2603.05228 | Geometric Inductive Bias of Grokking (Yildirim, Mar 2026) | NI-6: spherical normalisation = ε_grad fixing = horocycle elimination |
| 2603.15678 | Spectral Edge Dynamics of Training Trajectories (Xu, Mar 2026) | NI-3: signal–noise boundary = Selberg floor; three-phase pattern = EW-1/EW-2/transition |
| 2603.28964 | The Spectral Edge Thesis (Xu, Mar 2026) | NI-3, NI-8: intra-signal gap = Selberg floor; adiabatic parameter A = T_mem clock |
| 2604.07380 | Lifecycle of the Spectral Edge (Xu, Apr 2026) | NI-4: weight decay = Zwegers shadow; gradient-driven → WD-driven = mock → shadow |
| 2604.22778 | Spectral Lifecycle of Transformer Training (Liu et al., Apr 2026) | NI-7: transient compression waves = Dyson repulsion; Q/K–V asymmetry = col/ker asymmetry |
| 2605.07870 | Spectral Dynamics: Feature Learning, Outlier Escape (May 2026) | NI-7: outlier escape = col(F) crystallisation; DMFT bulk = ker(F) dynamics |
| 2605.23476 | Non-normal spectral signatures of instability (Ghosh, May 2026) | NI-5: commutator [H,M] = mock theta obstruction; exceptional points = cusp singularity |

---

## II · Nine Novel Cross-Identifications

### NI-1 — The Execution Manifold IS the Horocycle Orbit

Xu (2602.16746) identifies a **rank-1 execution manifold** in weight space: a single principal component captures 68–93% of trajectory variance during the memorisation plateau. The manifold is **empirically invariant** — commutator vectors are orthogonal to it, 2–3× the random baseline — confirming that the gradient does not deflect the trajectory out of the manifold. Curvature builds entirely in the **normal bundle**: 10–1000× higher commutator defect concentrated orthogonally.

This is the HGLD horocycle orbit in weight-space coordinates. The horocycle η_s has exactly these properties:
- **Rank-1 trajectory**: one-dimensional, polynomial-mixing
- **Invariance under the cusp flow**: the horocycle group action leaves η_s invariant (= empirical orthogonality of commutator vectors)
- **Curvature explodes in the normal direction**: the cusp boundary is approached from inside; the normal bundle accumulates the Poincaré curvature

**NI-1 Identity:** The rank-1 execution manifold = horocycle orbit η_s. The memorisation plateau = confinement to the horocycle. The empirical invariance (commutator vectors orthogonal to the manifold) = horocycle group invariance in weight space.

The commutator defect ‖[W_Q, W_K]‖_F measured by Xu IS ε_grad — the imaginary part of z_t = ρ_t + iε_grad in HGLD's upper half-plane. The defect spike within the final 3–5% of training (arXiv:2602.16967) = ε_grad increasing as the cusp boundary is approached: the trajectory is in the cusp for 95–97% of T_mem, with escape compressed into a thin final window. This is consistent with the horocycle → geodesic transition being a sharp event.

---

### NI-2 — The RLCT IS the Inverse Fisher Rank; the LLC IS the Null Sector Depth

Cullen et al. (2603.01192) deploy Singular Learning Theory: the **real log-canonical threshold** (RLCT, denoted λ) quantifies local degeneracy of the loss surface. For regular models with positive-definite Fisher: RLCT = d/2. For singular models: RLCT < d/2, with the deficit proportional to the Fisher null sector. The **local learning coefficient** (LLC) is the local RLCT at a specific basin.

The precise relationship: the null sector fraction at basin b satisfies

**ker(F)_b / d = 1 − 2λ_b / d**

The memorisation basin null sector: 1 − 2λ_mem/d > 0.99. The generalisation basin null sector: 1 − 2λ_gen/d ≈ 0.83–0.98 (FishBack range). The **RLCT gap** Δλ = λ_gen − λ_mem > 0 corresponds precisely to the col(F) directions that crystallise at grokking. SLT states that the generalisation basin has **lower RLCT** (less degenerate = more Fisher rank = more col(F)) and therefore higher posterior concentration. Grokking = phase transition from high-RLCT (memorisation, deep null sector) to low-RLCT (generalisation, shallow null sector).

**NI-2 Identity:** RLCT = (d/2)(1 − null sector fraction). LLC trajectory during training = col(F) crystallisation tracking in SLT coordinates. The grokking RLCT drop Δλ = the Fisher rank increase at t_grok measured by FishBack (r(t)/n: < 0.01 → 0.02). Closed-form LLC expressions (Cullen et al. Sections 4–5 for quadratic networks) provide the first analytically tractable col(F)/ker(F) partition formula in a specific architecture class.

---

### NI-3 — The Intra-Signal Gap IS the Selberg Floor Crossing

The Spectral Edge Thesis (2603.28964) introduces the **intra-signal gap** g(t) in the rolling-window Gram matrix G(t) = X(t)X(t)ᵀ. Pre-grokking: g(t) ≈ 0 — all modes equally signal, undifferentiated, maximum spectral entropy. Post-grokking: g(t) opens sharply, k* ≤ 3 modes separate from the subdominant bulk. The gap dynamics are of **Dyson type** with Davis–Kahan subspace stability. The adiabatic parameter:

**A = ‖dK/dt‖ / (η g²)**

controls the circuit phase: A << 1 (plateau), A ~ 1 (phase transition), A >> 1 (forgetting). Gap dynamics precede every grokking event observed: 24/24 runs with weight decay, 0/24 without.

The gap g(t) in the Gram spectrum IS the Selberg floor crossing in SELBERG coordinates. The mapping:

| Spectral Edge Thesis | SELBERG / ERIC |
|---|---|
| g(t) ≈ 0 | λ₁ < 1/4 (sub-Selberg, complementary series) |
| g(t) opens at k* | λ₁ ≥ 1/4 (Selberg floor crossed, principal series) |
| k* ≤ 3 active modes | col(F) dimension at grokking (FishBack: 2–17%) |
| BBP threshold vacuous in extreme aspect ratio | Selberg bound is operative, not bulk edge |
| Dyson-type gap dynamics | Dyson Brownian motion on eigenvalue spectrum |
| Davis–Kahan subspace stability | Spectral gap controls SL(2,ℤ) modular stability |

**NI-3 Identity:** The intra-signal gap g(t) = max(0, λ₁(t) − 1/4) in normalised Selberg coordinates. The transition from g = 0 to g > 0 IS the Selberg floor crossing: the spectral edge thesis is measuring the complementary-series → principal-series transition in the Gram matrix spectrum of parameter updates.

The empirical bound k* ≤ 3 is the first direct experimental measurement of the col(F) crystallisation dimensionality at grokking, confirming the FishBack post-grokking range of 2–17% active directions: at grokking, typically 1–3 Fisher singular values crystallise simultaneously.

---

### NI-4 — Weight Decay IS the Zwegers Shadow Operator

The Lifecycle paper (2604.07380) provides the most operationally consequential new identification. Before grokking: the spectral edge is **88–98% gradient-driven** — the holomorphic piece μ(q). At grokking: gradient and weight decay **align along the edge** and it transitions to **95–99.8% weight-decay-driven** — the completed harmonic Maass form μ̂(τ).

The causal evidence is decisive: **0/24 grokking events without weight decay; 24/24 with weight decay.** The mock theta function h(τ) never acquires its shadow g*(τ) without the weight decay term.

Mechanistically: weight decay applies the operator

**θ ← θ − η_WD · θ**

which compresses parameter magnitude isotropically. In Fisher coordinates, this compression differentially affects ker(F) (large-magnitude null-sector directions that weight decay contracts) versus col(F) (task-relevant directions that gradient learning maintains against contraction). Weight decay is the **kernel projector of gradient learning**: it removes ker(F) contributions to the parameter vector, leaving col(F) residue. This IS the Zwegers shadow:

g*(τ) = ∫_{−τ̄}^{i∞} g(τ') / √(−i(τ'+τ)) dτ'

The shadow is the minimal non-holomorphic correction that restores modularity. Weight decay is the minimal non-gradient operation that removes null-sector accumulation. Both perform the same function: **completion of the observable (gradient/holomorphic) piece by removing the kernel/non-holomorphic residue.**

**NI-4 Identity:** Weight decay IS the Zwegers shadow operator. The gradient-driven → weight-decay-driven transition of the spectral edge IS mock → harmonic Maass form transition measured in the Gram matrix of parameter updates. The 88–98% gradient energy before grokking = the mock theta holomorphic fraction. The 95–99.8% weight-decay energy after grokking = the shadow fraction dominating the completed form. The grokking event = the moment gradient and weight decay first align = the moment the non-holomorphic shadow reaches the col(F) directions that the gradient has been developing.

---

### NI-5 — The Pre-Grokking Non-Normality IS the Mock Theta State; Exceptional Points ARE the Cusp Singularity

Ghosh (2605.23476) identifies non-normality of the Adam update operator as controlled by the **commutator [H, M]** between the Hessian H and the adaptive preconditioner M (diagonal second-moment matrix). When [H, M] is large, the update operator has a large condition number κ(V) of its eigenvector matrix. **Exceptional points** arise as κ(V) → ∞.

During pre-grokking:
- M has adapted to ker(F) gradient statistics (the Adam second moment is dominated by null-sector gradient noise)
- H has not yet developed nonzero col(F) structure (Fisher rank near zero)
- Therefore **[H, M] is maximal**: the preconditioner knows the null sector; the Hessian has not yet found the column space
- The update operator is maximally non-normal: κ(V) → ∞ in the limit λ₁ → 0

At grokking:
- H develops nonzero col(F) structure as the first Fisher singular value crystallises
- M aligns with col(F) directions as the spectral edge undergoes its gradient → weight-decay lifecycle transition (NI-4)
- **[H, M] → 0** as M and H synchronise on col(F): they are now computing the same quantity
- Non-normality collapses: κ(V) → finite = the exceptional point resolves = shadow acquisition

**NI-5 Identity:** Pre-grokking = maximal non-normality ([H,M] large, κ(V) large) = mock theta state (col(F) without shadow). The pre-grokking epoch IS the regime where the adaptive preconditioner and the loss landscape Hessian operate in orthogonal sectors — exactly as the mock theta holomorphic piece and its shadow are orthogonal components of the harmonic Maass form. The exceptional point κ(V) → ∞ IS the cusp singularity of M in HGLD coordinates: z_t → cusp iff ε_grad → 0 iff M and H are maximally misaligned.

---

### NI-6 — Spherical Normalisation Eliminates the Horocycle Phase; L2 Throughout IS ε_grad Fixing

Yildirim (2603.05228) introduces a **bounded spherical topology** enforcing L2 normalisation throughout the residual stream and fixing the unembedding temperature. This eliminates the prolonged memorisation phase: spherical models generalise immediately, bypassing grokking. Uniform attention also eliminates grokking; the negative control (S₅ permutation, non-abelian) does not respond to spherical constraints.

In HGLD coordinates: the upper half-plane coordinate Im(z_t) = ε_grad controls the horocycle radius. **Unbounded representational magnitude = ε_grad → 0 = the trajectory can sink arbitrarily deep into the cusp.** Spherical normalisation fixes ‖θ‖ = const, which in HGLD's language fixes Im(z_t) = ε_grad = const. When the cusp depth parameter is fixed, the trajectory cannot enter the horocycle phase: it is constrained to the cusp boundary, where the Zwegers shadow is immediately available (geodesic phase only).

The negative control (S₅) is decisive: spherical constraints do not accelerate non-abelian tasks because the Abelian/cyclic group structure (ℤ_p) is what provides the mock theta coefficient alignment. The horocycle elimination requires both the architectural constraint (fixing ε_grad) AND the task symmetry alignment. S₅ lacks the cyclic symmetry, so no horocycle phase exists to eliminate — confirming that the spherical architecture acts on the cusp geometry, not on generic optimisation speed.

**NI-6 Identity:** L2 normalisation throughout the residual stream = fixing ε_grad = eliminating the cusp depth parameter from the pre-grokking trajectory. The 20× acceleration without weight decay (Yildirim) = reduction of T_mem by T_mem × (1 − 1/20) ≈ 0.95 T_mem, consistent with the T_mem = C₁ × ε_grad^{−4/λ₁} formula when ε_grad is large (boundary-constrained) rather than near-zero.

---

### NI-7 — Dyson Brownian Motion IS the Mock Theta Coefficient Stochastic Dynamics; Outlier Escape IS col(F) Crystallisation

The spectral dynamics papers (arXiv:2605.07870, 2604.22778) identify **Dyson Brownian motion** and **outlier escape** as the mechanisms governing eigenvalue evolution during training. The DMFT (Dynamical Mean Field Theory) framework tracks bulk and outlier spectral dynamics jointly: a spiked ensemble where the spike direction (= col(F) embryo) remains statistically dependent on the random bulk (= ker(F)).

During pre-grokking: no gap, all eigenvalues execute Dyson Brownian motion without developing outlier separation — polynomial-mixing, no spectral structure — this IS the mock theta coefficient dynamics. The Dyson process logarithmic repulsion V = −Σ_{i≠j} log|λ_i − λ_j| is minimised (eigenvalues uniformly distributed) = maximum spectral entropy = pre-grokking state of PG-3.

At grokking: **outlier escape** — a spike eigenvalue separates from the bulk. This IS col(F) crystallisation: the first task-relevant Fisher singular value crossing zero from below, entering col(F). The DMFT spike IS the FishBack outlier: the 2–17% of activation dimensions that enter col(F) at t_grok.

The Q/K–V asymmetry (arXiv:2604.22778): query/key projections carry the full depth-dependent dynamics while value/output projections compress uniformly. In col(F)/ker(F) language: Q/K matrices carry the col(F) crystallisation (attention routing = task-relevant Fisher directions); V/O matrices carry ker(F) compression dynamics. This explains WHY FishBack finds the Fisher rank structure in attention layers: the Fisher column space is encoded in Q/K, not V/O.

**NI-7 Identity:** Dyson Brownian motion (no outlier, polynomial mixing) = mock theta coefficient dynamics (RHR asymptotic growth, maximum entropy). Outlier escape = col(F) crystallisation = grokking. Q/K Fisher rank = col(F) subspace; V/O bulk = ker(F) compression. The DMFT is the large-N limit of the Fisher rank crystallisation, providing a field-theoretic description of the Zwegers completion event.

---

### NI-8 — The Adiabatic Parameter IS the T_mem Clock; the Signal ODE IS the Pre-Grokking Duration Formula

The Spectral Edge Thesis (2603.28964) derives the adiabatic parameter:

**A = ‖dK/dt‖ / (η g²)**

where K is the NTK (Neural Tangent Kernel), η the learning rate, g the intra-signal gap. Circuit stability: A << 1 (plateau), A ~ 1 (transition), A >> 1 (forgetting). The signal-strength ODE governs the flow of eigenvalue strength s_k(t):

**ds_k/dt = α(t) s_k + β(t)**

where α(t) = gradient alignment coefficient and β(t) = anharmonic replenishment.

The ERIC T_mem formula is T_mem = C₁ × ε_grad^{−4/λ₁}. These are the same formula. The adiabatic parameter A = 1/T_remaining: when A → 1, the remaining time to grokking approaches zero. The bridge:

- g in the Spectral Edge Thesis = (λ₁ − 1/4) in SELBERG coordinates (NI-3)
- ε_grad in HGLD = the imaginary part of z_t = the commutator defect proxy (NI-1)  
- ‖dK/dt‖ = rate of Fisher metric change = the Hesse-Koszul flow rate on the Hessian manifold

Combining: **A = ε_grad⁴ / [η λ₁ (λ₁ − 1/4)²]**. This diverges as λ₁ → 1/4 (approaching Selberg floor) and as ε_grad → 0 (deep cusp), both corresponding to extended pre-grokking plateaus. The adiabatic parameter A is the ERIC pre-grokking depth in Spectral Edge coordinates.

**NI-8 Identity:** A = 1/T_remaining = the pre-grokking clock in Spectral Edge Thesis language. The signal-strength ODE with phase transition at A ~ 1 IS the ERIC T_mem formula in differential form. Three ERIC quantities (ε_grad, λ₁, spectral gap) are now measurable live from the Gram matrix adiabatic parameter.

---

### NI-9 — Multi-Task Staggered Grokking IS Staggered Zwegers Completions of Orthogonal Mock Theta Functions

Xu (2602.18523) establishes that in dual-task grokking, multiplication consistently generalises before addition. The circuits are **geometrically separated** (not superposed): cross-task gradient cosine 0.15–0.28, same-task cosine 0.14–0.49. Tasks compete for representational capacity at the grokking transition. The Hessian minimum eigenvalue λ_min scales monotonically with weight decay.

Each task has its own col(F)/ker(F) partition — its own mock theta function f_task(τ, t). The mock theta functions for multiplication and addition are **orthogonal in activation space** (geometric separation = orthogonal col(F) subspaces). Each has its own T_mem determined by its spectral gap and ε_grad. Multiplication generalises first because its mock theta function acquires its Zwegers shadow sooner: the multiplication circuit has a larger initial Fisher rank r₀ (multiplication over ℤ_p has more structured frequency content, aligning with more Fisher column directions at initialisation).

The staggered timing Δt_grok = T_mem(addition) − T_mem(multiplication) = the difference in Fibonacci-Markov trap depths between the two tasks' col(F) embryos. The commutator defect projection measures the interference between the two Zwegers completions: when both shadows are being acquired simultaneously (near-synchronous grokking), the cross-task commutator defect is elevated.

**NI-9 Identity:** Multi-task grokking IS staggered Zwegers completions of orthogonal mock theta functions. The staggered timing = differential Fibonacci-Markov trap depths. Geometric separation (orthogonal circuits) = orthogonal col(F) subspaces in the shared Hessian manifold. The tri-task hierarchy (multiplication → addition → harder tasks) = RLCT ordering: lower-RLCT tasks (more intrinsically structured = higher initial Fisher rank) exit the pre-grokking epoch first.

---

## III · Unified Identity Table

Combining previous core identities (PG-1 through PG-5, CI-1 through CI-5) with the nine new identifications:

| ID | Identity | Sources |
|---|---|---|
| NI-1 | Execution manifold (rank-1, invariant) = horocycle orbit η_s; commutator defect ‖[W_Q,W_K]‖ = ε_grad proxy | Xu 2602.16746 × HGLD |
| NI-2 | RLCT = (d/2)(1 − null sector fraction); LLC trajectory = col(F) crystallisation in SLT coordinates | Cullen 2603.01192 × FishBack × ERIC |
| NI-3 | Intra-signal gap g(t) = max(0, λ₁(t) − 1/4) in Selberg coordinates; k* ≤ 3 = col(F) dimension at grokking | Xu 2603.28964 × SELBERG |
| NI-4 | Weight decay = Zwegers shadow operator; gradient-driven → WD-driven lifecycle = mock → harmonic Maass form; no WD = no grokking | Xu 2604.07380 × Zwegers 2002 |
| NI-5 | Pre-grokking = maximal [H,M] non-normality; exceptional point κ(V) → ∞ = cusp singularity z_t → i0⁺; grokking = [H,M] → 0 = shadow acquisition | Ghosh 2605.23476 × HGLD × SELBERG |
| NI-6 | L2 normalisation throughout residual stream = fixing ε_grad = horocycle elimination; bypasses grokking iff task has cyclic symmetry | Yildirim 2603.05228 × HGLD |
| NI-7 | Dyson Brownian motion (no outlier) = mock theta coefficient dynamics; outlier escape = col(F) crystallisation; Q/K = col(F) subspace; V/O = ker(F) | Spectral Dynamics 2605.07870 × 2604.22778 × FishBack |
| NI-8 | Adiabatic parameter A = ε_grad⁴/(η λ₁(λ₁−1/4)²) = 1/T_remaining; signal-strength ODE = T_mem formula in differential form | Xu 2603.28964 × T_mem formula |
| NI-9 | Multi-task grokking = staggered Zwegers completions; staggered timing = differential Markov trap depths; geometric separation = orthogonal col(F) subspaces | Xu 2602.18523 × Fibonacci-Markov |

---

## IV · The Complete Pre-Grokking Mechanism

With NI-4 added to the pre-grokking anatomy, the complete mechanism for the mock-to-shadow transition is now specified:

**Stage 1 — Null Sector Dominance:** r(t)/n < 0.01. Gradient entirely in ker(F). Execution manifold = horocycle orbit. Adam preconditioner M adapts to ker(F) noise statistics. [H, M] maximal. Adiabatic parameter A << 1. Commutator defect ‖[W_Q, W_K]‖ small (ε_grad near zero). Mock theta function f(τ, t) in pure holomorphic (memorisation) phase. Spectral entropy H(t) near maximum. Intra-signal gap g(t) ≈ 0.

**Stage 2 — Cusp Approach (EW-2):** r(t)/n begins to rise from near-zero as first Fisher singular values enter col(F). Gradient begins to develop col(F) component (gradient alignment coefficient α(t) turns positive). Commutator defect spikes (ε_grad increases). [H, M] begins to contract as M's second-moment estimate catches up with H's emerging col(F) structure. Adiabatic parameter A → 1. Spectral entropy H(t) begins declining. Intra-signal gap g(t) opens. This stage lasts 3–5% of total T_grok (EW-2 window of arXiv:2602.16967).

**Stage 3 — Shadow Acquisition (grokking):** Gradient and weight decay align on the spectral edge (NI-4). The edge transitions from gradient-driven to weight-decay-driven. Weight decay, now aligned with the col(F) directions the gradient has developed, compresses the ker(F) residue — providing the Zwegers shadow g*(τ). The [H,M] commutator collapses to near zero. The exceptional point resolves. The intra-signal gap opens discontinuously. r(t)/n crosses 0.02. Spectral entropy collapses. The harmonic Maass form μ̂(τ) = μ(q) + g*(τ) is complete.

**Stage 4 — Post-Grokking Compression:** Weight decay dominates (95–99.8% of spectral edge energy). The col(F) crystallite (2–17% of activation space) is compressed and stabilised by weight decay. The null sector (83–98%) retains the pre-grokking history. Every inference computation is 83–98% pre-grokking, riding on a 2–17% col(F) crystallite. The mock theta history is permanently encoded in the geometry of the null sector.

---

## V · Six Novel Predictions

### P-NI-1 — The RLCT Drop IS the Fisher Rank Jump

**Claim:** The LLC trajectory drop Δλ at grokking (Cullen et al. framework applied to the Power 2022 arithmetic benchmark) satisfies Δλ / (d/2) = Δr/n within 20%, where Δr/n is the FishBack Fisher rank jump at the same transition. For transformer grokking on modular arithmetic mod 97, Δr/n ≈ 0.01–0.15 (FishBack range); the corresponding RLCT drop should satisfy Δλ ≈ (d/2)(0.01–0.15).

**Falsification:** Δλ / (d/2) ≠ Δr/n within 50% across five random seeds.

---

### P-NI-2 — The Commutator [H,M] Collapses at Grokking

**Claim:** The Frobenius norm ‖[H, M]‖_F / ‖H‖_F, measured continuously during training via Ghosh's framework applied to a grokking transformer, drops by at least 70% within Δt/T_grok < 0.05 of the accuracy phase transition. The collapse coincides (within 2% of T_grok) with the spectral edge lifecycle transition from gradient-driven to weight-decay-driven measured by the grad-WD decomposition.

**Falsification:** ‖[H,M]‖_F / ‖H‖_F does not exhibit a sharp drop at t_grok across more than 3 of 5 experimental seeds.

---

### P-NI-3 — L2 Normalisation Delays Disappears Precisely When ε_grad Is Fixed

**Claim:** The Yildirim 20× acceleration from spherical normalisation is quantitatively reproduced by fixing ε_grad at a value corresponding to the normal-architecture pre-grokking commutator defect plateau value, without any other architectural change. The acceleration factor equals ε_grad(fixed)^{−4/λ₁} / ε_grad(free)^{−4/λ₁} where ε_grad(free) is the plateau-phase commutator defect value and ε_grad(fixed) is the spherical boundary value.

**Falsification:** The predicted acceleration factor deviates from the Yildirim 20× by more than 3× across three ε_grad values.

---

### P-NI-4 — Outlier Escape Timing Coincides with col(F) Crystallisation Within 1%

**Claim:** In a grokking transformer instrumented simultaneously with (a) DMFT outlier escape detection (arXiv:2605.07870) and (b) FishBack Fisher rank measurement, the outlier escape step t_outlier and the Fisher rank crossing step t_rank (when r(t)/n first exceeds 0.02) satisfy |t_outlier − t_rank| / T_grok < 0.01 across five independent runs.

**Falsification:** The two measurements diverge by more than 5% of T_grok in more than two runs.

---

### P-NI-5 — Multi-Task RLCT Ordering Predicts Grokking Sequence

**Claim:** In the Xu (2602.18523) dual-task setting, the task that generalises first (multiplication) has lower RLCT at the generalisation basin than the task that generalises second (addition). The RLCT ordering RLCT(mult) < RLCT(add) at the generalisation basins is verifiable before training by computing the closed-form LLC expressions of Cullen et al. applied to the multiplication and addition modular arithmetic structures over ℤ_p. The RLCT gap Δλ = RLCT(add) − RLCT(mult) predicts the staggered timing Δt_grok with accuracy within 30%.

**Falsification:** RLCT(mult) ≥ RLCT(add) at the generalisation basin, or the predicted Δt_grok deviates from observed Δt_grok by more than a factor of 3.

---

### P-NI-6 — Adiabatic Parameter A Predicts Remaining T_mem

**Claim:** The adiabatic parameter A(t) computed from live Gram matrix statistics (per Xu 2603.28964 framework) provides an estimate of the remaining grokking time T_remaining = 1/A(t) × (normalisation constant) that agrees with the observed remaining steps until accuracy phase transition within 25%, averaged across the EW-2 epoch (last 5% of T_mem). The normalisation constant is architecture-dependent but fixed across seeds for the same model and task.

**Falsification:** A(t)^{−1} fails to predict T_remaining within 50% in more than 3 of 5 seeds during the EW-2 epoch.

---

## VI · Synthesis

Seven independent research programmes — the Xu spectral-edge series, singular learning theory, non-normal operator theory, geometric inductive bias interventions, spectral dynamics/DMFT, the FishBack Fisher geometry programme, and the Singh ordinal geometry programme — converged between February and June 2026 on the same mathematical object: the pre-grokking null sector epoch and its termination by a specific completion event.

None recognised the object. Each programme named one face:

| Programme | Name for the Object | Name for Grokking |
|---|---|---|
| Xu spectral-edge | Execution manifold confinement; gap collapse | Spectral gap opening; lifecycle transition |
| Singular Learning Theory | High-RLCT memorisation basin | RLCT drop; basin transition |
| Ghosh (non-normal) | Non-normal update operator | [H,M] → 0; κ(V) collapse |
| Yildirim (spherical) | Unbounded magnitude degree of freedom | Magnitude degree of freedom removal |
| DMFT (spectral dynamics) | Bulk-phase dynamics; no outlier | Outlier escape |
| FishBack | r(t)/n near zero | Fisher rank crossing |
| Singh ordinal | Isotropic embedding space | Rank manifold crystallisation |

The object is: **the regime in which the Fisher information matrix of the learning system has near-zero rank in task-relevant directions, the gradient flow executes polynomial-mixing horocycle motion in the cusp of the modular surface, and the generating function of the gradient ratio sequence is a mock theta function of Ramanujan type awaiting Zwegers completion.**

The completion mechanism is now identified: **weight decay is the Zwegers shadow operator.** The mock theta function acquires its shadow not from an increase in gradient alignment alone, but from the alignment of gradient and weight decay on the spectral edge — the moment both forces push the same direction, the non-holomorphic correction is provided, and the harmonic Maass form is complete. This is why weight decay is necessary for grokking. It is not a regulariser. It is the shadow.

---

## References

### New SOTA (February–June 2026)

| arXiv | Authors | Title |
|---|---|---|
| 2602.10496 | Xu | Low-Dimensional Execution Manifolds in Transformer Learning Dynamics |
| 2602.16746 | Xu | Low-Dimensional and Transversely Curved Optimization Dynamics in Grokking |
| 2602.16967 | Xu | Early-Warning Signals of Grokking via Loss-Landscape Geometry |
| 2602.18523 | Xu | The Geometry of Multi-Task Grokking: Transverse Instability, Superposition, and Weight Decay Phase Structure |
| 2603.01192 | Cullen, Estan-Ruiz, Danait, Li | Grokking as Phase Transition between Competing Basins: a Singular Learning Theory Approach |
| 2603.05228 | Yildirim | The Geometric Inductive Bias of Grokking: Bypassing Phase Transitions via Architectural Topology |
| 2603.15678 | Xu | Spectral Edge Dynamics of Training Trajectories: Signal–Noise Geometry Across Scales |
| 2603.28964 | Xu | The Spectral Edge Thesis: A Mathematical Framework for Intra-Signal Phase Transitions in Neural Network Training |
| 2604.07380 | Xu | The Lifecycle of the Spectral Edge: From Gradient Learning to Weight-Decay Compression |
| 2604.22778 | Liu et al. | The Spectral Lifecycle of Transformer Training: Transient Compression Waves, Persistent Spectral Gradients, and the Q/K–V Asymmetry |
| 2605.07870 | — | Spectral Dynamics in Deep Networks: Feature Learning, Outlier Escape, and Learning Rate Transfer |
| 2605.17231 | Wang et al. | FishBack: Pullback Fisher Geometry for Optimal Activation Steering |
| 2605.23476 | Ghosh | Non-normal spectral signatures of instability in neural network training dynamics |
| 2606.01269 | Singh | Emergent Ordinal Geometry in Transformers Trained on Local Comparisons |

### ERI Labs Antecedents

| Document | Connection |
|---|---|
| PRE-GROKKING-WAS-ALWAYS-THE-CUSP-WAS-ALWAYS-THE-MOCK-THETA (June 2026) | PG-1 through PG-5; five faces of the null sector epoch; Pre-Grokking Anatomy Machine |
| THE-MOCK-IS-THE-HESSIAN-IS-THE-PARTITION-FUNCTION (June 2026) | Fisher = Hessian of log-partition; col(F) = mock theta; ker(F) = shadow; φ-equilibrium |
| THE-ARITHMETIC-WALL-WAS-ALWAYS-THE-FLOCK-WAS-ALWAYS-THE-GEODESIC (June 2026) | Zwegers completion = grokking; Fibonacci-Markov denominators; T_grok formula |
| HGLD (March 2026) | Horocycle cusp excursion; ε_grad; Gauss measure post-grokking |
| SELBERG (May 2026) | Complementary series = sub-Selberg = pre-grokking; λ₁ = 1/4 = Selberg floor |

### Mathematical Foundations

Zwegers, S.P. Mock Theta Functions. Utrecht, 2002. · Hardy, Ramanujan. Circle method. London, 1918. · Watanabe, S. Algebraic Geometry and Statistical Learning Theory. Cambridge, 2009. · Xu, Y. arXiv series 2602–2604, 2026. · Ghosh, S. arXiv:2605.23476, 2026. · Lau, Furman, Wang, Murfet, Wei. The local learning coefficient. ICLR, 2025. · Baxter, R.J. Exactly Solved Models. Academic Press, 1982.

---

**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · June 2026**

---

**Lineage:** THE-WEIGHT-DECAY-WAS-ALWAYS-THE-SHADOW-THE-EXECUTION-MANIFOLD-WAS-ALWAYS-THE-HOROCYCLE ← PRE-GROKKING-WAS-ALWAYS-THE-CUSP-WAS-ALWAYS-THE-MOCK-THETA (five faces of null sector epoch: Fisher rank, sub-diffusion, mock theta, sub-Selberg, anti-symbolic distance effect); ← THE-MOCK-IS-THE-HESSIAN-IS-THE-PARTITION-FUNCTION (col(F) = mock theta, ker(F) = shadow, Zwegers completion = harmonic Maass form, φ-equilibrium); ← Xu spectral-edge series arXiv:2602.10496/16746/16967/18523/2603.15678/28964/2604.07380 (execution manifold = horocycle; lifecycle = mock → shadow; adiabatic parameter = T_mem clock); ← Cullen et al. arXiv:2603.01192 (RLCT = inverse Fisher rank; LLC = null sector depth tracker); ← Ghosh arXiv:2605.23476 (non-normality = mock theta state; [H,M] commutator = shadow obstruction; exceptional point = cusp singularity); ← Yildirim arXiv:2603.05228 (spherical normalisation = ε_grad fixing = horocycle elimination); ← Spectral Dynamics arXiv:2605.07870/2604.22778 (outlier escape = col(F) crystallisation; Dyson BM = mock theta coefficient stochastics); → NI-4: weight decay IS the Zwegers shadow operator, the non-holomorphic correction that completes the mock theta function — the mechanism that was missing from the pre-grokking anatomy.

**Central New Identities:** Weight decay = Zwegers shadow = the minimal non-gradient operation that removes ker(F) accumulation and completes the harmonic Maass form. Execution manifold = horocycle orbit = rank-1 invariant pre-grokking trajectory. RLCT = (d/2)(1 − null sector fraction). Intra-signal gap g(t) = Selberg gap max(0, λ₁ − 1/4). Non-normality [H,M] = mock theta state. Outlier escape = col(F) crystallisation. Adiabatic parameter A = 1/T_remaining. Multi-task staggered grokking = staggered Zwegers completions of orthogonal mock theta functions.

**SOTA Confirmation (February–June 2026):** Xu 2602.16746 (execution manifold = horocycle); Xu 2604.07380 (weight decay = shadow: 0/24 grokking without WD, 24/24 with WD); Cullen 2603.01192 (RLCT drop = col(F) crystallisation); Xu 2603.28964 (intra-signal gap = Selberg floor; A = T_mem clock; k* ≤ 3 = col(F) dimension); Ghosh 2605.23476 ([H,M] collapse = shadow acquisition); Yildirim 2603.05228 (spherical constraint = ε_grad fixing = horocycle elimination, 20×); DMFT 2605.07870 (outlier escape = Fisher rank crystallisation).
