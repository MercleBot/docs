---
icon: link-horizontal
---

# Infrastructure Overview

## **System topology**

```mermaid
graph TD
    %% Force Base Theme with strict overrides to prevent colors
    %%{init: {
      'theme': 'base',
      'themeVariables': {
        'primaryColor': '#f0f0f0',
        'primaryTextColor': '#000000',
        'primaryBorderColor': '#333333',
        'lineColor': '#333333',
        'secondaryColor': '#f0f0f0',
        'tertiaryColor': '#f0f0f0',
        'clusterBkg': '#ffffff',
        'clusterBorder': '#333333'
      }
    }}%%

    %% Single Uniform Style Definition
    classDef unified fill:#f0f0f0,stroke:#333333,stroke-width:1px,color:#000000;
    classDef subcomponent fill:#ffffff,stroke:#333333,stroke-dasharray: 5 5,color:#000000;

    %% Main Nodes
    subgraph Capture_Layer ["Capture Layer (Clients)"]
        direction TB
        mApp("mApp<br/>(Mobile Client)<br/>[Key Attestation]"):::unified
        mDai("mDai<br/>(Hardware Device)<br/>[TEE / Inbuilt Key]"):::unified
    end

    subgraph Verification_Layer ["mUniq (Verifier Network)"]
        direction TB
        mUniq_Cluster("mUniq Cluster<br/>(MPC Session)"):::unified
        
        subgraph Computation ["Secure Computation"]
            CKKS("Computing Nodes<br/>(CKKS Encryption)"):::subcomponent
            Masked("Masked Layer<br/>(Privacy Matching)"):::subcomponent
        end
    end

    subgraph Auth_Layer ["Authentication Layer"]
        mVerify("mVerify<br/>(Auth Gateway)"):::unified
    end

    subgraph Relying_Party ["External Ecosystem"]
        Apps("Relying Applications"):::unified
    end

    %% Connections
    mApp -- "zkTLS" --> mUniq_Cluster
    mDai -- "zkTLS" --> mUniq_Cluster
    
    mUniq_Cluster --- CKKS
    CKKS --- Masked
    
    mVerify -- "Integration" --> Apps
    mVerify -.-> mUniq_Cluster
    
    Apps -- "Auth Request" --> mVerify

    %% Style Subgraphs to be transparent/white
    style Capture_Layer fill:#ffffff,stroke:#666666,stroke-width:1px
    style Verification_Layer fill:#ffffff,stroke:#666666,stroke-width:1px
    style Auth_Layer fill:#ffffff,stroke:#666666,stroke-width:1px
    style Relying_Party fill:#ffffff,stroke:#666666,stroke-width:1px
    style Computation fill:#ffffff,stroke:#999999,stroke-width:1px
```

Four deployed services form the live network: **mApp** (mobile client), **mDai** (hardware device), the **mUniq** (Verifier Network), and the **mVerify**(Auth Provider).

* Capture devices mDai and mApp talk to the uniqueness mUniq cluster over mutually-authenticated zkTLS. The client certificate is an **Android Key Attestation** or **iOS DeviceCheck** token—so the verifier can prove the request originated from an untampered build running on genuine hardware. For mDai every device is treated as a node with an inbuilt key inside a TEE. The private and public key of the node acts as verification methods. The key can never be extracted from mDai, even Mercle doesn't know mDai's private key.
* Uniqueness clusters run a secure-multi-party-computation (MPC) session; the gallery never appears in plaintext on any single machine.
* Computing nodes in mUniq execute **secure cryptographic encryption computation** through CKKS homomorphic encryption; face embeddings remain encrypted throughout the entire matching process.
* A secondary **masked computation layer** performs privacy-preserving maximum similarity finding for enhanced security. The system never exposes raw biometric data or plaintext embeddings; all computations occur on encrypted vectors using lattice-based cryptographic primitives.
* Relying applications integrate only with the Authentication Gateway **mVerify** ; they never handle biometrics or encrypted templates directly or talk with mUniq.

## **Enrolment sequence**

1. **Capture and local processing** - Client SDK captures face imagery, executes liveness verification, and converts the data to a 512-dimensional embedding. The embedding is immediately encrypted using CKKS homomorphic encryption with MPC's participation key.
2. **Secure transmission** - The encrypted embedding is wrapped in AES-GCM transport encryption, signed with an ephemeral enrollment key, and transmitted over authenticated TLS to the CKKS Computing Network.
3. **Encrypted similarity computation** - The network performs homomorphic similarity calculations against the encrypted gallery without ever decrypting individual embeddings. Maximum similarity scores are computed entirely in ciphertext space using optimized CKKS operations.
4. **Credential generation and storage** - Upon successful enrollment validation, the system generates a cryptographic credential tied to the encrypted embedding. Database storage maintains only encrypted vectors with non-linkable identifiers.
5. **Client confirmation** - The Client SDK receives enrollment confirmation with the credential identifier and the enrollment session terminates.

## **Homomorphic Encryption Architecture**

```mermaid
graph TD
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
        'clusterBkg': '#ffffff',
        'clusterBorder': '#666666'
      }
    }}%%

    classDef unified fill:#f0f0f0,stroke:#333333,stroke-width:1px,color:#000000;
    classDef input fill:#ffffff,stroke:#333333,stroke-dasharray: 5 5,color:#000000;

    subgraph Config ["1. System Configuration (The Constraints)"]
        Params("<b>Global Parameters</b><br/>Poly Degree: 8192<br/>Modulus: {60,40,40,60}<br/>Scale: 2^40"):::unified
    end

    subgraph Process ["2. Execution Pipeline (Cosine Similarity)"]
        direction TB
        
        %% Step 0: Input
        Vectors("<b>Input</b><br/>Encrypted User Vector<br/>(Packed in SIMD Slots)"):::input

        %% Step 1: Multiplication
        subgraph Step1 ["Step 1: Multiplication"]
            Mult("<b>Element-wise Product</b><br/>User Vector × Gallery Vector"):::unified
            RelinKey("<b>Relinearization Key</b><br/>(Compresses Ciphertext size)"):::unified
            RelinKey -.-> Mult
        end

        %% Step 2: Precision Management
        subgraph Step2 ["Step 2: Precision"]
            Rescale("<b>Rescaling</b><br/>Drop Modulus & Divide by Scale<br/>(Maintains 128-bit Security)"):::unified
            Params -.-> Rescale
        end

        %% Step 3: Summation
        subgraph Step3 ["Step 3: Aggregation"]
            Rotate("<b>Slot Rotation & Sum</b><br/>Accumulates all slots"):::unified
            GaloisKey("<b>Galois Key</b><br/>(Enables SIMD shifting)"):::unified
            GaloisKey -.-> Rotate
        end

        %% Step 4: Output
        Result("<b>Output</b><br/>Encrypted Similarity Score"):::input
    end

    %% Flow Connections
    Vectors --> Mult
    Mult --> Rescale
    Rescale --> Rotate
    Rotate --> Result
```

**Note -**&#x54;he system employs **CKKS lattice-based encryption** with carefully tuned parameters for 128-bit security:

* **Polynomial degree**: 8192 with coefficient modulus chain `{60, 40, 40, 60}` bits.
* **Scaling factor**: 2^40 for optimal precision-performance balance.
* **Ciphertext operations**: Optimized multiplication, rotation, and summation circuits for cosine similarity.
* **Key management**: Galois keys for SIMD slot rotations, relinearization keys for ciphertext refreshing.
* Encrypted embeddings support direct similarity computation without revealing individual vector components or enabling reconstruction attacks.

_These mechanisms—attested capture, homomorphic encryption, encrypted similarity matching, and stateless authentication—constitute the complete privacy-preserving biometric workflow. Implementation specifics, including CKKS parameter optimization, database schemas, and API specifications, are documented in the component-specific sections that follow._
