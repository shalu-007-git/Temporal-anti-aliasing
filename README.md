# Temporal Anti-Aliasing (TAA)

Implementation of **Temporal Anti-Aliasing (TAA)** for an Interactive Computer Graphics assignment using **C++, OpenGL, GLSL, and CMake**.

The goal of the project is to reduce temporal and spatial aliasing by combining information from the current rendered frame with information accumulated from previous frames.

## Features

The implementation includes:

- Temporal supersampling
- Projection matrix jitter using a Halton sequence
- Exponential temporal accumulation
- 3x3 weighted filtering
- Camera reprojection
- History color clamping
- Interactive comparison of different TAA stages

## How It Works

### 1. Projection Jitter

The projection matrix is slightly shifted every frame using samples from a Halton sequence.

This changes the sub-pixel sampling position between frames and provides additional sampling information over time.

### 2. Temporal Accumulation

The current frame is combined with the previously accumulated frame using a feedback value:

```text
result = (1 - feedback) * current + feedback * history
```

A high feedback value preserves more information from previous frames and produces smoother results for static scenes.

### 3. Weighted Sampling

A 3x3 neighborhood around the current pixel is sampled.

The samples are weighted according to their distance from the jittered sample position using:

```text
W(x) = exp(-2.29 * x²)
```

The weights are normalized before being used to calculate the filtered color.

### 4. Reprojection

When the camera moves, the same object can appear at a different screen position.

Reprojection transforms the current pixel position into the coordinate system of the previous frame so that the correct history sample can be retrieved.

Conceptually:

```text
Current Screen
      ↓
Current Camera
      ↓
World Space
      ↓
Previous Camera
      ↓
Previous Screen
```

This significantly reduces ghosting caused by camera movement.

### 5. History Color Clamping

Reprojection alone cannot completely prevent incorrect history samples, especially when previously hidden parts of the scene become visible.

The minimum and maximum RGB values of the current 3x3 neighborhood are calculated.

The reprojected history color is then clamped to this range before temporal accumulation, reducing visible ghosting artifacts.

## Project Structure

```text
.
├── shader/
│   └── taa.cs.glsl
├── data/
├── cmake/
├── demo/
│   └── TAA.mkv
├── a01.cpp
├── a01.hpp
├── CMakeLists.txt
├── .clang-format
├── .gitignore
└── README.md
```

## Main Files

### `a01.cpp`

Contains the main TAA setup, including:

- Halton jitter generation
- Jittered projection matrix
- 3x3 filter weight calculation
- Reprojection matrix preparation
- TAA render pass

### `shader/taa.cs.glsl`

Compute shader responsible for:

- Sampling the current frame
- 3x3 weighted filtering
- Reprojecting history coordinates
- History color clamping
- Temporal accumulation

## Build

The project uses CMake.

```bash
mkdir build
cd build
cmake ..
cmake --build .
```

If the project has already been configured, rebuilding is usually enough:

```bash
cd build
cmake --build .
```

## Demo

A recorded demonstration of the Temporal Anti-Aliasing implementation is available here:

```text
demo/TAA.mkv
```

The demonstration shows the effect of temporal accumulation, filtering, reprojection, and color clamping.

## Technologies

- C++
- OpenGL
- GLSL
- GLM
- CMake

## Notes

The `build/` directory is intentionally excluded from version control because it contains generated build files.

---

**Interactive Computer Graphics — Temporal Anti-Aliasing**
