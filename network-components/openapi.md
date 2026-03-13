---
description: CKKS Homomorphic Encryption Architecture for Large-Scale Biometric Matching
icon: camera-web
---

# mUniq - Uniqueness Network

This section details a hybrid cryptographic system designed for large-scale, privacy-preserving biometric matching. It begins by explaining why traditional encryption fails at this task, requiring data to be exposed for computation. The proposed solution combines the strengths of two advanced cryptographic techniques: CKKS homomorphic encryption to efficiently calculate similarity scores directly on encrypted face embeddings, and a Multi-Party Computation (MPC) tournament to securely find the best match among hundreds of thousands of candidates. This dual approach overcomes the limitations of individual methods, enabling a robust, scalable, and end-to-end secure identification pipeline without ever decrypting sensitive data.

```mermaid
graph LR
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
    classDef action fill:#ffffff,stroke:#333333,stroke-dasharray: 5 5,color:#000000;
    classDef warning fill:#e0e0e0,stroke:#333333,stroke-width:2px,color:#000000;

    subgraph Step1 ["1. PACKING (SIMD)"]
        direction TB
        Raw("<b>Raw Data</b><br/>[Face Vector]"):::action
        Pack("<b>Encryption</b><br/>(Packs entire vector into 1 Ciphertext)"):::unified
        Raw --> Pack
    end

    subgraph Step2 ["2. CALCULATION"]
        direction TB
        Math("<b>Homomorphic Math</b><br/>(Add, Multiply, Rotate)"):::unified
        Noise("<b>Noise Buildup</b><br/>(Math creates 'static')"):::warning
        Math -.-> Noise
    end

    subgraph Step3 ["3. MAINTENANCE"]
        direction TB
        Rescale("<b>RESCALE</b><br/>(The Cleaning Step)"):::unified
        Clean("<b>Reduces Noise</b><br/>(Consumes 1 Level of Modulus)"):::action
        Rescale --> Clean
    end

    subgraph Step4 ["4. RESULT"]
        Final("<b>Encrypted Result</b><br/>(Ready for Decryption)"):::unified
    end

    %% Flow
    Pack ==> Math
    Math ==> Rescale
    Noise -.-> Rescale
    Rescale ==> Final
```

***

### **Cosine Similarity** <a href="#undefined" id="undefined"></a>

```mermaid
graph TD
    %% Force Grayscale / High Contrast Theme
    %%{init: {
      'theme': 'base',
      'themeVariables': {
        'primaryColor': '#ffffff',
        'primaryTextColor': '#000000',
        'primaryBorderColor': '#000000',
        'lineColor': '#000000',
        'secondaryColor': '#ffffff',
        'tertiaryColor': '#ffffff',
        'clusterBkg': '#ffffff',
        'clusterBorder': '#000000'
      }
    }}%%

    classDef box fill:#ffffff,stroke:#000000,stroke-width:1px;
    classDef input fill:#ffffff,stroke:#000000,stroke-width:1px,stroke-dasharray: 5 5;
    classDef math fill:#f4f4f4,stroke:#000000,stroke-width:1px;

    subgraph Inputs ["1. Embedding Extraction"]
        direction TB
        FaceA("<b>Face A</b><br/>(Input Image)"):::input
        FaceB("<b>Face B</b><br/>(Input Image)"):::input
        
        VecA("<b>Raw Vector x</b><br/>(512-Dim Magnitude varies)"):::box
        VecB("<b>Raw Vector y</b><br/>(512-Dim Magnitude varies)"):::box
    end

    subgraph Normalization ["2. Normalization (The Optimization)"]
        direction TB
        NoteNorm("<b>Goal:</b> Make Length = 1<br/>(Removes Lighting/Pose bias)"):::math
        
        NormA("<b>x̃ = x / ||x||</b><br/>(Unit Vector)"):::box
        NormB("<b>ỹ = y / ||y||</b><br/>(Unit Vector)"):::box
    end

    subgraph Calculation ["3. Similarity Measurement"]
        direction TB
        Angle("<b>The Cosine Angle</b><br/>(Directional Difference)"):::input
        
        Formula("<b>Dot Product</b><br/>cos(θ) = x̃ · ỹ<br/>(Simple Multiply-Add)"):::math
        
        Result("<b>Similarity Score</b><br/>(-1.0 to 1.0)"):::box
    end

    %% Flow
    FaceA --> VecA
    FaceB --> VecB

    VecA --> NormA
    VecB --> NormB

    NormA --> Formula
    NormB --> Formula

    Formula --> Result

    %% Context connections
    NoteNorm -.-> NormA
    NoteNorm -.-> NormB
```

Cosine similarity is the gold standard for comparing face embeddings because it measures the angular distance between two vectors rather than their magnitude. This makes the comparison inherently invariant to common variations like lighting and pose, leading to a much more robust facial recognition system. The process begins by mapping each face to a high-dimensional vector. This vector is then normalized to have a unit length, which simplifies the final calculation and avoids costly divisions. Because the vectors are normalized, the cosine similarity calculation reduces to a simple and efficient inner product, which is ideal for privacy-preserving technologies that rely on linear multiply-add operations.

* Embeddings: Each face is mapped to a 512-dimensional vector. $$x \in \mathbb{R}^{512}$$
* Normalization: To standardize the comparison, we enforce a unit norm. This is achieved by scaling the vector, using a very small number $$\epsilon$$  to prevent division-by-zero errors.&#x20;

$$
\tilde{x} = x / \max(\|x\|_2, \epsilon)  \qquad with ~~\epsilon \ll 1
$$

* Cosine Similarity: The similarity between two normalized vectors, $$\tilde{x}$$  and  $$\tilde{y}$$, simplifies from the standard cosine formula to a direct inner product.

$$
\cos(\tilde{x}, \tilde{y}) = \frac{\tilde{x} \cdot \tilde{y}}{\|\tilde{x}\|_2 \|\tilde{y}\|_2} = \tilde{x} \cdot \tilde{y} = \sum_{i=1}^{512} \tilde{x}_i \tilde{y}_i
$$

***

### **Traditional Encryption Falls Short for Computation** <a href="#undefined" id="undefined"></a>

In cryptography, the primary goal has always been to make data unreadable without the correct key. This is known as ensuring confidentiality. However, this strength creates a fundamental problem for modern data processing: to perform any meaningful computation (like searching, analytics, or machine learning), you must first decrypt the data. This moment of decryption, even if brief and on a secure server, creates a window of vulnerability where the plaintext data is exposed.

Traditional cryptographic methods are not designed to overcome this "computational wall."

* Public Key Schemes (RSA/ECC): These are the workhorses of secure communication (like for HTTPS). They are excellent for encrypting data for a specific recipient but offer no way to compute on the encrypted data itself. The only path forward is $$Encrypt -> Transmit -> Decrypt -> Compute$$, which exposes the data.
* Zero-Knowledge Proofs (Pedersen Commitments): These are powerful tools for proving a statement is true without revealing the underlying data (e.g., "I know the solution to this puzzle" without showing the solution). However, their algebraic structure is designed for verification, not for complex calculations like biometric similarity scores.
* Cryptographic Hashes (Poseidon Hash): Hashes are designed to create a unique, fixed-size fingerprint of data. They are extremely fast and excellent for verifying data integrity. But the process is inherently destructive; the original vector structure of a face embedding is completely lost, making it impossible to calculate a similarity score.

The core issue is that these methods treat data as an opaque, untouchable block. To build a system that can _match_ biometric data while it remains encrypted, a fundamentally different approach is needed.

***

### **CKKS: Computing on Encrypted Face Embeddings** <a href="#undefined" id="undefined"></a>

The Cheon-Kim-Kim-Song (CKKS) scheme is a specialized form of homomorphic encryption designed specifically for computations on real and complex numbers. This makes it the ideal cryptographic tool for privacy-preserving machine learning, where data is almost always represented as vectors of floating-point numbers, such as face embeddings. CKKS allows us to perform arithmetic directly on encrypted data, enabling a full biometric matching pipeline without ever decrypting sensitive information.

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
    classDef security fill:#e0e0e0,stroke:#000000,stroke-width:2px,color:#000000;

    subgraph Foundation ["1. Foundation (Ring-LWE)"]
        direction TB
        RLWE("<b>Ring-LWE Problem</b><br/>(Polynomials + Noise)"):::security
        Security("<b>Security Guarantee</b><br/>1. Semantic Security<br/>2. Quantum Resistant (128-bit)"):::unified
        RLWE --- Security
    end

    subgraph Packing ["2. The Plaintext Space (SIMD Magic)"]
        direction TB
        Vector("<b>Input Vector</b><br/>[v1, v2, ... vN]"):::input
        Poly("<b>Polynomial Container</b><br/>(Cyclotomic Ring)"):::unified
        Slots("<b>SIMD Slots</b><br/>(1 Operation = 4096 Updates)"):::unified
        
        Vector -->|Pack| Poly
        Poly -.-> Slots
    end

    subgraph Operations ["3. Homomorphic Ops"]
        direction TB
        
        subgraph Add_Op ["Addition"]
            Op1("Enc(a) + Enc(b) = Enc(a+b)"):::unified
        end

        subgraph Mult_Op ["Multiplication"]
            Op2("Enc(a) · Enc(b) = Enc(a·b)"):::unified
        end

        subgraph Rot_Op ["Rotation (Re-indexing)"]
            Op3("<b>Cyclic Shift</b><br/>[v1, v2, v3] → [v3, v1, v2]"):::unified
            Key("<b>Galois Key</b><br/>(Required for Shift)"):::input
            Key -.-> Op3
        end
    end

    %% Structural Connections
    Foundation --> Packing
    Packing --> Operations
    
    Slots --> Add_Op
    Slots --> Mult_Op
    Slots --> Rot_Op
```

**Cryptographic Foundation: Ring-LWE Security**

The security of CKKS is built upon the hardness of the Ring Learning With Errors (Ring-LWE) problem. At a high level, this problem is equivalent to solving a large system of polynomial equations that has been intentionally distorted with a small amount of "noise." This noise makes it computationally infeasible for an attacker to recover the secret key from the public key and encrypted data.

* Semantic Security: The Ring-LWE foundation provides strong, provable security guarantees.
* Quantum Resistance: Unlike traditional schemes like RSA, which are vulnerable to quantum computers, LWE-based cryptography is believed to be resistant to quantum attacks. The parameters for this system are chosen to provide at least 128-bit classical security, a standard benchmark for strong cryptography.

**The Plaintext Space: Packing Vectors with SIMD Magic**

A key feature of CKKS is its efficiency, which comes from its ability to "pack" a large vector of numbers into a single ciphertext.

* Plaintext Space: Instead of encrypting one number at a time, CKKS encodes an entire vector (e.g., a 512-dimensional face embedding) into a mathematical object called a cyclotomic ring polynomial.
* Slots: You can think of this polynomial as a container with many "slots." A polynomial of degree $$N$$ can hold up to $$N/2$$  complex or real numbers. This allows for Single Instruction, Multiple Data (SIMD) processing, where a single homomorphic operation is applied to all 4096 slots in the vector simultaneously.

This packing mechanism is what makes CKKS powerful for vector-heavy workloads like machine learning.

**Homomorphic Operations: Computing in the Encrypted Domain**

CKKS supports a rich set of arithmetic operations that can be performed directly on ciphertexts. Let $$a$$and $$b$$ be two vectors packed into ciphertexts.

* Addition: Adding two ciphertexts results in a new ciphertext that encrypts the component-wise sum of the vectors $$\text{Enc}(a) + \text{Enc}(b) \rightarrow \text{Enc}(a+b)$$.&#x20;
* Multiplication: Multiplying two ciphertexts results in the component-wise product of the vectors. $$\text{Enc}(a) \cdot \text{Enc}(b) \rightarrow \text{Enc}(a \cdot b)$$.
* Rotation (Slot Re-indexing): This is a crucial operation for vector-wide calculations like inner products. Using a special key (the Galois key), we can cyclically shift the elements within an encrypted vector. For example, we can rotate

$$
\text{Enc}([v_1, v_2, ..., v_n]) ~~to ~~\text{Enc}([v_n, v_1, ..., v_{n-1}])
$$

* &#x20;This allows us to sum up all the elements of a vector after a multiplication without ever decrypting it.

**Error Handling: The Challenge of Noise and the Rescale Solution**

The noise that guarantees security also presents the biggest challenge: it grows with every operation.

1. Noise Accumulation: Addition causes noise to grow linearly, which is manageable. However, multiplication causes noise to grow quadratically, which is much more problematic. After a few multiplications, the noise can grow so large that it overwhelms the original data, rendering the ciphertext useless.
2. Approximate Arithmetic & Scaling: To handle real numbers, CKKS uses a scaling factor `$\Delta$`. A number $$z$$ is encoded as $$\lfloor \Delta \cdot z \rceil$$. After a multiplication of two encrypted numbers, the underlying plaintext is now scaled by $$\Delta^2$$ .
3. The Rescale Operation: This is the primary mechanism for noise control. After a multiplication, we apply a $$Rescale$$  operation. This procedure divides the underlying plaintext by $$\Delta$$  and simultaneously switches to a smaller mathematical modulus (from the pre-defined chain). The effect is twofold:
   * It brings the scaling factor back down from $$\Delta^2$$ to $$\Delta$$, keeping the data's scale consistent.
   * It reduces the size of the noise relative to the message, effectively "cleaning" the ciphertext and extending its computational life. $$\text{Rescale}(\text{Enc}(z), \Delta) \Rightarrow \text{Enc}(z/\Delta)$$ .

The number of moduli in our chain determines the multiplicative depth—the maximum number of sequential multiplications and rescale operations we can perform before the noise becomes unmanageable.

**Vector Normalization vs. Cryptographic Rescaling**

It's important to distinguish between these two concepts:

* Vector Normalization: This is a data pre-processing step performed _before_ encryption. A face embedding vector `$x$` is divided by its magnitude $$\|x\|_2$$  to create a unit vector. This ensures that the cosine similarity is equivalent to a simple inner product.
* Rescaling: This is a cryptographic operation performed _after_ homomorphic multiplication. It divides the encrypted message by the scale $$\Delta$$ to manage noise and control the plaintext scale.

**A Typical Parameter Set**

To tie this all together, here is how a typical parameter set for 512-dimensional inner products is configured:

* Polynomial Degree ( $$N=8192$$ ): Provides a slot capacity of $$N/2 = 4096$$ , which is more than enough to hold a 512-dimensional vector and allows for efficient SIMD operations.
* Coefficient Modulus Chain (e.g. { $${{60, 40, 40, 60}}$$ } bits): This chain of numbers defines the "size" of the mathematical space. The length of this chain determines the multiplicative depth, providing enough "fuel" for the required multiplications, rotations, and rescale operations in an inner product.
* Scale ( $$\Delta = 2^{40}$$): This offers a good balance between the precision of the floating-point numbers and the rate of noise growth. Higher precision would lead to faster noise accumulation.

***

### **CKKS Advantages vs. Trade-offs** <a href="#undefined" id="undefined"></a>

* **Advantages:**
  * **Native Floating Point:** Designed for real number computations (perfect for embeddings)
  * **Approximate Arithmetic:** Small precision loss acceptable for biometric matching
  * **Massive Parallelism:** GPU acceleration possible for bulk operations
  * **No Decryption Required:** Entire similarity pipeline remains encrypted
* **Trade-offs:**
  * **Approximation Error:** \~0.001% precision loss per operation (acceptable for biometrics)
  * **Ciphertext Expansion:** 500x size increase (512 floats → 256KB ciphertext)
  * **Noise Accumulation:** Each operation adds cryptographic noise requiring careful management

***

### The Maximum Finding Challenge: 100000+ Encrypted Similarities

**Post-Similarity Problem:** Have { $${Enc(sim₁), Enc(sim₂), ..., Enc(sim₁₀₀₀₀₀)}$$ } - need maximum without decryption

**Polynomial ArgMax:**

This is a clever workaround to find the maximum value among a set of encrypted numbers. Since homomorphic encryption can't perform a direct comparison like $$A>B$$ , this method uses a polynomial function—which only requires addition and multiplication—to approximate the behavior of a maximum-finding operation.

#### How It Works on Encrypted Data

The core idea is to design a polynomial $$P(x_1, x_2)$$  that, when given two numbers, outputs a value very close to the larger of the two. Since polynomials are just a sequence of arithmetic steps that homomorphic encryption supports, we can compute this directly on encrypted inputs:

$$
P(\text{Enc}(x_1), \text{Enc}(x_2)) = \text{Enc}(P(x_1, x_2))
$$

To find the maximum in a large list, this polynomial comparison is repeated in a "tournament" style, where the winner of each pair moves to the next round until only one value remains.

#### Why This Method Fails at Scale

Despite being a creative solution, the polynomial approach has two fatal flaws that make it impractical for real-world use.

1. It's an Approximation, Not Exact: A smooth polynomial can never perfectly replicate the sharp, decisive logic of a true comparison. This leads to inaccuracies, especially when two encrypted scores are very close. For example, a standard degree-6 polynomial might only achieve \~94% accuracy, which is unacceptable for a reliable system.
2. Exponential Noise Growth: This is the critical failure. Every multiplication in homomorphic encryption adds a small amount of cryptographic noise to the ciphertext. To find the maximum of  $$N$$ items, the polynomial must be applied repeatedly in roughly $$\log_2(N)$$  rounds. The noise from one round carries over and is amplified in the next, causing the total noise to grow exponentially. For a large database of 100,000 items, the noise accumulates so rapidly that it completely drowns out the original data, making the final result meaningless.

***

### &#x20;**MPC Tournament: Distributed Maximum Finding** <a href="#undefined" id="undefined"></a>

```mermaid
graph TB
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
    classDef secret fill:#e0e0e0,stroke:#333333,stroke-width:2px,stroke-dasharray: 5 5,color:#000000;
    classDef input fill:#ffffff,stroke:#333333,stroke-dasharray: 5 5,color:#000000;

    subgraph Network_Layer ["1. P2P Network (The Key Holders)"]
        direction LR
        P1("<b>Node P1</b><br/>(Share sk_1)"):::unified
        P2("<b>Node P2</b><br/>(Share sk_2)"):::unified
        Pn("<b>Node Pn</b><br/>(Share sk_n)"):::unified
    end

    subgraph Logic_Layer ["2. Distributed Logic"]
        direction TB
        Formula("<b>Math:</b> sk = Σ(sk_i)"):::input
        Constraint("<b>Security:</b> Full Key NEVER Exists"):::secret
    end

    subgraph Process_Layer ["3. Collaborative Decryption"]
        direction TB
        CipherText("<b>Input:</b> Encrypted Ciphertext C"):::unified
        
        subgraph Computation ["Step A: Partial Decryption"]
            Dec1("P1 Share"):::unified
            Dec2("P2 Share"):::unified
            DecN("Pn Share"):::unified
        end

        Aggregator("<b>Step B: Aggregator</b><br/>Combine Shares → Plaintext"):::unified
    end

    %% Clean Vertical Connections
    P1 -.-> Formula
    P2 -.-> Formula
    Pn -.-> Formula
    Formula --- Constraint

    %% The Operation Flow
    CipherText --> Computation
    
    %% Implicit Data Flow (Nodes provide compute to the process)
    P1 --> Dec1
    P2 --> Dec2
    Pn --> DecN

    Dec1 --> Aggregator
    Dec2 --> Aggregator
    DecN --> Aggregator
```

After the CKKS homomorphic encryption scheme computes thousands of encrypted similarity scores, we face a critical challenge: finding the maximum score without decryption. The Polynomial ArgMax method fails due to exponential noise growth. The solution is to switch from a single-party computation model (pure HE) to a distributed one using Multi-Party Computation (MPC).

This protocol is structured as a collaborative tournament executed by a network of independent peer-to-peer (P2P) nodes. It leverages distributed key shares to perform exact comparisons on encrypted data without ever exposing the private key or the underlying scores.

**The Foundation: P2P Network and Distributed Keys**

The system is built on two core components:

1. P2P Network Architecture: The computation is handled by a set of $$n$$ parties or nodes,  $$\{P_1, P_2, ..., P_n\}$$, connected by a high-speed, low-latency network. These nodes act as peers, and no single node is in charge.
2. Distributed Key Shares: The CKKS private key $$sk$$ is never constructed or held by any single party. Instead, the nodes run a Distributed Key Generation (DKG) protocol. This results in each party  $$P_i$$ holding a unique _share_ of the private key, `$sk_i$`. These shares are additively homomorphic, meaning: $$\sum_{i=1}^{n} sk_i = sk \pmod{q}$$  To decrypt a ciphertext $$C$$ , all parties must collaborate. Each party $$P_i$$  computes a partial decryption $$\text{DecShare}(sk_i, C)$$ . Combining these shares reveals the plaintext. This ensures that no minority of parties can collude to reconstruct the key or decrypt data.

***

### The **Tournament Algorithm: Collaborative Knockout Rounds**

The algorithm finds the maximum of `$M$` encrypted scores in a series of knockout rounds. The number of rounds required is logarithmic, making it highly efficient.

* Number of Rounds: $$k = \lceil \log_2(M) \rceil$$, For a database of  $$M = 100,000$$ candidates, this requires only $$\lceil \log_2(100000) \rceil = 17$$ rounds of comparisons.

<figure><img src="../.gitbook/assets/mpc.jpeg" alt=""><figcaption></figcaption></figure>

In each round, the set of encrypted scores is divided into pairs. The network of MPC nodes then collaboratively executes a secure comparison protocol on each pair to determine a winner. The winners from all pairs advance to the next round, halving the number of candidates until a single champion score remains.

**The Core Mechanism: The Encrypted Bit Comparison Protocol**

This is the heart of the MPC tournament. The goal is for the parties $$\{P_i\}$$  to take two encrypted scores, $$\text{Enc}(pk, s_A) ~~and ~~\text{Enc}(pk, s_B)$$ , and jointly compute an encrypted bit $$\text{Enc}(pk, b)$$, where $$b=1$$ if $$s_A > s_B$$ and $$b = 0$$ otherwise. This must be done without learning $$s_A$$ or $$s_B$$.

Here is the step-by-step protocol for a single pair comparison:

* Homomorphic Subtraction: Any party can publicly compute the encrypted difference of the two scores. This requires no secret information.&#x20;

$$
C_{diff} = \text{Enc}(pk, s_A) - \text{Enc}(pk, s_B) = \text{Enc}(pk, s_A - s_B)
$$

* &#x20;The problem is now reduced to securely determining the sign of the value encrypted within .
* Secure Masking with a Random Value: To prevent information leakage, the parties must mask the difference before the collaborative decryption. They jointly generate a very large random number $$r$$ such that each party $$P_i$$ holds a share $$r_i$$ . This mask $$r$$ is encrypted and homomorphically added to the difference

$$
C_{masked} = C_{diff} + \text{Enc}(pk, r) = \text{Enc}(pk, s_A - s_B + r)
$$

* Collaborative Partial Decryption: The nodes now engage in the distributed decryption protocol on $$C_{masked}$$. Each party $$P_i$$ uses its private key share $$sk_i$$ to compute a partial decryption message. These messages are broadcast and combined to reveal the masked plaintext value: $$v = s_A - s_B + r$$ Since $$r$$ is a large, cryptographically secure random value known only in shares to the parties, the revealed value $$v$$ leaks no statistical information about the true difference $$s_A - s_B$$.
* Public Comparison and Bit Extraction: With the plaintext masked value $$v$$ now public, any party can perform a simple comparison against the random value $$r$$ . The parties combine their shares $$r_i$$ to reveal $$r$$ and compute the bit $$b: b = (v > r)$$ This is mathematically equivalent to the desired comparison:&#x20;

$$
(s_A - s_B + r) > r \iff s_A - s_B > 0 \iff s_A > s_B
$$

* Re-encryption and Winner Selection: The resulting bit $$b$$ is re-encrypted using the public key to produce $$\text{Enc}(pk, b)$$. This encrypted bit acts as a selector to choose the winning ciphertext for the next round. This can be done homomorphically:&#x20;

$$
\text{Enc}(s_{winner}) = \text{Enc}(pk, b) \cdot \text{Enc}(pk, s_A) + (\text{Enc}(pk, 1) - \text{Enc}(pk, b)) \cdot \text{Enc}(pk, s_B)
$$

**Security and Performance Advantages**

This MPC-based approach provides a robust and efficient solution.

* Zero Single Point of Failure: The system remains secure even if a significant fraction (e.g., up to 49%) of the MPC nodes are malicious or compromised. The distribution of the key ensures there is no single target for an attacker.
* Elimination of Noise Buildup: The comparison logic is handled in plaintext on masked data, completely sidestepping the homomorphic multiplications that cause exponential noise growth in the polynomial method.
* Sub-Second Performance: The computation is dominated by network latency between the nodes. With dedicated, high-speed connections, the 17 rounds of communication can be completed in under a second, providing a scalable and practical solution for finding the maximum among hundreds of thousands of encrypted values.

***

### Scaling, Searching & Storage

This section details the end-to-end architecture for storing, retrieving, and searching 1 billion identity vectors. We utilize a privacy-first approach using Homomorphic Encryption (CKKS) combined with high-performance hardware acceleration (NVIDIA H100s) and optimized storage pathways (NVIDIA GDS and LMDB).<br>
