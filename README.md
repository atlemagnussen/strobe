# Testing WebXR

[Immersive examples](https://immersive-web.github.io/webxr-samples/)

## Deploy

```sh
firebase deploy --only hosting:atle-xr
```

# WebXR Audio-Visual Entrainment (AVE) Engine

A self-contained, single-file HTML/JavaScript application that uses a VR headset's display and stereo audio output to induce altered states of consciousness (deep relaxation, Alpha stillness, and Theta hypnagogia) via **Audio-Visual Entrainment (AVE)**.

## How It Works (Physiological Mechanism)

The application leverages the brain's **Frequency Following Response (FFR)**—the natural tendency of cortical neural oscillations to synchronize with external rhythmic stimuli:

1. **Photic Driving & The Ganzfeld Effect:** Designed to be used with **eyes closed**, the VR display floods the entire visual field with uniform, rhythmic pulses of light through the eyelids. Because there are no edges or focal points in the visual field, the visual cortex generates spontaneous, shifting geometric patterns (phosphenes and form constants) synchronized to the strobe frequency.
2. **Synchronized Auditory Entrainment:** Simultaneously, the audio engine generates phase-locked auditory pulses that reinforce the visual rhythm:
   - **Binaural Beats:** Plays two slightly detuned sine waves separately to the left and right ears (`carrier - targetHz/2` vs. `carrier + targetHz/2`). The brainstem perceives the mathematical difference as an internal rhythmic beat.
   - **Isochronic Tones:** Modulates the amplitude envelope of the carrier tone in direct lockstep with the visual strobe duty cycle (`50%` on/off), producing a crisp acoustic pulse.
3. **Frequency Ramping:** Sessions start near waking Beta/high-Alpha frequencies (e.g., `12 Hz`) to match waking brain activity and smoothly ramp down over 15–25 minutes into lower Alpha (`8–10 Hz`) or Theta (`4.5–6 Hz`) bands.

## Technical Architecture

- **Zero-Dependency Single File:** All UI, WebGL rendering, phase accumulation, and audio synthesis live inside `ave.html`.
- **Hardware Frame-Locked WebXR (`immersive-vr`):**
  - Requests an `immersive-vr` session via the WebXR Device API and explicitly targets `72 Hz` (`session.updateTargetFrameRate(72)`) when supported by the headset, aligning cleanly with integer divisors (`12 Hz`, `9 Hz`, `8 Hz`, `6 Hz`, `4 Hz`).
  - Uses raw WebGL (`gl.clearColor` + `gl.clear`) inside `session.requestAnimationFrame` rather than a heavy 3D scene graph. On OLED headsets (such as the Oculus Quest 1), clearing to `#000000` during the dark phase turns pixels completely off for true pitch-black contrast.
- **Phase-Continuous Oscillator & Strobe Sync:**
  - Tracks instantaneous phase (`phase = (phase + currentHz * dt) % 1.0`) across smooth frequency ramps so changing target frequencies never causes phase jumps or visual tearing.
  - Shares the exact same `isOn` pulse state between the WebGL clear color and the Web Audio `GainNode` (`isoGain`) to guarantee sub-frame audio-visual synchronization.
- **2D Fullscreen Fallback:** Includes a standard `requestAnimationFrame` + Fullscreen API mode for testing on desktop monitors or mobile devices without WebXR hardware.

## Running Locally

Because the WebXR Device API requires a **secure context** its easiest to just deploy to firebase or something
