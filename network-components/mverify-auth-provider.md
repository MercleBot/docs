---
description: Stateless “human-verified” token service
icon: square-check
---

# mVerify - Auth Provider

The Auth Provider is the final hop in the Proof-of-Personhood pipeline. It accepts a nonce that has been signed on a user’s handset after a local face check, confirms with credential storage that the associated credential is still valid, and returns a short-lived OAuth/OIDC token. Because it handles only signatures, and hashes—not biometrics—it can be deployed as ordinary web infrastructure while giving relying applications an easy, privacy-safe way to ask “is this request coming from a unique, live human?”

```mermaid
sequenceDiagram
    autonumber
    %% Force Base Theme with Single Shade Grey Overrides
    %%{init: {
      'theme': 'base',
      'themeVariables': {
        'primaryColor': '#f0f0f0',
        'primaryTextColor': '#000000',
        'primaryBorderColor': '#333333',
        'lineColor': '#333333',
        'secondaryColor': '#f0f0f0',
        'tertiaryColor': '#ffffff',
        'actorBkg': '#f0f0f0',
        'actorBorder': '#333333',
        'actorTextColor': '#000000',
        'signalColor': '#333333',
        'signalTextColor': '#000000',
        'noteBkg': '#ffffff',
        'noteBorder': '#333333',
        'noteTextColor': '#000000'
      }
    }}%%

    participant App as Relying App<br/>(Backend)
    participant Client as User Client<br/>(mApp / Browser)
    participant Auth as Auth Provider<br/>(Stateless Gateway)
    participant Registry as Uniqueness Node Registry<br/>(Credential Storage)

    Note over App, Client: 1. Nonce Generation
    App->>Client: Generate & Send 32-byte Nonce

    Note over Client: 2. Local Re-Auth
    Client->>Client: Biometric Liveness Check (Face)
    Client->>Client: Sign Nonce with Credential Key

    Note over Client, Auth: 3. Token Request
    Client->>Auth: POST /v1/token<br/>{Signed Nonce, PubKey, Audience ID}

    Note over Auth, Registry: 4. Credential Verification
    Auth->>Registry: Read Credential Registry (Cached)
    
    par Validation Checks
        Registry-->>Auth: Check 1: Status == Active
        Registry-->>Auth: Check 2: Merkle Leaf ∈ Root
    end

    Note over Auth, App: 5. Token Response
    alt Verification Passed
        Auth->>App: Issue JWT / OIDC Token<br/>(Short-lived)
        Note right of App: Latency: < 500ms
    else Verification Failed
        Auth-->>App: Error 401: Unauthorized
    end
```

***

#### Purpose & position in the pipeline

* **Decoupling.** Web2 and Web3 applications need no blockchain RPC or biometric logic; they speak plain HTTPS to the Auth Provider.
* **Final gate.** Every token the service issues is verifiable by developer credentials and users proof; if the credential is quarantined or revoked, the request is denied.
* **Stateless scaling.** Because all authoritative data lives on uniqueness node registry, each Auth Provider instance carries zero user state and can be replicated worldwide.

***

#### High-level flow

1. **Nonce generation** A relying app (or its backend) creates a 32-byte nonce and hands it to the browser or mobile client.
2. **Local re-auth** mApp performs an on-device face check. If liveness passes, the handset signs the nonce with the credential’s private key.
3. **Token request** The signed nonce, the public key, and the requesting app’s `aud` identifier are POSTed to `/v1/token`.
4. **Credential verification** The Auth Provider reads `CredentialRegistry`&#x20;
   * status must be **Active**
   * credential’s Merkle leaf must belong to the current root
   * block height must not be older than Δ blocks (configurable freshness window).
5. **Token response** If every test passes, the server returns a JWT/OIDC token; otherwise it returns an error code.

Nominal end-to-end latency: one HTTP round-trip plus a cached node read, typically under 500 ms within a region.
