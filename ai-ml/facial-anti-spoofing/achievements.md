---
description: Let's step back and see what we've built.
---

# Achievements

### The Problem We Solved

Face recognition has a fatal flaw: cameras can't tell the difference between a real face and a photograph. Every system built on face recognition inherits this vulnerability. And until now, every defense was just another patch waiting to be bypassed.

We took a different approach. Instead of trying to catch fakes, we verify what's real.

***

### Two Paths to Truth

**The edge path (mDai)** exploits physics. Living tissue scatters infrared light in ways that paper and screens cannot. Real faces have three-dimensional geometry that flat media cannot replicate. Human anatomy produces curvature signatures that masks cannot perfectly imitate.

By measuring these properties directly — with infrared imagers, structured light projectors, and depth sensors — we achieve detection rates that border on mathematical certainty. Fewer than one in ten million attacks succeed. That's not a statistical claim; it's a consequence of measuring things that fakes physically cannot have.

**The mobile path (mApp)** exploits statistics. Every reproduction introduces artifacts: moiré patterns from screens, texture uniformity from paper, blending boundaries from deepfakes. These artifacts are invisible to humans but detectable by models trained on millions of examples.

Vision transformers see globally where CNNs see locally, catching distributed patterns that simpler architectures miss. Server-side processing keeps the detection logic secure and updatable. The result is robust liveness detection on any smartphone, without specialized hardware.

***

### The Numbers

<table><thead><tr><th width="163.1015625">Deployment</th><th width="164.41796875">False Accept Rate</th><th>What It Means</th></tr></thead><tbody><tr><td>Edge (mDai)</td><td>&#x3C; 10⁻⁷</td><td>Fewer than 1 in 10,000,000 attacks succeed</td></tr><tr><td>Mobile (mApp)</td><td>&#x3C; 10⁻⁴</td><td>Fewer than 1 in 10,000 attacks succeed</td></tr></tbody></table>

Both exceed ISO/IEC 30107-3 requirements. Both provide production-grade security. The difference is in the threat model: edge is for environments where security cannot be compromised; mobile is for environments where accessibility matters.

***

### What This Means

For the first time, biometric authentication can be trusted.

Not because we've built better patches. Not because we've made attacks slightly harder. But because we've changed the question from "does this look real?" to "does this exhibit the physical properties of a living human?"

The first question has infinite wrong answers — every new fake is another way to look real. The second question has only one right answer, and attackers can't manufacture it.

***

### The Foundation

This anti-spoofing framework isn't a feature. It's the foundation.

Without verified liveness, face recognition is just pattern matching — impressive technology that anyone with a photograph can defeat. With verified liveness, face recognition becomes something new: reliable proof of human presence.

That proof enables everything else. Identity systems. Access control. Financial authorization. Digital trust at scale.

**Is this a real human?**

We can finally answer that question with confidence.
