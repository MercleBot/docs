# mDai Assembly

mDAI is designed to feel like an compact, minimal and approachable tool. It should invite people to walk up, look into it and follow a short guided interaction, rather than feel like a gate or a surveillance box.

Inside this simple cylinder is a tightly constrained hardware stack whose job is clear:

* Capture high quality RGB, IR and depth data from a human face.
* Run liveness and identity logic locally.
* Produce a privacy preserving identity vector.
* Do all of this in a package that is portable, robust and visually memorable.

This document describes how the physical device is put together and why the major design choices were made.

***

### A. Vision And Design Philosophy

#### A.1 Original Design Goal

The goal from day one was to build a device that feels like a small sci-fi gadget rather than a kiosk or a wall terminal.

We wanted mDAI to:

* Look futuristic but not cold or clinical.
* Feel iconic enough that people remember it after a single interaction.
* Be friendly and non-threatening across age groups and cultures.
* Read as “a clever object” rather than “a piece of infrastructure”.

Rounded geometry, a cylindrical silhouette, soft light and a small, focused screen all contribute to this character. Someone may only use mDAI once in their life; that one experience should feel smooth, clear and considered.

#### A.2 Constraints That Shaped The Device

The industrial design had to work under several concrete constraints:

*   **On device inference and privacy**

    All core logic runs locally. Raw face frames are processed in memory, converted into an identity vector and then wiped. This required:

    * A compute module capable of running ML and encryption.
    * Enough thermal headroom to do that repeatedly.
    * A form factor that still feels handheld and compact.
*   **Multi sensor imaging**

    For liveness and uniqueness, plain RGB is not enough. The device needs:

    * RGB for appearance and micro expressions.
    * Infrared for low light conditions.
    * Depth for 3D structure and spoof resistance.

    That pushed us toward a dedicated depth camera module that provides RGB, IR and depth in a single calibrated unit.
*   **Minimal but clear user interface**

    The device has to guide the user through:

    * Positioning and alignment.
    * A short active motion.
    * A clear success or failure outcome.

    Too little UI feels confusing. A full tablet screen dominates the design. We settled on:

    * A small front display for precise cues.
    * A subtle LED ring at the base for ambient feedback.
*   **Thermals**

    A compute module running vision workloads and a depth camera capturing at real-time frame rates both generate heat. The internal layout needed:

    * A direct airflow path across the compute board.
    * Rear or side venting that does not spoil the front aesthetic.
    * Space for a fan and heatsink in the right orientation.
*   **Battery and portability**

    mDAI is meant to be carried and placed on tables at events, offices or pop-up locations. We targeted:

    * A practical runtime of around 5 to 6 hours under typical verification usage.
    * Support for swapping or supplementing battery packs when needed.
    * A size and weight that remain comfortable in the hand.

These constraints were considered together, not sequentially. Changing the compute module affects thermals, battery size, shell dimensions, cost and even mounting options for the camera and display.

#### A.3 Intentional Trade-offs

Some key trade-offs were made deliberately:

*   **Data quality over minimum power and cost**

    We chose to keep a richer sensor stack and on device processing instead of cutting down to a minimal RGB-only setup. The core value of mDAI depends on robust liveness and identity, which require better data.
*   **Moderate runtime over maximum runtime**

    Very large battery packs would increase runtime but also add bulk and cost. A mid-sized pack that supports several hours of real usage, plus the ability to recharge or swap, is a better balance for a portable device.
*   **Small screen over large screen**

    A large display made early prototypes look like small kiosks. A smaller panel, paired with an LED ring, keeps the visual language closer to “object” than “terminal” while still providing clear guidance.

#### A.4 Form Factor Inspirations

The form language is closer to consumer and sci-fi objects than to traditional access control hardware.

Sources of inspiration included:

* Minimal monolithic objects that stand alone and make a quiet statement.
* Portable speakers and smart bottles that are comfortable to hold and place on surfaces.
* Projectors and lamps with simple cylindrical or softly rounded shapes.

An early hardware version leaned more toward a compact PC with a larger screen and heavier board. The current version shifts toward a cleaner, cylindrical “speaker-like” form, which better matches the personality and use pattern of mDAI.

#### A.5 How mDAI Differs From Typical Biometric Hardware

Most biometric hardware tries to be invisible. It hides in walls and doors and simply admits or denies.

mDAI aims for a different role:

* The device is deliberately visible, but calm and minimal.
* The experience is framed as a one-time, guided ritual rather than a daily checkpoint.
* Light, screen and motion are designed together so that the user always knows what is happening, without being overwhelmed by UI.

Functionally, mDAI is a biometric device. In practice, it feels more like meeting a small, unusual object that happens to do a serious job.

***

### B. Hardware Architecture Overview

#### B.1 Core Components

At a high level, mDAI is built from four primary hardware blocks:

1. **Compute module (SBC)**
   * Runs the operating system.
   * Handles camera input, ML inference, crypto and networking.
   * Distributes power to camera, display, LEDs and cooling.
2. **Depth camera module**
   * Captures:
     * RGB frames.
     * Infrared frames.
     * A depth map or point cloud.
   * Provides the 3D facial information needed for uniqueness and liveness.
3. **Visual feedback system**
   * A small front display for alignment and status.
   * A circular LED ring at the base.
   * One or more microcontrollers that:
     * Drive the display and LEDs.
     * Convert high level state into animations and colors.
4. **Power system**
   * A custom battery pack sized to:
     * Power the SBC, depth camera, display, LEDs and fan for several hours of typical use.
   * Battery management and protection circuitry.

These sit inside an internal frame, which is then enclosed in the outer cylindrical shell.

#### B.2 Why These Components

The depth camera was chosen because we needed a single, calibrated module that:

* Provides RGB, IR and depth in a consistent way.
* Is supported by a stable SDK for rapid integration.
* Allows us to focus on liveness and identity logic instead of low level driver work.

The compute module was selected to balance:

* Enough compute and accelerator capability to run the model and cryptography.
* A compact footprint that fits comfortably into a cylindrical enclosure.
* Manageable power draw and thermal output.

The display and LED ring were selected because they directly affect the perceived quality of the interaction:

* The display handles precise instructions: countdowns, alignment outlines, status messages.
* The LED ring handles emotional feedback: progress, success, failure in the periphery.

Frame and shell materials were chosen for strength, heat tolerance and prototyping speed, using a mix of ABS, PETG and resin.

#### B.3 What We Did Not Use

Some candidate components were intentionally not carried forward:

* Higher power, larger compute boards that added cost, heat and size without a clear benefit for the tuned model.
* Large front displays that shifted the visual identity from “object with a small screen” to “small kiosk”, without improving the core interaction enough to justify the trade-off.

Removing these options helped keep the device precise in its purpose and form.

#### B.4 Data And Power Flow In Words

A conceptual block diagram looks like this:

* The battery delivers regulated power to the compute module.
* The compute module:
  * Powers the depth camera through its data interface.
  * Powers and controls the front display and its microcontroller.
  * Powers and drives the LED ring and its microcontroller.
  * Powers and controls the cooling fan.

On the data side:

* The depth camera streams RGB, IR and depth into the compute module.
* The compute module processes those frames and runs the ML pipeline.
* The compute module sends simple state messages to the microcontrollers to change display screens and LED animations.
* All external communication is initiated and controlled from the compute module.

#### B.5 Power Distribution And Stability

The power architecture is intentionally simple:

* Battery pack → compute module → peripherals.

The battery management system is sized with margin in voltage and current to handle peak loads from inference, camera operation and user interface components. In practice:

* The device operates stably within its designed runtime window.
* As the battery depletes, visual outputs such as the LED ring are gracefully dimmed and controlled by firmware, rather than causing instability in core functions.

***

### C. Camera System And Sensor Stack

#### C.1 Why A Depth Camera Instead Of RGB Only

For the problem mDAI is trying to solve, flat RGB images are not enough. We need to understand:

* Fine surface detail.
* True three dimensional facial structure.
* Motion and liveness signals.

A depth camera provides:

* A depth map of the scene in front of the device.
* Infrared views that work even when visible light is limited.
* A consistent geometry that allows the model to reason about shape, not just color.

This is central to making the identity vector robust and making spoofing significantly harder.

#### C.2 Signals Used For Liveness

The depth camera provides three key modalities:

* **RGB**
  * Observes overall appearance, micro expressions and blink patterns.
  * Helps detect simple print and screen attacks.
* **Infrared**
  * Operates reliably in low visible light.
  * Provides additional texture cues that can distinguish real skin from screens or prints.
* **Depth**
  * Confirms the presence of a real 3D face instead of a flat surface.
  * Helps reject masks, printed photos and phone or tablet screens.
  * Ensures the face is within a valid distance range before processing.

Liveness and anti spoofing rely on all three together rather than any single signal.

#### C.3 Orientation And Field Of View

Several camera orientations were evaluated.

* An upward tilt can be comfortable for a device on a table, but it increases susceptibility to strong overhead lights.
* A top down configuration reduces ceiling glare but forces awkward mounting and makes the device behave more like a fixed webcam.

The current design keeps the camera broadly front facing and uses the camera’s field of view to accommodate different heights and positions. Users are guided to a correct position by on screen cues rather than being forced into a narrow, fixed pose.

#### C.4 Illumination And Front Glass

mDAI is optimized for normal interior lighting. In extremely dark environments, signal quality inevitably drops. In those cases:

* Software quality checks determine whether a capture is usable.
* The device can prompt the operator to adjust lighting if necessary.

A tinted front glass panel sits in front of the camera and display. It:

* Hides individual lenses so the device feels less confrontational.
* Filters and softens harsh light and reflections.
* Is specified to preserve sufficient transmission for both RGB and IR.

Keeping this glass clean and within specification is important for stable image quality.

***

### D. LED System And User Cues

#### D.1 LED Configuration

The LED system consists of a ring of 16 addressable LEDs at the base of the device, covered by a white diffuser.

This configuration:

* Matches the base geometry of the cylinder.
* Provides enough resolution around the circle to show progress, direction and state changes.
* Produces a soft, continuous band of light instead of discrete hot spots.

#### D.2 Mapping States To Light

The LED ring is tightly coupled to the state machine:

* **Idle**\
  A slow breathing animation in a brand accent color signals that the device is ready.
* **Alignment and scanning**\
  Segments of the ring light up progressively to show how much of the scan is complete.
* **Processing**\
  A moving segment travels around the ring to indicate that the device is working on the captured data.
* **Error**\
  Short red flashes signal a failure clearly.
* **Success**\
  A sequence of green flashes confirms a successful verification.

These cues are visible from multiple angles and provide immediate feedback even if the user is not focused on the display at that moment.

#### D.3 Power And Optical Behavior

The LED ring is a modest but non-trivial power consumer. Its usage is controlled carefully:

* Brightness and animation patterns are optimized so that the LEDs remain responsive without materially impacting runtime.
* As the battery approaches lower levels, the controller can adjust brightness to keep the output stable.

The diffuser is critical. It smooths out the individual LEDs into a continuous, soft glow that better matches the rest of the device’s visual language.

#### D.4 Placement

The LEDs sit at the base rather than around the camera and display.

This placement:

* Keeps the visual focus on the front glass, where the user should be looking.
* Uses peripheral vision for state awareness.
* Avoids shining bright light directly at the user’s eyes during scanning.

***

### E. Mechanical Design And Assembly

#### E.1 Structural Concept

Mechanically, mDAI is composed of:

* An internal frame that holds all functional components in a fixed relationship.
* An outer shell that defines the final shape and appearance.

The internal frame:

* Anchors the compute module, depth camera, display, battery and LED ring.
* Provides cable routing channels and mounting points.
* Aligns components correctly for optics and airflow.

The outer shell:

* Is a cylindrical enclosure with openings for the front glass and LED diffuser.
* Contains vents aligned with the compute module’s fan.
* Provides the visible, finished surface.

#### E.2 Component Layout

The internal layout follows a clear logic:

* The depth camera and display are mounted on the same front plane and kept close to each other. When the user looks at the display, their gaze is naturally aligned with the camera.
* The compute module is mounted toward the rear, with its heatsink and fan oriented so air can flow from inside the device out through the rear vents.
* The battery sits between the front and rear sections, using the central volume efficiently while avoiding the hottest area near the compute module.
* The LED ring is located at the base, with its cable routed up through the frame to the compute module.

Cables are routed along defined channels in the frame so they do not interfere with airflow or obstruct assembly.

#### E.3 Materials

The choice of materials reflects both current prototyping needs and future manufacturability.

* The frame typically uses ABS or PETG, which provide:
  * Sufficient rigidity.
  * Better heat resistance than basic PLA.
  * Reasonable manufacturability for brackets and mounts.
* The shell is currently produced via high resolution resin printing and then finished through curing, sanding and painting to achieve a durable, visually consistent surface.
* The front glass and LED diffuser are selected for:
  * Optical clarity and controlled tinting (glass).
  * Even light distribution and durability (diffuser).

#### E.4 Assembly Approach

Assembly is structured in a way that keeps it repeatable:

* Subassemblies are built on the frame:
  * Camera and display are mounted and wired on the front section.
  * Compute module and cooling are mounted and wired on the rear section.
  * Battery is placed in the central cavity and connected.
  * LED ring is mounted in the base piece and connected.
* The completed frame is then slid into the shell and secured.
* The front tinted glass panel is installed.
* The base diffuser and any remaining trim pieces are attached.
* A calibration sequence is run to align depth, RGB and IMU readings for that unit.

This allows most fine work to be done on accessible frame parts before closing the shell.

#### E.5 Cooling Strategy

Cooling relies on:

* A fan and heatsink on the compute module.
* Vents in the shell that are aligned with the direction of airflow.
* Clear air paths around the compute module inside the frame.

Under expected workloads, this keeps temperatures within specification without requiring large visible openings on the front of the device.

***

### F. Power System

The power system is designed with a clear goal: enough capacity and stability to support real-world use without overbuilding.

Key characteristics:

* Nominal operation around 5 volts.
* Current draw up to roughly 3 amps under peak inference and capture load.
* A battery pack and management system sized with margin above typical consumption.

Power routing:

* The battery connects to the compute module as the primary load.
* The compute module supplies power to the depth camera, display, microcontrollers, LED ring and cooling fan.

Under normal use, the device operates stably within its intended runtime, and any visual degradation at low battery is handled gracefully by the firmware rather than causing crashes or reboots.

***

### H. Assembly To Software Interaction Notes

A few hardware characteristics directly influence software behavior and expectations.

*   **Front glass**

    The tint and coating of the glass can change reflections, contrast and color reproduction. Different batches can behave slightly differently. The software pipeline is designed to be robust to reasonable variation, and calibration procedures can be used to fine-tune thresholds if needed.
*   **Camera alignment**

    Small deviations in how the camera is mounted are expected in production. A calibration step aligns depth, RGB and IMU so that pose estimation and distance checks are accurate.
*   **Orientation and distance**

    The quality of the ML signal depends strongly on face distance and orientation. Software uses:

    * Depth information.
    * Landmark positions.
    * IMU readings.

    to check whether a capture attempt falls inside an acceptable operating envelope before it is accepted for processing.

These links between hardware and software are part of the design, not afterthoughts.

***

### K. Security And Anti-Tampering (Hardware Side)

On the hardware side, the long-term direction includes:

* Using non-volatile storage and secure elements suitable for holding device keys.
* Adding TPM-style capabilities to support remote attestation.
* Structuring the enclosure and internals so that opening the device can be detected and responded to at the firmware level, for example by invalidating sensitive material.

The intent is that each device can prove that it is a genuine mDAI unit running approved code, and that physical tampering risks can be mitigated.

***

### L. Future Hardware Roadmap

Looking ahead, the hardware roadmap focuses on three main areas:

*   **Materials and optics**

    Moving from prototype materials to production ready shells, higher grade optical glass and more optimized diffusers, while preserving the current aesthetic.
*   **Power and thermals**

    Further tuning battery chemistry and pack design, improving airflow paths and potentially introducing quieter or more efficient cooling solutions.
*   **Security and resilience**

    Completing secure boot chains on the compute module, standardizing attestation flows and adding hardware tamper detection where appropriate.

The core principle will remain the same: mDAI should stay a small, approachable object that performs a complex and privacy sensitive job without drawing unnecessary attention to that complexity.
