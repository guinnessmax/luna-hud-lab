![Luna HUD Lab — concept illustration](assets/banner.svg)

# Luna HUD Lab

**Build your own heads-up display for MemoMind One.**

An independent, experimental project exploring how smart glasses can become a customizable everyday interface. Built around the official MemoMind SDK, not a screen mirroring workaround.

> 🟢 First real-glasses milestone: 22 December 2026. A custom text overlay appeared on physical MemoMind One glasses and changed during a timed test.

## What works today

- Native text overlays and positioning in the desktop simulator.
- Installation on physical MemoMind One glasses through Developer Workbench.
- A timed sequence of text updates, visually confirmed on the glasses.

## How it works

```mermaid
flowchart LR
    A[Custom phone plugin] -->|Display commands| B[Official MemoMind Web Bridge]
    B -->|Bluetooth| C[MemoMind One]
    C --> D[Native HUD rendering]
```

The phone sends text and layout commands; the glasses render the overlay locally. The first prototype uses display access only.

## Roadmap

- [x] First native overlay in the simulator
- [x] First physical device test
- [ ] Repeatable text and layout controls
- [ ] Test voice conversation and HUD together
- [ ] Explore buttons, gestures, and useful everyday cards
- [ ] Document a reproducible build and developer installation flow
- [ ] Prepare a reviewed, privacy-safe first release

## Current limitations

This is an early prototype, not an official MemoMind product. Starting a plugin during a voice feature can fail; simultaneous voice and HUD operation needs further testing. Text input behavior also needs refinement.

## Build with us

Have ideas for useful overlays, interaction patterns, or device tests? Open an issue. Please use synthetic examples and keep credentials, personal data and private endpoints out of reports.

Our source and installation instructions will follow once the public package has been reviewed. The vendor SDK and binaries are not included here; obtain them from the [official MemoMind SDK repository](https://github.com/memomind-open/plugin-open-platform) and consult the [developer documentation](https://open-platform.memo-mind.com/).

Independent project. Not affiliated with or endorsed by MemoMind.
