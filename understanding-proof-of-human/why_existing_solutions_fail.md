---
icon: mendeley
---

# Biometrics as the Foundation

Proof of human requires a signal that can verify both humanity and uniqueness. That signal must satisfy five properties simultaneously.

***

### Five Requirements

| Property                       | What It Means                                                               |
| ------------------------------ | --------------------------------------------------------------------------- |
| **High collision cost**        | Expensive for attackers to generate duplicate valid samples                 |
| **Universal accessibility**    | Available to billions without special hardware or institutional credentials |
| **Temporal stability**         | Consistent over years, not weeks                                            |
| **Privacy-compatible**         | Matchable without exposing raw personal data                                |
| **Infrastructure-independent** | Works without relying on governments, telcos, or platforms                  |

Only one category of signals satisfies all five: biometrics.

***

### Why Biometrics Win

#### High Collision Cost

Biometrics are tied to physical bodies. Creating a fake biometric requires:

* Physical spoofing (masks, prosthetics, printed images)
* Each spoof attempt costs money and time
* Detection systems raise the cost further

Compare to phone numbers ($1 per SIM) or social accounts (free to create). Biometrics have orders of magnitude higher collision cost.

#### Universal Accessibility

Face and fingerprint sensors exist in 4.5+ billion smartphones globally. No special hardware purchase required. No enrollment center to visit. No institutional credential to obtain.

Compare to government IDs (1.1 billion people excluded) or specialized biometric hardware (iris scanners, vein readers).

#### Temporal Stability

Skeletal structure — the foundation of facial geometry — remains stable for decades after adolescence. Fingerprint ridge patterns are set before birth and persist for life. Iris patterns remain stable for 30+ years.

Compare to phone numbers (carriers reassign them), behavioral patterns (change with mood, injury, device), or social graphs (relationships evolve).

#### Privacy-Compatible

Modern cryptographic techniques enable biometric matching without exposing raw data:

* **Cancelable templates** — transform biometrics so they can be revoked and reissued
* **On-device processing** — raw biometrics never leave the phone
* **Zero-knowledge proofs** — prove a match without revealing the template

Compare to government IDs (require exposing name, DOB, address) or phone numbers (linked to identity via carrier records).

#### Infrastructure-Independent

Biometric verification can run entirely on-device. No government database lookup. No carrier API. No platform dependency.

Compare to government IDs (require issuing authority) or phone numbers (require telco infrastructure).

***

### Non-Biometric Signals Fail

| Signal Type    | Fails On                                                 |
| -------------- | -------------------------------------------------------- |
| Government IDs | Accessibility (1.1B excluded), Infrastructure dependence |
| Phone numbers  | Collision cost ($1 SIMs), Stability (recycling)          |
| Social graphs  | Collision cost (collusion), Accessibility (cold start)   |
| Behavioral     | Stability (high variance), Collision cost (low entropy)  |

***

### Summary

| Requirement    | Why Biometrics Win                                        |
| -------------- | --------------------------------------------------------- |
| Collision cost | Physical bodies are expensive to fake                     |
| Accessibility  | Billions of smartphones have cameras and sensors          |
| Stability      | Skeletal structure persists for decades                   |
| Privacy        | Cryptographic techniques enable matching without exposure |
| Independence   | On-device processing, no institutional dependency         |

Biometrics are the only signal category that satisfies all five requirements.

