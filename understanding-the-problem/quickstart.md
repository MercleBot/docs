---
icon: person-simple
---

# The Basics

### Overview

Proof of human is a verification mechanism that confirms a participant is a real, unique individual—not a bot, not a duplicate account, and not someone controlling multiple identities.

The goal is simple: **one human, one credential.** If you've already registered, you can't register again. If you're not human, you can't register at all.

Mercle implements proof of human using facial biometrics processed entirely on your device. The system never sees your face—only a cryptographic proof that you're real and unique.

***

### Formal Definition

For technical readers: Proof of Human (PoH) is a protocol that cryptographically proves that one—and only one—living human controls a given credential, without disclosing personal data.

The system exposes a public verifier:

```
PoP-Verify(pk, π) → {true, false}
```

Where:

* `pk` is the claimant's public key (where the credential is stored)
* `π` is a zero-knowledge proof attesting that a hidden uniqueness value `u` satisfies three conditions:

<table><thead><tr><th width="171.97265625">Guarantee</th><th>Meaning for the protocol</th><th>Practical consequence</th></tr></thead><tbody><tr><td><strong>Liveness</strong></td><td><code>u</code> was captured during an interactive, anti-spoof session</td><td>Bots and pre-recorded media cannot pass</td></tr><tr><td><strong>Uniqueness</strong></td><td>No previously accepted proof contains a value matching <code>u</code></td><td>Each human can register exactly once (Sybil resistance)</td></tr><tr><td><strong>Non-disclosure</strong></td><td>Only cryptographic commitments are recorded on-chain; raw data never leaves the user's device</td><td>Verifiers learn nothing about the user's biometric data</td></tr></tbody></table>

***

### How It Compares

Proof of human is often confused with KYC (identity verification) or CAPTCHAs (bot detection). They solve different problems:

<table><thead><tr><th width="142.39453125">Parameter</th><th width="213.16015625">Proof of Human</th><th width="172.04296875">KYC</th><th>CAPTCHA</th></tr></thead><tbody><tr><td>What it proves</td><td>Human liveness + uniqueness</td><td>Legal identification for compliance</td><td>Throttle automated traffic</td></tr><tr><td>What it proves</td><td>"This is a real human who hasn't registered before"</td><td>"This is John Smith, passport #12345"</td><td>"This session is probably not a script"</td></tr><tr><td>Data exposed</td><td>None</td><td>Full personal dossier</td><td>Interaction metadata</td></tr><tr><td>Sybil resistance</td><td>Strong</td><td>Weak (same person can pass KYC multiple times)</td><td>Very weak (ML solves most CAPTCHAs)</td></tr><tr><td>Privacy</td><td>High (Full Homomorphic Encryption)</td><td>Low (central database of PII)</td><td>Moderate </td></tr><tr><td>Inclusion</td><td>Anyone with a smartphone camera</td><td>Excludes ~1B people without government ID</td><td>Universal</td></tr></tbody></table>

**Key distinction:**

* **KYC** answers: _"Who are you?"_
* **Proof of Human** answers: _"Are you a unique person?"_ — without needing to know who
* **CAPTCHA** answers: _"Is this session human?"_ — but says nothing about uniqueness or identity

***

### Defining uniquness

At large scale human systems, companies try to capture a **human signature** — a signal that should be tied to a probable human. That signal/signature is reduced to a cryptographic digest and checked against all existing digests. If it matches an existing record, registration is rejected. If it's novel, the credential is issued.

The strength of any proof-of-human system depends on the **collision cost** of its chosen signal: how difficult is it for an attacker to produce a second, distinct signature?

| Signal Type                   | Example                      | Collision Cost | Weakness                                   |
| ----------------------------- | ---------------------------- | -------------- | ------------------------------------------ |
| Email/Social handles          | Gmail, Twitter OAuth         | Very low       | Unlimited free accounts                    |
| Phone/SIM                     | SMS verification             | Low            | SIM farms, VoIP numbers                    |
| Device fingerprints           | Browser canvas, hardware IDs | Low            | VM cloning, spoof headers                  |
| Government ID                 | Passport hash via KYC        | Medium         | Forgery, data leaks, excludes 1B+ people   |
| Social graph                  | Vouching, web-of-trust       | Medium         | Collusion rings, bribery                   |
| **Biometrics (face + depth)** | 3D facial scan with liveness | **High**       | Spoofing (mitigated by depth sensors + ML) |

Mercle uses depth-assisted facial recognition because it offers the highest collision cost while remaining accessible to anyone with a modern smartphone.

***

### What Happens When You Verify

1. **You open the Mercle app** and initiate verification
2. **Your camera captures a 3D facial scan** — depth and infrared sensors confirm you're physically present (not a photo or video)
3. **Anti-spoofing checks run locally** — the app verifies liveness before proceeding
4. **A cryptographic proof is generated on your device** — your actual biometric data never leaves your phone
5. **The proof is checked against the network** — if no matching proofs exists, your credential is issued
6. **You receive your Mercle ID (mID)** — usable anywhere that integrates with Mercle's verification system

Total time: approximately 50 seconds.
