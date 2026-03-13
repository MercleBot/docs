# mDai SW + HW Communication

## High-Level Overview

mDai was made like an opinionated computer that refuses to move forward unless it’s convinced there’s a real human in front of it and that this human’s data will remain private. Once it is convinced that the user is human it securely extracts the vectors.

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

At a high level, the software stack does three things in a single pass processing flow:

1. Guides a person through a short, active liveness flow (circular head movement).
2. Uses RGB and depth signals to generate a single identity vector on-device.
3. Sends only that vector to the backend for matching, never the raw face image.

Along with this it also has state machines, networking, micro-controllers, watchdogs is there to make those three things reliable, safe, and boringly predictable.

***

### 1. Core Purpose & Philosophy

The core job of the mDAI software stack is:

* To **confirm there is a live human** in front of the device, not a screen or a mask.
* To **distill that human’s face into a single identity vector** on-device.
* To **send only that vector** to the backend for matching, under tight security and time limits.

The design is driven by a few non-negotiables:

* **Privacy-first**
  * Raw face images never leave the device.
  * Frames live only in RAM and are explicitly wiped at the end of a session.
  * The device has no concept of “who” the person is no platform IDs, no usernames.
* **Fail-closed security**
  * If a QR is invalid, a session is expired, or liveness fails, verification stops.
  * If the device is uncertain, it prefers to say “no” rather than “maybe.”
* **Real-time experience**
  * Target around 30 FPS landmark tracking for a smooth guidance flow.
  * End-to-end verification typically completes in \~10–12 seconds.
* **Field reliability over lab perfection**
  * Built to survive bad WiFi, shaky power, and long uptime.
  * Watchdogs, auto-reconnect, and crash recovery are part of the design, not afterthoughts.

***

### 2. How a Verification Session Feels

<figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

From the outside, a complete session looks very simple:

1. The mobile app creates a verification session and shows a QR code.
2. The person walks up to mDAI and lets the device scan that QR.
3. The device connects to the backend, gets authenticated for that specific session, and enters a **READY** state.
4. When the mobile app starts the verification, the device shows a brief countdown and then asks the user to move their head in a circular motion.
5. A small UI on the micro-controller display shows:
   * The tracked nose position.
   * A circular progress ring that fills as the motion is completed.
6. Once the circular motion is successfully captured:
   * The device selects a good frame, preprocesses it, and runs its on-device model.
   * A single identity vector is generated locally.
   * That vector is sent to the backend over a secure channel.
7. The backend matches the vector against enrolled data and sends back success or failure.
8. The device shows a **SUCCESS** or **ERROR** screen and resets to **IDLE** for the next person.

Behind this simple flow is a fairly strict state machine that refuses to skip steps.

***

### 3. Architecture at a Glance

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
    classDef hardware fill:#ffffff,stroke:#333333,stroke-width:1px,stroke-dasharray: 5 5,color:#000000;

    subgraph Hardware_Layer ["Hardware Peripherals"]
        Cam("<b>Vision Sensors</b><br/>RGB + 2x IR + Depth"):::hardware
        Sunrise("<b>Sunrise 5 AI</b><br/>Neural Accelerator"):::hardware
        MCU("<b>Micro-Controller</b><br/>Display Driver"):::hardware
    end

    subgraph Software_Stack ["Cortex-A55 Host (Linux)"]
        direction TB
        
        subgraph Core ["mdai-system (Orchestrator)"]
            State("<b>State Machine</b><br/>BOOT → READY → ALIGN..."):::unified
        end

        subgraph Pipelines ["Processing Pipelines"]
            CamPipe("<b>Camera Pipeline</b><br/>Ring Buffer Mgmt"):::unified
            FaceEng("<b>Face Engine</b><br/>Landmarks & Alignment"):::unified
            LiveTrack("<b>Liveness Tracker</b><br/>Nose Motion Analysis"):::unified
        end

        subgraph Interfaces ["Interfaces"]
            Net("<b>Networking Stack</b><br/>WebSocket + Secure API"):::unified
            Serial("<b>Serial Bridge</b><br/>Compact Status Msgs"):::unified
        end
        
        subgraph Reliability ["System Health"]
            Watchdog("<b>Watchdogs</b><br/>Health Monitor & Auto-Restart"):::unified
        end
    end

    subgraph External ["External Systems"]
        Backend("Backend API"):::hardware
        UI("User Display"):::hardware
    end

    %% Data Flow Connections
    
    %% Camera Flow
    Cam ==> CamPipe
    CamPipe --> FaceEng
    FaceEng --> LiveTrack
    
    %% ML Offload
    FaceEng -.-> Sunrise
    Sunrise -.-> FaceEng
    
    %% Core Orchestration
    State --> CamPipe
    State --> Net
    State --> Serial
    
    %% Micro-controller Flow
    Serial ==> MCU
    MCU ==> UI
    
    %% Network Flow
    Net <==> Backend

    %% Watchdog Supervision
    Watchdog -.-> Core
    Watchdog -.-> Pipelines

    %% Styling for "Data Heavy" pipes vs Control signals
    linkStyle 0,10,11 stroke-width:3px;
```

Think of the mDAI stack as a small distributed system in a box:

* A **Cortex-A55 SBC** running a custom Linux image.
* A **Sunrise 5 AI accelerator** handling the heavy ML lifting.
* One RGB camera, two IR cameras, and a depth emitter.
* A **micro-controller driving the display**, responsible for user-facing feedback.
* A set of system services and watchdogs keeping all this alive.

#### 3.1 Major Software Components

* **mdai-system (core controller)**
  * Owns the state machine (BOOT → IDLE → READY → ALIGN → PROCESSING → SUCCESS/ERROR).
  * Coordinates camera capture, liveness tracking, ML inference, networking, and the micro-controller UI.
* **Camera pipeline**
  * Manages RGB + depth capture via USB.
  * Uses a ring buffer to decouple capture from processing.
* **Face detection & landmark engine**
  * Detects face bounding boxes.
  * Produces high-resolution landmark maps (thousands of points) used for guidance, alignment, and quality checks.
* **Liveness & motion tracking**
  * Tracks the nose landmark in 2D during a circular motion.
  * Computes progress and ensures the motion is continuous and realistic.
* **ML inference pipeline**
  * Runs a ViT-based model on the Sunrise 5 accelerator.
  * Outputs a single identity vector and a spoof / no-spoof confidence.
* **Networking stack**
  * Maintains a secure WebSocket connection for session control and status updates.
  * Uses a secure API channel to send the identity vector to the backend.
* **Micro-controller interface**
  * Sends compact status and progress messages over serial.
  * Drives the display: countdowns, nose tracking, circular progress, success/error screens.
* **System services & watchdogs**
  * Monitor camera health, network connectivity, and state-machine stalls.
  * Restart components if something freezes or crashes.

***

### 4. Camera, Depth & Liveness

The camera pipeline is where most of the “physical world mess” is absorbed.

#### 4.1 Capture Settings

The device typically runs with:

* Resolution tuned for a balance between detail and speed.
* Frame rate around 30 FPS.
* Auto exposure enabled for all relevant streams.
* Depth emitter active when needed for liveness and structure checks.
* Dual IR streams available, depending on the environment and model configuration.

These choices are less about benchmark perfection and more about consistency in real rooms, under real lighting, with real humans moving unpredictably.

#### 4.2 Preprocessing

For each candidate frame:

* Detect a face and crop an appropriate region.
* Rotate and align the face using landmark geometry.
* Normalize and resize to what the ML model expects.
* Attach landmark confidence and visibility scores.

This step is crucial because:

* The anti-spoof model is trained on normalized, aligned faces.
* Texture differences between human skin, screens, and printed surfaces show up best when the face is cleanly aligned.
* Depth checks are easier when the head pose is understood.

#### 4.3 Circular Liveness Motion

The liveness flow is deliberately “active”:

* The user is asked to trace a **circular motion** with their head.
* The nose landmark is tracked in 2D on each frame.
* The micro-controller display shows:
  * Where the nose is currently.
  * A circular progress ring that fills as the motion completes.

Under the hood:

* 3D landmarks are also captured during this motion.
* They are used to confirm true 3D structure and distance, not just a 2D pattern sliding on a flat surface.
* Excessive jitter, sudden jumps, or unrealistic motion patterns can be treated as suspicious.

***

### 5. ML & Identity Vectors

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
    classDef input fill:#ffffff,stroke:#333333,stroke-dasharray: 5 5,color:#000000;
    classDef firewall fill:#ffffff,stroke:#000000,stroke-width:2px,color:#000000;

    subgraph Device_Context ["mDai Device (Trusted Edge)"]
        direction TB
        
        subgraph Sensors ["Raw Inputs"]
            RGB("RGB Data"):::input
            IR("IR Data"):::input
            Depth("Depth Map"):::input
        end

        subgraph Compute ["Sunrise 5 Accelerator"]
            ViT("<b>Vision Transformer</b><br/>(ViT Model)"):::unified
            
            subgraph Tasks ["Inference Tasks"]
                Spoof("<b>Anti-Spoofing</b><br/>(Texture, Artifacts, 3D Check)"):::unified
                Vector("<b>Vectorization</b><br/>(Identity Encoding)"):::unified
            end
        end

        Decision{"<b>Spoof Check</b>"}:::unified
    end

    subgraph External ["External Backend"]
        Cloud("Identity Server"):::unified
    end

    %% Data Flow
    RGB --> ViT
    IR --> ViT
    Depth --> ViT

    ViT --> Spoof
    ViT --> Vector

    Spoof --> Decision
    Vector --> Decision

    %% Logic Paths
    Decision -- "Result: Fake/Spoof" --> Block["<b>REJECT</b><br/>Terminate Session"]:::input
    Decision -- "Result: Real" --> Output("<b>Identity Vector</b><br/>(Mathematical Representation)"):::unified

    Output --> Cloud

    %% The Data Wall
    RGB -.->|BLOCKED| Cloud
    IR -.->|BLOCKED| Cloud
    Depth -.->|BLOCKED| Cloud
    
    linkStyle 10,11,12 stroke-width:2px,stroke-dasharray: 5 5;
```

mDAI’s opinion is simple: the “heavy thinking” should happen on the device, not on a distant server with your raw image.

#### 5.1 On-Device Models

* A Vision Transformer–style model runs on the Sunrise 5 accelerator.
* It learns both:
  * Texture patterns that help detect spoofs.
  * Features that can be compressed into a stable identity vector.

The model is compiled into a format that runs efficiently on the hardware, and inference is orchestrated by native C++ builds on the SBC.

#### 5.2 What We Actually Send

From each successful verification:

* The device produces **one identity vector**.
* That vector is computed using both:
  * The RGB information.
  * The depth information (via depth map signals).

The backend never receives:

* Raw RGB images.
* Raw IR images.
* Depth maps or video frames.

It only sees an identity vector and minimal session context enough to perform matching, but not enough to reconstruct the original face.

#### 5.3 Spoof Detection

Spoof detection is also done on-device and combines:

* Texture cues (skin vs print vs screen).
* Color and pattern artifacts (moire, reflections).
* Depth consistency (real 3D face vs flat plane).

If the anti-spoof classifier is not convinced, the verification is rejected before the backend even has a chance to match anything.

***

### 6. Networking, Privacy & Security

The device is chatty, but cautious.

#### 6.1 Session & QR Binding

* The mobile app requests a verification session from the backend.
* The backend returns an encrypted token, which is embedded in a QR code.
* The mDAI device scans that QR and decrypts the token locally.
* Using that token and its own device identity, it authenticates over a secure control channel.

If anything looks wrong expired token, unknown device, reused QR the session is rejected.

#### 6.2 Secure Channels

The device uses:

* A **secure WebSocket-style channel** to:
  * Authenticate the device for a session.
  * Exchange commands and status (READY, ALIGN, PROCESSING, etc.).
  * Receive the final “success/failure” decision.
* A **secure API call** to:
  * Upload the identity vector for that specific session.

Transport-level security, token verification, and session TTLs are handled at the protocol level so that even if someone sits on the network, they cannot meaningfully reuse or replay what they see.

#### 6.3 Privacy Guarantees

By design:

* Raw images are not sent to the backend.
* Frames live only in memory and are explicitly wiped after the session ends.
* The device does not store long-term biometric logs.
* The device does not know “who” the person is, only that it must produce a vector for this session.

The backend is the only place where identity matching happens, and even there, it is working purely in vector space.

***

### 7. Reliability & Field Learnings

The stack has been exercised in real environments: busy venues, noisy networks, and variable lighting.

Key observations:

* **WiFi quality matters**, but the system is built to reconnect and resume states gracefully.
* **USB and power stability** can impact cameras and micro-controllers:
  * Watchdogs and auto-reconnect logic reduce the need for physical intervention.
* **Long runtimes** exposed memory and freeze issues in earlier versions:
  * These led to native C++ rewrites for critical loops and a more robust ring buffer.

From an operator’s perspective, most “field issues” reduce to:

* Check power and cables.
* Check WiFi strength.
* If in doubt, reboot the services are designed to come up cleanly and resync.

***

### 8. Roadmap Direction (Software)

Looking ahead, the evolution is more about tightening guarantees than changing the core idea.

Planned or desired directions include:

* **Stronger device attestation**
  * Deeper use of hardware-backed keys and trusted execution environments.
  * Clearer proofs that “this is a genuine mDAI device running approved firmware.”
* **Offline-tolerant flows**
  * Ability to queue verifications when the network is momentarily unavailable.
  * Safe, privacy-preserving sync when connectivity returns.
* **Richer diagnostics**
  * Better remote visibility into device health without exposing any biometric detail.
  * Structured logs and telemetry suitable for a dashboard.
  * Adding thermal sensor for becoming at fighting spoof attacks.
* **Tighter security hardening**
  * Certificate pinning and more aggressive rate limiting.
  * Signed updates for micro-controllers and stricter update paths.

What will not change is the core contract:\
mDAI will continue to do liveness and vector generation on-device, and it will continue to treat raw biometric data as something that should never casually leave the hardware that captured it.

***
