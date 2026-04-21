# Hand Tracking x Particle Sim

A TouchDesigner project combining real-time MediaPipe hand tracking with a GPU particle simulation. Move your hands in front of a webcam and interact with thousands of particles live.

## Overview

This project merges two sources:

- **Hand tracking** — Torin Blakesmith's [MediaPipe TouchDesigner toolkit](https://github.com/torinblakesmith), which pipes Google MediaPipe landmark data into TouchDesigner via custom toxes.
- **Particle simulation** — Anya Maryina's [particle sim tutorial](https://www.youtube.com/watch?v=Jz-irdEYUZM&t=534s), a GPU-accelerated particle system built with TOPs and feedback loops.

The main project file wires hand landmark positions as force/attractor inputs into the particle simulation so the particle field responds to your hands in real time.

## Files

| File | Description |
|------|-------------|
| `toxes/particle sim hand tracking.tox` | **Main project file** — open this in TouchDesigner |
| `toxes/MediaPipe.tox` | MediaPipe runtime component (by Torin Blakesmith) |
| `toxes/hand_tracking.tox` | Hand landmark extraction and output (by Torin Blakesmith) |
| `toxes/clamp_math.tox` | Utility math component (by Torin Blakesmith) |

## Requirements

- [TouchDesigner](https://derivative.ca/) 2023.11 or newer (tested on Windows)
- A webcam
- GPU with CUDA or Metal support recommended for the particle sim

## Getting Started

1. Clone the repo (Git LFS required — see below).
2. Open `toxes/particle sim hand tracking.tox` in TouchDesigner.
3. Allow webcam access when prompted.
4. Move your hands in the camera frame to interact with the particle field.

## Git LFS

The `.tox` files in this repo are large binary files tracked with [Git LFS](https://git-lfs.com/).

Install Git LFS before cloning:

```bash
# macOS
brew install git-lfs

# Windows (via winget)
winget install GitHub.GitLFS

# then initialize
git lfs install
```

Then clone normally:

```bash
git clone https://github.com/<your-username>/hand-tracking-x-particle-sim.git
```

## Credits

- [Torin Blakesmith](https://github.com/torinblakesmith) — MediaPipe hand tracking toxes
- [Anya Maryina](https://www.youtube.com/@anyamaryina) — Particle simulation tutorial
