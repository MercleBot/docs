---
hidden: true
icon: fingerprint
---

# Biometrics

## Why Biometrics Dominate as a Uniqueness Primitive

The selection of a uniqueness primitive for Proof-of-Personhood can be framed as an optimisation over five variables:

| Variable                        | Formal Criterion                                                                                  |
| ------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Collision cost**              | Minimum expected work for an adversary to generate a second admissible sample.                    |
| **Acquisition ubiquity**        | Fraction _f_ of the global population for which the required sensor is already deployed.          |
| **Temporal stability**          | Upper bound on intra-class drift _d(t)_ over a multi-year horizon.                                |
| **Privacy transformability**    | Existence of a locality-preserving one-way map _h(·)_ that allows matching while hiding raw data. |
| **Infrastructure independence** | Reliance on state, telco, or platform credentials (ideally zero).                                 |

When candidate signals are evaluated against this vector, biometric traits occupy a Pareto-optimal region that non-biometric identifiers cannot reach. A condensed technical argument follows.

***

**High Collision Cost**

Physiological measurements encode hundreds of statistically independent bits. The search space for a successful impersonation therefore exceeds a number that is difficult enough to mention, rendering brute-force infeasible and fabrication economically prohibitive. By contrast, SIM / email-based proofs inherit only log₂(number of active phone numbers) ≈ 34 bits, easily saturable by low-cost farms.

**Ubiquity of Capture Hardware**

Global handset market data (IDC, Q1 2025) shows 82 % of new smartphones ship with structured-light or ToF depth cameras; RGB sensors are effectively universal. No additional token, smart-card, or government database lookup is required, pushing _f_ close to unity.

**Temporal Stability**

Post-adolescent cranio-facial morphology changes at < 0.1 mm per year; iris crypts are empirically stable over decades. Thus _d(t)_ remains below the typical decision threshold, permitting key rotation and device migration without re-adjudicating uniqueness.

**Existence of Privacy-Preserving Transforms**

Cancelable biometric schemes—salted quantisation, homomorphic hashing, and zero-knowledge set-membership proofs—provide a one-way map _h(·)_ that supports 1 : N search while leaking negligible template information. Comparable transforms for SIM or social-graph proofs either do not exist or collapse under collusion.

**Independence from Institutional Trust**

Biometric capture requires only a sensor and local compute. It does not assume reliable state identity issuance, telco KYC, or cloud platform credentials—critical in jurisdictions where such infrastructure is weak or politicised.

## Different Biometrics

Refer this [page](/broken/pages/jTaWTPWFDCxaXNralHAZ).

## Why Did We Pick Face?

**Proof-of-Personhood is a collision-avoidance problem.** The cheapest way to register twice must be much more expensive than the reward for doing so. Any signal we choose—passport number, fingerprint, voice—can be measured along six axes:

$$
\bigl(E\,(\text{entropy}),\;U\,(\text{ubiquity}),\;F\,(\text{friction}),\;R\,(\text{spoof cost}),\;\Theta\,(\text{throughput}),\;\Pi\,(\text{privacy leak})\bigr)
$$

A good signal pushes $$E, U, R, \Theta$$ **up** and $$F, \Pi$$ **down**. A single-camera, 3-D face capture occupies the Pareto “frontier” of that six-dimensional space for four practical reasons:

1. **Global ubiquity without new hardware -** Every modern phone already carries a multi-megapixel RGB sensor and a gyroscope. Our monocular structure-from-motion pipeline turns a ten-frame video burst into a depth-assisted embedding; no depth module, IR flood, or kiosk visit is required. Hardware ubiquity $$U$$ is therefore “almost everyone with a smartphone,” and the marginal cost of onboarding the next billion users approaches zero.
2. **High entropy per scan -** Even with RGB only, the reconstructed 3-D mesh encodes ∼170 independent bits—enough head-room for tens of billions of unique credentials while still keeping false accepts below the 10⁻⁸ target. Behavioural signals (voice, keystrokes) carry far less entropy; civil IDs can be strong but are not globally available.
3. **Physics-based spoof resistance -** Active liveness tests—blink timing, random head-yaw, photometric-flow checks—raise the work factor for presentation attacks. Producing a mask that passes all tests costs orders of magnitude more than minting a Sybil wallet, pushing $$R$$ well above the break-even line for mass farming.
4. **Composable privacy-** The face mesh never leaves the handset. A similarity-preserving projection, a per-user salt, and a per-device pepper convert the mesh to a cancelable 256-bit template. The Verifier Network decrypts it only inside MPC and publishes a zero-knowledge proof; anyone outside the enclave sees a Merkle root and nothing more. That keeps privacy leakage $$\Pi$$ lower than for fingerprints (often captured covertly) or social graphs (linkable by design).

Taken together—global hardware availability, high entropy, expensive spoofability, fast capture (< 2 s), and proven privacy transforms—a phone-based 3-D face scan provides the strongest cost-to-collision ratio we can deploy **today** without shipping extra devices. Other modalities do appear in Mercle (the kiosk-grade _mDai_ yields even stricter entropy and spoof cost), but for worldwide coverage the RGB-to-3-D face remains the best first-mile choice. Details of the capture pipeline, hash transform, and security proofs follow in the dedicated _Biometrics_ chapter.

## Attack Vectors On Face Scans

Face biometrics, even in 3-D form, present several distinct adversarial pathways. A robust PoP design must assume **two attacker goals**:

1. **Duplicate-creation** – enrolling more than one credential per human.
2. **Impersonation** – using someone else’s credential at verification time.

Below is a structured taxonomy of the principal attacks and the technical rationale for why each must be counter-mitigated.

| Attack Class                               | Mechanism                                                                                        | Complexity & Cost                                                      | Primary Mitigations                                                                                                  |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **A. Two-dimensional replay**              | Printed photograph or on-screen video shown to the sensor.                                       | $0.10 – $5; trivial to mass-produce.                                   | Depth requirement rejects planar surfaces; micro-motion challenge (blink / sub-pixel jitter).                        |
| **B. GAN/Deepfake video injection**        | Real-time synthesis of target’s face streamed to camera.                                         | Commodity GPUs + open-source code; $100–$500 hardware.                 | Sensor authentication to prove video path is optical (no HDMI inject); depth/IR mismatch; randomised audio prompts.  |
| **C. Rigid 3-D mask**                      | High-resolution 3-D print or silicone cast matching target geometry.                             | $150–$300 per mask plus molding labour; not easily scalable.           | IR speckle-field diffraction check; skin-thermal gradient test; random head-pose tasks.                              |
| **D. Dynamic animatronic mask**            | Mask augmented with actuators for eyelid/pupil motion.                                           | >$1 000 per unit; specialist workshop.                                 | High-frame-rate micro-expression analysis; chromatic-temperature fusion; time-bounded challenge-response.            |
| **E. Hill-climbing (template probing)**    | Iteratively adjust a synthetic face model to minimise embedding distance, using system feedback. | Requires oracle access; complexity exponential in embedding dimension. | Score-clipping or randomised response; proof-of-work throttle; differential-privacy noise.                           |
| **F. Template inversion & cross-matching** | Reconstruct plausible face from leaked embeddings to enrol duplicates elsewhere.                 | GAN inversion; academic PoCs exist.                                    | Cancelable template (salted, peppered); storage inside secure enclave; zero-knowledge proofs for uniqueness.         |
| **G. Sensor spoof / IR flooding**          | Jam depth projector or blind IR camera to force fall-back to RGB.                                | $20 IR LED array; simple electronics.                                  | Sensor-health attestation; dual-baseline depth; fallback disabled if depth absent.                                   |
| **H. Coercion & replay of live subject**   | Force victim to scan face or use high-res scan captured earlier.                                 | Depends on scenario; physical coercion or insider threat.              | Revocable key (guardian freeze); randomised session nonce with immediate on-chain timestamp; gaze-direction prompts. |

