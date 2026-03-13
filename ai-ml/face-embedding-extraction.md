---
hidden: true
icon: user-robot
---

# Face Embedding Extraction

This document explains, how we design and reason about a large-scale face embedding system for proof-of-personhood at Mercle.

We begin with the core problem: we want a face representation that can, in principle, separate up to  $$10^{10}$$ human identities while also providing strong liveness / anti-spoofing signals. To achieve this without compromising either objective, we introduce a **Hybrid Split-ViT architecture**. We then:

* define a _2048-dimensional identity subspace_ $$V_{\text{id}}$$ derived from a specialized **Spatial Branch** and show, using high-dimensional geometry, why this has ample capacity for ten-billion scale;
* explain how we partition $$V_{\text{id}}$$ into geometry, texture, and fine-grain regional blocks and attach specific losses to each;
* describe a separate _1024-dimensional security / liveness subspace_ $$V_{\text{sec}}$$  derived from a **Temporal Branch** (using 3D-Convolution/Attention adapters) for PAD and rPPG, computed per session but not stored;
* motivate our choice of a **Split-ViT** backbone to resolve the "gradient conflict" between identity invariance and liveness sensitivity, replacing the standard monolithic CNN or ViT approach.

Our goal here is a clear explanation of design choices, math, and training procedures, written for engineers and researchers who want to understand how and why this architecture is put together.

### Introduction: Problem and Goals

At Mercle, we are building a proof-of-personhood (PoP) layer: we want to verify that there is a _unique, real human_ behind an account, and we want to do this at internet scale.

Concretely, we want a system that:

* can distinguish one human from another even when we have millions or more identities enrolled;
* can detect spoofing attempts (printed photos, replayed videos, 3D masks, deepfakes) by analyzing temporal physiological cues;
* can bridge a multi-modal onboarding device (RGB + depth + NIR + thermal) and a phone camera (RGB-only);
* remains reasonably robust under pose, illumination, occlusion, and device changes;
* can be extended over time as more users join and more data becomes available.

The rest of this document explains how we address these goals in our representation:

* We define a 2048-D identity embedding that we _store and index_, explicitly disentangled from liveness cues via adversarial training.
* We define a 1024-D security / liveness embedding that we _compute per session_ using a dedicated temporal adapter to decide whether the current capture is a live human.
* We show why 2048 dimensions are enough (and more than enough) for up to $$10^{10}$$ identities, using standard results in high-dimensional geometry.
* We explain why we moved from standard CNNs/ViTs to a **Hybrid Split-ViT** architecture, specifically to prevent the "invariance vs. sensitivity" conflict inherent in joint face recognition and anti-spoofing tasks.

We start with the core of everything: the identity subspace.

## Geometric Capacity of the Identity Embedding

#### Setup

Let $$h(x)\in\mathbb{R}^{1024}$$ denote the backbone representation (output of the final ViT block) for an input $$x$$, and let the identity head be linear:

$$
V_{\mathrm{id}}(x) \;=\; W_{\mathrm{id}}\,h(x)\in\mathbb{R}^{2048}.
$$

Stored identity templates are L2–normalized:

$$
\hat v_i \;=\; \frac{V_{\mathrm{id}}(x_i)}{\|V_{\mathrm{id}}(x_i)\|_2} \;\in\; S^{2047},
$$

where $$S^{d-1}$$ denotes the unit sphere in $$\mathbb{R}^d$$ and $$x_i$$ is a representative sample for identity $$i$$.

Since  $$\mathrm{rank}(W_{\mathrm{id}})\le 1024$$ , all identity embeddings lie in some linear subspace

$$
\mathcal{M} \;\subseteq\; \mathbb{R}^{2048}, \qquad \dim \mathcal{M} = m \le 1024.
$$

After a change of basis, we can regard $$\hat v_i$$ as living on a sphere $$S^{m-1}\subset\mathbb{R}^m$$. We refer to $$m$$ as the _intrinsic dimension_ available for identity separation; in practice $$m$$ can be estimated from the spectrum of the identity embedding covariance, but for this section it is treated as a parameter.

We target

$$
N_{\mathrm{target}} = 10^{10}
$$

enrolled identities and an angular margin $$\theta_\star$$ between identity centres at the template level.

#### Spherical caps and a packing bound

For  $$u\in S^{m-1}$$  and $$\phi\in[0,\pi]$$, define the spherical cap

$$
\mathrm{Cap}_m(u,\phi) \;:=\; \{x\in S^{m-1} : \angle(x,u)\le \phi\}.
$$

Its normalized surface measure (fraction of the total sphere area) is

$$
V_{\mathrm{cap}}(m,\phi) \;:=\; \frac{\mathrm{Area}(\mathrm{Cap}_m(u,\phi))} {\mathrm{Area}(S^{m-1})}.
$$

By rotational symmetry this quantity does not depend on $$u.$$ A standard computation gives the closed form

$$
V_{\mathrm{cap}}(m,\phi) \;=\; \frac{1}{2}\, I_{\sin^2\phi}\!\Bigl(\frac{m-1}{2},\frac{1}{2}\Bigr),
$$

where $$I_z(a,b)$$ is the regularized incomplete beta function; we will only need to evaluate this numerically for specific $$(m,\phi)$$.

> **Lemma (Disjoint caps and maximum class count).** Let $$\hat v_1,\dots,\hat v_N \in S^{m-1}$$ satisfy
>
> $$
> \angle(\hat v_i,\hat v_j)\;\ge\;\theta_\star \quad\text{for all } i\neq j,
> $$
>
> with some fixed $$\theta_\star\in(0,\pi]. Set \phi := \theta_\star/2 and C_i := \mathrm{Cap}_m(\hat v_i,\phi)$$. Then the caps $$C_i$$ are pairwise disjoint up to measure-zero boundaries, and
>
> $$
> N \, V_{\mathrm{cap}}(m,\phi) \;\le\; 1.
> $$
>
> In particular,
>
> $$
> N \;\le\; \frac{1}{V_{\mathrm{cap}}(m,\theta_\star/2)}.
> $$

**Proof:** If $$x\in C_i\cap C_j$$ for some $$i\neq j$$, then $$\angle(x,\hat v_i)\le\phi$$ and $$\angle(x,\hat v_j)\le\phi$$. The spherical triangle inequality gives

$$
\angle(\hat v_i,\hat v_j) \;\le\; \angle(\hat v_i,x) + \angle(x,\hat v_j) \;\le\; \phi+\phi=\theta_\star,
$$

so for strict separation $$\angle(\hat v_i,\hat v_j)>\theta_\star$$ the caps are disjoint. When allowing equality, two caps can only intersect on their boundaries, which have measure zero. All caps have the same area, so

$$
N \cdot \mathrm{Area}(C_i) \;\le\; \mathrm{Area}(S^{m-1}),
$$

and dividing both sides by $$\mathrm{Area}(S^{m-1})$$ yields the claim. Q.E.D.

Lemma above is purely geometric: it applies to any configuration of unit vectors with minimum angular separation $$\theta_\star$$, without any probabilistic assumptions.

#### Capacity for $$N=10^{10} \  identities \ at \ 30^\circ$$ margin

We now evaluate the Lemma numerically for the regime of interest. Set

$$
N_{\mathrm{target}} = 10^{10}, \qquad \theta_\star = 30^\circ, \qquad \phi = \theta_\star/2 = 15^\circ.
$$

For a given intrinsic dimension $$m$$, the maximum number of class centres with pairwise angle at least $$\theta_\star$$ is bounded by

$$
N_{\max}(m,\theta_\star) \;\le\; \frac{1}{V_{\mathrm{cap}}(m,15^\circ)}.
$$

We compute $$V_{\mathrm{cap}}(m,15^\circ)$$ via the incomplete beta expression and obtain, for example:

$$
\begin{aligned}
V_{\mathrm{cap}}(17,15^\circ) &\approx 4.10\times 10^{-11}, & N_{\max}(17,30^\circ) &\approx 2.44\times 10^{10}, \\[0.25em]
V_{\mathrm{cap}}(64,15^\circ) &\approx 5.41\times 10^{-39}, & N_{\max}(64,30^\circ) &\approx 1.85\times 10^{38}.
\end{aligned}
$$

The first line shows that in dimension $$m=17$$, a $$30^\circ$$ centre margin is compatible with at most $$N_{\max}\approx 2.4\times 10^{10}$$ identities. In particular, since $$N_{\mathrm{target}}=10^{10} < N_{\max}(17,30^\circ)$$, the inequality from the Lemma does not rule out placing $$10^{10}$$ identity centres on $$S^{16}$$ with a $$30^\circ$$ minimum angular separation.

The second line shows that for $$m=64$$ the geometric headroom is enormous; the bound allows on the order of $$10^{38}$$ classes at the same $$30^\circ$$ centre margin. For $$m\in{{128,256,512}}$$ the values of $$V_{\mathrm{cap}}(m,15^\circ)$$ become even smaller and $$N_{\max}$$ becomes astronomically large.

**Dimension safety factor.** The backbone representation has ambient dimension $$1024$$, while the packing calculation above already accommodates $$N_{\mathrm{target}}$$ identities with margin $$\theta_\star=30^\circ$$ in intrinsic dimension $$m=17$$. In practice we choose a conservative design lower bound $$m_{\mathrm{design}} := 64$$ on the effective dimension used for identity. The ratio

$$
S_{\mathrm{dim}} \;:=\; \frac{1024}{m_{\mathrm{design}}} \;=\; \frac{1024}{64} \;=\; 16
$$

is a _dimension safety factor_: the backbone exposes $$16\times$$ more linear degrees of freedom than the conservative lower bound required by the packing analysis. Equivalently, comparing $$m_{\mathrm{design}}=64$$ to the minimal intrinsic dimension $$m_{\mathrm{req}}=17$$ for $$N_{\mathrm{target}}$$ and $$\theta_\star$$,

$$
\frac{m_{\mathrm{design}}}{m_{\mathrm{req}}} \;\approx\; \frac{64}{17} \;\approx\; 3.8,
$$

so the design lower bound itself carries a substantial internal margin.

#### Why collisions still occur in 512D and 1024D models

The argument above isolates the role of dimension and angular margin. It shows that, at the level of sphere geometry, already modest intrinsic dimensions (e.g. $$m=17$$) admit $$10^{10}$$ identity centres at $$30^\circ$$ separation, and that a 1024D backbone has a large safety factor relative to this requirement.

Observed collisions in real 512D or 1024D face recognition systems are therefore not caused by an absolute shortage of geometric capacity, but by how the model actually arranges identity embeddings inside the available space. Several mechanisms contribute:

* **Insufficient centre margin for hard identities.** Margin-based losses such as ArcFace or AdaFace encourage separation in expectation, but they operate on sampled embeddings in mini-batches. For visually similar identities (e.g. twins, synthetic lookalikes), the learned class centres can end up much closer than a global $$30^\circ$$ target, violating the hypothesis of the Lemma for those pairs.
* **Intra-class spread.** The packing bound treats each identity as a single point with a fixed angular bubble. Real identities exhibit pose, illumination, aging, and device variation. If the network leaves large intra-class spread, the regions of the sphere where genuine samples appear can overlap even when the centres themselves are well separated.
* **Effective manifold dimension and entanglement.** Although the backbone is 1024-dimensional, the identity manifold can occupy a much lower-dimensional and highly structured subset, with some directions dominated by nuisance factors (lighting, background, camera artefacts). In regions where the effective dimension is small or where identity is entangled with nuisance, centres can be packed much more tightly than the global ambient dimension suggests.
* **Data and optimisation.** The capacity bound assumes nothing about data distribution or sampling. In training, certain identities may be underrepresented, or rarely co-occur in the same batches, so the optimiser never receives a strong repulsive signal between them. Local minima and regularisation can freeze configurations that are far from saturating the geometric capacity.

The sphere geometry therefore sets a generous upper limit on how many identities can be separated at a given angular margin for a given intrinsic dimension. The fact that collisions appear in practice at 512D or 1024D indicates that the current loss functions, sampling strategy, and architecture do not fully exploit this capacity. The next section (loss design and error analysis) focuses on these aspects and on how to push the learned identity manifold closer to the favourable high-margin regime quantified above.

***

## Classical CNN Face Recognition and Its Limits

With the identity capacity story in place, we briefly revisit how CNN-based face recognition works and why we chose not to stick with it as the main backbone for our goal.

### How CNN-Based Face Recognition Works

The typical pipeline is:

1. Detect and align faces in an image.
2. Crop and normalize each face (e.g., $$112\times112$$ RGB).
3. Pass the crop through a CNN (ResNet, IR-ResNet, etc.) to get an embedding $$f(x)\in\mathbb{R}^d$$.
4. Normalize $$f(x)$$ and train with a margin-based softmax loss (ArcFace/AdaFace).
5. At inference, compare embeddings with cosine similarity.

This recipe is very successful: ArcFace and its variants are state-of-the-art on many face benchmarks and have strong FRVT results.

### Why CNNs Become Problematic for Our Use Case

Despite their success, CNNs have structural limitations for our specific goals:

* **Local receptive fields:** Convolutions focus on local patches; global relationships (eye–jaw, forehead–chin, left–right symmetry) are aggregated indirectly and may not be strongly represented.
* **Aggressive downsampling:** Pooling and striding reduce resolution, which can erase fine-grain identity cues (periocular detail, skin micro-texture).
* **Invariance vs. identity:** CNNs are designed for translation invariance, which is excellent for "is there a dog or not?" but can blur identity-specific structure when distinguishing among millions of humans.
* **Multi-modal fusion:** CNNs can process multi-modal inputs, but flexible joint processing of RGB, depth, NIR, and thermal in a single shared backbone is more naturally handled by attention-based architectures.
* **Joint FR+PAD:** Many CNN pipelines bolt a separate spoof detector onto a face recognizer. We prefer a unified representation where identity and liveness have linked but disentangled embeddings.

For reasonable-scale face recognition, CNNs remain a solid baseline. For our long-term PoP goals, however, we want an architecture that natively supports global reasoning, multi-modal token fusion, and multiple specialized subspaces within the embedding. These are exactly the strengths of ViTs.



## Rationale for the Hybrid Split-Vision Transformer

In this section, we motivate the design of our backbone architecture. While Convolutional Neural Networks (CNNs) have historically served as the standard for face recognition, we posit that they are insufficient for the dual objectives of billion-scale identity separation and subtle liveness detection.

Furthermore, we demonstrate that a monolithic Vision Transformer (ViT) is equally ill-suited for this multi-task problem due to gradient conflict. The competing requirements of Identity (demanding invariance) and Security (demanding sensitivity) necessitate a specialized architectural approach. Consequently, we introduce the **Hybrid Split-ViT**. This design leverages the global context of Transformers for identity verification while introducing a specialized temporal branch to capture liveness cues, effectively resolving the tension between semantic recognition and liveness verification.

### The Limitations of CNNs for Billion-Scale Identity

CNNs process visual data through local receptive fields. Neurons in early layers capture only immediate pixel neighborhoods; while deeper layers aggregate these features, the integration of information remains strictly hierarchical and local.

For the objective of separating $$10^{10}$$ identities, this local bias presents a significant bottleneck. Facial identity is frequently defined by long-range geometric relationships such as the proportional distance between the jawline and the forehead, or bilateral symmetry between the eyes. In a standard CNN, these spatially distant features are only integrated at the final stages of the network, typically after aggressive downsampling operations have degraded fine-grained spatial fidelity.

### The Advantage of Global Self-Attention

Vision Transformers replace local convolution with global self-attention mechanisms. In a ViT, every image patch can attend to every other patch starting from the initial layer. This offers two distinct advantages for identity recognition:

* **Holistic Reasoning:** The model can explicitly model relationships between distant facial regions (e.g., comparing skin texture consistency between the chin and forehead) without relying on deep stacks of local convolutions.
* **Information Preservation:** Unlike CNNs, which typically reduce spatial resolution by factors of $$32\times$$ or $$64\times$$, our ViT implementation maintains a uniform resolution. This preserves high-frequency details such as iris texture or scar patterns that are critical for distinguishing between highly similar identities (e.g., twins).

### The Gradient Conflict: Invariance vs. Sensitivity

While ViTs excel at static identity recognition, a monolithic ViT fails when simultaneously tasked with **Remote Photoplethysmography (rPPG)** and **Liveness Detection**. This failure stems from a fundamental conflict in optimization objectives:

1. **The Identity Objective (Invariance):** To extract a stable Identity embedding ( $$V_{id}$$ ), the model must be invariant to environmental noise. It must learn to ignore changes in lighting, white balance, and minor motion, ensuring the embedding remains constant across different conditions.
2. **The Security Objective (Sensitivity):** Conversely, rPPG relies on detecting minute, sub-perceptual color changes in the skin caused by blood flow. If the model is trained to be invariant to lighting shifts (as required for ID), it inevitably suppresses the subtle temporal pulse signal required for liveness.

Standard ViTs, which pool tokens into a single static representation, tend to average out these high-frequency temporal signals, thereby destroying the liveness data.

### Proposed Architecture: The Hybrid Split-Backbone

To address this gradient conflict, we depart from off-the-shelf ViT implementations in favor of a **Hybrid Split-Backbone**. The network is architected into two distinct stages to decouple the competing objectives.

```mermaid
graph TD
    %% Force Grayscale Theme
    %%{init: {
      'theme': 'base',
      'themeVariables': {
        'primaryColor': '#ffffff',
        'primaryTextColor': '#000000',
        'primaryBorderColor': '#333333',
        'lineColor': '#333333',
        'secondaryColor': '#f4f4f4',
        'tertiaryColor': '#e0e0e0',
        'clusterBkg': '#fafafa',
        'clusterBorder': '#999999'
      }
    }}%%

    classDef box fill:#ffffff,stroke:#333333,stroke-width:1px;
    classDef input fill:#eeeeee,stroke:#333333,stroke-width:1px,rx:5,ry:5;
    classDef branch fill:#f9f9f9,stroke:#666666,stroke-dasharray: 5 5;

    %% ZONE A
    subgraph ZoneA ["Zone A: Input & Stem"]
        direction TB
        Inputs("<b>Inputs</b><br/>(RGB, Depth, NIR, Thermal)"):::input
        Fusion("<b>Token Fusion</b><br/>& Projection"):::box
        SharedEnc("<b>Shared Transformer</b><br/>(General Features)"):::box
        
        Inputs --> Fusion
        Fusion --> SharedEnc
    end

    %% ZONE B
    subgraph ZoneB ["Zone B: Lateral Fork"]
        LatFusion("<b>Lateral Fusion Module</b><br/>(Combines Layers 3,6,9)"):::branch
    end

    %% ZONE C
    subgraph ZoneC ["Zone C: Specialized Outputs"]
        direction TB
        
        %% Identity Components
        IdPath("<b>Identity Transformer</b>"):::box
        IdVec("<b>Identity Vector</b><br/>(2048-D)"):::input

        %% Security Components
        TempAdapt("<b>Temporal Adapter</b><br/>(3D Convolution)"):::box
        SecVec("<b>Security Vector</b><br/>(1024-D)"):::input
    end

    %% CONNECTIONS (Node to Node)
    
    %% Main Stem to Branches
    SharedEnc -->|Spatial Flow| IdPath
    SharedEnc -.->|Layer Taps| LatFusion

    %% Lateral Fusion to Branches
    LatFusion -->|High-Freq Flow| TempAdapt
    LatFusion -.->|Stop Gradient| IdPath

    %% Final Outputs
    IdPath --> IdVec
    TempAdapt --> SecVec
```

#### Stage 1: Shared Low-Level Features (Layers $$1 \dots K$$)

The initial layers of the ViT form a shared stem. Both identity recognition and liveness detection rely on identical low-level visual primitives: edge detection, basic texture analysis, and chromatic processing. Sharing these layers significantly reduces the computational overhead on edge devices.

#### Stage 2: The Fork

At layer $$K$$, the network bifurcates into two independent pathways:

**Branch A: The Spatial Identity Branch**

This branch proceeds with standard Self-Attention blocks, focusing on:

* Aggregating global geometry and long-range dependencies.
* Learning robustness to pose and illumination variations.
* Outputting the static identity embedding $$V_{id} \in \mathbb{R}^{2048}$$.

**Branch B: The Temporal Security Branch**

This branch diverges from the standard Transformer architecture by incorporating a **Temporal Adapter** (utilizing lightweight 3D-Convolution or Temporal Attention). Its specific focus is:

* Explicitly preserving frame-to-frame temporal dynamics.
* Capturing high-frequency changes (flicker, micro-motion) rather than static semantic content.
* Outputting the dynamic security embedding $$V_{sec} \in \mathbb{R}^{1024}$$.

### Summary of Contributions

The proposed split architecture resolves the multi-task dilemma, offering three key advantages:

1. **Decoupled Optimization:** The Identity branch can maximize invariance to lighting noise without suppressing pulse signals, while the Security branch can over-fit to subtle color shifts without degrading identity verification accuracy.
2. **Theoretical Completeness:** The system simultaneously addresses the semantic question ("Who is this?") and the liveness question ("Is this real?") without performance parasitism.
3. **Inference Efficiency:** By sharing the computationally intensive early layers (Stage 1), we avoid the latency cost of running two separate neural networks, ensuring feasibility for mobile deployment.

## High-Level Architecture Overview

At a high level, our system is designed to bridge the gap between high-end onboarding devices (which have depth and infrared sensors) and everyday user devices (which typically have only standard RGB cameras).

The system consists of three main components:

1. **A Multi-Modal Teacher ViT:** A large model that runs on the onboarding device, consuming RGB, Depth, NIR, and Thermal inputs.
2. **An RGB-Only Student ViT:** A compact, optimized model that runs on the user’s smartphone, consuming a short sequence of **raw RGB frames directly from the camera preview (before H.264/H.265 encoding).**&#x20;
3. **Two Specialized Embedding Heads:**
   * A **2048-D Identity Embedding** $$V_{id}(x)$$, which is stored in the database and indexed for matching.
   * A **1024-D Security Embedding** $$V_{sec}(x)$$, which is computed only during a live session to detect spoofing and is never stored.

We explicitly separate these two embeddings because they serve fundamentally different purposes: Identity must be permanent and invariant to lighting, while Security must be transient and highly sensitive to lighting changes (to detect pulse and skin material).

### The Hybrid Split-ViT Backbone with Multi-Scale Fusion

To resolve the gradient conflict between semantic identity preservation and high-frequency liveness detection, we propose the Hybrid Split-ViT. Unlike monolithic backbones or naive single-split architectures, our architecture $$F(x)$$ processes the input sequence $$X$$ through a primary spatial stem while employing a **Multi-Scale Lateral Security Branch** that fuses features from multiple depths.

### Stage 1: The Primary Spatial Stem

The input video frame $$x \in \mathbb{R}^{H \times W \times C}$$ is first tokenized into $$N$$ non-overlapping patches $$x_p \in \mathbb{R}^{N \times (P^2 \cdot C)}$$. These patches are linearly projected to an embedding dimension $$D$$ and summed with learnable positional embeddings $$E_{pos}$$:

$$
z_0 = [x_{class}; \, x_p^1 E; \, x_p^2 E; \, \dots; \, x_p^N E] + E_{pos}
$$

where $$z_0 \in \mathbb{R}^{(N+1) \times D}$$ represents the initial token sequence. This sequence passes through $$L$$ total Transformer Encoder layers. Each layer $$l$$ consists of Multi-Head Self-Attention (MSA) and a Multi-Layer Perceptron (MLP), applied with Layer Normalization (LN):

$$
\begin{aligned}
z'_l &= \text{MSA}(\text{LN}(z_{l-1})) + z_{l-1} \\
z_l &= \text{MLP}(\text{LN}(z'_l)) + z'_l
\end{aligned}
$$

The primary stem is responsible for extracting high-level semantic features required for the Identity task. The final identity embedding $$v_{id}$$ is derived from the class token of the final layer $$L$$, ensuring a compact, global summary of the facial identity:

$$
v_{id} = \text{LayerNorm}(z_{L}^{0})
$$

### Stage 2: The Multi-Scale Security Adapter

A single bifurcation point at deep layers often leads to "signal washout," where subtle high-frequency liveness cues (such as sensor noise or rPPG color shifts) are suppressed by the dominant identity-invariance objective in the shared layers.

To address this, we replace the single split with a **Lateral Fusion Strategy**. We define a set of tap-in layers $$\mathcal{K} = {k_1, k_2, \dots, k_M}$$ (e.g., layers 3, 6, and 9). The Security Branch aggregates intermediate representations from these layers to preserve both low-level texture and high-level semantics.

**Feature Aggregation**

For a sequence of $$T$$ frames, we extract patch embeddings $$Z^{(k)}$$ from each layer $$k \in \mathcal{K}$$. These are projected to a lower dimension $$D_{sec}$$ via linear adapters $$W_k$$ and fused:

$$
Z_{fused} = \sum_{k \in \mathcal{K}} \text{ReLU}(Z^{(k)} W_k)
$$

This fused tensor $$Z_{fused} \in \mathbb{R}^{T \times N \times D_{sec}}$$ contains raw sensor artifacts from early layers that would otherwise be lost in the deep identity backbone.

**Temporal Security Branch (** $$E_{sec}$$ **)**

The fused features are processed by a specialized **Temporal Adapter Module** designed to capture dynamic spoofing artifacts. We apply a depth-wise 3D convolution to explicitely model frame-to-frame dynamics:

$$
Z'_{sec} = \text{Conv3D}(Z_{fused}, k_t \times 1 \times 1)
$$

where $$k_t$$ is the temporal kernel size. Unlike the spatial self-attention used in the identity branch, this operation forces the network to attend to _temporal gradients_ (flicker noise, micro-motion) rather than static semantic content.

The final security vector $$v_{sec}$$ is obtained by global average pooling over the spatiotemporal volume. This architecture ensures that the Security Branch has direct access to the "raw" signal required for liveness detection, independent of the depth of the Identity backbone.

### Onboarding vs. Verification

The usage of these embeddings differs depending on whether a user is registering (Onboarding) or logging in (Verification).

#### Onboarding (Enrollment)

Let $$\mathcal{I}$$ be the set of enrolled users. For a new user $$i \in \mathcal{I}$$, the onboarding device captures a set of $$K$$ multi-modal samples $$x^{(1)}, ..., x^{(K)}$$, where each sample contains aligned RGB, Depth, NIR, and Thermal data.

The **Teacher ViT** processes these samples to produce high-fidelity identity vectors. We normalize these vectors and compute their mean to create a robust **Identity Template** $$\overline{V}_{id,i}$$:

$$
\overline{V}_{id,i} = \frac{1}{K} \sum_{k=1}^{K} \frac{V_{id}(x^{(k)})}{\|V_{id}(x^{(k)})\|_2}
$$

This averaged vector $$\overline{V}{id,i}$$ _is the only data stored in the database for user_ $$i$$_. The security vector_ $$V{sec}$$ is computed during onboarding solely to train the liveness heads, but it is discarded immediately after.

#### Verification (Login)

At login time, the user presents their face to a standard smartphone camera. The phone captures a sequence of RGB frames $$y_{1:T}$$  **from the live camera preview (not from a recorded/encoded video file)**.&#x20;

The **Student ViT** processes this sequence using the split architecture:

1.  **Identity Check:** The spatial branch produces a 2048-D vector $$V_{id}(y)$$. We verify the user by computing the Cosine Similarity against the stored template $$\overline{V}_{id,i}$$:

    $$
    s_{id} = \cos \angle (V_{id}(y), \overline{V}_{id,i}) = \frac{\langle V_{id}(y), \overline{V}_{id,i} \rangle}{\|V_{id}(y)\|_2 \|\overline{V}_{id,i}\|_2}
    $$
2.  **Liveness Check:** The temporal security branch analyzes the frame sequence to produce the 1024-D vector $$V_{sec}(y_{1:T})$$. This vector is passed to a liveness classifier (a linear layer with weight $$w$$ and bias $$b$$) to generate a probability score:

    $$
    s_{live} = \sigma(w^\top V_{sec}(y_{1:T}) + b)
    $$

    where $$\sigma(\cdot)$$ is the sigmoid function.

**Final Decision Rule:**

Access is granted if and only if both the identity match is strong and the liveness score is high:

$$
\text{Decision} =
\begin{cases}
  \text{Accept} & \text{if } s_{id} \ge \tau_{id} \text{ AND } s_{live} \ge \tau_{live} \\
  \text{Reject} & \text{otherwise}
\end{cases}
$$

where $$\tau_{id}\ and \ \tau_{live}$$ are pre-determined security thresholds.



## How We Structure the Identity Embedding

Rather than viewing the 2048-D identity vector as an opaque blob, we explicitly divide it into interpretable subspaces and attach different auxiliary tasks and losses to each. Crucially, in our **Hybrid Split-ViT** architecture, this embedding is derived exclusively from the **Spatial Identity Branch**, ensuring it remains invariant to the temporal fluctuations used for liveness detection.

### Splitting $$V_{\text{id}}$$  into Geometry, Texture, and Fine-Grain Blocks

We represent the identity embedding as three concatenated blocks:

$$
V_{\text{id}}(x) = \bigl[\,G(x)\;\|\;T(x)\;\|\;F(x)\,\bigr] \in \mathbb{R}^{1024} \times \mathbb{R}^{512} \times \mathbb{R}^{512},
$$

where:

* $$G \in \mathbb{R}^{1024}$$ is the _geometry block_, encouraged to encode 3D craniofacial structure;
* $$T \in \mathbb{R}^{512}$$ is the _texture block_, encouraged to encode albedo and high-frequency texture;
* $$F \in \mathbb{R}^{512}$$ is the _fine-grain residual block_, encouraged to capture subtle regional cues for twins and near-duplicates.

**Why exactly these three?**

We aim to factor identity into the most important _stable_ components of a human face that we can actually supervise in practice:

1. **3D geometry:** the shape of the skull, jaw, nose, cheekbones, orbital cavity, etc. This is what a 3D face scanner would measure. It is:
   * high-dimensional,
   * largely invariant to lighting, camera, and makeup,
   * and remains stable over long time scales for an adult. We supervise this directly using depth, multi-view images, and 3DMM fits during the multi-modal onboarding process.
2. **Albedo / texture:** the “paint” on the 3D shape: skin tone, freckles, moles, scars, eyebrows, hairline, etc. This is what you would see in a well-lit, texture-only render:
   * it changes slowly over years (age, sun exposure) but is much more stable than hairstyle,
   * it carries strong identity cues (moles, scars, pore patterns at macro scale),
   * and it differs from “raw RGB” because we explicitly attempt to factor out illumination. We supervise this via albedo estimators (HiFiAlbedo-style codebooks) and patch-level contrastive losses.
3. **Fine-grain residual:** whatever identity signal is _not_ captured by “global 3D shape” + “global albedo”:
   * tiny periocular patterns (eyelid folds, iris boundary, skin pickiness around eyes),
   * ear contours,
   * small asymmetric details that often separate very similar faces (twins, siblings, lookalikes). We supervise this with region teachers (eye/ear specialists) and nearest-negative proxy losses.

Other factors like expression, lighting, and background are _not_ given their own blocks. In our Split-ViT design, these are treated as nuisance variables to be suppressed by the Spatial Branch, whereas the Temporal Branch (Section 7) might exploit them for liveness.

Crucially, this disentanglement supports **long-term** **temporal robustness:**

* G (Geometry): Is trained to map soft-tissue variations (weight gain/loss) back to the invariant underlying craniofacial structure (skull shape).
* F (Fine-grain): Is trained to act as the primary identity carrier when the lower face is occluded (e.g., beard growth), relying on periocular and ear details.
* T (Texture): While sensitive to aging and hair, is allowed to vary without penalizing the other two blocks during consistency training."

**Implementation Details.**

In practice, the **Spatial Identity Branch** of the ViT produces a global feature vector $$z_{\text{id}} \in \mathbb{R}^{D_T}$$ (distinct from the temporal security features). We apply three linear heads to this spatial vector:

$$
G = W_G z_{\text{id}},\quad T = W_T z_{\text{id}},\quad F = W_F z_{\text{id}},
$$

with $$W_G\in\mathbb{R}^{1024\times D_T}$$, $$W_T\in\mathbb{R}^{512\times D_T}$$, $$W_F\in\mathbb{R}^{512\times D_T}$$.

The global identity loss uses the $$\ell_2$$-normalized concatenation:

$$
f(x) = \frac{V_{\text{id}}(x)}{\|V_{\text{id}}(x)\|_2},
$$

while the sub-blocks are specialized by their auxiliary tasks:

* $$G$$ is “forced” to become geometric because only $$G$$ receives 3DMM / depth / pose supervision;
* $$T$$ is “forced” to become the albedo/texture carrier because only $$T$$ predicts albedo codes;
* $$F$$ is “forced” to pick up fine-grained cues via region distillation and twin losses.

Additionally, as detailed in Section 8, this entire vector $$V_{\text{id}}$$  is subjected to **Adversarial Disentanglement** via a Gradient Reversal Layer (GRL) to actively strip any liveness or spoofing cues, ensuring $$V_{\text{id}}$$ contains only identity information.

### How $$G$$ Learns 3D Geometry

Onboarding provides depth, multi-view RGB, and sometimes NIR. We exploit this by attaching geometry-related supervision to $$G$$:

*   **3D Morphable Model (3DMM) or point-map regression.** For onboarding captures, we either fit a 3DMM to obtain shape coefficients $$\alpha_{\text{gt}}$$ or reconstruct a coarse point-map $$P_{\text{gt}}$$ via a DUSt3R-style multi-view pipeline. We train a regression head $$h_{\text{3d}}$$:

    $$
    \hat{\alpha} = h_{\text{3d}}(G),\quad \mathcal{L}_{\text{3dmm}} = \|\hat{\alpha} - \alpha_{\text{gt}}\|_2^2,
    $$

    or

    $$
    \hat{P} = h_{\text{pt}}(G),\quad \mathcal{L}_{\text{pt}} = \|\hat{P} - P_{\text{gt}}\|_1.
    $$
*   **Pose regression.** We estimate ground-truth head pose $$(\text{yaw},\text{pitch},\text{roll})$$ and predict it from $$G$$:

    $$
    \hat{p} = h_{\text{pose}}(G),\quad \mathcal{L}_{\text{pose}} = \|\hat{p} - p_{\text{gt}}\|_2^2.
    $$
*   **Depth / normal consistency.** Using depth maps or pseudo-depth, we encourage $$G$$ to reconstruct coarse depth or surface normals:

    $$
    \hat{d} = h_{\text{depth}}(G),\quad \mathcal{L}_{\text{depth}} = \|\hat{d} - d_{\text{gt}}\|_1.
    $$

These losses ensure $$G$$ acts as the geometric anchor of the identity space.

### How $$T$$ Learns Albedo and Texture

The texture block $$T$$ is trained with appearance-focused auxiliary tasks:

*   **Albedo estimation.** From RGB and NIR, we derive approximate albedo maps $$A_{\text{gt}}$$. A head $$h_{\text{alb}}$$ predicts a compact code $$z_A$$ from $$T$$, with loss:

    $$
    \hat{z}_A = h_{\text{alb}}(T),\quad \mathcal{L}_{\text{alb}} = \|\hat{z}_A - z_{A,\text{gt}}\|_1,
    $$

    where $$z_{A,\text{gt}}$$ are precomputed codes.
* **Patch contrastive learning.** We sample patches (skin, periocular, hair) and enforce a contrastive objective on $$T$$: patches from the same identity implies high similarity in $$T$$-space. This pushes $$T$$ to encode discriminative, illumination-robust appearance features.

### How $$F$$ Learns Twin-Specific Fine-Grain Features

Twins and near-duplicates require more than global shape and coarse texture. We want $$F$$ to specialize in subtle regional cues (periocular details, ear contours, stable asymmetries). We implement $$F$$ as a region-aware residual subspace with two kinds of supervision:

1.  **Region distillation.** We extract region crops (eyes, ears) and feed them into small _region teacher ViTs_, producing embeddings $$z_{\text{reg}}$$. A region-attention module aggregates main ViT tokens into $$F$$. A head $$h_{\text{reg}}$$  maps $$F$$ to $$\hat{z}_{\text{reg}}$$, minimizing:

    $$
    \mathcal{L}_{\text{distill-F}} = \sum_{\text{regions}} \|\hat{z}_{\text{reg}} - z_{\text{reg}}\|_2^2.
    $$
2.  **Nearest-negative proxy triplet on** $$F$$**.** We introduce class proxies $$U_j\in\mathbb{R}^{512}$$ and define normalized fine-grain embeddings $$\hat{F}(x) = F(x)/|F(x)|_2$$. Let

    $$
    s_{ij} = \langle \hat{F}(x_i), U_j \rangle,\quad j_i^- = \arg\max_{j\neq y_i} s_{ij}.
    $$

    The NPT loss on $$F$$ is:

    $$
    \mathcal{L}_{\text{NPT}} = \frac{1}{B}\sum_{i=1}^B \max\bigl(0,\, m_F + (1 - s_{i,y_i}) - (1 - s_{i,j_i^-}) \bigr).
    $$

    For twins, the nearest negative proxy is typically the other twin, so $$\mathcal{L}_{\text{NPT}}$$ explicitly enforces a gap in $$F$$-space.

### Identity Loss on the Full Embedding

On top of the concatenated embedding $$V_{\text{id}} = [G| T| F]$$, we need a _global_ loss that scales to $$10^{10}$$ identities and aligns with a single verification threshold. We adopt two complementary improvements over standard ArcFace/AdaFace: **LVFace-style CosFace** (for cluster geometry) and **USS** (for unified thresholding).

**LVFace-style CosFace with centroids.**

Let $$f_i = V_{\text{id}}(x_i)/|V_{\text{id}}(x_i)|2$$ _be the normalized embedding, and_ $$W_j$$ _be normalized class weights. We define the logits_ $$z_{ij}$$ with margin $$m$$ and scale $$s$$:

$$
z_{ij} =
\begin{cases}
s(\cos\theta_{ij} - m), & j = y_i,\\
s\cos\theta_{ij}, & j\ne y_i.
\end{cases}
$$

The classification loss is:

$$
\mathcal{L}_{\text{Cos}} = -\frac{1}{B} \sum_{i=1}^B \log
\frac{\exp(z_{i,y_i})}{\exp(z_{i,y_i}) + \sum_{j\ne y_i} \exp(z_{ij})}.
$$

We augment this with a centroid consistency term $$\mathcal{L}{\text{cent}} = \frac{1}{B} \sum{i=1}^B |f_i - \mu_{y_i}|_2^2$$ to reduce intra-class spread, and use progressive hard-negative sampling to stabilize convergence on the ViT backbone.

**USS loss and a unified similarity threshold.**

To explicitly optimize for a global threshold, we use the Unified Similarity Scoring (USS) loss. For identity $$i$$, with positive pair $$(x^{(i)}, x^{(i)})$$_, and negatives_ $${x^{(j)}}$$, let $$g_{ij}$$ be the cosine similarity. We introduce a learnable parameter $$b$$ and scale $$\gamma$$:

$$
\mathcal{L}_{\text{USS}}(X^{(i)}) =
\log\bigl(1 + e^{-\gamma g_{ii} + b}\bigr)
+ \sum_{j\ne i} \log\bigl(1 + e^{\gamma g_{ij} - b}\bigr).
$$

Here, $$t = b/\gamma$$ acts as a learnable global threshold. The optimization forces positive pairs to have similarity $$> t$$ and negative pairs $$< t$$. As shown in \[Section 3 / derivation], a stationary point for $$b$$ exists and provides a stable threshold for $$N=10^{10}$$ identities.

**Global identity loss.**

The total identity loss on the full embedding is:

$$
\mathcal{L}_{\text{id}} = \mathcal{L}_{\text{Cos}} + \lambda_{\text{cent}} \mathcal{L}_{\text{cent}} + \lambda_{\text{USS}} \mathcal{L}_{\text{USS}} + \mathcal{L}_{\text{twin}}.
$$

This combination ensures that $$V_{\text{id}}$$ is discriminative, geometrically structured, and threshold-aligned, utilizing the high capacity of the 2048-D space provided by the Spatial Identity Branch.



## Security / Liveness Embedding

<figure><img src="../.gitbook/assets/second.png" alt=""><figcaption></figcaption></figure>

Identity alone is not enough for proof-of-personhood. We also need to know whether a session is bona fide or a spoof, and we want this liveness information to live in a separate subspace.

We attach a security / liveness head $$V_{\text{sec}}(x) \in \mathbb{R}^{1024}$$:

$$
V_{\text{sec}}(x) = \bigl[M(x)\,\Vert\,P(x)\,\Vert\,D(x)\bigr] \in \mathbb{R}^{384} \times \mathbb{R}^{384} \times \mathbb{R}^{256},
$$

where:

* $$M$$ (_material block_) captures material and reflectance cues;
* $$P$$ (_physiology block_) captures rPPG and micro-motion signals over time;
* $$D$$ (_device/session block_) encodes device fingerprints and codec signatures.

**Material block** $$M$$**.** The material block looks at _what_ the face surface looks like in the image or video.

We train $$M$$ mainly to answer: “does this look like real skin, or like a printed photo / screen / mask?”.

Concretely:

*   **Live vs. attack classification.** We feed $$M(x)$$ into a small classifier that predicts one of several labels:

    $$
    \text{live},\ \text{print attack},\ \text{screen replay},\ \text{3D mask},\ \dots
    $$

    and train it with standard cross-entropy. This teaches $$M$$ to separate real skin from different kinds of fake faces.
* **NIR / thermal consistency (when available).** At enrolment, we may have NIR (near-infrared) or thermal frames. Real skin has characteristic patterns in NIR and temperature that paper or screens do not. We attach small heads to $$M$$ that predict simple “skin descriptors” from NIR/thermal (for example, average reflectance values or temperature statistics) and penalize deviations from the ground truth. This encourages $$M$$ to encode “this looks like real human tissue” vs “this looks like a flat medium”.
*   **Depth plausibility (when depth is available).** If we have a depth sensor (or high-quality depth reconstruction), we compare:

    $$
    \text{depth predicted from RGB} \quad vs.\quad \text{depth measured by the sensor}.
    $$

    Flat attacks (printed photos, screens) often show a mismatch: the RGB suggests a face, but the measured depth is almost flat. We feed a discrepancy score into $$M$$ and penalize “implausible” faces. This makes $$M$$ sensitive to 2D vs 3D structure.

**Physiology block** $$P$$**.**  The physiology block looks at how the face behaves over time in the **stream of raw frames** (not a heavily compressed recording), not just how it looks in a single frame..

We train $$P$$ to answer: “does this sequence behave like a living human face?”.

Given a sequence of frames $$x_{1:T}$$:

* We run a small temporal model (e.g. a lightweight transformer or state-space model) on the backbone features to get a sequence of latent states and then pool them to obtain $$P(x_{1:T}) \in \mathbb{R}^{384}$$.
* **Pulse (rPPG) regression.** We estimate a pulse signal $$s(t)$$ from the face (remote photoplethysmography, rPPG). A head on top of $$P$$ predicts this signal or its summary (such as heart rate), and we minimize a regression loss (e.g. 1 minus correlation between predicted and target). This teaches $$P$$ to encode “human heartbeat-like” patterns, which are hard to fake consistently.
* **Physiology-based liveness.** We also attach a classifier on $$P$$ that predicts whether the sequence’s physiology is plausible or not (e.g. live vs. spoof). For instance, a perfectly static face with no meaningful color variation over time is suspicious; a live face has small, natural fluctuations. We train this classifier with cross-entropy, so $$P$$ learns to separate live vs. attack from the temporal signal alone.

**Device/session block** $$D$$**.** The device/session block looks at the _imaging channel_: which device captured the video, and are there hints of replay or manipulation?

We train $$D$$ so that it carries information like “this came from camera X” or “this looks like a screen recording”.

Concretely:

* **Device classification (if labels are available).** If we know which camera or phone each sample came from, we attach a classifier on $$D$$ that predicts the device ID. This encourages $$D$$ to encode device-specific fingerprints (sensor noise pattern, color calibration, etc.).
* **Sensor noise (PRNU) correlation.** Every camera sensor leaves a tiny, unique noise pattern on images (Photo-Response Non-Uniformity, PRNU). We can pre-compute a PRNU map for each device and train heads on $$D$$ to either reconstruct or correlate with that map. Real camera captures will match their device fingerprint; replays or composites often break this pattern.
* **Codec / compression artefacts.** Replays and deepfakes often involve multiple rounds of compression or unusual encoding. We attach a small classifier that looks for signs of double compression, blockiness, or strange quantization patterns (using $$D$$ as input). This helps $$D$$ detect “this looks like a video played on a screen and recaptured” rather than a direct camera feed.

Together, $$M$$, $$P$$, and $$D$$ cover three complementary angles:

* $$M$$: “does the _surface_ look like real skin and 3D structure?”
* $$P$$: “does the _motion and color over time_ look like a living person?”
* $$D$$: “does the _recording channel_ look like a genuine camera, not a replay or composite?”

We concatenate them into $$V_{\text{sec}} = [M\Vert P\Vert D]$$ and then use a small head on $$V_{\text{sec}}$$ to produce the final liveness score.

### Liveness Score and One-Class PAD

In each verification session we want a single scalar

$$
s_{\text{live}}(x) \in [0,1]
$$

that answers the question: “how likely is this session to be a real, live human rather than a spoof?”.

Recall that the security embedding for a session is

$$
V_{\text{sec}}(x) \in \mathbb{R}^{1024},
$$

which already bundles together three types of evidence:

$$
V_{\text{sec}}(x) = [\,M(x)\,\Vert\,P(x)\,\Vert\,D(x)\,],
$$

where

* $$M(x)$$ captures “material” and spoof cues (paper vs skin vs screen, etc.),
* $$P(x)$$captures physiological signals (rPPG, micro-motions),
* $$D(x)$$ captures device/session artefacts (sensor noise, codec patterns).

**Step 1: turning** $$V_{\text{sec}}$$ **into a liveness score.**

We attach a small linear classifier (“head”) on top of $$V_{\text{sec}}$$:

$$
s_{\text{live}}(x) \;=\; \sigma\bigl(w^\top V_{\text{sec}}(x) + b\bigr),
$$

where

* $$w\in\mathbb{R}^{1024}$$ and $$b\in\mathbb{R}$$ are learnable parameters,
* $$\sigma(\cdot)$$ is the sigmoid function, mapping any real number to $$(0,1)$$.

During training we have a label $$y^{(i)}_{\text{live}}\in{0,1}$$ for each session $$x_i$$:

$$
y^{(i)}_{\text{live}} =
\begin{cases}
1, & \text{if session $i$ is bona fide (live)},\\
0, & \text{if session $i$ is a spoof/attack}.
\end{cases}
$$

We then minimize the standard binary cross-entropy (BCE) loss over a batch:

$$
\mathcal{L}_{\text{live}} \;=\; -\frac{1}{B}\sum_{i=1}^B
\Bigl(
 y^{(i)}_{\text{live}} \log s_{\text{live}}(x_i)
+ (1 - y^{(i)}_{\text{live}})\log\bigl(1 - s_{\text{live}}(x_i)\bigr)
\Bigr),
$$

which simply says: push $$s_{\text{live}}$$ close to $$1$$ for real sessions and close to $$0$$ for spoof sessions.

**Step 2: one-class PAD to handle unseen attacks.**

The BCE loss above learns to separate live vs. spoof for the _known_ attack types seen in training. However, in practice new and unseen attacks will appear. To improve robustness to such unknown attacks, we add a _one-class_ PAD objective that models only the distribution of live embeddings and treats spoofs as “outliers”.

Concretely, we:

* collect a large set of security embeddings $$V_{\text{sec}}(x)$$ from bona fide (live) sessions,
* fit a simple density model $$p_{\text{live}}(\cdot)$$ on these (e.g. a multivariate Gaussian with mean $$\mu_{\text{live}}$$ and covariance $$\Sigma_{\text{live}}$$),
* encourage live embeddings to stay in high-density regions under $$p_{\text{live}}$$, and spoof embeddings to move away from those regions.

Let $$\mathcal{B}_{\text{live}}$$ _and_ $$\mathcal{B}_{\text{spoof}}$$ be the sets of live and spoof samples in a training batch, with sizes $$B_{\text{live}}$$ and $$\mathcal{B}_{\text{spoof}}$$. We define:

$$
\mathcal{L}_{\text{OC}} \;=\;
-\frac{1}{B_{\text{live}}}\sum_{i\in\mathcal{B}_{\text{live}}} \log p_{\text{live}}\bigl(V_{\text{sec}}(x_i)\bigr)
\;+\;
\frac{1}{B_{\text{spoof}}}\sum_{j\in\mathcal{B}_{\text{spoof}}} \phi\Bigl(p_{\text{live}}\bigl(V_{\text{sec}}(x_j)\bigr)\Bigr),
$$

where:

* the first term says “live sessions should have _high_ likelihood under the live distribution” (we penalize low $$\log p_{\text{live}}$$),
*   the second term says “spoof sessions should not look like typical live embeddings” (we apply a penalty $$\phi(\cdot)$$ when $$p_{\text{live}}$$ is too large). For example, we can choose

    $$
    \phi(z) = \max\bigl(0,\,\log z - \log \varepsilon\bigr),
    $$

    so spoof embeddings that fall inside the high-density live region (where $$z \ge \varepsilon$$) incur a positive penalty.

Intuitively, this equation encourages all live $$V_{\text{sec}}$$ to cluster around $$\mu_{\text{live}}$$ (forming a compact “live” cluster), and pushes spoof $$V_{\text{sec}}$$away from this cluster, even if the specific spoof type was never seen during training.

**Step 3: total security loss.**

The security head has several components (liveness BCE, spoof-type classification, rPPG supervision, device/PRNU losses, one-class PAD). We combine them as:

$$
\mathcal{L}_{\text{sec}} \;=\; \mathcal{L}_{\text{live}}
+ \beta_{\text{attack}} \mathcal{L}_{\text{attack}}
+ \beta_{\text{rPPG}} \mathcal{L}_{\text{rPPG}}
+ \beta_{\text{OC}} \mathcal{L}_{\text{OC}}
+ \beta_{\text{dev}} \mathcal{L}_{\text{dev}},
$$

where each $$\beta_{\cdot}$$ is a scalar weight controlling the importance of the corresponding term.

At inference time, the model only outputs the scalar $$s_{\text{live}}(x)$$ as the liveness score from the security head; the density term $$\mathcal{L}{\text{OC}}$$ _has already shaped the embedding space so that unseen attacks tend to fall outside the “live” region and therefore receive low_ $$s_{\text{live}}$$ values.

### Disentangling Identity and Security Embeddings

**Problem statement.** Our backbone produces two high–level representations from a shared encoder: an _Identity_ embedding $$V_{id} \in \mathbb{R}^{m \times d}$$, used for face recognition, and a _Security_ embedding $$V_{sec} \in \mathbb{R}^{m \times d}$$, used for liveness / spoof detection. Here $$m$$ is the batch size and $$d$$ is the embedding dimension.

Naively training these heads with their respective supervision leads to _entangled_ representations:

* $$V_{id}$$ tends to absorb _presentation–attack cues_ (e.g. printing artefacts, screen moiré, illumination inconsistencies), because these often correlate with identity and camera/device.
* $$V_{sec}$$ tends to reuse identity information as a shortcut for predicting spoof labels when identities and attacks are not perfectly balanced.

This is undesirable for three reasons:

1. **Security.** If $$V_{id}$$ can predict spoof labels, a downstream attacker could train an external spoof detector on top of an identity embedding that was never intended to carry security information.
2. **Robustness.** When $$V_{id}$$ and $$V_{sec}$$ rely on overlapping factors (e.g. texture+lighting), changes in the security branch can feed back into the shared backbone and degrade recognition accuracy.
3. **Interpretability.** The intended factorization (static identity vs. dynamic/physical liveness) is lost if both heads carry mixed information.

We therefore seek a disentanglement mechanism with the following goals:

1. $$V_{id}$$ should be _maximally invariant_ to liveness/presentation–attack cues.
2. $$V_{sec}$$ should concentrate the security–relevant variation (rPPG, motion, device artefacts, presentation medium), while relying minimally on identity.
3. The disentanglement procedure must not erode fine–grained identity detail (e.g. pores, moles, twin–separation cues) or destabilize training of the backbone.

Achieving these simultaneously is non-trivial. In practice there is a three–way trade–off between (1) how aggressively we remove shared information, (2) how easy the objective is to optimize, and (3) how much discriminative power we lose in the process. Below we discuss three families of constraints we considered: adversarial disentanglement via Gradient Reversal (GRL), geometric Orthogonal Subspace Projection (OSP), and kernel–based statistical independence via HSIC with a “Gradient Sentry”.

#### Adversarial Disentanglement via Gradient Reversal (GRL)

The first approach uses an _adversarial_ objective to explicitly remove liveness information from $$V_{id}$$. We attach a spoof discriminator $$D_{\text{spoof}}$$ directly on top of $$V_{id}$$:

$$
D_{\text{spoof}} : \mathbb{R}^d \rightarrow [0,1],
$$

trained to predict a binary label $$y_{\text{spoof}} \in {0,1}$$ indicating live ( $$1$$ ) vs. spoof ( $$0$$ ). The discriminator loss is the standard cross–entropy

$$
\mathcal{L}_{\text{spoof}}^{(D)} =
\frac{1}{m} \sum_{i=1}^m
\ell_{\mathrm{CE}}\bigl(D_{\text{spoof}}(v_{id}^{(i)}),\, y_{\text{spoof}}^{(i)}\bigr),
$$

where $$v_{id}^{(i)}$$ is the $$i$$-th row of $$V_{id}$$.

To _remove_ spoof information from$$V_{id}$$, we insert a Gradient Reversal Layer (GRL) between the encoder and $$D_{\text{spoof}}$$. In the forward pass, GRL is the identity:

$$
\mathrm{GRL}(v) = v.
$$

In the backward pass, it multiplies the gradient by $$-\lambda_{\text{adv}}$$:

$$
\frac{\partial \mathrm{GRL}(v)}{\partial v} = -\lambda_{\text{adv}} I.
$$

Thus the encoder is updated to _maximize_ the spoof loss, while the discriminator minimizes it:

$$
\begin{aligned}
\theta_{\text{disc}}
&\leftarrow
\theta_{\text{disc}} - \eta \,\frac{\partial \mathcal{L}_{\text{spoof}}^{(D)}}{\partial \theta_{\text{disc}}},
\\
\theta_{\text{enc}}
&\leftarrow
\theta_{\text{enc}} - \eta \,\frac{\partial}{\partial \theta_{\text{enc}}}
\bigl(
    \mathcal{L}_{\text{id}} - \lambda_{\text{adv}} \mathcal{L}_{\text{spoof}}^{(D)}
\bigr),
\end{aligned}
$$

where $$\mathcal{L}_{\text{id}}$$ _denotes the sum of identity–related losses (ArcFace/AdaFace, twin supervision, distillation, etc.). Equations above implement a standard minimax game:_ $$D_{\text{spoof}}$$ learns to detect any residual spoof signal in $$V_{id}$$, and the encoder learns to hide it.

**Stability considerations.** Vanilla adversarial feature learning is known to be brittle: if $$D_{\text{spoof}}$$ becomes too strong too early, the encoder gradients vanish or explode. We control this in two ways:

*   **Spectral Normalization.** We apply spectral normalization to each weight matrix $$W$$ in $$D_{\text{spoof}}$$, replacing it with

    $$
    W_{\text{SN}} = \frac{W}{\sigma(W)}, \quad
    \sigma(W) = \max_{h \neq 0} \frac{\|Wh\|_2}{\|h\|_2}.
    $$

    This controls the Lipschitz constant of $$D_{\text{spoof}}$$ and bounds the gradient passed through the GRL.
*   **Curriculum on** $$\lambda_{\text{adv}} = 0$$**.** We first train the identity and security branches independently (Stages 1–2) with $$\lambda_{\text{adv}} = 0$$, and only introduce the adversarial penalty in Stage 3, ramping it linearly:

    $$
    \lambda_{\text{adv}}(t) =
    \min\!\left(
        \lambda_{\max},
        \frac{t - t_{\text{start}}}{T_{\text{ramp}}} \lambda_{\max}
    \right).
    $$

    This ensures that disentanglement acts as a mild regularizer on top of already–trained identity features.

**Strengths and weaknesses.** Adversarial disentanglement has two key advantages: (i) it is _semantic_ it explicitly targets spoof information rather than generic correlation and (ii) it can, in principle, zero out liveness leakage from $$V_{id}$$ if the discriminator is strong enough. The main weaknesses are: (i) the minimax dynamics can be unstable without careful scheduling and normalization, and (ii) if $$D_{\text{spoof}}$$ exploits fine–grain texture cues correlated with attacks, the GRL can unintentionally erode some identity–relevant texture unless counterbalanced by strong identity supervision (as we do via our T and F branches).

#### Geometric Orthogonality via Orthogonal Subspace Projection (OSP)

A second family of methods removes explicit adversarial training and instead enforces a _geometric_ separation between $$V_{id}$$ and $$V_{sec}$$. The simplest version is to penalize their cosine similarity on a per–sample basis. Let $$v_{id}^{(i)}, v_{sec}^{(i)} \in \mathbb{R}^d$$ denote the embeddings for the $$i$$-th sample. We define:

$$
\mathcal{L}_{\text{ortho}} =
\frac{1}{m} \sum_{i=1}^m
\left(
    \frac{\langle v_{id}^{(i)}, v_{sec}^{(i)} \rangle}
         {\|v_{id}^{(i)}\|_2 \,\|v_{sec}^{(i)}\|_2}
\right)^{\!2}.
$$

Minimizing $$\mathcal{L}_{\text{ortho}}$$ _encourages_ $$V_{id}$$ and $$V_{sec}$$ to lie in approximately orthogonal subspaces in $$\mathbb{R}^d$$.

**Theoretical intuition.** If $$V_{id}$$ encodes primarily identity–relevant factors and $$V_{sec}$$ encodes primarily security–relevant factors, then the optimal solution to the combined loss $$\mathcal{L}_{\text{id}} + \mathcal{L}_{\text{sec}} + \lambda_{\text{ortho}}\mathcal{L}_{\text{ortho}}$$ _will tend to push shared factors out of the overlap. Unlike GRL, there is no discriminator and no minimax game;_ $$\mathcal{L}_{\text{ortho}}$$ is a simple quadratic regularizer with a convex local structure in the embeddings.

**Strengths and weaknesses.** OSP is attractive for three reasons: (i) it is extremely simple to implement, (ii) it has negligible computational overhead, and (iii) it is numerically stable for a wide range of $$\lambda_{\text{ortho}}$$. However, it also has a fundamental limitation: orthogonality is a _linear_ constraint on the _final_ vectors. In high dimensions, it is possible for both $$V_{id}$$ and $$V_{sec}$$ to remain entangled internally (each encoding a mixture of identity and liveness factors), while still yielding nearly orthogonal directions overall. In other words, $$\mathcal{L}_{\text{ortho}}$$ _can be satisfied without truly eliminating non–linear leakage of security information from_$$V_{id}$$. For this reason we regard OSP as a useful but relatively weak disentanglement prior.

#### Statistical Independence via HSIC with a Gradient Sentry

The third approach replaces both the adversarial dynamics of GRL and the purely linear nature of OSP with a kernel–based statistical independence objective. We use the Hilbert–Schmidt Independence Criterion (HSIC) to penalize non–linear dependence between$$V_{id}$$ and $$V_{sec}$$, combined with an auxiliary “Gradient Sentry” head to protect fine–grain identity structure.

**HSIC loss.** Given a batch of embeddings $${v_{id}^{(i)}}{i=1}^m \ and  \ {v_{sec}^{(i)}}_{i=1}^m$$, we construct kernel Gram matrices

$$
\begin{aligned}
K_{id}(i,j) &= k\bigl(v_{id}^{(i)}, v_{id}^{(j)}\bigr), \\
K_{sec}(i,j) &= k\bigl(v_{sec}^{(i)}, v_{sec}^{(j)}\bigr),
\end{aligned}
$$

where $$k(\cdot,\cdot)$$ is a positive–definite kernel, e.g. an RBF kernel

$$
k(u, v) = \exp\!\left(-\frac{\|u-v\|_2^2}{2\sigma^2}\right).
$$

Let $$H = I_m - \frac{1}{m}\mathbf{1}\mathbf{1}^\top$$ be the centering matrix. The empirical HSIC between $$V_{id}$$ and $$V_{sec}$$ is

$$
\mathcal{L}_{\text{HSIC}}(V_{id}, V_{sec}) =
\frac{1}{(m-1)^2} \operatorname{Tr}\!\left(
    K_{id} H K_{sec} H
\right).
$$

When $$k$$ is characteristic (e.g. RBF with a suitable bandwidth), $$\mathcal{L}_{\text{HSIC}} = 0$$ _if and only if the random variables represented by_ $$V_{id}$$ and $$V_{sec}$$ are statistically independent. Thus minimizing equation above pushes the encoder to remove _all_ shared structure between the two embeddings, including non–linear dependencies that OSP does not see.

**Gradient Sentry for feature preservation.** A purely independence–driven objective can, in principle, encourage the encoder to discard useful identity detail that happens to correlate with security features. To counteract this _feature erosion_, we attach a small decoder  $$g_{\text{sentry}}$$  to $$V_{id}$$ and ask it to reconstruct the spatial gradient structure of the input image, rather than raw RGB pixels. Let $$x$$ denote the input image and $$\nabla(x)$$ denote a fixed gradient operator (e.g. Sobel filter or gradient magnitude). We define:

$$
\mathcal{L}_{\text{sentry}} =
\frac{1}{m} \sum_{i=1}^m
\left\|
    g_{\text{sentry}}\bigl(v_{id}^{(i)}\bigr) - \nabla(x^{(i)})
\right\|_2^2.
$$

The intuition is that $$\nabla(x)$$ captures edges and pore structure necessary for fine–grain identity discrimination (e.g. twins), while being less sensitive than raw RGB to global illumination and some chromatic spoof artefacts. By forcing $$V_{id}$$ to retain enough information to reconstruct $$\nabla(x)$$, we explicitly preserve high–frequency geometric detail even as HSIC tries to remove statistical dependence with $$V_{sec}$$.

**Strengths and weaknesses.** HSIC–based disentanglement has several appealing properties:

* It is a pure minimization problem no discriminator, no saddle–point dynamics.
* It targets _non–linear_ dependence, going beyond the linear constraints of OSP.
* The Gradient Sentry provides an explicit mechanism to protect high–frequency identity cues.

However, it also introduces new challenges:

* The HSIC estimate requires kernel hyper–parameters (e.g. $$\sigma$$ ) and is sensitive to batch size; computing $$K_{id}$$ and $$K_{sec}$$ has $$O(m^2)$$ cost.
* $$\mathcal{L}{\text{HSIC}}$$ _is agnostic to which factors are shared; it penalizes all mutual information between_ $$V{id}$$ and $$V_{sec}$$, not only spoof–related information.
* The combination of HSIC, identity losses, security losses, and the Sentry reconstruction can create a complex trade–off that must be tuned carefully to avoid over–regularization.

#### Discussion and Practical Choice

All three mechanisms GRL, OSP, and HSIC+Sentry attempt to solve the same underlying problem: ensure that the identity embedding $$V_{id}$$ is as insensitive as possible to liveness/presentation–attack factors, while preserving fine–grain identity information and maintaining a stable training procedure.

* **GRL** provides the most direct, semantically aligned pressure: it explicitly removes spoof information from $$V_{id}$$ as judged by a spoof classifier. With spectral normalization and curriculum scheduling, its training is manageable in practice, and it integrates naturally with our existing identity/security losses. Its main drawback is the inherent instability of minimax dynamics if not carefully controlled.
* **OSP** is extremely simple, cheap, and stable, but enforces only linear orthogonality of the final vectors. It does not guarantee true disentanglement of non–linearly entangled factors and can be satisfied even when both $$V_{id}$$ and  $$V_{sec}$$ internally encode mixed identity and liveness information.
* **HSIC+Sentry** offers a conceptually elegant alternative: it removes non–linear dependence between the two embeddings and uses a Gradient Sentry to protect high–frequency identity structure. In practice, however, it adds kernel hyper–parameters, $$O(m^2)$$ computation, and a more involved trade–off between independence and reconstruction.

From a theoretical perspective, there is no universally “perfect” solution: each method occupies a different point in the space of _stability_ vs. _disentanglement strength_ vs. _feature preservation_. In this work, our primary experiments use adversarial disentanglement via GRL (Section 7.2.1), combined with strong identity supervision and a staged curriculum, because it offers the most direct control over spoof leakage from $$V_{id}$$  while remaining trainable at scale. The geometric (OSP) and statistical (HSIC+Sentry) approaches are complementary and can be used as auxiliary regularizers or ablations; they illustrate that disentangling identity and security is a genuinely hard problem and that multiple, partially overlapping tools are often required to balance robustness, accuracy, and optimization stability in a production–grade system.



## Training the Teacher and Student Models

Training a multi-objective system with conflicting goals (identity invariance vs. liveness sensitivity) is unstable if all losses are simply summed together from the start. To address this, we adopt a Curriculum Training Strategy for both the Teacher and Student models, ensuring that the shared backbone learns robust features before the delicate disentanglement constraints are enforced.

<figure><img src="../.gitbook/assets/third.png" alt=""><figcaption></figcaption></figure>

### 8.1 Curriculum Training Strategy

We divide the training process into three distinct stages to prevent gradient interference between the Spatial (Identity) and Temporal (Security) branches:

1. \[cite\_start]**Stage 1: Identity & Physical Invariance Warm-up.** We freeze the Security Branch and train the Shared Backbone and Spatial Identity Branch.
   * **Goal:** Establish strong, lighting-invariant identity features and **learn robustness to physical changes (aging, weight gain, facial hair)** using synthetic augmentation pairs.
   * **Active Losses:** $$\mathcal{L}_{id} \ ,  \ \mathcal{L}_{twin}$$, and the consolidated subspace consistency losses ( $$\mathcal{L}_{G-total}, \ \mathcal{L}_{F-total}, \ \mathcal{L}_{T-total} )$$
2. **Stage 2: Security Warm-up.** We freeze the Shared Backbone and Spatial Branch. We train only the Temporal Security Branch (and its adapter).
   * **Goal:** Learn to extract rPPG and motion cues from the shared low-level features without disturbing the identity manifold.
   * **Active Losses:** $$\mathcal{L}_{sec}, \  \mathcal{L}_{rPPG}$$.
3. **Stage 3: Joint Tuning & Adversarial Disentanglement.** We unfreeze all layers and introduce the Gradient Reversal Layer (GRL) between the Identity Branch and the Liveness Discriminator.
   * **Goal:** Fine-tune boundaries and actively "scrub" liveness information from the identity vector.
   * \[cite\_start]**Active Losses:** All losses + $$\mathcal{L}_{adv-dis}$$ (Adversarial Disentanglement).

### 8.2 Teacher: Multi-Modal Split-ViT

The teacher backbone $$f_{teach}$$ is a large Hybrid ViT that ingests tokens from RGB, depth, NIR, and thermal channels. As described in Section 5, it splits after layer K into a Spatial Branch (producing $$V_{id}$$) and a Temporal Branch (producing $$V_{sec}$$).

The teacher is trained with the following set of consolidated objectives:

**Spatial Branch Losses (Identity):** These enforce the geometric and textural structure of $$V_{id} = [G || T || [cite_start]F]$$. To ensure convergence without "loss conflict," we consolidate supervision into specific consistency objectives for each block:

* \[cite\_start]**Global Identity:** $$\mathcal{L}_{id}$$ (LVFace-style CosFace + Centroids + USS).
* \[cite\_start]**Twin Separation:** $$\mathcal{L}_{twin}$$ (Twin-aware hinge loss).
* **Geometry Consistency (** $$\mathcal{L}_{G-total}$$ **):** Instead of simple regression, we enforce that $$G$$ remains constant between a real image $$x$$ and its synthetically aged/weighted variant $$x_{aug}$$. We add 3DMM regression only as a weak geometric guide:&#x20;

$$
\mathcal{L}_{G-total} = || G(x) - G(x_{aug}) ||_2^2 + \lambda_{reg}\mathcal{L}_{3dmm} + \lambda_{depth}\mathcal{L}_{depth}
$$

* **Fine-Grain Consistency (** $$\mathcal{L}_{F-total}$$ **):** We enforce that $$F$$ remains constant even when facial hair is added synthetically (occluding the jaw/texture), protecting the periocular/ear signals:&#x20;

$$
\mathcal{L}_{F-total} = || F(x) - F(x_{aug}) ||_2^2 + \lambda_{distill}\mathcal{L}_{distill-F} + \mathcal{L}_{NPT}
$$

* **Texture Subspace (** $$\mathcal{L}_{T-total}$$ **):** We explicitly **exclude** $$T$$ from synthetic aging/beard consistency checks, allowing it to adapt naturally. It is supervised purely by appearance: $$\mathcal{L}_{T-total} = \mathcal{L}_{alb} \text{ (Albedo regression)} + \mathcal{L}_{patch} \text{ (Patch Contrastive)}$$

**Temporal Branch Losses (Security):** These train the temporal attention head to detect liveness:

* **Liveness Classification:** $$\mathcal{L}_{live}$$ (BCE on live vs. spoof).
* **rPPG Regression:** $$\mathcal{L}_{rPPG}$$ (Negative Pearson correlation with ground truth pulse).
* **One-Class PAD:** $$\mathcal{L}_{OC}$$ (Density modeling for unseen attacks).

**Adversarial Disentanglement Loss (** $$\mathcal{L}_{adv-dis}$$ **):** Instead of a static orthogonality penalty, we employ a dynamic adversary. We attach a discriminator $$D_{spoof}$$ to $$V_{id}$$ that attempts to classify the session as "Live" or "Spoof" solely from the identity vector. We optimize the backbone to maximize the discriminator's error via a Gradient Reversal Layer (GRL):

$$
\mathcal{L}_{adv-dis} = \min_{\theta_{enc}} \max_{\theta_{disc}} \mathbb{E} [\log D_{spoof}(GRL(V_{id}))]
$$

This mathematically forces $$V_{id}$$ to be statistically independent of liveness cues.

**Total Teacher Loss (Stage 3):**

$$\mathcal{L}_{teach} = \underbrace{\mathcal{L}_{id} + \mathcal{L}_{twin} + \lambda_{subs}(\mathcal{L}_{G-total} + \mathcal{L}_{T-total} + \mathcal{L}_{F-total})}_{\text{Spatial/Identity}} + \underbrace{\mathcal{L}_{sec}}_{\text{Temporal/Security}} + \underbrace{\lambda_{dis}\mathcal{L}_{adv-dis}}_{\text{Disentanglement}}$$



### Student: RGB-Only Split-ViT and Distillation

The student backbone $$f_{\text{phone}}$$ is a lighter, RGB-only implementation of the split architecture. It is trained to mimic the teacher's embeddings while remaining robust to device-specific noise.

**Split-Distillation Loss.** Since the student also has a split architecture, we distill the branches separately:

$$
\mathcal{L}_{\text{distill}} = \mathbb{E} \left[
\underbrace{\| \hat{V}_{\text{id}}^{(S)} - \hat{V}_{\text{id}}^{(T)} \|_2^2}_{\text{Spatial Alignment}}
+ \alpha \underbrace{\| V_{\text{sec}}^{(S)} - P_{\text{RGB}} V_{\text{sec}}^{(T)} \|_2^2}_{\text{Temporal Alignment}}
\right],
$$

where $$P_{\text{RGB}}$$ is a projection that maps the teacher's multi-modal security features to the subset observable from RGB (e.g., rPPG is preserved, but thermal signatures are projected out).

**Domain-Adversarial Training.** To ensure $$V_{\text{id}}$$ depends on the face and not the phone camera, we include a domain discriminator $$D_{\text{device}}$$ with GRL:

$$
\mathcal{L}_{\text{domain}} = \mathbb{E} \left[ \text{CE}(D_{\text{device}}(\text{GRL}(V_{\text{id}}^{(S)})), y_{\text{device}}) \right].
$$

### Adversarial Robustness

To increase robustness to small perturbations (digital attacks) and artifacts, we include adversarial training on the identity embedding, identical to the teacher's protocol. For each $$(x_i, y_i)$$, we generate an adversarial example $$x_i^{\text{adv}} = x_i + \delta^*$$ by ascending the gradient of $$\mathcal{L}_{\text{id}}$$. The loss is:

$$
\mathcal{L}_{\text{adv}} =
\frac{1}{B} \sum_{i=1}^B
\Big[\mathcal{L}_{\text{id}}(x_i^{\text{adv}}, y_i)
+ \gamma \big\|\hat{V}_{\text{id}}(x_i^{\text{adv}}) - \hat{V}_{\text{id}}(x_i)\big\|_2^2\Big].
$$

### Total Student Loss

The final objective for the student combines the distilled teacher knowledge with domain and adversarial robustness:

$$
\mathcal{L}_{\text{student}} =
\mathcal{L}_{\text{id}}^{(S)} + \mathcal{L}_{\text{sec}}^{(S)}
+ \lambda_{\text{distill}} \mathcal{L}_{\text{distill}}
+ \lambda_{\text{domain}} \mathcal{L}_{\text{domain}}
+ \lambda_{\text{adv}} \mathcal{L}_{\text{adv}}.
$$

This formulation ensures the student inherits the disentangled, multi-modal structure of the teacher while adapting specifically to the constraints of single-camera mobile verification.

## Evaluation and Fairness

Finally, we describe how we evaluate the system. Given our specific architectural choice a Hybrid Split-ViT designed to disentangle identity from liveness our evaluation must go beyond standard accuracy metrics. We must verify that the "Split" actually solves the gradient conflict and that the "Adversarial Disentanglement" truly purges liveness cues from the identity vector.

### Identity Accuracy and Scale

For identity, we evaluate the robustness of the **Spatial Identity Branch**:

* **Standard Benchmarks:** We report performance on LFW, CFP-FP, and IJB-C.
* **Large-Scale & Synthetic:** We utilize WebFace-type datasets and the FRCSyn benchmark \[zhu2022webface260m, deandres2024frcsyn] to test scaling behavior.
* **Metrics:** We focus on False Non-Match Rate (FNMR) at strict False Match Rate (FMR) thresholds (e.g., $$10^{-6}$$ ), visualizing results via ROC and DET curves.

Crucially, we also examine **Identity Manifold Capacity**: how performance holds up as the gallery size grows to millions of templates, and specifically how the $$F$$ (Fine-grain) subspace performs on "hard" pairs like identical twins.

### Liveness and PAD Performance

We evaluate the **Temporal Security Branch** on multi-modal and RGB-only Face Anti-Spoofing (FAS) datasets. We measure:

* **APCER:** Attack Presentation Classification Error Rate (how often we accept a spoof).
* **BPCER:** Bona Fide Presentation Classification Error Rate (how often we reject a real person).
* **ACER:** The average of the two.

We test across diverse attack vectors including high-quality prints, video replays, 3D masks, and emerging threats like screen-based Deepfakes and GAN-generated spoofs.

### Evaluating Disentanglement and Gradient Conflict

Because we claim that our **Split-ViT** architecture prevents "gradient conflict" between Identity and Liveness, we explicitly evaluate this interaction:

* **Conflict Ablation:** We compare our Hybrid Split-ViT against a standard Monolithic ViT. We look for the "see-saw" effect: does improving liveness accuracy cause identity accuracy to drop? We expect the Split-ViT to allow simultaneous improvement on both.
* **Leakage Analysis (Adversarial Check):** To verify the Gradient Reversal Layer (GRL) works, we train a diagnostic classifier to guess "Live vs. Spoof" solely from the frozen Identity embedding $$V_{\text{id}}$$. If disentanglement is successful, this classifier should fail (accuracy $$\approx 50%$$), proving $$V_{\text{id}}$$ contains no liveness information.

### Robustness Under Corruptions

Using benchmarks such as OODFace \[kang2024oodface], we measure how the Identity and Security branches degrade under:

* digital corruptions (noise, blur, compression),
* physical occlusions and partial visibility,
* sensor variations (different camera characteristics).

We specifically compare models trained with **Adversarial Robustness**  ( $$\mathcal{L}_{\text{adv}}$$ ) against baselines to quantify the stability gain.

### Synthetic Data Integration

FRCSyn \[deandres2024frcsyn] provides a controlled setting for analyzing the impact of synthetic data. We experiment with:

* different mixtures of real and synthetic identities,
* how synthetic data aids the Geometry ($$G$$) subspace in learning pose invariance,
* the impact on underrepresented demographics when real data is scarce.
* We extend the use of synthetic data beyond demographics to simulate temporal degradation. We evaluate the model's stability by testing against synthetic progressions of age (+5, +10 years) and BMI (+10%, +20%) to verify that the Geometry ( $$G$$ ) and Fine-grain $$F$$ subspaces remain stable even when the Texture $$T$$ subspace drifts.

### Fairness Evaluation

Following recent work \[howard2022fairness, kotwal2025fairness], we evaluate demographic fairness by:

* measuring FMR/FNMR separately across groups (skin tone, gender, age) at standardized thresholds;
* aggregating disparities using fairness discrepancy measures;
* reporting how our subspace constraints (specifically Albedo $$T$$ and Geometry $$G$$) affect these gaps compared to "black box" embeddings.

For mitigation, we explore balanced sampling, group-aware score normalization , and consistent instance false positive losses . Our objective is to minimize unjustified error rate variance across groups, ensuring the "Proof of Personhood" barrier is equally accessible to all valid users.

## Summary

This document has outlined the design and reasoning behind Mercle's large-scale face embedding system. We have moved beyond standard architectures to address the specific conflict between billion-scale recognition and robust anti-spoofing.

* **Hybrid Split-ViT Backbone:** We replace the monolithic CNN/ViT with a bifurcated architecture. A shared base extracts low-level features, while separate **Spatial** and **Temporal** branches prevent the competing gradients of "invariance" (Identity) and "sensitivity" (Liveness) from canceling each other out.
* **High-Capacity Identity Space:** We define a 2048-D identity embedding $$V_{\text{id}}$$ with sufficient geometric capacity for $$10^{10}$$ users. We explicitly factor this into Geometry ( $$G$$ ), Texture ( $$T$$), and Fine-grain $$F$$ blocks, supervised by 3DMMs, albedo estimators, and region distillation.
* **Temporal Security Space:** We define a 1024-D security embedding $$V_{\text{sec}} = [M| P| D]$$ derived from a specialized **Temporal Adapter**. This captures rPPG pulse signals and motion cues that standard spatial attention would discard.
* **Adversarial Disentanglement:** Instead of static constraints, we use a **Gradient Reversal Layer (GRL)** to actively purge liveness and device signatures from the identity vector, ensuring $$V_{\text{id}}$$remains pure and robust.
* **Curriculum Training:** We employ a staged training protocol warming up the Identity and Security branches independently before joining them with adversarial tuning to ensure stable convergence.
* **Holistic Evaluation:** We validate the system not just on accuracy, but on disentanglement success, OOD robustness, synthetic data leverage, and demographic fairness.

The resulting system is a carefully structured, evidence-backed solution. By acknowledging the mathematical tension between Identity and Security and resolving it via the **Split-ViT** design, we create a Proof-of-Personhood layer compatible with internet-scale deployment.



### FAQs:

{% hint style="success" %}
The derivations and architecture in this section are the result of extensive study of prior work in face recognition, spoof detection, and representation learning, combined with our own experiments and iterations. This is an actively evolving system: if you have questions, critiques, or suggestions on any part of the approach, we would genuinely appreciate hearing from you via X, LinkedIn, Discord, or Telegram. We are continuously researching and testing new methods, and whenever we find approaches that are measurably better for this problem, we will update the design and documentation accordingly.
{% endhint %}

#### Q1. If the student only sees RGB frames, how can it output the same 2048-D identity and 1024-D security vectors as the multi-modal teacher (which sees depth / NIR / thermal)?

**Short answer:** The student never predicts depth/NIR/thermal. Those sensors are used only on the teacher side to shape a better embedding space. The student is trained to approximate the _teacher’s embeddings_ (not the raw sensors), restricted to the part that is explainable from RGB.

**More precisely:**

* Teacher (offline, multi-modal) implements&#x20;

$$
f_T: (x_{\text{RGB}}, x_{\text{Depth}}, x_{\text{NIR}}, x_{\text{Thermal}}) \rightarrow (V_{id}^{(T)} \in \mathbb{R}^{2048},, V_{sec}^{(T)} \in \mathbb{R}^{1024})
$$

* Student (on-device, RGB-only) implements&#x20;

$$
[ f_S: x_{\text{RGB}} \rightarrow (V_{id}^{(S)} \in \mathbb{R}^{2048},, V_{sec}^{(S)} \in \mathbb{R}^{1024}). ]
$$

Internally, the student is a split transformer: a shared backbone processes the RGB frame sequence, and two heads map the backbone tokens into a 2048-D identity vector and a 1024-D security vector. It has **the same output dimensions as the teacher**, but different inputs.

During training, we freeze the teacher and optimize the student with a distillation loss on **embeddings**, not raw sensors. On unit-normalized identity vectors: \[ $$L_{\text{distill,id}}$$}

$$
|\hat V_{id}^{(S)} - \hat V_{id}^{(T)}|_2^2, \quad \hat V = \frac{V}{|V|_2}
$$

For security, we explicitly drop the parts that depend on pure thermal/NIR signals using a projection ( $$P_{\text{RGB}}): [ L_{\text{distill,sec}}]$$

$$
|V_{sec}^{(S)} - P_{\text{RGB}},V_{sec}^{(T)}|_2^2.
$$

Here $$(P_{\text{RGB}})$$(a learned linear projection or mask) keeps only components that are actually inferable from RGB (rPPG, motion, codec artefacts, screen patterns, etc.) and discards purely thermal/NIR components. The total student loss combines:

* its own RGB identity and liveness losses, and
* these distillation terms as a strong regularizer.

So the student is **not** reconstructing depth/NIR/thermal. It is learning an RGB→embedding mapping that approximates the teacher’s 2048-D / 1024-D embeddings in the subspace that is visible from RGB. Depth/NIR/thermal are “privileged information” used only to sculpt the teacher space; the phone never needs those sensors or to predict them.

***

#### Q2. How do we achieve >95% cosine similarity for the same person across minor changes (light / pose / background) when one vector comes from the teacher and the other from the on-device student?

We separate the problem into two measurable properties and link them with a simple geometric bound.

Define three unit-norm vectors:

* (a = $$v_T(x_{\text{enroll}})$$): teacher embedding at enrollment.
* (b = $$v_T(x_{\text{live}})$$): teacher embedding for a later live scan of the same person (different light/pose/etc.).
* (c = $$v_S(x_{\text{live}})$$): student embedding on that same live scan (RGB-only).

We care about $$(\cos(a,c))$$: teacher-enroll vs student-live cosine.

We measure and enforce two quantities separately:

* **Teacher invariance across conditions**&#x20;

$$
[ \rho_T := \cos(a,b) = \cos\big(v_T(x_{\text{enroll}}), v_T(x_{\text{live}})\big) ]
$$

Training (large-margin metric loss + multi-modal supervision + augmentations) is designed so that, on our “normal variation” set (small pose / light changes), $$(\rho_T)$$ is very high (e.g. ≥0.99 for most users).



* **Student alignment with the teacher on the same frame**&#x20;

$$
[ \rho_{TS} := \cos(b,c) = \cos\big(v_T(x_{\text{live}}), v_S(x_{\text{live}})\big) ]
$$

&#x20;The identity distillation loss $$[ L_{\text{distill,id}} = |\hat V_{id}^{(S)} - \hat V_{id}^{(T)}|2^2 = 2\big(1 - \cos(b,c)\big) ]$$ _directly pushes_ $$(\rho_T)$$ towards 1. With sufficient model capacity and weight on this term, we can empirically reach $$(\rho_T)$$ ≈ 0.995+ on held-out data.

Because all vectors are unit-norm, their Euclidean distances and cosines are related: $$[ |a-b| = \sqrt{2(1-\rho_T)},\quad |b-c| = \sqrt{2(1-\rho_{TS})}. ]$$

By the triangle inequality $$(|a-c| \le |a-b| + |b-c|)$$, and since $$(|a-c|^2 = 2(1-\cos(a,c)))$$, we get the exact bound: $$[ \cos(a,c) ;\ge; 1 - \frac{1}{2}\left( \sqrt{2(1-\rho_T)} + \sqrt{2(1-\rho_{TS})} \right)^2. ]$$

So if, on our “basic env change” validation set, we empirically achieve e.g.

* ( $$\rho_T \ge 0.99$$ ) (teacher stable across pose/light),
* ( $$\rho_{TS} \ge 0.995$$ ) (student tightly matches teacher per frame),

then plugging in gives:

* $$(\cos(a,c) \gtrsim 0.97)$$.

In practice, we enforce high $$(\rho_T)$$ and $$(\rho_{TS})$$ via training and verify them on a held-out stress-test set (tilt, small lighting shifts, background changes). The inequality above then gives a **concrete, non-hand-wavey** lower bound on teacher-enroll vs student-live cosine, which comfortably exceeds 0.95 within that operating regime.

#### Q3. With over a dozen distinct objectives (identity, liveness, geometry, texture, etc.), how do we prevent "loss soup" where conflicting gradients destabilize the model and ensure robust convergence?

A: We address the risk of gradient conflict and training instability through two primary architectural mechanisms: a strict Curriculum Training Strategy and Loss Consolidation.

Instead of summing all losses from the start, we serialize the learning process into three protected stages to ensure the shared backbone learns robust features before delicate constraints are applied. Furthermore, we group related objectives into consolidated "Consistency Losses" rather than treating them as independent regression tasks.

1\. Curriculum Training Strategy (Staged Optimization)

We divide training to prevent interference between the Spatial (Identity) and Temporal (Security) branches:

* Stage 1 (Identity & Physical Warm-up): We freeze the Security branch and focus solely on the Spatial branch. The goal is to establish lighting-invariant identity features and learn robustness to physical changes (aging, weight, facial hair) using synthetic augmentation.
* Stage 2 (Security Warm-up): We freeze the Identity branch and train only the Temporal Security branch. This allows the model to learn rPPG and motion cues from low-level features without disturbing the identity manifold.
* Stage 3 (Joint Tuning): Only after both branches are stable do we unfreeze all layers and introduce the Gradient Reversal Layer (GRL) for adversarial disentanglement.

2\. Loss Consolidation (Subspace Consistency)

To further reduce complexity, we bundle related losses into specific consistency objectives for the interpretable subspaces (G, T, F), rather than summing them as loose terms:

* Geometry ($$G$$) & Fine-Grain ($$F$$): Supervised by $$\mathcal{L}_{G-total}$$ and $$\mathcal{L}_{F-total}$$, which enforce strict consistency between real and synthetically aged/occluded images, ensuring stability against physical changes.
* Texture ($$T$$): Explicitly excluded from aging consistency to allow natural drift, supervised only by $$\mathcal{L}_{T-total}$$ (appearance).

_For the complete mathematical definitions, specific formulas for_ $$\mathcal{L}_{G-total}$$ _and_ $$\mathcal{L}_{F-total}$$_, and the full implementation details of the curriculum stages, please refer to Section 8.1 (Curriculum Training Strategy) and Section 8.2 (Teacher: Multi-Modal Split-ViT) in the documentation._
