---
description: >-
  Anti-spoofing and liveness detection for face recognition. Verifies physical
  human presence using RGB, IR, depth sensing, and deep learning blocking photo,
  screen, mask, and deepfake attack.
icon: watchman-monitoring
---

# Facial Anti Spoofing

### The Problem

Standard cameras cannot tell the difference between a real face and a reproduction. When a photograph is held up to a camera, the pixels look identical to a live person. The camera only sees reflected light and both real skin and printed paper reflect light the same way.

This isn't a software bug. It's a fundamental limitation of how cameras work.

Every patch creates a new attack vector:

* Add blink detection → attackers use video
* Add texture analysis → attackers use high-resolution prints
* Add challenge-response → attackers use real-time deepfakes

The cycle never ends. **The industry needs a fundamentally different approach.**

***

### Our Approach

```mermaid
graph LR
    %% Force Base Theme with Single Shade Grey Overrides
    %%{init: {
      'theme': 'base',
      'themeVariables': {
        'primaryColor': '#f0f0f0',
        'primaryTextColor': '#000000',
        'primaryBorderColor': '#333333',
        'lineColor': '#333333',
        'secondaryColor': '#f0f0f0',
        'tertiaryColor': '#ffffff',
        'clusterBkg': '#ffffff',
        'clusterBorder': '#666666'
      }
    }}%%

    classDef unified fill:#f0f0f0,stroke:#333333,stroke-width:1px,color:#000000;
    classDef input fill:#ffffff,stroke:#333333,stroke-dasharray: 5 5,color:#000000;
    classDef metric fill:#e0e0e0,stroke:#333333,stroke-width:1px,color:#000000;
    classDef goal fill:#333333,stroke:#000000,stroke-width:2px,color:#ffffff;

    subgraph Solutions_Column [" "]
        direction TB
        
        subgraph Solution_A ["mDai (The Physics Engine)"]
            direction TB
            HardwareA("<b>Hardware:</b><br/>IR + Depth + Structured Light"):::input
            
            subgraph Physics_Checks ["Physical Measurement"]
                direction LR
                Check1("<b>IR Subsurface Scattering</b><br/>(Filters Paper/Screens)"):::metric
                Check2("<b>3D Geometry</b><br/>(Filters Flat Media)"):::metric
                Check3("<b>Anatomical Curvature</b><br/>(Filters Rigid Masks)"):::metric
                Check4("<b>Motion Parallax</b><br/>(Filters 2D Video)"):::metric
            end
            
            StatsA("<b>Performance:</b><br/>FAR < 10⁻⁷ (1 in 10M)<br/>On-Device Processing"):::unified
        end

        subgraph Solution_B ["mApp (The Neural Engine)"]
            direction TB
            HardwareB("<b>Hardware:</b><br/>Standard Smartphone Camera"):::input
            
            subgraph ML_Checks ["Vision Transformer Analysis"]
                direction LR
                Detect1("<b>Moire Patterns</b><br/>(Screen Artifacts)"):::metric
                Detect2("<b>Compression Signatures</b><br/>(Digital Forgery)"):::metric
                Detect3("<b>Temporal Inconsistency</b><br/>(Deepfake Glitches)"):::metric
            end

            StatsB("<b>Performance:</b><br/>FAR < 10⁻⁴ (1 in 10k)<br/>Server-Side Processing"):::unified
        end
    end

    subgraph Goal ["The Single Guarantee"]
        direction TB
        Result("<b>HUMAN PRESENCE</b>"):::goal
    end

    %% Wiring within solutions
    HardwareA --> Physics_Checks
    Physics_Checks --> StatsA

    HardwareB --> ML_Checks
    ML_Checks --> StatsB

    %% Wiring to Goal
    StatsA --> Result
    StatsB --> Result

    %% Style the container to be invisible
    style Solutions_Column fill:none,stroke:none;
```

A photograph can look like a face, but it cannot scatter infrared light like skin does. A screen can display a face, but it cannot have three-dimensional depth. A mask can replicate shape, but it cannot match the curvature of real bone structure.

We don't ask "does this look real?" that question has infinite wrong answers. We ask "does this exhibit properties that only a living human can have?" that question has only one right answer.

Our system measures four physical properties simultaneously:

* **Infrared subsurface scattering**: light penetrates living skin and scatters; paper and screens reflect from the surface
* **3D facial geometry:** real faces have depth; photos and screens are flat
* **Anatomical curvature:** bone structure creates specific surface topology; masks can't replicate it precisely
* **Motion parallax:** when the head moves, closer features shift more than distant ones; flat media shows no parallax

No attack medium exhibits all four. By requiring all four to pass, we make successful attacks physically impossible, not just statistically unlikely.

When specialized hardware isn't available, deep learning fills the gap. Vision transformers trained on millions of attacks detect artifacts invisible to human inspection like moire patterns, compression signatures, temporal inconsistencies that betray every fake.

***

### What We Built

Two systems, one guarantee - **verified human presence.**

Here we introduce two method on how we are solving the issue mentioned.

**mDai** is our edge solution. It uses specialized sensors — infrared imagery, structured light projectors, and depth cameras — to measure physical properties directly. Everything processes on-device. No data leaves the hardware. False acceptance rate below 10⁻⁷, meaning fewer than 1 in 10 million attacks succeed.

**mApp** is our mobile solution. It works with any smartphone camera, using server-side vision transformers to detect attack artifacts. No specialized hardware required. False acceptance rate below 10⁻⁴, meaning fewer than 1 in 10,000 attacks succeed.

|                      | mDai (Edge)                   | mApp (Mobile)              |
| -------------------- | ----------------------------- | -------------------------- |
| **Detection method** | Physics-based measurement     | ML-based pattern detection |
| **Hardware**         | IR + Depth + Structured Light | Any smartphone camera      |
| **Processing**       | On-device                     | Server-side                |
| **Security**         | FAR < 10⁻⁷ (1 in 10 million)  | FAR < 10⁻⁴ (1 in 10,000)   |
| **Best for**         | High-security environments    | Universal deployment       |

Both exceed ISO/IEC 30107-3 requirements. Both answer the same question: **Is this a real human?**

***

### Going Deeper

This page gives you the overview. If you want to understand the science behind it:

**Theory** — Why current solutions fail, the physics of detection, and how our system architecture works.

**mDai Logic** — The edge implementation. Structured light, infrared imaging, depth analysis, and how they fuse together.

**mApp Logic** — The mobile implementation. Vision transformers, server pipeline, and how we achieve robust detection without specialized hardware.
