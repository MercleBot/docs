# mApp Logic

The mApp mobile solution brings anti-spoofing to any smartphone. Not everyone has access to mDai hardware but everyone has a phone. mApp ensures that accessibility doesn't compromise security. Both mDai and mApp feed into the same verification pool. Users can register through either path, and both answer the same question:&#x20;

**is this a real human?** The difference is how they get there.

mDai measures physical properties that fakes cannot have. mApp detects statistical artifacts that fakes cannot hide. As smartphone cameras improve higher resolution, better sensors, computational photography the gap between these approaches will narrow. mApp is built for that future.

***

## How mApp Works

The system operates as a client-server pipeline. The mobile client handles capture and validation; the server handles inference and decision.

```mermaid
flowchart LR
    subgraph CLIENT["Mobile Client"]
        C1["Capture"] --> C2["Validate Quality"] --> C3["Extract Frames"]
    end
    
    subgraph SERVER["ML Server"]
        S1["Preprocess"] --> S2["Inference"] --> S3["Aggregate"]
    end
    
    CLIENT --> SERVER --> R["Live / Spoof"]
```

**Client-side validation** rejects bad captures before transmission. The client checks head pose (yaw, roll, pitch within acceptable ranges), lighting conditions, and image clarity. If the capture fails validation, the user is prompted to retry. No data leaves the device until quality thresholds are met.

**Server-side inference** runs the anti-spoofing model on validated frames. Frames are processed independently, scores are aggregated, and a final decision is returned.

This split serves three purposes:

1. **Compute efficiency -** Transformer inference is expensive. Running 88 million parameters on mid-range phones degrades user experience.
2. **Model security** - Weights stored on-device can be extracted and reverse-engineered. Server-side deployment keeps detection logic protected.
3. **Continuous improvement** - When new attack vectors emerge, we update the server model. No app updates, no user action required.

***

## Part 1: The Model

### **1.1 Why Vision Transformers ?**

Traditional convolutional neural networks process images through small local windows - typically 3×3 or 5×5 patches. Even with deep architectures, the effective receptive field remains limited. This creates blind spots for attacks that leave global artifacts.

| Attack Artifact          | Spatial Extent    | CNN Limitation                    |
| ------------------------ | ----------------- | --------------------------------- |
| Moire patterns           | Span entire image | Exceeds effective receptive field |
| Paper texture uniformity | Global property   | Local patches match real skin     |
| Boundary artifacts       | Image periphery   | Outside central attention         |
| Lighting inconsistency   | Whole scene       | Normalized away by batch norm     |

Vision Transformers solve this through self-attention. Every region of the image can attend to every other region. Long-range dependencies become visible.

A moire pattern spanning the entire face? The transformer sees the full periodic structure. Uniform paper texture that locally resembles skin? The transformer notices it's too uniform globally. Lighting inconsistencies between face and background? The transformer captures the relationship.

This architectural advantage compounds with scale. As we increase model capacity and training data, transformers continue to improve where CNNs plateau. mApp is built for iterative enhancement each generation pushes FAR lower.

### **1.2 Architecture: Swin Transformer V2**

We use Swin Transformer V2 as our backbone, pre-trained on ImageNet-21K (14 million images across 21,000 categories). This pre-training provides robust low-level feature extraction edges, textures, shapes that transfers well to downstream tasks.

The Swin architecture offers two properties critical for anti-spoofing:

**1.2.1 Hierarchical feature extraction**

The image is processed at progressively lower resolutions, capturing artifacts at multiple scales:

<table><thead><tr><th width="101.68359375">Stage</th><th width="144.9375">Resolution</th><th>What It Captures</th></tr></thead><tbody><tr><td>1</td><td>64×64</td><td>Micro-texture, sensor noise, compression artifacts</td></tr><tr><td>2</td><td>32×32</td><td>Skin pores, fine wrinkles, paper fiber patterns</td></tr><tr><td>3</td><td>16×16</td><td>Facial structure, specular highlights, moire interference</td></tr><tr><td>4</td><td>8×8</td><td>Scene context, illumination consistency, global patterns</td></tr></tbody></table>

Attacks leave traces at different scales. A print attack might pass texture analysis at one resolution but fail at another. The hierarchy ensures nothing slips through.

**1.2.2 Shifted window attention**

Global self-attention is computationally expensive O(n²) for n tokens. Swin computes attention within local windows, then shifts the windows between layers to create cross-window connections. This achieves global context without quadratic cost.

### **1.3 Modifications for Anti-Spoofing**

The pre-trained backbone provides general visual understanding. We modify and fine-tune for liveness detection:

**1.3.1 Classification head**

The original ImageNet head (21,000 classes) is replaced with a binary output layer optimized for live/spoof discrimination. The head outputs a probability score indicating likelihood of presentation attack.

**1.3.2 Multi-scale feature aggregation**

We tap features from multiple stages of the hierarchy, not just the final layer. Attack artifacts manifest at different resolutions aggregating across scales improves detection of subtle signals that single-scale analysis might miss.

**1.3.3 Fine-tuning strategy**

The full network is fine-tuned end-to-end on anti-spoofing data. Early layers (low-level features) receive smaller learning rates to preserve pre-trained representations. Later layers (task-specific features) adapt more aggressively to the liveness detection objective.

**Model Specifications**

<table><thead><tr><th width="350.25">Parameter</th><th>Value</th></tr></thead><tbody><tr><td>Architecture</td><td>Swin Transformer V2-Base</td></tr><tr><td>Input Resolution</td><td>256 × 256 × 3</td></tr><tr><td>Patch Size</td><td>4 × 4</td></tr><tr><td>Window Size</td><td>8 × 8</td></tr><tr><td>Embedding Dimension</td><td>128</td></tr><tr><td>Stage Depths</td><td>[2, 2, 18, 2]</td></tr><tr><td>Attention Heads</td><td>[4, 8, 16, 32]</td></tr><tr><td>Parameters</td><td>~88 million</td></tr></tbody></table>

***

### Part 2: Training

**2.1 Data**

The model is trained on a curated dataset combining publicly available anti-spoofing benchmarks with proprietary data collection. Sources are cleaned, deduplicated, and balanced across attack categories.

The dataset covers:

* **Print attacks** - Photographs on various paper types, finishes, and resolutions
* **Screen replay** - Videos displayed on phones, tablets, monitors across manufacturers
* **3D masks** - Silicone, resin, and paper craft masks at varying quality levels
* **Partial attacks** - Cut-out photographs, eye-hole masks, hybrid presentations
* **Digital manipulation** - Face swaps, deepfakes, morphed images

Coverage spans common attack vectors that dominate real-world attempts, with representation of emerging threats to ensure forward compatibility.

**2.2 Augmentation**

Training employs augmentation strategies that simulate real-world variation without introducing unrealistic artifacts:

* **Geometric transforms** - Random crops, rotations, horizontal flips
* **Color perturbation** - Brightness, contrast, saturation, hue shifts within natural bounds
* **Compression simulation** - JPEG artifacts at varying quality levels to match transmission degradation
* **Blur and noise** - Gaussian blur, motion blur, sensor noise injection
* **Resolution scaling** - Downsampling and upsampling to handle varying capture quality

Augmentation serves dual purpose: it prevents overfitting to specific dataset characteristics, and it hardens the model against capture variability in deployment.

***

## Part 3: Server Pipeline

### **3.1 Preprocessing**

Every frame undergoes standardized preprocessing to match training conditions:

```python
# Resize to model input
image = resize(image, 256, 256)

# Normalize using ImageNet statistics
mean = [0.485, 0.456, 0.406]
std  = [0.229, 0.224, 0.225]
image = (image / 255.0 - mean) / std
```

These normalization values come from ImageNet - the dataset used for backbone pre-training. Using identical statistics ensures the model sees inputs in the expected distribution.

### **3.2 Inference**

Each of the 10 validated frames is processed independently through the model. The output is a probability score between 0 and 1, where higher values indicate greater likelihood of attack.

**Multi-Frame Aggregation**

We aggregate across frames rather than deciding on any single capture:

$$P_spoof = (1/N) × Σ p_spoof[i]$$

{% hint style="info" %}
Where:\
N = number of frames (10)\
p\_spoof\[i] = spoof probability for frame i
{% endhint %}

Aggregation provides three benefits:

**3.2.1 Noise reduction**\
Individual frame errors average out. A momentarily blurry frame or odd lighting in one capture doesn't compromise the result.

**3.2.2 Temporal consistency**\
Attacks must fool all frames, not just one. A looping video or glitching deepfake will show inconsistencies across the sequence.

**3.2.3 Statistical confidence**\
More samples mean tighter confidence intervals. The final score reflects stable model consensus rather than single-frame variance.

***

## Part 4: What the Model Detects

Every attack medium introduces artifacts. The model learns to detect these signals across categories:

### **4.1 Print Attacks**

Paper has different optical properties than skin:

* **Flat color response** - No subsurface scattering creates flat, uniform tones
* **Texture artifacts** - Paper fibers or ink dot patterns at high frequency
* **Missing specularity** - Real skin has subtle shine; matte prints don't

### **4.2 Screen Replay**

Displays introduce artifacts invisible to casual inspection:

* **Moire interference** - Pixel grid interacts with camera sensor, creating wave patterns
* **Color banding** - Limited color depth creates subtle steps in gradients
* **Refresh artifacts** - Rolling shutter captures partial refresh cycles

These artifacts span the entire image - exactly where transformers excel.

### **4.3 Masks**

Physical masks leave traces:

* **Material texture** - Silicone and resin have different micro-texture than skin
* **Boundary discontinuities** - Edge between mask and real skin shows seams
* **Specular irregularities** - Reflectance properties differ from biological tissue

### **4.4 Deepfakes**

Synthetic faces have telltale signs:

* **Blending artifacts** - Face boundary shows processing traces
* **Temporal inconsistencies** - Frame-to-frame coherence breaks down
* **Unnatural micro-expressions** - Synthesis models don't capture subtle muscle movements

**Attack Coverage Summary**

<table><thead><tr><th width="242.18359375">Attack Type</th><th>Detection Signals</th></tr></thead><tbody><tr><td>Print</td><td>Paper texture, flat color, missing specularity</td></tr><tr><td>Screen Replay</td><td>Moire patterns, color banding, refresh artifacts</td></tr><tr><td>3D Mask</td><td>Material texture, boundary discontinuities</td></tr><tr><td>Partial (cut-out)</td><td>Inconsistent lighting, visible boundaries</td></tr><tr><td>Deepfake</td><td>Blending artifacts, temporal inconsistencies</td></tr></tbody></table>

No single artifact catches everything. The model learns to weigh multiple signals simultaneously, creating robust detection across attack types.

***

## Part 5: Security Specifications

<table><thead><tr><th width="173.83984375">Metric</th><th width="180.96484375">Value</th><th>Meaning</th></tr></thead><tbody><tr><td>APCER</td><td>&#x3C; 0.01%</td><td>Fewer than 1 in 10,000 attacks succeed</td></tr><tr><td>BPCER</td><td>&#x3C; 1%</td><td>Fewer than 1 in 100 genuine users rejected</td></tr><tr><td>Latency</td><td>&#x3C; 200ms</td><td>Network + inference time</td></tr><tr><td>Frames Required</td><td>10</td><td>For temporal aggregation</td></tr></tbody></table>

**The Security Gap**

mApp achieves 10⁻⁴ FAR compared to mDai's 10⁻⁷. This 1000× difference reflects fundamental constraints:

**What mDai has:**

* Physical measurements that fakes cannot produce
* Multiple independent sensing modalities
* On-device processing with no network attack surface

**What mApp has:**

* The same visual information available to attackers
* Learned patterns that sophisticated attacks might evade
* Network dependency and server trust assumptions

mApp is highly secure - 1 in 10,000 exceeds industry standards. But it's not physics. The security model is statistical rather than physical.

For most applications app onboarding, social verification, casual authentication mApp provides appropriate security. For high-stakes applications financial authorization, legal identity, border control  mDai remains the right choice.

***

## What This Achieves

mApp extends verified human presence to any smartphone, anywhere.

The model sees what humans cannot moire patterns too subtle for visual inspection, texture uniformities too consistent for biological tissue, temporal inconsistencies too brief for conscious perception. Every print, every screen, every mask, every deepfake leaves traces that statistical learning can find.

Vision transformers are uniquely suited to this task. Global attention captures artifacts that span the entire frame. Hierarchical processing catches signals at every scale. Pre-trained representations transfer knowledge from millions of images. Fine-tuning specializes that knowledge for liveness detection.

The result is robust anti-spoofing without specialized hardware. It's not physics-based detection — nothing running on a standard camera can be. But it's secure enough for real-world deployment, accessible enough for universal adoption, and architected for continuous improvement.

As cameras get better, so does mApp. The gap narrows with every generation.

And when the gap matters, there's always mDai.
