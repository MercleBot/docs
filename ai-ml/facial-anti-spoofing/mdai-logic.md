---
description: >-
  Deep dive into mDai's anti-spoofing architecture IR analysis, depth geometry,
  surface topology, Deep learning and multi-modal fusion.
---

# mDai Logic

The mDai edge device represents our complete anti-spoofing solution. It combines two independent verification paths: physics-based analysis that measures properties fakes cannot have, and ML based analysis that detects artifacts fakes cannot hide.

Both paths must pass. This dual-path architecture is why mDai achieves FAR below 10⁻⁷ an attacker would need to defeat physics AND fool the ML model simultaneously.

This page focuses on the physics path. The ML path uses the same approach detailed in mApp Logic, running in parallel on the RGB stream.

***

### How mDai Works

The system captures three data streams from a single camera module:

* **IR stream** - Infrared images that reveal subsurface scattering and material properties
* **Depth stream** - 3D geometry computed from IR stereo imaging with projected patterns
* **RGB stream** - Color images for ML-based artifact detection

These streams feed two parallel analysis paths:

```mermaid
flowchart LR
    CAM["Camera Module"] --> IR["IR Stream"]
    CAM --> DEPTH["Depth Stream"]
    CAM --> RGB["RGB Stream"]
    
    IR --> R["Radiometric Analysis"]
    DEPTH --> G["Geometric Analysis"]
    DEPTH --> T["Topological Analysis"]
    RGB --> ML["ML Model"]
    
    R --> PF["Physics Fusion"]
    G --> PF
    T --> PF
    
    PF --> D{"Decision"}
    ML --> D
    
    D --> OUT["Accept / Reject"]
```

The physics path analyzes IR and depth data for properties that attack instruments physically cannot have. The ML path analyzes RGB data for statistical artifacts that betray every fake. Both must pass for the system to accept a presentation.

Let's walk through the physics path in detail.

***

### The Physics Path

The physics path runs three types of analysis on the IR and depth streams. Each targets a different physical limitation of attack instruments.

| Input        | Analysis Path         | What It Detects                                     |
| ------------ | --------------------- | --------------------------------------------------- |
| IR stream    | Radiometric (Physics) | Subsurface scattering, material properties, texture |
| Depth stream | Geometric (Physics)   | 3D structure, planarity, volumetric consistency     |
| Depth stream | Topological (Physics) | Surface curvature, normals, motion parallax         |
| RGB stream   | ML Model              | Statistical artifacts, attack patterns              |

These aren't redundant they catch different attacks. A high-quality print might have convincing texture but zero depth. A mask might have 3D shape but wrong material response. By requiring all three to pass, we eliminate the gaps.

***

## Part 1: Geometric Analysis

We start with geometry because it's the most intuitive, photographs and screens are flat, faces are not.

### 1.1 Depth from Structured Light

The camera module includes an IR projector that emits a pattern of dots onto the scene. IR cameras capture how this pattern deforms based on surface geometry. From this deformation, we compute depth through triangulation:

$$Z = (B × f) / d$$

{% hint style="info" %}
Where,\
&#xNAN;_&#x5A;_ = depth to the surface point\
&#xNAN;_&#x42;_ = baseline between projector and camera\
&#xNAN;_&#x66;_ = focal length\
&#xNAN;_&#x64;_ = disparity (how much each dot shifted from reference)
{% endhint %}

Dots on nearby surfaces shift more than dots on distant surfaces. By measuring these shifts, we recover exact 3D positions with millimeter precision.

### 1.2 Depth Precision

The measurement accuracy depends on system geometry:

$$δZ = Z² × δd / (B × f)$$

{% hint style="info" %}
Where,\
δd = sub-pixel disparity accuracy (typically < 0.1 pixels)

At 0.5m operating distance, this yields \~2mm depth precision.
{% endhint %}

Two millimeters is enough to distinguish facial geometry from flat attack surfaces.

### 1.3 Planarity Detection

The core insight: attack surfaces are flat, faces are not.

We fit a mathematical plane to the recovered 3D points and measure deviation:

$$E = Σᵢ (axᵢ + byᵢ + czᵢ + d)²$$

{% hint style="info" %}
Where,\
(xᵢ, yᵢ, zᵢ) = recovered 3D points\
ax + by + cz + d = 0 = best-fit plane
{% endhint %}

| Surface         | RMS Residual |
| --------------- | ------------ |
| Photo or screen | < 1mm        |
| Real face       | > 5mm        |

The separation is definitive.

### 1.4 Depth Discontinuity

Attack instruments have physical edges phone bezels, photo borders, mask perimeters. These create sharp depth jumps:

$$∇Z = √((∂Z/∂x)² + (∂Z/∂y)²)$$

{% hint style="info" %}
This is just measuring "how fast is the depth changing?"

`∂Z/∂x` = how much depth changes as you move left/right

`∂Z/∂y` = how much depth changes as you move up/down

`∇Z` = the overall rate of change (gradient)
{% endhint %}

Real faces have smooth depth transitions. A phone bezel creates a gradient spike that no facial geometry can produce.

### 1.5 Volumetric Consistency

Real faces occupy predictable volumes:

| Feature                          | Expected Range             |
| -------------------------------- | -------------------------- |
| Nose protrusion from cheek plane | 15–30mm                    |
| Eye socket recession             | 8–15mm                     |
| Forehead-to-chin arc             | Proportional to face width |

_Values vary by individual but fall within anatomical bounds._

Masks fail volumetric checks because manufacturing constraints prevent precise replication of facial spatial relationships.

***

## Part 2: Radiometric Analysis

Geometric analysis tells us the shape is right. But shape alone isn't enough a well-made mask has 3D geometry too. Radiometric analysis goes deeper, detecting whether the material itself is living tissue.

### 2.1 Subsurface Scattering

When IR light hits human skin, it penetrates about 1–2mm into the tissue, scatters through multiple layers, and exits at nearby points. This creates a characteristic soft, diffuse glow.

Paper reflects IR from the surface only no penetration, no scattering. Screens don't emit IR at all they appear as dark rectangles. No attack medium has a subsurface to scatter through.

### 2.2 Screen Behavior

Digital displays fail completely under IR:

**LCD Panels** Backlights emit only visible light. Under IR illumination, the screen appears as a dark rectangle. Displayed content is invisible.

**OLED Panels** Organic emitters are confined to visible wavelengths. The panel reflects IR uniformly from the glass. No content visible.

There's no way to build a screen that shows a face in both visible light and infrared. The physics don't allow it.

### 2.3 Texture Analysis

Real skin has texture pores, wrinkles, sebaceous glands. We capture this using Local Binary Patterns:

$$LBP(P,R) = Σₚ s(gₚ - gᶜ) × 2ᵖ$$

{% hint style="info" %}
Where:\
gₚ = gray value of neighbor p\
gᶜ = gray value of center pixel\
s(x) = 1 if x ≥ 0, else 0
{% endhint %}

Real skin produces organic, irregular patterns. Screens show pixel-grid periodicity. Paper shows fiber patterns. Each has a distinct signature.

### 2.4 Frequency Analysis

Some artifacts are invisible spatially but obvious in frequency space. This converts an image from "what's at each pixel" to "what patterns repeat across the image :

$$F(u,v) = ∫∫ f(x,y) × e^(-j2π(ux+vy)) dx dy$$

{% hint style="info" %}
Where:\
f(x,y) = image intensity at pixel position (x,y)\
F(u,v) = strength of pattern at frequency (u,v)\
u,v = spatial frequencies (how often a pattern repeats)
{% endhint %}

Screens have hidden periodic structures pixel grids, subpixel stripes, refresh artifacts. Real faces have smooth, broadband frequency content. The Fourier transform reveals what direct inspection misses.

***

## Part 3: Topological Analysis

Topology analysis extracts shape information from the depth stream how the surface curves and flows, not just where it is.

### 3.1 Surface Normals

From depth Z(x,y), we compute which direction each surface point faces.&#x20;

This calculates which direction each point on the surface is facing. On a real face, normals vary smoothly nose points outward, cheeks angle back. On a flat photo, every normal points straight at the camera (no variation). On a curved screen, normals follow a cylindrical pattern that doesn't match any face.:

$$n = (-∂Z/∂x, -∂Z/∂y, 1) / |(-∂Z/∂x, -∂Z/∂y, 1)|$$

{% hint style="info" %}
Where, \
n = surface normal (a vector pointing perpendicular to the surface) \
∂Z/∂x = how depth changes in the horizontal direction \
∂Z/∂y = how depth changes in the vertical direction \
|...| = length of the vector (used to normalize it to unit length)
{% endhint %}

Real faces have normals that follow anatomy nose outward, cheeks curving back. Flat attacks have constant normals pointing at the camera. Curved screens have cylindrical patterns that don't match any face.

### 3.2 Curvature Analysis

Surface shape is characterized by principal curvatures κ₁ and κ₂:

| Region Type | Curvature | Facial Location      |
| ----------- | --------- | -------------------- |
| Elliptic    | κ₁κ₂ > 0  | Nose tip, cheekbones |
| Hyperbolic  | κ₁κ₂ < 0  | Nose bridge (saddle) |
| Parabolic   | κ₁κ₂ = 0  | Transition regions   |

Gaussian curvature K = κ₁κ₂ and mean curvature H = (κ₁+κ₂)/2 form a topological signature:

* **Flat attacks**: K = 0, H = 0 everywhere
* **Curved screens**: K ≠ 0 but wrong pattern
* **Real faces**: Anatomically plausible distribution

### 3.3 Motion Parallax

When the head moves, closer points shift more than distant points:

$$δu = f × δx / Z$$

{% hint style="info" %}
Where:\
δu = image displacement\
f = focal length\
δx = head motion\
Z = depth
{% endhint %}

On a real face, nose shifts more than ears. On a flat photo, everything shifts equally. No parallax means no depth means not real.

***

## Part 4: Fusion

### 4.1 Physics Fusion

The three physics analyses produce independent scores:

| Analysis    | Output                        |
| ----------- | ----------------------------- |
| Radiometric | Material authenticity score   |
| Geometric   | Structural authenticity score |
| Topological | Shape authenticity score      |

These combine into a single physics decision:

$$S_physics = Σᵢ wᵢ × Score(fᵢ) / Σᵢ wᵢ$$

{% hint style="info" %}
Where:\
wᵢ = learned weight for feature i
{% endhint %}

### 4.2 Cross-Modal Consistency

Beyond combining scores, we verify agreement:

* IR scattering should correlate with surface roughness from depth
* Geometric structure should match topological curvature
* Temporal variations should be consistent across streams

Disagreement flags sophisticated attacks that fool individual analyses but can't maintain consistency across all of them.

#### Final Decision

The physics path produces a result. The ML path (running on RGB) produces a result. Both must pass:

```
Physics: PASS/FAIL + confidence
ML: PASS/FAIL + confidence

Final: ACCEPT only if Physics=PASS AND ML=PASS
```

This is why mDai achieves 10⁻⁷ FAR. Defeating either path alone isn't enough.

***

### Part 5: Temporal Analysis

Single frames are noisy. We analyze across multiple frames for robustness.

All the analysis above happens per-frame. But single frames are noisy, and sophisticated attacks might slip through occasionally. Temporal analysis adds robustness by requiring consistency across multiple frames.

### 5.1 Multi-Frame Smoothing

$$S_temporal[t] = Σₖ w(k) × S[t-k] / Σₖ w(k)$$

{% hint style="info" %}
Where:\
w(k) = exp(-k/τ)
{% endhint %}

Recent frames weighted more heavily, but consistency required across the buffer.

### 5.2 Physiological Signals

Real faces exhibit involuntary movements:

* **Micro-saccades -** Subtle eye movements
* **Blink patterns** - 12–15 per minute average
* **Micro-expressions** - Involuntary muscle activity

Static attacks lack these entirely.

### 5.3 Parallax Over Time

Across frames, we verify motion follows the parallax equation:

$$Δu_observed ∝ 1/Z$$'

Flat reproductions show uniform motion. Real faces show depth-dependent motion. The correlation is unmistakable.

***

## Security Specifications

| Metric          | Value                                                   |
| --------------- | ------------------------------------------------------- |
| APCER           | < 0.00001% (fewer than 1 in 10 million attacks succeed) |
| BPCER           | < 0.1% (fewer than 1 in 1,000 genuine users rejected)   |
| Latency         | < 50ms                                                  |
| Operating Range | 0.3–1.0m                                                |

***

## What This Achieves

The mDai system doesn't just detect attacks - it verifies reality.

Physics analysis measures properties that no attack medium can have: subsurface scattering requires living tissue, 3D geometry requires actual depth, anatomical curvature requires real bone structure. ML analysis catches everything else the statistical artifacts that betray even sophisticated fakes.

Neither path alone would be enough. Physics can be fooled by sophisticated masks; ML can be fooled by adversarial attacks. But defeating both simultaneously that requires an attack medium that is physically real AND statistically invisible. No such thing exists.

Together, they create a verification standard that attacks cannot meet. Not because we've seen every possible attack, but because we're measuring what makes a face real rather than what makes a fake fake.

That's the difference between playing defense and holding ground that can't be taken.
