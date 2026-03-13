---
icon: mobile
---

# mApp - The MercleID App

mApp is the software-only client designed for universal deployment. It transforms any standard smartphone (Android or iOS) into a secure biometric capture terminal without requiring specialized depth sensors or infrared hardware.

Unlike traditional face unlock mechanisms which rely on local OS matching, mApp functions as a Zero-Knowledge Capture Terminal. It captures, encrypts, and proves liveness, but never stores biometric data and never transmits raw images to the backend.

<figure><img src="../.gitbook/assets/Frame 3990.png" alt=""><figcaption></figcaption></figure>

## Core Architecture

mApp is built on three foundational pillars:

1. Deep Learning Liveness: Replaces hardware depth sensing with server-side Vision Transformers (ViT) to detect digital forgery artifacts.
2. Hardware-Backed Trust: Leverages the device's Trusted Execution Environment (TEE) via Android Key Attestation or iOS DeviceCheck to prove the request originates from genuine, untampered hardware.
3. Privacy-First Encryption: Immediately converts face data into CKKS Homomorphic Vectors. The raw image is discarded instantly; only the encrypted vector leaves the device.

## Data Processing Pipeline

The following diagram illustrates how mApp handles data from the moment of capture to network transmission. Note the strict separation between the Unsafe World (OS/UI) and the Secure Context.

```mermaid
graph TD
    %% Force Grayscale Theme
    %%{init: {
      'theme': 'base',
      'themeVariables': {
        'primaryColor': '#ffffff',
        'primaryTextColor': '#000000',
        'primaryBorderColor': '#333333',
        'lineColor': '#333333',
        'secondaryColor': '#f4f4f4',
        'tertiaryColor': '#e0e0e0',
        'clusterBkg': '#fafafa',
        'clusterBorder': '#999999'
      }
    }}%%

    classDef secure fill:#e8e8e8,stroke:#333333,stroke-width:2px;
    classDef process fill:#ffffff,stroke:#333333,stroke-width:1px;
    classDef output fill:#333333,stroke:#333333,stroke-width:2px,color:#ffffff;

    subgraph User_Device ["User Device (Mobile)"]
        direction TB
        
        subgraph Input_Layer ["1. Capture"]
            Camera("<b>RGB Camera</b><br/>(Video Stream)"):::process
            Quality("<b>Quality Gate</b><br/>(Focus, Lighting, Pose)"):::process
        end

        subgraph Secure_Enclave ["2. Secure Processing (TEE)"]
            Attest("<b>Device Attestation</b><br/>(Android Key / iOS DeviceCheck)"):::secure
            Liveness("<b>Liveness Check</b><br/>(Motion & Artifact Analysis)"):::secure
            Encrypt("<b>CKKS Encryption</b><br/>(Vectorization & Packing)"):::secure
        end

        subgraph Transport_Layer ["3. Transmission"]
            zkTLS("<b>Mutually Auth zkTLS</b><br/>(Transport Tunnel)"):::output
        end
    end

    %% Flow
    Camera --> Quality
    Quality --> Liveness
    
    %% Security Injection
    Attest -.->|Sign Request| Liveness
    
    Liveness -->|Embedding| Encrypt
    Encrypt -->|Ciphertext| zkTLS
    
    %% Data Disposal
    Liveness -.->|Raw Data Purge| Garbage("<b>Discard Raw Image</b>"):::process
```

## Integration Flow

Relying applications do not handle biometrics directly. The mApp SDK handles the entire capture-to-token lifecycle:

1. Initialize: App requests a nonce from the Auth Provider.
2. Capture: mApp launches the camera UI and guides the user.
3. Process: Liveness is verified, and the vector is encrypted.
4. Tokenize: The mApp SDK returns a signed JWT to the host application only after the backend confirms validity.
