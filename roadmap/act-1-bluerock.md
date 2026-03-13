---
description: 'Closed-alpha build: prove the end-to-end flow with a human base.'
icon: earth-europe
---

# Act 1 - BlueRock

## Objective

Deliver a working mobile PoP application that runs the full chain—capture → liveness → hash → encrypted upload → zero-knowledge proof → on-chain credential—while guaranteeing that no face image or raw template ever leaves the handset.

***

## Technical scope

| Area                       | Included in Bluerock                                                                                              |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **mVault-alpha**           | RGB capture, on-device liveness, cancelable template, single API endpoint.                                        |
| **Verifier (centralised)** | One hardened cluster running the MPC de-duplication and Groth16 proving flow; no staking or slashing yet.         |
| **mChain contracts**       | `CredentialRegistry` and a minimal `SmartAccountFactory` deployed to an EVM test network via upgradeable proxies. |
| **OAuth façade**           | `/v1/token` endpoint returning an ES256 JWT that contains `cred_hash`, `block_height`, and `merkle_root`.         |
| **Ops tooling**            | Basic dashboard: enrolment count, latency histogram, error code distribution.                                     |

***

## Handover criteria to Act 2 — Redrock

Bluerock closes when:

1. mVault-alpha, the central verifier, and the test-chain contracts have run continuously for a burn-in window _T_ without critical incidents.
2. External auditors have signed off the CredentialRegistry and SmartAccountFactory contracts.
3. Migration scripts and a readiness checklist for deploying decentralised verifier shards are published in the engineering run-book.

With those prerequisites met, the project moves on to **Redrock**: distributing the verifier network, introducing the mDai kiosk, and extending OAuth services.
