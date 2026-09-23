# Project Status

DQ8Recomp is an experimental static recompilation of the PlayStation 2 version of Dragon Quest VIII. It is not yet a finished, consistently playable port.

## Current support — September 2026

The active target is NTSC-U `SLUS_212.07`. The game reaches the title screen, loads into the opening sequence and field, and supports field movement and menu interaction with the SDL GPU renderer. These checks do not constitute a full playthrough or broad compatibility certification.

Recent measurements on an Apple M1 Pro with locally compiled VU coverage were approximately **15.5 completed renders/s in a demanding starting-field view** and **22 completed renders/s beside the stream**. The stream route was visually checked at **18–23 render FPS without visible glitches**. Scene workload and compiled VU coverage matter; these numbers are not a general hardware benchmark or a guarantee for a clean build.

**Sustained 30 FPS remains unmet.** VU execution is still a major measured CPU cost even after ahead-of-time regions and retained loops. A local optimization passing isolated tests does not become an accepted feature until its real replay and gameplay checks are complete.

## Working foundations

- Native compiled EE game code and revision-specific overlay dispatch.
- SDL3 GPU rendering with resolution scaling, an ordered GS worker and immutable presentation snapshots.
- Ahead-of-time VU regions and selected retained loops, with interpreter fallback and differential replay verification.
- Guest scheduling and presentation boundaries kept separate so performance work does not accelerate game logic.

The last checked route showed no visible glitches, but known renderer limitations remain and wider game coverage is unfinished. See [[Graphics]] and [[Testing]].

## Priorities and unfinished work

1. Reach sustained playable field performance while preserving graphics and guest timing.
2. Implement and validate game audio: Standard Kit command handling, banks/sequences, synthesis and streaming still need work. Opening a host audio device does not mean game sound works.
3. Broaden gameplay, rendering, save and platform coverage beyond the current test routes.
4. Develop stable extension interfaces and presentation options after the underlying execution is dependable.

Custom FPS or selectable 30/50/60/90/120/240 Hz presentation, interpolation, an ImGui interface, a public mod SDK, language switching and 3DS content additions are **future work**. They are not supported features today. Higher display cadence must preserve guest logic and audio timing; repeating a completed frame is distinct from producing new animation frames.

Contributions are most useful when they include a focused reproduction, an authored regression where possible, and measurements at the affected layer. See [CONTRIBUTE.md](https://github.com/Sinan-Karakaya/DQ8-Recompiled/blob/main/CONTRIBUTE.md), [[Architecture]] and [[Testing]].
