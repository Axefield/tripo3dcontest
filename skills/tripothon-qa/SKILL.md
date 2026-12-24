---
name: tripothon-qa
description: "Independently verify a Tripothon Chapter Zero playable loop, duration, installation, runtime, UI and performance; record reproducible release blockers."
---

# Candidate acceptance

1. Identify the candidate version/hash, intended runtime, build/launch instructions and platform requirements. Discover actual project check commands rather than assuming a framework.
2. Test from a clean extraction directory or fresh browser profile using shipped instructions only. For web, verify the intended static-host/embedded path where possible; detect root-relative assets, broken routes, missing permissions, backend reliance and WebGL/WebGPU support. For native, verify OS/architecture, dependencies and launch.
3. Walk through start, onboarding, input, objective, main mechanic, feedback, progression, success/end, and restart or retry. Measure playtime. Try failure paths, repeated interactions, focus/input loss and relevant resolution variations. Verify no blockers and clear player feedback.
4. Check loading, logs, missing asset references, severe errors, frame pacing, memory and supported hardware characteristics. Record measured context and avoid invented FPS thresholds. Verify actual video matches this build's gameplay.
5. Record each problem with build, test environment, steps, expected vs actual, severity, evidence and owner. Blocker = cannot launch/complete or corrupts essential state; critical = core experience unreliable; other defects may be accepted with disclosure. Retest exact fixes and regressions.

**Exit:** full timed run from clean artifact, max 15 min, required flow passes, no unresolved blockers/critical issues, test notes reproducible. If any condition cannot be verified, output BLOCKED/FAIL rather than PASS.
