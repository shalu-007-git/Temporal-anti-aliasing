# Temporal Anti-Aliasing (TAA)

A real-time **Temporal Anti-Aliasing (TAA)** implementation developed as part of an Interactive Computer Graphics assignment.

The project demonstrates how information from previous frames can be reused to reduce aliasing while addressing common temporal artifacts such as **jitter, ghosting, and incorrect history samples**.

---

## Demo

<p align="center">
  <img src="demo/TAA.gif" alt="Temporal Anti-Aliasing Demo" width="900">
</p>

<p align="center">
  <b>Temporal Anti-Aliasing running in real time</b>
</p>

The original recorded demonstration is also available in:

```text
demo/TAA.mkv
```

---

## Overview

Traditional rendering generates one sample for each pixel in a frame. This can produce visible aliasing, especially around thin geometry and object edges.

Temporal Anti-Aliasing improves the result by taking slightly different samples over multiple frames and accumulating them over time.

The implementation consists of four main stages:

```text
Projection Jitter
       ↓
3×3 Weighted Filtering
       ↓
History Reprojection
       ↓
Color Clamping
       ↓
Temporal Accumulation
       ↓
Final TAA Image
```

---

## 1. Temporal Supersampling

The projection matrix is slightly jittered every frame using samples from a **Halton sequence**.

Instead of sampling exactly the same location every frame:

```text
Frame 1      Frame 2      Frame 3

   •             •          •
```

different sub-pixel locations are sampled.

Over multiple frames, these samples provide additional information that can be combined to produce smoother edges.

The current frame and history are combined using exponential smoothing:

```text
result = (1 - feedback) × current + feedback × history
```

A high feedback value keeps more information from previous frames.

---

## 2. Weighted 3×3 Filtering

Before temporal accumulation, a **3×3 neighborhood** around the current pixel is sampled.

```text
┌───┬───┬───┐
│ 0 │ 1 │ 2 │
├───┼───┼───┤
│ 3 │ 4 │ 5 │
├───┼───┼───┤
│ 6 │ 7 │ 8 │
└───┴───┴───┘
```

Samples closer to the jittered pixel position receive a larger weight.

The filter uses:

```text
W(x) = exp(-2.29 × x²)
```

The nine weights are normalized before calculating the final filtered color.

This helps smooth the current frame and counteracts visible projection jitter.

---

## 3. Reprojection

Simply reading the same pixel from the previous frame does not work when the camera moves.

For example:

```text
Previous Frame                 Current Frame

        Object                 Object
           ↓                     ↓
---------●----------      -----●--------------
        x = 600                 x = 450
```

The same object can appear at a different screen position.

Reprojection determines where a current pixel was located in the **previous frame**.

Conceptually:

```text
Current Screen Position
          ↓
   Current Camera Space
          ↓
       World Space
          ↓
   Previous Camera Space
          ↓
Previous Screen Position
```

The previous screen position is then used to retrieve the corresponding history color.

This significantly reduces ghosting when the camera moves.

---

## 4. History Color Clamping

Even with correct reprojection, some history samples can be invalid.

This commonly happens when previously hidden parts of the scene become visible.

To reduce these artifacts, the minimum and maximum RGB values of the current **3×3 neighborhood** are calculated.

```text
Current 3×3 neighborhood
          ↓
     RGB min / max
          ↓
      Valid range
          ↓
    History color
          ↓
        Clamp
```

The history color is constrained to this range before temporal accumulation.

This removes a large amount of visible ghosting.

---

## Implementation

The TAA implementation is mainly contained in two files.

### `a01.cpp`

Handles the CPU-side setup, including:

- Halton sequence jitter
- Jittered projection matrix
- 3×3 filter weight calculation
- Reprojection matrix
- Previous camera matrix
- TAA render pass

### `shader/taa.cs.glsl`

The compute shader performs:

- Current-frame sampling
- 3×3 weighted filtering
- Screen-space reprojection
- History texture sampling
- RGB neighborhood calculation
- History color clamping
- Temporal accumulation

---

## Rendering Pipeline

```text
                    Scene
                      │
                      ▼
              Jittered Projection
                      │
                      ▼
               Current Frame
                      │
              ┌───────┴───────┐
              │               │
              ▼               ▼
       Weighted Filter    RGB Min / Max
              │               │
              │               │
History ──► Reprojection      │
              │               │
              ▼               │
        History Sample        │
              │               │
              └──────┬────────┘
                     ▼
               Color Clamping
                     │
                     ▼
            Temporal Accumulation
                     │
                     ▼
                TAA Output
                     │
                     ▼
                  Display
```

---

## Project Structure

```text
.
├── shader/
│   └── taa.cs.glsl
│
├── data/
├── cmake/
│
├── demo/
│   ├── TAA.gif
│   └── TAA.mkv
│
├── a01.cpp
├── a01.hpp
├── CMakeLists.txt
├── .clang-format
├── .gitignore
└── README.md
```

---

## Build

The project uses **CMake**.

Create a build directory:

```bash
mkdir build
cd build
```

Configure the project:

```bash
cmake ..
```

Compile:

```bash
cmake --build .
```

---

## Technologies

The project uses:

- **C++**
- **OpenGL**
- **GLSL**
- **Compute Shaders**
- **GLM**
- **CMake**

---

## TAA Stages

| Stage | Purpose |
|---|---|
| Projection Jitter | Samples different sub-pixel positions |
| Temporal Accumulation | Combines information across frames |
| Weighted Filtering | Smooths the current frame |
| Reprojection | Finds corresponding pixels in previous frames |
| Color Clamping | Reduces invalid history and ghosting |

---

## Result

Temporal Anti-Aliasing produces smoother edges by accumulating sub-pixel information over multiple frames.

For static scenes, temporal accumulation can produce a highly stable anti-aliased image.

For moving cameras, **reprojection** allows history samples to follow the scene, while **color clamping** helps reject incorrect history and reduce ghosting.

---

## Demo Files

Animated preview:

```text
demo/TAA.gif
```

Full recording:

```text
demo/TAA.mkv
```

---

## Author

Developed as part of an **Interactive Computer Graphics** assignment.
