---
description: >-
  Before diving into implementation details, it helps to understand why this
  problem is hard and why most solutions fail.
---

# Theory

### The Threat Landscape

Face recognition is used everywhere smartphone authentication, payment authorization, banking authentication, airport e-gates, national ID systems, access control, employee attendance, and online identity verification. But the attack surface is embarrassingly simple:

| Attack                 | Effort    | Cost             |
| ---------------------- | --------- | ---------------- |
| Printed Photograph     | 5 minutes | $1               |
| Phone Displaying Video | 2 minutes | Already owned    |
| 3D Mask                | 2 days    | $50–200          |
| Silicone Prosthetic    | 1–2 weeks | $500+            |
| AI Generated Video     | 1 day     | Can code with AI |

A determined attacker needs only a social media photograph. An unsophisticated attacker with a home printer can bypass face recognition entirely.

This isn't theoretical. Presentation attacks have compromised authentication systems across banking, enterprise security, and government applications.

***

### Why Current Solutions Fail

The core problem is simple: **cameras see light, and both real faces and fake faces reflect light.**

When you hold a printed photo up to a camera, the resulting image is nearly pixel-identical to a live person. The camera has no way to know the difference because it's only measuring one thing — visible light reflectance — and both sources produce the same measurement.

This is why single-modality defenses always fail:

| Defense            | What It Checks       | How Attackers Beat It  |
| ------------------ | -------------------- | ---------------------- |
| Texture analysis   | Surface patterns     | High-resolution prints |
| Blink detection    | Eye movement         | Video replay           |
| Challenge-response | User interaction     | Real-time deepfakes    |
| Basic depth (ToF)  | Distance measurement | Curved screens, masks  |

Each patch addresses one attack while leaving others wide open. Security becomes a game of whack-a-mole, and attackers have the advantage — they only need to find one hole.

***

### Physics in Real Life

Here's what changes everything, **living tissue has properties that cameras can measure but fakes cannot replicate.**

<figure><img src="../../.gitbook/assets/antuspoof1.png" alt=""><figcaption></figcaption></figure>

**Infrared Subsurface Scattering**

When near-infrared light hits human skin, it doesn't just bounce off the surface. It penetrates about a millimeter into the tissue, scatters through multiple layers, and exits at nearby points. This creates a characteristic soft glow that only living tissue produces.

Paper reflects IR light from the surface — no penetration, no scattering. Screens don't emit IR at all — they appear as dark rectangles. No attack medium replicates subsurface scattering because no attack medium has a subsurface.

**Three-Dimensional Geometry**

Real faces are complex 3D structures. Photographs are flat. Screens are flat. This seems obvious, but measuring it precisely is powerful.

By projecting an infrared dot pattern onto the face and analyzing how it deforms, we can reconstruct exact 3D geometry with millimeter precision. A photograph has zero depth variation. A screen has zero depth variation. The math is unambiguous.

**Anatomical Curvature**

Even masks that replicate 3D shape fail on curvature. A real face has specific topological signatures the nose bridge forms a saddle point, cheekbones are convex, eye sockets are concave. These curvature patterns follow human anatomy.

Masks, even good ones, have manufacturing artifacts. The curvature is never quite right. Either it's too smooth (lost detail) or geometrically inconsistent (wrong proportions). The human face is harder to fake than it looks.

**Motion Parallax**

When your head moves slightly, closer objects shift more in the visual field than distant objects. Your nose moves more than your ears. This is called parallax, and it's a direct function of depth.

On a flat photograph, everything is at the same depth. When the photo moves, every part shifts identically — no parallax. This signal is impossible to fake without actual 3D geometry.

***

### Our Insight

We don't try to detect fakes. We verify what's real.

Instead of asking "does this look like an attack?", we ask "does this exhibit the physical properties of living tissue?" The question is fundamentally different, and it inverts the security model.

Attackers can always create new types of fakes. But they cannot create new physics. As long as we measure properties that require actual biological tissue, the attacker's job is impossible — not just difficult.

***

### System Architecture

The framework supports two deployment modes, optimized for different constraints:

**Edge Path (mDai)** — Uses specialized hardware: infrared imagers, structured light projectors, depth sensors. Measures physical properties directly. Achieves FAR below 10⁻⁷ because it exploits physics that cannot be faked.

**Mobile Path (mApp)** — Uses standard smartphone cameras. No specialized hardware. Compensates through deep learning trained on millions of attacks. Achieves FAR below 10⁻⁴ through statistical pattern detection.

```mermaid
flowchart TB
    A["Presentation Attack"] --> B{"Deployment"}
    
    B --> E1
    B --> M1
    
    subgraph EDGE["Edge Path (mDai)"]
        direction TB
        E1["Specialized Sensors"] --> E2["Physics Detection"] --> E3["FAR < 10⁻⁷"]
    end
    
    subgraph MOBILE["Mobile Path (mApp)"]
        direction TB
        M1["RGB Camera"] --> M2["ML Detection"] --> M3["FAR < 10⁻⁴"]
    end
    
    E3 --> R["Verified Human"]
    M3 --> R
```

Both paths answer the same question. Both exceed ISO/IEC 30107-3 requirements. The difference is in how they get there.

***

### Why Multi-Modal Sensing Matters

No single measurement is unbeatable. High-quality prints might fool texture analysis. Curved screens might fool basic depth sensing. Sophisticated masks might fool IR material detection.

But fooling all of them simultaneously? That requires an attack medium that:

* Has biological subsurface scattering (like real skin)
* Has complex 3D geometry (like a real face)
* Has anatomically correct curvature (like real bone structure)
* Exhibits depth-dependent parallax (like a real 3D object)

No such medium exists. Each modality is a lock. Together, they're a vault.

| Modality         | What It Measures          | Weakness Alone                         |
| ---------------- | ------------------------- | -------------------------------------- |
| RGB Camera       | Visible light reflectance | Cannot distinguish photo from face     |
| Near-Infrared    | Subsurface scattering     | High-quality prints may pass           |
| Structured Light | 3D surface geometry       | Curved screens, some masks             |
| Depth Sensing    | Distance and topology     | Needs fusion for material verification |

The fusion of all four is what makes the system robust. Attackers don't get to choose which modality to defeat they have to defeat all of them.

***

### Where This Goes Next

You now understand the theory: why cameras fail, what makes real faces measurable, and how multi-modal sensing creates an unbreakable chain.

The next question is implementation. How do we actually measure these properties? What's the math? What are the algorithms?

**mDai Logic** covers the edge implementation structured light triangulation, infrared radiometric analysis, depth-based topology, and how the fusion engine combines them.

**mApp Logic** covers the mobile implementation vision transformers, shifted window attention, server-side inference, and how we achieve robust detection with just an RGB camera.

Both paths lead to the same destination: **verified human presence.**
