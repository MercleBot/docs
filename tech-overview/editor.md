---
icon: gear
---

# Components

A Proof-of-Personhood system succeeds only if its moving parts are few, clearly-scoped, and independently auditable. Our design uses four such parts, arranged in a straight pipeline:

* **mApp** - a phone app that captures and protects the user’s biometrics in a portable fashion
* **mDai** - a specialized hardware for high-entropy face capturing
* **mUniq** - a verifier cluster that proves uniqueness without ever seeing a face
* **mVerify** - and a stateless OAuth service that hands relying apps a “human-verified” token

Every hand-off is either end-to-end-encrypted, zero-knowledge-proved, or immutably logged—so each module can fail, upgrade, or scale without breaking the others. Let's look at them one by one:-

## mApp – Mobile Capture & Credential Wallet

The user-facing app that turns a face scan into a private key vault.

* Captures a software constructed 3D-scan of the face (RGB-only fallback is allowed but tagged **lower-assurance** until the user visits a kiosk).
* Runs liveness and feature extraction on-device; converts the face-vector into a salted, cancelable template and deletes raw frames.
* Wraps the template in AES-GCM, signs the envelope, and posts it over zkTLS to the Verifier Network.
* Holds an ECDSA signing key, an encryption key, and guardian metadata inside Secure Enclave / Android Keystore.
* Re-authenticates locally for every high-value action, signs nonces for Auth Provider, and can trigger key rotation or freeze.

## mDai – High-Assurance Kiosk Scanner

Dedicated hardware for users adding double verification security.

* Sensor stack: RGB, dual IR, ToF depth, IR flood, dot projector, structured-light pattern.
* Same hashing pipeline as mVault, but higher SNR → lower false-reject and stricter false-accept targets.
* Tamper-evident enclosure, secure boot, encrypted sealed storage; can queue templates offline and push in batches.
* A successful mDai scan “up-levels” an existing mApp credential to **double-verified** status making proof of humanity even stronger.

## Verifier Network – Distributed Uniqueness Oracle

Bonded cluster that decides if a face template has been seen before.

* Encrypted Computation: Uses CKKS SIMD and Galois rotations to execute 512-dimension cosine similarity entirely in ciphertext space.
* Encrypted Storage & Matching: Employs an LMDB database for end-to-end encrypted embeddings, supporting both 1:N gallery searches and 1:1 self-matching.
* Privacy-First Comparison: Offloads similarity ranking to a distributed MPC network using masked protocols and secure tournament algorithms to prevent key exposure.
* Performance Benchmarks: Delivers 1:1 verification in <5 seconds and 1:N enrollment (100k+ templates) in <180 seconds via optimized CKKS parameters.

## Auth Provider

Thin edge service that converts “live credential” into a developer-friendly token.

* Receives a nonce signed by mApp after local face re-auth.
* Checks mVerify if credential exists, unfrozen, Merkle root current.
* Returns a short-lived JWT / OIDC token (block height and credential hash in the claims).
* Stateless, horizontally scalable, rate-limited per public key; rotates its JWK set every 24 h.
* Stores zero biometric or personal data, so multiple operators can host independent instances.

