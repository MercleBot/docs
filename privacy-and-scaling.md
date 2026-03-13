---
hidden: true
icon: shield-check
---

# Privacy & Scaling

## Privacy Vulnerabilities Inherent to Face-Scanning Systems

Face templates encode immutable geometry; once disclosed they cannot be “changed” like a password. Four threat classes dominate our risk model:

* **Covert Capture** Long-range lenses or high-density CCTV can acquire frontal images without consent; if the feature extractor is public, those images become query templates.
* **Cross-Correlation** If two providers use comparable embedding spaces, a template leaked from system A can be matched against database B, deanonymising users across applications.
* **Template Inversion** Recent GAN-based inversion reconstructs recognisable faces from 128-D embeddings with FID ≈ 14, enabling doxxing or defamation with synthetic imagery.
* **Secondary Analytics (“Function Creep”)** Raw or lightly processed images contain gender, age, ethnicity, affect—attributable under GDPR’s “special categories” and vulnerable to profiling or discrimination.

These risks scale super-linearly with user-count: a breach in a ten-million-record database enables _N²_ linkage queries against every open-source or commercial model.

## Mitigation Patterns in Current Systems

| Mitigation Layer                        | Technique                                                                    | Field Example                                       | Residual Weakness                                         |
| --------------------------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------------- |
| **Data-minimisation**                   | On-device template extraction; delete raw frames post-feature                | Apple FaceID Secure Enclave                         | Vulnerable if OS jailbreak gains enclave access           |
| **Cancelable Templates**                | Salt + non-invertible transform F(x, salt) before storage                    | ICAO e-Passport “BioHashing” pilot                  | Breaks interoperability; salt escrow risk                 |
| **Zero-Knowledge Proof of Membership**  | User proves “my template ∉ set” without revealing template (zk-SNARK)        | Worldcoin uniqueness backend (Orb → SNARK)          | Heavy prover cost; circuit upgrades needed for new models |
| **Differential-Privacy Noise in Score** | Add Laplace/Gaussian noise to similarity responses                           | Microsoft Azure Face API (rate-limited noisy score) | Only effective if query budget strictly enforced          |
| **Ephemeral Verification Channels**     | Live capture sent over P2P TLS; verifier deletes template after ZKP verified | SwissID mobile e-Gov app                            | Relies on verifier honesty; must audit deletion logs      |
| **Regulatory Ring-Fencing**             | Contractual purpose limitation + DPIA audits under GDPR Art.35               | Estonia’s e-Residency v2 pipeline                   | Compliance varies across jurisdictions                    |

A best-practice stack layers at least three of these controls—local feature extraction, cancelable hashing, and ZK uniqueness attestations—so that no single breach yields linkable templates.

## Principal Scaling Constraints

1. **Computation** 1:N search in a billion-entry gallery naïvely requires 10¹¹ dot-products per enrolment.
2. **Bandwidth & Latency** Edge devices in rural networks may offer slow uplink; large template uploads or interactive ZKP rounds amplify dropout risk.
3. **Verifier Throughput** A bonded verifier cluster must sustain peak‐season enrolments without failing uniqueness checks.
4. **UX Time Budget** Human impatience threshold ≈ 2 s; any second pass or fallback modality raises abandonment.
5. **Storage Footprint** 256-D float templates ≈ 2 KB; at 10 B users the raw store reaches 20 TB excluding indices and backups—manageable but non-trivial for MPC clusters.
6. **Energy & Mobile Compute** Privacy mandates on-device inference; depth CNN + liveness adds small jerks to power day-to-day consumption

## Empirical Solutions Already Deployed at Scale

| Constraint              | Solution Archetype                                                                                           | Real-World Deployment                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------- |
| **1:N Search Cost**     | Two-stage search: (a) Locality-Sensitive Hash (LSH) narrows to k ≈ 1 000; (b) exact cosine on k.             | Aadhaar (fingerprint + iris) deduplication pipeline                         |
| **Bandwidth / Latency** | Quantise template to 8-bit; compress with Brotli; piggy-back upload on background sync.                      | Android Face Unlock GMS. Even tho it's 1:1, it shows things can be managed. |
| **Verifier Throughput** | Shard gallery across MPC nodes by LSH bucket; run uniqueness proofs in parallel; aggregate with Merkle-root. | Worldcoin SNARK farm (2024 release)                                         |
| **UX Budget**           | Fuse depth capture with rolling shutter to collect RGB + IR + motion in a single 300 ms burst.               | Apple FaceID                                                                |
| **Storage Footprint**   | Bloom-filter pre-screen + columnar Zstd compression for cold templates.                                      | Clearview internal archive (leaked spec)                                    |
| **Mobile Energy**       | NNAPI / CoreML offload; depth CNN pruned to 2.2 M params; duty-cycle IR projector.                           | OPPO 3-D Face Pay (China)                                                   |

\
With all that we feel, depth-based facial PoP can hit global scale when privacy engineering (local processing → cancelable hashing → ZK proofs) is paired with computational sharding and compression tricks that bound 1:N complexity to ⇀ O(log N). Field deployments already validate each ingredient; integrating them in one open protocol is an engineering, not theoretical, barrier.



If you feel the same, let's dive into our architecture next!
