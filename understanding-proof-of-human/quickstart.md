---
icon: user-alien
---

# What is Proof of Human?

Proof of human solves two distinct problems:

1. **Is this a human?** — Not a bot, not AI-generated, not a photo or video replay
2. **Is this a unique human?** — Hasn't registered before under a different credential

The second is a subset of the first. You must verify humanity before you can verify uniqueness. Most existing systems only solve the first problem. Mercle solves both.

***

### Two Problems, One System

| Problem        | What It Answers                            | Who Solves It Today                                              |
| -------------- | ------------------------------------------ | ---------------------------------------------------------------- |
| **Humanity**   | "Is there a real human present right now?" | CAPTCHAs (poorly), basic liveness detection, behavioral analysis |
| **Uniqueness** | "Has this human registered before?"        | Almost no one at scale without KYC                               |

**Why both matter:**

* Solving only humanity → One person creates unlimited accounts
* Solving only uniqueness → Bots and AI pass verification
* Solving both → One credential per real human

The combination is what makes proof of human valuable. It's the primitive that enables "one person, one action" online.

***

### Proof of Human ≠ Identity Verification

This distinction matters. It's the difference between surveillance infrastructure and privacy-preserving infrastructure.

|                          | Identity Verification (KYC)         | Proof of Human                            |
| ------------------------ | ----------------------------------- | ----------------------------------------- |
| **Question answered**    | "Who is this person?"               | "Is this a unique human?"                 |
| **Information revealed** | Name, address, DOB, government ID   | Nothing beyond humanity + uniqueness      |
| **Data model**           | Accumulate personal information     | Minimize to single bit: human / not human |
| **Privacy stance**       | Collect everything, secure it later | Never collect what you don't need         |
| **Failure mode**         | Data breach exposes identity        | No identity to expose                     |
| **Power dynamic**        | Verifier holds leverage over user   | User holds their own proof                |

Traditional KYC asks: _"Prove you are John Smith of 123 Main Street, born January 15, 1985."_

Proof of human asks: _"Prove you are a unique human who hasn't registered before."_

The second question requires dramatically less information to answer — and that's the point.

***

### Four Required Properties

A valid proof-of-human system must satisfy four properties simultaneously. Sacrificing any one breaks the system.

#### 1. Liveness — Solves "Is this a human?"

The credential proves a human is present _right now_, not that a human existed at some point.

This requires:

* Detecting the difference between a live person and a photograph, video, or mask
* Resistance to replay attacks (reusing a previous valid session)
* Binding the proof to a specific moment in time

Without liveness, bots and AI-generated content pass verification. The humanity problem remains unsolved.

#### 2. Uniqueness — Solves "Is this a unique human?"

Each human can obtain exactly one valid credential.

This requires:

* A signal with enough entropy to distinguish 8 billion people
* A matching system that detects duplicates across the entire population
* Resistance to adversaries who control multiple physical bodies (e.g., paying people to enroll)

Without uniqueness, the system collapses to phone-number-level security. One person creates unlimited accounts.

#### 3. Privacy — Enables adoption at scale

The system proves humanness and uniqueness without revealing identity.

This requires:

* On-device processing of raw biometric data
* Cryptographic techniques that enable matching without exposing templates
* No central database of faces, names, or linkable identifiers

A proof-of-human system that creates a global face database would be a surveillance catastrophe. The cure would be worse than the disease.

#### 4. Non-Transferability — Preserves uniqueness over time

The credential cannot be sold, rented, or stolen.

This requires:

* Binding the proof to something the human _is_, not something they _have_
* Re-verification mechanisms that detect transferred credentials
* Economic designs that make transfer unprofitable

If proofs are transferable, a market emerges. Wealthy attackers buy proofs from poor humans, recreating Sybil attacks with extra steps.

***

### Summary

| Missing Property    | Consequence                           |
| ------------------- | ------------------------------------- |
| Liveness            | Bots pass verification                |
| Uniqueness          | One person, unlimited accounts        |
| Privacy             | Surveillance state; users won't adopt |
| Non-Transferability | Credentials become sellable tokens    |
