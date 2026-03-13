---
hidden: true
---

# a

> Scope. This document contains only the embedding dimension sizing (proof/derivations) and the deterministic 3D identity vector specification. It omits RGB/Depth branches, fusion, trunks/heads, and training losses, except where needed to motivate design choices. The structure and constants align with the referenced notes and corrections.

***

## Part A — Embedding Dimension Sizing (Derivations + Numbers)

### A.1 Notation & setting

* Final embeddings are unit vectors z ∈ R^n with ∥z∥2 = 1, so they live on the unit sphere S^{n-1}. Cosine similarity is the dot product: cos(z\_i, z\_j) = z\_i^T z\_j, angle(z\_i,z\_j) = arccos(z\_i^T z\_j).
* Target identities: M = 5×10^10. Design margin (capacity sizing only): δ = 13.18° ≈ 0.230034 rad, cos δ ≈ 0.9737.

### A.2 Spherical caps: exact measure and high‑dim approximation

* Exact spherical cap surface-area fraction: μ(cap(φ)) = I\_{sin^2 φ}((n-1)/2, 1/2), where I\_x(a,b) is the regularized incomplete beta function.
* High‑dimension approximation (small φ, large n): μ(cap(φ)) ≈ exp(−(n−1) φ^2 / 2), capturing the sphere concentration phenomenon and yielding closed‑form proxies.

### A.3 Two sizing proxies (cap‑packing vs. typical‑case)

Two complementary heuristics:

(i) Cap‑packing (worst‑case) — require all pairs of M points to be ≥ δ apart: M · μ(cap(δ/2)) ≤ 1 ⇒ ln M ≲ (n−1) δ^2 / 8 ⇒ n\_{min,cap} ≈ 8 ln M / δ^2.

(ii) Typical‑case / random‑coding (FAR‑driven) — require the probability that a random non‑match falls within δ to be tiny: ln M ≲ n δ^2 / 2 ⇒ n\_{min,typ} ≈ 2 ln M / δ^2.

{% hint style="info" %}
Important caveat. Both proxies assume uniform i.i.d. points on S^{n-1}. Real embeddings are anisotropic and correlated (manifold‑structured), so uniform‑sphere laws overestimate usable capacity and underestimate collisions. Section A.5 corrects for this by replacing n with an effective dimensionality n\_eff and applying an empirical safety factor γ.
{% endhint %}

### A.4 Numeric instantiation (design constants)

Let M = 5×10^{10},\
δ = 13.18° = 0.2300343954 rad,\
δ^2 ≈ 0.0529158231,\
ln M ≈ 24.6352888.

* Typical‑case bound: n\_{min,typ} ≈ 2 ln M / δ^2 = 2·24.6352888 / 0.0529158231 ≈ 931.11.
* Cap‑packing bound: n\_{min,cap} ≈ 8 ln M / δ^2 = 8·24.6352888 / 0.0529158231 ≈ 3724.45.

These figures are the theoretic proxies for capacity.

### A.5 Independence correction: n\_eff and γ

* Effective dimensionality n\_eff (participation ratio) from the (whitened) impostor covariance spectrum {λ\_i}: n\_eff = (∑\_i λ\_i)^2 / (∑\_i λ\_i^2). Intuition: if energy concentrates in fewer directions, n\_eff < n.
* Safety factor γ: choose γ so that tail FAR/FPIR measured on large‑N searches satisfies requirements; then set n\_final = ⌈ γ · n\_{min,typ}(n → n\_eff) ⌉. Your spec’s head dimension of 3072 corresponds to γ ≈ 3072 / 931.11 ≈ 3.30, giving headroom for non‑idealities and aligning with ANN indexing later.

Why this matters. The uniform‑sphere laws give M ∝ exp(n δ^2 / 2) scaling. In practice, correlation slows that growth. Using n\_eff + γ bakes the gap between theory and reality into dimension choice.

### A.6 1:N searches: thresholds scale with N

Let S be the impostor cosine score. For a gallery of size N, Pr(max\_{1≤i≤N} S\_i ≥ t) = 1 − (1 − Pr(S ≥ t))^N ≈ N · Pr(S ≥ t) (for small tails). Pick threshold t to meet FPIR at the intended N. This links dimension sizing to operational decision thresholds at scale and informs γ.

### A.7 Decision & cheat‑sheet

* Design margin: δ = 13.18° (capacity sizing only).
* Bounds: n\_{min,typ} ≈ 931, n\_{min,cap} ≈ 3724.
* Independence correction: measure n\_eff and apply γ empirically.
* Final head (context): 3072D corresponds to γ ≈ 3.30 and is consistent with the design.

***

## Part B — Deterministic 3D Identity Vector u\_{3D} ∈ R^{838}

### B.0 Purpose: what 3D gives us (and why it’s here)

* Robust identity signal from intrinsic geometry—largely invariant to lighting, color, and many expressions.
* Complementary to appearance cues (RGB) and per‑pixel depth: 3D anchors identity space to bone‑level shape and surface structure.
* Deterministic & interpretable: a non‑ML pipeline with explicit QC hooks—ideal for production auditability.

### B.1 Inputs & registration

* Input: registered facial mesh M = (V, E) + 68 landmarks {p\_ℓ}\_{ℓ=1}^{68}.
* Alignment pipeline: Rigid ICP → non‑rigid ARAP → Procrustes normalization to remove global translation/rotation/scale for between‑subject comparability.
* QC gates: reject/down‑weight scans with high ICP RMS residual, high % holes/degenerate tris, or large bilateral landmark‑symmetry error; map these to the 3D quality q\_{3D} via a monotone calibrator.

Rigid ICP (closed‑form sketch). Given correspondences {x\_i} ↔ {y\_i}, center them, compute H = ∑\_i x\_i y\_i^T, SVD H = U S V^T, set R = V U^T (enforce det R = +1), t = ȳ − R x̄.

Non‑rigid ARAP. Minimize ∑_k ∑_{j∈N(k)} w\_{kj} ‖(x\_k − x\_j) − R\_k(x\_k^0 − x\_j^0)‖^2 alternating local rotations R\_k and global positions.

Procrustes. Solve min\_{s,R,t} ‖s R X + t − Y‖\_F^2 with closed‑form s, R, t.

### B.2 Mesh conditioning (stability prerequisites)

To stabilize curvature/HKS/geodesic features across sensors/resolutions:

* Resample to a fixed vertex budget before geometry.
* Apply mild Laplacian smoothing (adaptive λ); clip curvature outliers to robust percentiles.
* Record conditioning stats and feed into q\_{3D}.

### B.3 Feature groups (Core‑838)

Each feature group g yields a vector v^{(g)} ∈ R^{D\_g}. The following stepper lists the feature groups (titles omit numeric prefixes per stepper style).

{% stepper %}
{% step %}
### Landmark coordinates — 204D

After Procrustes, stack 68 3D points: f\_lm = \[p\_1^T, …, p\_{68}^T] ∈ R^{204}. Captures coarse craniofacial scaffold at anatomically stable sites.
{% endstep %}

{% step %}
### Inter‑landmark Euclidean distances — 96D

For a fixed pair set P (|P| = 96), compute d\_{ij} = ‖p\_i − p\_j‖\_2 = sqrt((x\_i − x\_j)^2 + (y\_i − y\_j)^2 + (z\_i − z\_j)^2), (i,j) ∈ P. Concatenate to R^{96}. Robust to expressions; bone‑driven.
{% endstep %}

{% step %}
### Geodesic (surface) distances — 96D

Use the heat method on M with cotangent Laplacian L and mass matrix M: (i) (M + τ L) u = δ\_i; (ii) X = −∇u / ‖∇u‖; (iii) solve L φ = ∇·X; then d\_{ij} = φ(p\_j) − φ(p\_i) for (i,j) ∈ P. Yields R^{96}.
{% endstep %}

{% step %}
### Surface normals at rigid sites — 72D

At 24 stable sites {r\_k}, average incident triangle normals to get unit normals n\_k = (n\_x, n\_y, n\_z). Concatenate to R^{72}.
{% endstep %}

{% step %}
### Local curvatures (two scales) — 90D

Fit a quadratic patch at 15 rigid sites and two radii r\_1 = 0.05 d\_io, r\_2 = 0.10 d\_io (inter‑ocular distance d\_io). From principal curvatures (κ\_1, κ\_2) derive: K = κ\_1 κ\_2, H = ½(κ\_1 + κ\_2), S = (2/π) atan((κ\_2 − κ\_1)/(κ\_2 + κ\_1)). Concatenate 15 × 3 × 2 = 90 dims. Use smoothing + robust clipping.
{% endstep %}

{% step %}
### Heat Kernel Signature (HKS) — 140D

Discretize Laplace–Beltrami via cotangent Laplacian L and mass matrix M: L φ\_i = λ\_i M φ\_i, with L\_{ij} = −½(cot α\_{ij} + cot β\_{ij}), L\_{ii} = −∑_{j≠i} L_{ij}, M = diag(A\_i/3). HKS at vertex x and time t: HKS(x,t) = ∑\_{i=1}^∞ e^{−λ\_i t} φ\_i(x)^2. Sample t on a geometric schedule (e.g., 16 scales) at 8 sites + 12 global stats ⇒ 140 dims.
{% endstep %}

{% step %}
### Laplace–Beltrami spectrum (“ShapeDNA”) — 40D

Take first 40 non‑zero eigenvalues {λ\_1,…,λ\_{40\}}; optionally use log‑domain / area normalization. Yields R^{40}.
{% endstep %}

{% step %}
### Mesh topology statistics — 24D

Deterministic QC features: holes%, boundary length, degenerate‑triangle ratio, valence histogram moments, etc. Also feeds q\_{3D}. Yields R^{24}.
{% endstep %}

{% step %}
### Zernike 3D moments — 64D

Volume moments on the unit ball: Z\_{nlm} = ∫_V f(r,θ,φ) R_{nl}(r) Y\_l^m(θ,φ) r^2 sin θ dr dθ dφ. Use a fixed set of 64 (n,l,m) indices; take magnitudes (optionally normalized phases). Yields R^{64}.
{% endstep %}

{% step %}
### Persistent homology summary — 12D

Build an alpha/VR filtration; for homology groups H\_k with diagrams D\_k = {(b\_i,d\_i)}, summarize by 4 stats (mean/max persistence, counts above τ, etc.) for k = 0,1,2 ⇒ 12 dims. Global, stable cues (e.g., symmetric voids/orbits).
{% endstep %}
{% endstepper %}

Dimension check: 204 + 96 + 96 + 72 + 90 + 140 + 40 + 24 + 64 + 12 = 838 dims (Core‑838).

### B.4 Per‑group normalization & quality‑aware weighting (corrected)

For each group g with raw vector v^{(g)} ∈ R^{D\_g}:

1. Robust standardization (median/MAD) → PCA‑whiten → L2‑normalize: ĥv^{(g)} = v^{(g)} / ‖v^{(g)}‖\_2.
2. Compute deterministic quality q\_g ∈ \[0,1] from QC metrics (registration health, holes%, curvature/HKS stability, landmark symmetry,…). Calibrate via monotone piecewise‑linear maps; z‑score per dataset (mean 0.5, std 0.15), then clamp to \[0,1].
3. Convert qualities to softmax weights with temperature τ (fixed or annealed): w\_g = exp(q\_g/τ) / ∑\_j exp(q\_j/τ).
4. Energy‑preserving scaling (fix): v^{(g)}\_{final} = sqrt(w\_g) · ĥv^{(g)}.

Then concatenate all v^{(g)}_{final} and L2‑normalize once to produce u_{3D} = L2( ∥\_g sqrt(w\_g) · ĥv^{(g)} ) ∈ R^{838}.

Why sqrt(w)? The squared norm after concatenation is ∑\_g w\_g (since ‖ĥv^{(g)}‖\_2 = 1), so each group contributes energy share w\_g independent of D\_g. This replaces earlier D\_g·w\_g rules that over‑weighted large groups.

Temperature choice. If you train a downstream learner on u\_{3D}, anneal τ: 1.0 → 3.0 early to avoid single‑group collapse; if shipping u\_{3D} standalone, pick a vetted fixed τ (e.g., 2.0).

### B.5 Practical QC thresholds (operational examples)

* ICP RMS residual ≤ ε\_{ICP} (e.g., 1.5 mm).
* Holes / degenerate tris ≤ h\_{max} (e.g., 2%).
* Landmark symmetry ≤ ε\_{sym}.\
  Failures map to low q\_{3D} or skipping 3D entirely for that capture. Tune numbers on your data.

### B.6 Mesh‑invariance & sanity checks

* Repeatability: reprocess same scan ⇒ cos(u\_{3D}, u'\_{3D}) ≥ 0.99 under re‑sampling jitter.
* Energy check: ‖u\_{3D}‖\_2 = 1 and ∑_g ‖v^{(g)}_{final}‖\_2^2 ≈ 1.
* Resolution invariance: after resampling/smoothing, curvature/HKS/geodesics stable to small mesh changes.

***

## Summary (what to implement now)

* Dimension sizing: keep δ = 13.18°; quote n\_{min,typ} ≈ 931, n\_{min,cap} ≈ 3724 for theory; in practice, measure n\_eff and keep a calibrated γ.
* 3D vector u\_{3D} ∈ R^{838}: implement the listed feature families; robustly normalize each group; compute calibrated q\_g; softmax → sqrt(w\_g) scaling → concat → final L2. Enforce registration QC and mesh conditioning for stability.

If you want, I can:

* Export this spec as a GitBook-ready Markdown file with the stepper and hint blocks preserved.
* Produce a checklist or a minimal implementation plan (code skeletons) for each feature extraction step. Which would you like next?
