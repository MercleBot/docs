---
icon: ban
---

# Why Existing Solutions Fail

Before building something new, we evaluated every major approach to human verification. Each fails at least one critical requirement for a global-scale proof-of-human system. CAPTCHAs fail against vision models. Phone verification falls to SIM farms. Social proof fractures under coordinated inauthentic behavior.

***

### Government IDs

Government-issued documents (passports, national IDs, driver's licenses) are the traditional gold standard for identity verification.

**What works:**

* Legally recognized and difficult to forge at scale
* High entropy (unique identifiers, photos, biometric data)

**What breaks:**

* **1.1 billion people lack any form of ID** — World Bank data shows 14%+ of the global population excluded, disproportionately the poorest and most marginalized
* **Institutional gatekeeping** — Requires trust in government issuance; fails in jurisdictions with corruption, political exclusion, or collapsed institutions
* **Centralized verification** — Checking validity requires integration with government databases, creating single points of failure and surveillance vectors
* **No native digital binding** — A photo of an ID doesn't prove the holder is present; enables credential sharing
* **Revocation is political** — Governments can revoke or refuse IDs for political reasons

**Bottom line:** The 1.1 billion unidentified people aren't edge cases — they're precisely who needs permissionless digital identity most.

***

### Phone Numbers

SMS verification is the most widely deployed "humanness" signal on the internet today.

**What works:**

* Near-universal mobile penetration (8.6 billion subscriptions globally)
* Familiar user experience with low friction

**What breaks:**

* **SIM farms defeat it** — Bulk SIMs cost $0.50–$2 each; attackers run farms with thousands of numbers
* **Low entropy** — Only \~10 billion possible numbers globally (\~34 bits); trivially enumerable
* **Telco dependency** — Requires carrier infrastructure; excludes people without service
* **Number recycling** — Carriers reassign numbers, creating identity collisions
* **Regulatory capture** — Governments can compel carriers to block numbers or intercept SMS

**Bottom line:** If a SIM costs $1 and a Sybil account yields $0.10 in value, an attacker with $10,000 creates 100,000 fake identities. Phone verification is a speed bump, not a wall.

***

### Social Graphs (Web of Trust)

Web-of-trust systems use social connections as proof of humanity — if enough trusted humans vouch for you, you're probably human.

**What works:**

* Decentralized with no central authority required
* Leverages existing human relationships
* Resistant to isolated bot creation

**What breaks:**

* **Cold start problem** — New users with no connections cannot bootstrap trust; creates gatekeeping by incumbents
* **Collusion attacks** — Coordinated groups can vouch for fake identities; 50 colluding humans can create unlimited Sybils
* **Cultural bias** — Favors well-connected individuals; excludes the socially marginalized
* **Graph topology attacks** — Adversaries analyze structure to identify and target verification bottlenecks
* **Doesn't scale** — Human attention is scarce; can't process billions of verifications

**Bottom line:** Social proof is only as strong as the weakest trusted node. A single compromised voucher injects unlimited fake identities into the graph.

***

### Behavioral Biometrics

Behavioral signals — keystroke dynamics, mouse movements, typing cadence — offer continuous, passive authentication.

**What works:**

* Non-intrusive; captured in background
* Hard to consciously replicate
* Continuous rather than point-in-time

**What breaks:**

* **High variance** — Your typing changes when tired, injured, stressed, or using a different device
* **Low entropy** — Insufficient distinctiveness for global-scale deduplication (\~20-50 bits)
* **Device dependency** — Keyboard/mouse behaviors don't transfer across mobile, tablet, desktop
* **AI synthesis** — Generative models now mimic behavioral patterns with high fidelity
* **Privacy concerns** — Continuous monitoring creates detailed activity profiles

**Bottom line:** Useful for session authentication but lacks the stability required for one-time identity binding.

***

### Summary

| Approach              | Why It Breaks                            |
| --------------------- | ---------------------------------------- |
| Government IDs        | 1.1B excluded; institutional gatekeeping |
| Phone numbers         | $1 SIM farms                             |
| Social graphs         | Cold start; collusion at scale           |
| Behavioral biometrics | High variance; low entropy               |

Every non-biometric approach fails under real-world conditions. Only physical biometrics remain as candidates for global-scale proof of human.

