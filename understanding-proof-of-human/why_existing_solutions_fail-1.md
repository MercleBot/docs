---
icon: database
---

# Biometric Modalities Compared

Physical biometrics are the only remaining candidates for global-scale proof of human. But not all biometrics are equal. This page compares the five major modalities: face, iris, fingerprint, palm, and voice.

***

### Comparison Overview

| Modality         | Entropy                           | Hardware Required         | Largest Benchmark         | Smartphone Compatible |
| ---------------- | --------------------------------- | ------------------------- | ------------------------- | --------------------- |
| **Iris**         | \~250 bits                        | NIR camera                | 1B+ (government programs) | No                    |
| **Face**         | \~45-50 bits (2D), higher with 3D | RGB camera                | 12M (NIST)                | Yes                   |
| **Fingerprint**  | \~40-80 bits                      | Capacitive/optical sensor | 150M+ (law enforcement)   | Partial               |
| **Palm (print)** | \~40-60 bits                      | RGB camera                | None at scale             | Yes                   |
| **Palm (vein)**  | High                              | NIR camera                | Limited                   | No                    |
| **Voice**        | \~20-40 bits                      | Microphone                | None at scale             | Yes                   |

***

### Iris

**Entropy:** \~250 bits (Daugman's foundational research identifies \~249 degrees of freedom)

**Hardware:** Near-infrared (NIR) camera with controlled illumination. Absent from consumer smartphones.

**Measurement method:** Iris patterns are captured under NIR light, segmented from the eye image, normalized to a fixed polar coordinate system, and encoded using Gabor wavelets into a 2048-bit IrisCode. Matching uses Hamming distance between codes.

**Population-scale benchmark:** Government biometric ID programs have enrolled 1B+ people using iris. False match rate better than 10⁻¹¹ in controlled conditions.

**Strengths:**

* Highest entropy of any biometric
* Stable for 30+ years
* Low false match rate

**Weaknesses:**

* Requires specialized NIR hardware not in smartphones
* Capture friction — precise positioning required
* Eye conditions, bright light, and glasses interfere
* Centralized deployments require dedicated infrastructure

***

### Face

**Entropy:** \~45-50 bits from 2D analysis. 3D reconstruction and multi-frame capture increase effective entropy.

**Hardware:** Standard RGB camera. Every smartphone has one.

**Measurement method:** Deep neural networks extract embedding vectors (typically 128-512 dimensions) from facial images. These vectors encode geometric relationships between landmarks and texture patterns. Matching uses cosine similarity or Euclidean distance between embeddings.

**Population-scale benchmark:** NIST FRTE (March 2025) tested algorithms against a 12 million face gallery. Top algorithms achieved 0.07% false negative rate at 0.3% false positive rate — 99.93% accuracy.

**Strengths:**

* Universal hardware availability (4.5B+ smartphones)
* Non-contact, fast capture
* Mature anti-spoofing (ISO 30107-3 compliant liveness using RGB only)
* Geometric rigidity — skull-anchored, stable over decades

**Weaknesses:**

* Lower raw entropy than iris
* Publicly exposed (photos exist of most people)
* Affected by aging, though bone structure remains stable

**Entropy compensation techniques:**

* 3D reconstruction from monocular video
* Multi-frame fusion (10+ frames)
* Liveness signals add entropy impossible to replicate in spoofs

***

### Fingerprint

**Entropy:** \~40-80 bits depending on capture quality. Single finger typically \~55 bits. Poor sensors yield as low as 12.7 bits.

**Hardware:** Capacitive, optical, or ultrasonic sensor. Common in smartphones but not universal.

**Measurement method:** Minutiae points (ridge endings and bifurcations) are extracted and encoded. Matching algorithms compare minutiae positions and orientations. Some systems also use ridge flow and pore patterns for higher entropy.

**Population-scale benchmark:** Law enforcement databases contain 150M+ prints. Government ID programs have enrolled 1B+ using fingerprint. However, these are high-quality controlled captures, not smartphone sensors.

**Strengths:**

* Established technology with decades of research
* Fast capture (\~1 second)
* Persists for lifetime

**Weaknesses:**

* **Passive exposure** — you leave fingerprints on every surface you touch
* Silicone molds cost \~$50 and defeat many sensors
* Quality highly variable across devices
* Manual laborers, elderly, and those with skin conditions have degraded prints
* Sensor fragmentation — no cross-device standardization

***

### Palm

#### Palm Print (RGB)

**Entropy:** \~40-60 bits from surface patterns (principal lines, wrinkles, creases)

**Hardware:** RGB camera with controlled positioning

**Measurement method:** Principal lines and creases are extracted using edge detection and Gabor filters. Encoding methods include PalmCode and deep learning embeddings.

**Population-scale benchmark:** No independent benchmark at 1M+ scale exists. Academic studies achieved 98% accuracy on smaller datasets using sophisticated multi-scale feature fusion.

**Strengths:**

* Lower passive exposure than fingerprint
* Large capture surface area

**Weaknesses:**

* **Elastic deformation** — palm stretches and folds based on hand position
* Requires precise positioning for consistent capture
* RGB surface patterns have limited discriminative entropy at scale
* Many individuals share similar line configurations

#### Palm Vein (NIR)

**Entropy:** High (vein patterns are unique and subsurface)

**Hardware:** Near-infrared camera to capture hemoglobin absorption patterns

**Measurement method:** NIR light penetrates skin and is absorbed by deoxygenated hemoglobin in veins, creating a pattern image. Vein network is extracted and encoded.

**Population-scale benchmark:** Vendor reports claim false acceptance rate <0.00008% in controlled deployments. No independent billion-scale benchmark exists.

**Strengths:**

* Vein patterns are internal — cannot be passively captured
* High spoofing resistance
* Stable over lifetime

**Weaknesses:**

* Requires NIR hardware not in consumer smartphones
* Full accuracy requires specialized device
* Limited accessibility

***

### Voice

**Entropy:** \~20-40 bits

**Hardware:** Standard microphone. Every smartphone has one.

**Measurement method:** Acoustic features (MFCCs, pitch, formants) are extracted from speech samples. Speaker embeddings are generated using deep neural networks. Matching uses cosine similarity.

**Population-scale benchmark:** No benchmark at 1M+ scale for speaker identification (1:N matching). Most voice biometric deployments are verification (1:1) only.

**Strengths:**

* Universal hardware
* Non-contact
* Natural user interaction

**Weaknesses:**

* **Low entropy** — insufficient for global-scale deduplication
* **High variance** — changes with health, emotion, aging, background noise
* **Passive exposure** — voice recordings are easily captured
* **AI synthesis** — voice cloning is increasingly accessible
* Most voice biometrics designed for 1:1 verification, not 1:N identification

***

### Hardware Availability

| Modality    | Required Sensor  | Smartphones with Sensor   | Global Reach       |
| ----------- | ---------------- | ------------------------- | ------------------ |
| Face        | RGB camera       | \~100%                    | 4.5B+ devices      |
| Voice       | Microphone       | \~100%                    | 4.5B+ devices      |
| Fingerprint | Touch sensor     | \~60% (flagships)         | \~2.7B devices     |
| Palm print  | RGB camera + app | \~100% (with constraints) | Limited by UX      |
| Palm vein   | NIR camera       | \~0%                      | Requires accessory |
| Iris        | NIR camera       | \~0%                      | Requires accessory |

***

### Spoofing Resistance

| Modality        | RGB-Only Liveness  | Spoof Cost                   | Passive Exposure     |
| --------------- | ------------------ | ---------------------------- | -------------------- |
| **Iris**        | N/A (requires NIR) | High                         | Low                  |
| **Face**        | Certified          | $600-$4,000 (silicone masks) | Medium               |
| **Fingerprint** | Insufficient       | \~$50 (silicone mold)        | High (every surface) |
| **Palm print**  | Insufficient       | Low-Medium                   | Low                  |
| **Palm vein**   | N/A (requires NIR) | High                         | None                 |
| **Voice**       | Insufficient       | Low (AI cloning)             | High (recordings)    |

***

### Summary

<table><thead><tr><th width="171.40234375">Requirement</th><th width="95.0390625">Iris</th><th width="113.890625">Face</th><th>Fingerprint</th><th width="114.171875">Palm</th><th>Voice</th></tr></thead><tbody><tr><td>Sufficient entropy for 8B scale</td><td>✅</td><td>✅</td><td>⚠️</td><td>⚠️</td><td>❌</td></tr><tr><td>Smartphone compatible</td><td>❌</td><td>✅</td><td>⚠️</td><td>⚠️</td><td>✅</td></tr><tr><td>Geometric stability</td><td>✅</td><td>✅</td><td>✅</td><td>❌</td><td>❌</td></tr><tr><td>Resistant to passive capture</td><td>✅</td><td>⚠️</td><td>❌</td><td>✅</td><td>❌</td></tr><tr><td>RGB-only anti-spoofing</td><td>N/A</td><td>✅</td><td>❌</td><td>❌</td><td>❌</td></tr><tr><td>Population-scale benchmark</td><td>✅</td><td>✅</td><td>✅</td><td>❌</td><td>❌</td></tr></tbody></table>

\*With 3D reconstruction and multi-frame fusion

**Conclusion:** Face is the only modality that satisfies all requirements for a permissionless, global-scale proof-of-human system. Iris has superior entropy but requires hardware that excludes billions. Fingerprint has passive exposure problems. Palm lacks population-scale validation and requires NIR for full accuracy. Voice has insufficient entropy.

