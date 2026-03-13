---
hidden: true
icon: user-robot-xmarks
---

# Machine learning

### Part A — Embedding Dimension Sizing (Derivations + Numbers)

#### A.1 Notation & setting

* Final embeddings are unit vectors ( $$z \in \mathbb{R}^n$$ ) with $$(|z|_2 = 1)$$, so they live on the unit sphere ( $$S^{n-1}$$ ). Cosine similarity is the dot product.

$$
\cos(z_i, z_j) ;=; z_i^\top z_j,\qquad \angle(z_i,z_j) ;=; \arccos(z_i^\top z_j)
$$

* We want to support up to ( $$M=5\times10^{10}$$ ) identities. We size (n) using a **design margin** ( $$\delta$$ ) that is **not** a runtime threshold; it is a conservative angle used for capacity calculations. Your spec adopts ( $$\delta = 13.18^\circ \approx 0.230034\ \text{rad}$$ ) with ( $$\cos\delta \approx 0.9737$$ ).

#### A.2 Spherical caps: exact measure and high‑dim approximation

* A spherical cap of angular radius (\varphi) has **exact** surface‑area fraction: \[  $$\mu(\text{cap}(\varphi)) ;=; I_{\sin^2!\varphi}!\Big(\frac{n-1}{2}, \frac{1}{2}\Big)$$  ] where ( $$I_x(a,b)$$ ) is the **regularized incomplete beta function**.
* For small ( $$\varphi$$ ) and large (n), a standard **high‑dimension** approximation is   $$\mu(\text{cap}(\varphi)) ;\approx; \exp!\Big(-\tfrac{(n-1),\varphi^2}{2}\Big)$$   This captures the sphere’s concentration phenomenon and yields clean, closed‑form proxies.&#x20;

#### A.3 Two sizing proxies (cap‑packing vs. typical‑case)

We consider two classical (complementary) heuristics:

**(i) Cap‑packing (worst‑case)** — require **all pairs** of (M) points to be ( $$\ge \delta$$ ) apart. A standard bound is&#x20;

$$
M \cdot \mu(\text{cap}(\delta/2)) \le 1 \Rightarrow\ln M \lesssim \frac{(n-1)\delta^2}{8} \Rightarrow n_{\min,\text{cap}} \approx \frac{8\ln M}{\delta^2}.
$$

**(ii) Typical‑case / random‑coding (FAR‑driven)** — require the probability that **a random non‑match** falls within (\delta) to be tiny. A common surrogate is&#x20;

$$
\ln M \lesssim \frac{n,\delta^2}{2} \Rightarrow n_{\min,\text{typ}} \approx \frac{2\ln M}{\delta^2}.
$$

> **Important caveat (made explicit).** Both proxies implicitly assume **uniform i.i.d.** points on $$(S^{n-1})$$. Real embeddings are **anisotropic and correlated** (manifold‑structured), so uniform‑sphere laws **overestimate** usable capacity and **underestimate** collisions. We correct for this in $$§A.5$$ by (i) replacing (n) with an **effective dimensionality** ( $$n_\text{eff}$$ ) and (ii) applying an empirical **safety factor** ( $$\gamma$$ ) calibrated on tail FAR at large (N).&#x20;

#### A.4 Numeric instantiation (our design constants)

Let&#x20;

$$
M = 5\times 10^{10},\qquad \delta = 13.18^\circ = 0.2300343954\ \text{rad},\qquad
$$

$$
\delta^2 \approx 0.0529158231,\qquad \ln M = \ln(5\times10^{10}) \approx 24.6352888.
$$

&#x20; Then

* **Typical‑case bound**: \[ $$n_{\min,\text{typ}} ;\approx; \frac{2\ln M}{\delta^2} ;=; \frac{2\cdot 24.6352888}{0.0529158231} ;\approx; \boxed{931.11}.$$ ]
* **Cap‑packing bound**: \[ $$n_{\min,\text{cap}} ;\approx; \frac{8\ln M}{\delta^2} ;=; \frac{8\cdot 24.6352888}{0.0529158231} ;\approx; \boxed{3724.45}.$$  ] These are the same figures presented in your spec.&#x20;

#### A.5 Independence correction: ( $$n_\text{eff}$$ ) and ( $$\gamma$$ )

* **Effective dimensionality** ($$n_\text{eff}$$) from the **participation ratio** of the (whitened) impostor covariance spectrum ( $${\lambda_i}$$ ): \[ $$n_\text{eff} ;=; \frac{\big(\sum_i \lambda_i\big)^2}{\sum_i \lambda_i^2}.$$] Intuition: if the energy is concentrated in fewer directions, ( $$n_\text{eff} < n$$ ).&#x20;
* **Safety factor** ($$\gamma$$): choose ($$\gamma$$) so that tail **FAR/FPIR** measured on large‑(N) searches satisfies requirements; then set \[ $$n_\text{final} = \Big\lceil \gamma \cdot n_{\min,\text{typ}}\big(n!\to!n_\text{eff}\big)\Big\rceil.$$ ] Your spec’s head dimension choice of **3072** corresponds to ( $$\gamma \approx \tfrac{3072}{931.11}\approx \mathbf{3.30}$$ ), giving generous headroom for non‑idealities while aligning with ANN indexing later.&#x20;

> **Why this matters.** The “uniform sphere” laws give the elegant ( $$M \propto e^{n\delta^2/2}$$ ) scaling. In practice, correlation **slows** that growth. Using ($$n_\text{eff}$$) + ($$\gamma$$) bakes the gap between theory and reality into the dimension choice rather than assuming it away.&#x20;

#### A.6 1:N searches: thresholds scale with (N)

Let (S) be the **impostor** cosine score. For a gallery of size (N),

$$
\Pr\big(\max_{1\le i\le N} S_i \ge t\big) = 1 - \big(1 - \Pr(S \ge t)\big)^N \approx N,\Pr(S\ge t)\quad(\text{small tails}).
$$

&#x20;Pick threshold (t) to meet FPIR at the intended (N). This is the operational link between **dimension sizing** and **decision thresholds** at scale; it also informs the choice of ($$\gamma$$).&#x20;

#### A.7 Decision & cheat‑sheet

* **Design margin:** ( $$\delta=13.18^\circ$$ ) (capacity sizing only).
* **Bounds:** ( $$n_{\min,\text{typ}}\approx 931), (n_{\min,\text{cap}}\approx 3724$$ ).
* **Independence correction:** use ($$n_\text{eff}$$) + ($$\gamma$$) (empirical).
* **Final head (context):** **3072D** in our full system corresponds to ( $$\gamma\approx 3.30$$) and is consistent with the spec.&#x20;

***

### Part B — Deterministic 3D Identity Vector ( $$u_{\mathbf{3D}}\in\mathbb{R}^{838}$$ )

#### B.0 Purpose: what 3D gives us (and why it’s here)

* **Robust identity signal** from **intrinsic geometry**—largely invariant to lighting, color, and many expressions.
* **Complementary** to appearance cues (RGB) and per‑pixel depth: 3D anchors the identity space to **bone‑level** shape and surface structure.
* **Deterministic & interpretable:** a non‑ML pipeline with explicit QC hooks—ideal for production auditability. These were core motivations in your spec.

B.1 Inputs & registration

* **Input:** registered facial mesh ( $$\mathcal{M}=(\mathcal{V},\mathcal{E})) + 68 landmarks ({p_\ell}_{\ell=1}^{68}$$ ).
* **Alignment:** **Rigid ICP** → **non‑rigid ARAP** → **Procrustes** normalization to remove global translation/rotation/scale for between‑subject comparability.
* **QC gates:** reject/down‑weight scans with high **ICP RMS residual**, high **% holes/degenerate tris**, or large **bilateral landmark‑symmetry** error; map these to the 3D quality ( $$q_\text{3D}$$ ) via a **monotone** calibrator.&#x20;

**Rigid ICP (closed‑form sketch).** Given correspondences ( $${x_i}\leftrightarrow{y_i}$$ ), center them, compute .

$$
(H=\sum_i x_i y_i^\top), SVD (H=USV^\top), set (R=VU^\top) (enforce (\det R=+1)), (t=\bar y - R\bar x)
$$

**Non‑rigid ARAP.** Minimize $$(\sum_k\sum_{j\in \mathcal{N}(k)} w_{kj},| (x_k-x_j) - R_k(x_k^0-x_j^0)|^2)$$ alternating local rotations (R\_k) and global positions.\
**Procrustes.** Solve $$(\min_{s,R,t}|sRX+t-Y|_F^2)$$ with closed‑form (s,R,t). (Details as standard.)

#### B.2 Mesh conditioning (stability prerequisites)

To stabilize curvature/HKS/geodesic features across sensors/resolutions:

* **Resample** to a fixed vertex budget before geometry.
* Apply mild **Laplacian smoothing** ( $$adaptive (\lambda)$$ ); **clip** curvature outliers to robust percentiles.
* Record conditioning stats and feed into ( $$q_\text{3D}$$ ).

#### B.3 Feature groups (11 families, total 838D)

Each feature group (g) yields a vector ( $$v^{(g)}\in\mathbb{R}^{D_g}$$ ). Dimensions match your spec.&#x20;

1. **Landmark coordinates — 204D**\
   After Procrustes, stack (68) 3D points: $$[ \mathbf{f}{\text{lm}}=\big[p_1^\top,\dots,p{68}^\top\big]\in\mathbb{R}^{204}. ]$$ Captures coarse craniofacial scaffold at anatomically stable sites.
2. **Inter‑landmark Euclidean distances — 96D**\
   For a fixed pair set $$(\mathcal{P}) ((|\mathcal{P}|=96))$$, compute $$[ d_{ij}=|p_i-p_j|_2=\sqrt{(x_i-x_j)^2+(y_i-y_j)^2+(z_i-z_j)^2},\quad (i,j)\in\mathcal{P}. ]$$ Concatenate to $$(\mathbb{R}^{96})$$. Robust to expressions; bone‑driven.
3. **Geodesic (surface) distances — 96D**\
   Use the **heat method** on ( $$\mathcal{M}$$ ) with cotangent Laplacian (L) and mass matrix (M):\
   $$\begin{align*} (i) &\quad (M+\tau L)u=\delta_i \\ (ii) &\quad \mathbf{X}= -\frac{\nabla u}{|\nabla u|} \\ (iii) &\quad \text{solve } (L\phi=\nabla\cdot \mathbf{X}) \end{align*}$$;\
   then $$(d_{ij}=\phi(p_j)-\phi(p_i)) for ((i,j)\in\mathcal{P}). Yields (\mathbb{R}^{96})$$.&#x20;
4. **Surface normals at rigid sites — 72D**\
   At (24) stable sites ({r\_k}), average incident triangle normals to get unit normals $$(n_k=(n_x,n_y,n_z)). Concatenate to (\mathbb{R}^{72})$$ .&#x20;
5. **Local curvatures (two scales) — 90D**\
   Fit a quadratic patch at (15) rigid sites and two radii $$(r_1=0.05,d_\text{io}), (r_2=0.10,d_\text{io}) (inter‑ocular distance (d_\text{io}))$$. From principal curvatures ( $$(\kappa_1,\kappa_2)$$ ) derive $$[ K=\kappa_1\kappa_2,\qquad H=\tfrac{1}{2}(\kappa_1+\kappa_2),\qquad S=\frac{2}{\pi}\arctan!\frac{\kappa_2-\kappa_1}{\kappa_2+\kappa_1}. ]$$ Concatenate $$(15\times 3\times 2=90)$$ dims. Use smoothing + robust clipping as in §B.2.
6. **Heat Kernel Signature (HKS) — 140D**\
   Discretize the Laplace–Beltrami operator via cotangent Laplacian (L) and mass matrix (M): $$[ L\phi_i=\lambda_i M\phi_i,\qquad L_{ij}=-\tfrac{1}{2}(\cot\alpha_{ij}+\cot\beta_{ij}),\quad L_{ii}=-\sum_{j\neq i}L_{ij},\quad M=\mathrm{diag}(A_i/3). ]$$ The HKS at vertex (x) and time (t) is $$[ \operatorname{HKS}(x,t)=\sum_{i=1}^{\infty}e^{-\lambda_i t},\phi_i(x)^2. ]$$ Sample (t) on a geometric schedule (e.g., 16 scales) at 8 sites + 12 global stats $$(\Rightarrow 140)$$ dims.
7. **Laplace–Beltrami spectrum (“ShapeDNA”) — 40D**\
   Take first 40 **non‑zero** eigenvalues  ; optionally use log‑domain/area normalization. $$(\in\mathbb{R}^{40})$$.&#x20;
8. **Mesh topology statistics — 24D**\
   Deterministic QC features: holes%, boundary length, degenerate‑tri ratio, valence histogram moments, etc. Also feeds $$(q_\text{3D}). (\in\mathbb{R}^{24})$$.&#x20;
9. **Zernike 3D moments — 64D**\
   Volume moments on the unit ball: $$[ Z_{nlm}=\int_V f(r,\theta,\phi),R_{nl}(r),Y_l^{m}(\theta,\phi);r^2\sin\theta,dr,d\theta,d\phi. ]$$ Use a fixed set of (64) ((n,l,m)) indices; take magnitudes (and optionally normalized phases). $$(\in\mathbb{R}^{64})$$.&#x20;
10. **Persistent homology summary — 12D**\
    Build an alpha/VR filtration; for homology groups (H\_k) with diagrams $$(\mathcal{D}_k={(b_i,d_i)})$$, summarize by 4 stats (e.g., mean/max persistence, counts above ( $$\tau$$ )) for (k=0,1,2) $$(\Rightarrow 12)$$ dims. Global, stable cues (e.g., symmetric voids/orbits).&#x20;

> **Dimension check:** (204 + 96 + 96 + 72 + 90 + 140 + 40 + 24 + 64 + 12 = $$\mathbf{838}$$) dims (Core‑838), matching your spec.

#### B.4 Per‑group normalization & **quality‑aware** weighting&#x20;

For each group (g) with raw vector $$(v^{(g)}\in\mathbb{R}^{D_g})$$ :

1. **Robust standardization** (median/MAD) ( $$\rightarrow$$ ) **PCA‑whiten** ( $$\rightarrow$$ ) **L2‑normalize**: $$(\hat v^{(g)}=v^{(g)}/|v^{(g)}|_2)$$.
2. Compute deterministic **quality** ( $$q_g\in[0,1]$$ ) from QC metrics (registration health, holes%, curvature/HKS stability, landmark symmetry,…). **Calibrate** via monotone piecewise‑linear maps; **z‑score per dataset** (mean (0.5), std (0.15)), then clamp to (\[0,1]).&#x20;
3. Convert qualities to **softmax weights** with temperature $$(\tau)$$ (fixed or annealed): $$[ w_g = \frac{\exp(q_g/\tau)}{\sum_j \exp(q_j/\tau)}. ]$$
4. **Energy‑preserving scaling (fix)**: $$[ v^{(g)}{\text{final}} = \sqrt{w_g},\hat v^{(g)}. ]$$ _Then **concatenate** all_ $$(v^{(g)}{\text{final}})$$and **L2‑normalize** once to produce $$[ u_{\text{3D}} = \operatorname{L2}!\Big(\big\Vert_{g} \sqrt{w_g},\hat v^{(g)}\Big) \in \mathbb{R}^{838}. ]$$ _Why (_$$\sqrt{w}$$_)?_ The squared norm after concatenation is ( $$\sum_g w_g$$ ) (since $$(|\hat v^{(g)}|_2=1)$$), so each group contributes **energy share (** $$w_g$$**)** independent of ( $$D_g$$ ). This **replaces** the earlier ( $$D_g\cdot w_g$$ ) rule that over‑weighted large groups.&#x20;

**Temperature choice.** If you train a downstream learner on $$(u_{\text{3D}})$$ , **anneal** $$(\tau:1.0\rightarrow 3.0)$$ early to avoid single‑group collapse; if you ship $$(u_{\text{3D}})$$ standalone, pick a vetted fixed $$(\tau)$$ (e.g., 2.0).&#x20;

#### B.5 Practical QC thresholds (operational examples)

* **ICP RMS residual** $$(\le \varepsilon_{\text{ICP}})$$ (e.g., 1.5 mm).
* **Holes/degenerate tris** $$(\le h_{\max})$$(e.g., 2 %).
* **Landmark symmetry** $$(\le \varepsilon_{\text{sym}})$$.\
  Failures map to low ( $$q_\text{3D}$$ ) or skipping 3D entirely for that capture. (Tune numbers on your data.)&#x20;

#### B.6 Mesh‑invariance & sanity checks

* **Repeatability:** reprocess same scan ( $$\Rightarrow$$ ) $$(\cos(u_{\text{3D}},u'_{\text{3D}})\ge 0.99)$$ under re‑sampling jitter.
* **Energy check:** $$(|u_{\text{3D}}|2=1) and (\sum_g |v^{(g)}{\text{final}}|_2^2 \approx 1)$$.
* **Resolution invariance:** after resampling/smoothing, curvature/HKS/geodesics stable to small mesh changes.&#x20;

***

### Summary&#x20;

* **Dimension sizing:** keep ( $$\delta=13.18^\circ$$ ); for theory, quote $$(n_{\min,\text{typ}}\approx 931)$$, $$(n_{\min,\text{cap}}\approx 3724);$$ in practice, measure ( $$n_\text{eff}$$ ) and keep a calibrated (\gamma).&#x20;
* **3D vector** $$(u_{\text{3D}} \in \mathbb{R}^{838})$$ implement the 11 feature families; normalize each group; compute calibrated $$(q_g) softmax (\to) (\sqrt{w_g}) scaling (\to) concat (\to) final L2$$. Enforce registration **QC** and mesh conditioning for stability.

## RGB, Depth, Fusion & ArcFace

***

### Part C — RGB Branch $$( \mathbf{e}_{\text{RGB}} \in \mathbb{R}^{1024} )$$

#### C.1 Purpose & design goals

* Provide **appearance/texture** cues (skin, iris, brows, lips) complementary to geometry.
* Produce a **unit‑length** 1024‑D vector amenable to cosine distance and ArcFace training.
* Keep alignment consistent with Depth and 3D landmarks. Our spec uses an **InsightFace IR‑100** family backbone with **112×112** aligned crops, which we retain.

#### C.2 Pre‑processing & alignment (canonical crop)

1. **Face detection & landmarks.**  RetinaFace‑class detector to obtain 5‑ or 68‑point landmarks.
2. **Similarity transform to canonical frame.** Given source landmarks ( $$X\in\mathbb{R}^{2\times k}$$ ) and canonical template ( $$Y\in\mathbb{R}^{2\times k}$$ ), estimate scale (s), rotation (R\in SO(2)), translation ( $$t\in\mathbb{R}^2$$ ) by Procrustes:\
   $$[ \min_{s,R,t}\ |,sRX+t\mathbf{1}^\top - Y,|_F^2, \quad \Rightarrow \quad R=UV^\top,\ s=\tfrac{\mathrm{tr}(\Sigma)}{|X_c|_F^2},\ t=\bar Y - sR\bar X. ]$$ Warp the image with the 2×3 matrix $$(\begin{bmatrix} sR & t \end{bmatrix})$$ to **112×112**.
3. **Color normalization.** Convert to float, per‑channel mean/variance normalize; (optional) gray‑world or CLAHE for extreme lighting.

#### C.3 Backbone & head (architecture choices)

* **Backbone:** InsightFace **IR‑100** (or IR‑50 if constrained).
* **Neck:** BN + FC → **1024**, followed by **L2‑normalization**:

$$
[ \tilde e_{\text{RGB}} = W_{\text{RGB}},f_{\text{IR100}}(I),\qquad e_{\text{RGB}}=\frac{\tilde e_{\text{RGB}}}{|\tilde e_{\text{RGB}}|_2}\in\mathbb{R}^{1024}. ]
$$

* **Augmentations:** random crop/flip, color jitter, Gaussian blur, cutout/occlusion, pose sampling.

#### C.4 RGB quality score $$(q_{\text{RGB}}\in[0,1])$$

Computing raw diagnostics (pose yaw/pitch/roll, blur via Laplacian variance, exposure/overexposure, occlusion %, face‑box size). **Calibrate** to $$(q_{\text{RGB}})$$ with **monotone piecewise‑linear maps** fit to predict verification success; then **z‑score per dataset** to mean **0.5**, std **0.15**, and **clamp** to (\[0,1]). This normalization is critical to prevent gating domination by a modality’s raw scale.&#x20;

***

### Part D — Depth Branch $$( \mathbf{e}_{\text{Depth}} \in \mathbb{R}^{1024} )$$

#### D.1 Purpose & design goals

* Provide **reflectance‑agnostic shape** complementary to RGB and 3D; robust to lighting/color.
* Operate on **depth aligned** to the RGB canonical crop so cross‑modal features agree spatially. :

#### D.2 Pre‑processing & alignment

1. **Register depth to RGB.** Using factory intrinsics/extrinsics; undistort; project depth to RGB plane; bilinear resample.
2. **ROI crop.** Applying the **same similarity transform** as RGB to obtain a 112×112 depth patch.
3. **Depth normalization.** In‑face robust z‑score (median/MAD), mask invalid pixels; (optional) hole‑filling (joint bilateral), edge‑aware smoothing to reduce “flying pixels.”

#### D.3 Backbone & head

* **Backbone:** IR‑50 or IR‑100 adapted to **1‑channel** depth. Options:\
  (a) Replicate depth to 3 channels; or\
  (b) Replace first conv with ( $$1!\times!k$$ ) kernels.
* **Neck:** BN + FC → **1024**, then **L2‑normalize**:

$$
[ \tilde e_{\text{Depth}} = W_{\text{Depth}},f_{\text{IR}}(D),\qquad e_{\text{Depth}}=\frac{\tilde e_{\text{Depth}}}{|\tilde e_{\text{Depth}}|_2}\in\mathbb{R}^{1024}. ]
$$

#### D.4 Depth quality score $$(q_{\text{Depth}}\in[0,1])$$

Using sensor confidence, %invalid pixels, **flying‑pixel ratio** near depth discontinuities, fill‑rate, temporal noise, and amplitude SNR. **Calibrate** to ( $$q_{\text{Depth}}$$ ) via monotone maps; **z‑score** (μ=0.5, σ=0.15); **clamp** to (\[0,1]).&#x20;

***

### Part E — Quality Calibration & Gating (Per‑capture)

#### E.1 Calibration (unifying the scales)

For each modality $$(m\in{\text{3D},\text{RGB},\text{Depth}})$$ with raw metrics, produce a calibrated score $$(q_m\in[0,1])$$ via monotone piecewise‑linear maps fit on held‑out data; then **z‑score** to mean 0.5, std 0.15, and **clamp**. This ensures comparability of qualities before gating.&#x20;

#### E.2 Softmax gating with annealed sharpness

Convert ({q\_m}) to weights ({w\_m}) with a **softmax** of sharpness $$(\alpha)$$: $$[ w_m = \frac{\exp(\alpha q_m)}{\sum_{j}\exp(\alpha q_j)},\quad m\in{\text{3D},\text{RGB},\text{Depth}},\quad \alpha:\ 1\rightarrow 3\ \text{(annealed)}. ]$$ Annealing avoids **single‑modality collapse** early in training.

#### E.3 Missing‑modality robustness

During early training, **modality‑dropout**: with probability (p=0.1), zero out one entire branch (3D/RGB/Depth) before fusion; **linearly decay** $$(p\to 0)$$by epoch 20. This simulates missing sensors and stabilizes gating.&#x20;

***

### Part F — Fusion & Projection Trunk

#### F.1 Energy‑preserving fusion (fixed)

Ensuring each input is **unit‑norm**. Form the fused vector with **energy‑sharing** $$(\sqrt{w})$$ scaling: $$[ u_{\text{all}} ;=; \big[\ \sqrt{w_{\text{3D}}},u_{\text{3D}}\ \Vert\ \sqrt{w_{\text{RGB}}},e_{\text{RGB}}\ \Vert\ \sqrt{w_{\text{Depth}}},e_{\text{Depth}}\ \big]\in\mathbb{R}^{2886},\qquad u_{\text{all}}\leftarrow \frac{u_{\text{all}}}{|u_{\text{all}}|_2}. ]$$ _Why_ $$(\sqrt{w})$$_?_ The post‑concat energy becomes $$(\sum_m w_m)$$ (since each block has unit norm), so each modality contributes **energy share** $$(w_m)$$independent of its raw dimensionality. **This corrects** the older (w) (no sqrt) and ( $$D_g$$ ) multipliers.

#### F.2 Projection trunk (mixer) with regularizers

Two affine blocks with BN + PReLU:&#x20;

$$
[ h_1 = \mathrm{PReLU}!\left(\mathrm{BN}1(W_1 u{\text{all}})\right),\quad h = \mathrm{PReLU}!\left(\mathrm{BN}_2(W_2 h_1)\right),\quad W_1\in\mathbb{R}^{3200\times2886},\ W_2\in\mathbb{R}^{2400\times3200}. ]
$$

&#x20;**Regularizers to ensure stability & decorrelation:**

* **Isotropy** on (h): $$(L_{\text{iso}} = \lambda_{\text{iso}}\big|\mathrm{Cov}(h)-I\big|_F^2)$$, with&#x20;

$$
(\mathrm{Cov}(h)=\tfrac{1}{B-1}(H-\mu)(H-\mu)^\top)
$$

* **Orthogonality** between modality‑specific slices in $$(W_1)$$: Split $$(W_1=[W_1^{(3D)}W_1^{(RGB)}W_1^{(Depth)}])$$ and penalize $$(L_\perp=\lambda_\perp\sum_{i\neq j}|{W_1^{(i)}}^\top W_1^{(j)}|_F^2)$$.
* **Dropout** at fused input (p=0.2); **weight decay** ( $$1!\times!10^{-4}$$ ).&#x20;

#### F.3 Dual heads & numerics

* **Head‑A (compact):** $$(z_{1024}=\dfrac{W_A h}{|W_A h|_2}), (W_A\in\mathbb{R}^{1024\times2400})$$
* **Head‑B (high‑capacity):** $$(z_{3072}=\dfrac{W_B h}{|W_B h|_2})$$, $$(W_B\in\mathbb{R}^{3072\times2400})$$.\
  **Compute cosines in FP32.** Apply the final **L2‑norm after** the last affine/BN to avoid direction drift.&#x20;

***

### Part G — Training Losses at Scale (ArcFace + SubCenters + PartialFC)

#### G.1 ArcFace (additive angular‑margin softmax)

Let (z) be L2‑normalized ( $$(|z|2=1)$$ _) and class weights_ $$({w_c})$$_be L2‑normalized. Define_$$(\cos\theta_c=w_c^\top z)$$ _For the target class (y), replace_ $$(\cos\theta_y)$$_with_ $$(\cos(\theta_y+m))$$_and scale logits by (s)_

$$
[ \mathcal{L}{\text{Arc}} = -\log \frac{\exp\big(s\cdot \cos(\theta_y+m)\big)}{\exp\big(s\cdot \cos(\theta_y+m)\big)+\sum_{c\neq y}\exp\big(s\cdot \cos\theta_c\big)}. ]
$$

$$
Defaults: (s=64), base margin (m_0=0.455)
$$

#### G.2 Quality‑adaptive margin (stable, sublinear)

Let (q) be the **calibrated** quality of the sample ( $$\in[0,1]$$ ) (from the branch used to produce (z)). Use a **sublinear** schedule and a low‑quality guard: $$[ m(q) = \min!\big(m_{\max},\ m_0 + k,\sqrt{\max(0,\ \mathrm{zscore}(q))}\big),\quad m_{\max}=0.60,\ k\in[0.08,0.10]. ]$$&#x20;

If (q<0.3), **stop‑grad** through (m) to avoid oscillatory logits on poor samples. This replaces the older linear (m=m\_0+0.1q).&#x20;

#### G.3 SubCenter‑ArcFace (multi‑prototype per class)

For each class (y), maintain (S) prototypes $$({w_{y,s}}{s=1}^S)$$ _(e.g., (S=3)). Use the **max** positive cosine:_ $$(\cos\theta_y=\max_s w{y,s}^\top z).$$This models intra‑class spread (expressions/accessories) and improves margins.&#x20;

#### G.4 PartialFC (sampled classifier for huge (C))

With millions of identities, sample a subset ( $$\mathcal{C}_{\text{mb}}\subset{1,\dots,C}$$ ) per step for efficiency. Reduce popularity bias by sampling with \[ $$p(c)\ \propto\ \big(\log(1+N_c)\big)^{\beta},\quad \beta\in[0.5,1.0],$$ ] where $$(N_c)$$ is images for class (c). Compute cross‑entropy on the sampled logits with proper normalization.&#x20;

#### G.5 Multi‑head training

* Prefer **separate classifiers** per head (1024D and 3072D) to avoid capacity coupling, or apply ArcFace **only on 3072D** if memory‑constrained.
* Balance gradients via **GradNorm** or **per‑batch head alternation**. With GradNorm, adapt per‑head weights ( $$a_i$$ ) to match target gradient norms $$(G_i^)$$ _, minimizing (_ $$\sum_i|G_i-a_i\cdot G_i^|$$).&#x20;

***

### Part H — Training Schedule (Working & Stable)

1. **Precomputing** ( $$u_{\text{3D}}$$ ) (838D).
2. **Pretraining RGB** to 1024D with ArcFace.
3. **Pretraining Depth** to 1024D with ArcFace.
4. **Assembling** fusion (with ($$\alpha:1\to 3$$); modality‑dropout $$(p=0.1\to0))$$ → trunk → heads; **freeze backbones**, train heads+trunk (ArcFace + SubCenters + PartialFC).
5. **Unfreezing backbones**; train **end‑to‑end**.
6. **Cross‑modal alignment loss (enabled):**&#x20;

$$
[ L_{\text{align}}=\lambda_{\text{align}}\big(1-\cos(e_{\text{RGB}},e_{\text{Depth}})\big)+\lambda_{\text{align}}\big(1-\cos(e_{\text{RGB}},u_{\text{3D}})\big),\ \ \lambda_{\text{align}}\approx 0.02. ]
$$

* **Regularization:** dropout 0.2 at fused input; weight decay $$(1!\times!10^{-4})$$; **isotropy** and **orthogonality** penalties as in §F.2.&#x20;

**Suggested defaults (robust starting point).**

* Optimizer: AdamW, base LR $$(2!\times!10^{-4})$$ for trunk/heads, $$(5!\times!10^{-5})$$ when unfreezing backbones; cosine LR with warm‑up 2–3 epochs.
* Batch: ( $$B\in[256,512]$$ ) (per‑GPU if possible); **quality‑aware sampling** to mix low/med/high qualities per batch.
* SubCenters: (S=3); PartialFC sampling $$(\beta=0.75)$$.
* ArcFace: (s=64); (m(q)) as in §G.2.
* Gating: anneal ( $$\alpha:1\to 3$$ ) over 20 epochs; modality‑dropout ( $$p:0.1\to 0$$ ).

***

### Part I — Numerics, Evaluation & Stability Guards

* **L2 after last affine/BN**, compute cosines in **FP32**; you may compress for indexing later, but **search/rerank in FP32** to avoid angle skew.
* **Monitoring:** angle histograms (same/diff), per‑modality weights ( $$w_m$$ ) vs outcomes, quality distributions, and head gradient norms (for GradNorm).
* **Acceptance checks:**\
  (i) No modality dominates: ( $$\max_m w_m \le 0.8$$ ) on typical data;\
  (ii) Isotropy penalty ( $$L_{\text{iso}}$$ ) decreases;\
  (iii) Tail FAR conforms at target (N) (validate thresholds via $$(1-(1-F(t))^N)$$).&#x20;

***

### Shapes & Parameter Counts (for reference)

* **Concat input:** (2886 = 838 + 1024 + 1024).
* **Trunk:** $$(2886\to 3200) (≈ 9.24 M) → (3200\to 2400) (≈ 7.68 M).$$
* **Heads:** $$(2400\to 1024) (≈ 2.46 M), (2400\to 3072) (≈ 7.37 M)$$.\
  Total trunk+heads ≈ **26.75 M** (+ BN). Matches your spec.&#x20;

***

### Summary and Updates from the previous version

* **Quality calibration** before gating (z‑score to μ=0.5, σ=0.15) to avoid domination.
* **(** $$\sqrt{w}$$**)** scaling in fusion (and per‑group in 3D) to preserve energy shares.
* **Modality‑dropout**, **orthogonality**, and **isotropy** regularizers to prevent redundancy/overfit.
* **Quality‑adaptive margin** uses **sublinear** √ form with low‑quality guard (no linear (m=m\_0+0.1q)).
* **FP32** for cosine math; L2 **after** final  $$affine/BN$$ .\
  All of these are from the issues memo and are necessary for the “fully working and stable” requirement at scale.&#x20;
