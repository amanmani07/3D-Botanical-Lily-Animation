# 🌸 3D Botanical Lily Animation

**Procedural Parametric Construction & Cinematic Animation of Oriental Lilies using Python**

A procedural 3D botanical animation project that generates a realistic bouquet of Oriental Lilies (*Lilium orientalis*) entirely through mathematical modelling, parametric geometry, and computer graphics.

The animation progressively constructs the bouquet, revealing its stems, leaves, flower petals, stamens, pistils, and buds through a cinematic wireframe-to-surface rendering process.

## ✨ Project Preview

<!-- Add your demo GIF here -->
![3D Botanical Lily Animation](assets/demo.gif)

## 🎯 Project Overview

This project explores procedural 3D modelling and animation using Python without relying on traditional 3D modelling software.

The entire botanical scene is generated programmatically using mathematical equations, Bézier curves, parametric surfaces, and custom lighting calculations.

### Key Features

- **Procedural 3D Geometry:** Mathematical generation of realistic botanical structures.
- **Parametric Lily Petals:** Curved, recurved, and naturally ruffled petal surfaces.
- **Botanical Details:** Six stamens, pollen-covered anthers, central pistils, and flower buds.
- **Lanceolate Leaves:** Procedurally generated leaves with natural curvature and venation.
- **Progressive Construction:** Animated wireframe and surface materialization.
- **Custom Lighting Engine:** Physically inspired diffuse lighting, specular highlights, and subsurface scattering approximation.
- **Cinematic Camera:** Smooth camera movement, perspective projection, and 3D parallax.
- **Particle Effects:** Floating pollen particles, construction wavefronts, and glowing highlights.
- **Parallel Rendering:** Multiprocessing for faster frame generation.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| NumPy | Numerical computing and vectorized geometry |
| OpenCV | Rendering, rasterization, and image processing |
| FFmpeg | MP4 video encoding |
| Multiprocessing | Parallel frame rendering |
| Mathematics | Parametric surfaces, Bézier curves, and transformations |

## 🌺 Botanical Scene Composition

The generated bouquet consists of:

- 3 main curved stems
- 5 branching pedicels
- 15 lanceolate leaves
- 3 blooming Oriental Lilies
- 2 developing lily buds
- 6 stamens per flower
- 1 central pistil per flower

## 🎬 Animation Specifications

| Specification | Value |
|---|---|
| Resolution | 1080 × 1920 |
| Aspect Ratio | 9:16 |
| Frame Rate | 30 FPS |
| Duration | 13 Seconds |
| Total Frames | 390 |
| Output Format | MP4 |
| Video Codec | H.264 |

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/3D-Botanical-Lily-Animation.git
cd 3D-Botanical-Lily-Animation
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Install FFmpeg

Install FFmpeg and make sure the `ffmpeg` command is accessible from your system PATH.

## 🚀 Usage

### Render the complete animation

```bash
python src/lily_animation.py
```

The rendered animation will be saved as:

```text
lily_3d_botanical_animation.mp4
```

### Generate preview frames

```bash
python src/lily_animation.py --preview
```

This generates selected preview frames for inspecting the animation.

## 🧮 Technical Implementation

The project uses several mathematical and computational techniques:

1. Cubic Bézier curves for stems and botanical structures.
2. Parametric surface equations for petals, leaves, and buds.
3. Bishop frames for stable 3D orientation along curved structures.
4. Vector transformations and perspective camera projection.
5. Blinn-Phong-inspired specular lighting.
6. Subsurface scattering approximation for translucent-looking petals.
7. Depth sorting and polygon rasterization.
8. Smoothstep and smootherstep interpolation for animation timing.

## 📂 Project Structure

```text
3D-Botanical-Lily-Animation/
├── assets/
├── src/
│   └── lily_animation.py
├── output/
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## 🔮 Future Improvements

- More botanical flower species.
- Interactive camera controls.
- Additional procedural flower variations.
- Improved physically based shading.
- GPU-accelerated rendering.
- Configurable animation parameters.
- Real-time 3D visualization.

## 👨‍💻 Author

**Raja Amman**

AI Student | AI & ML Enthusiast | Software Developer

[GitHub](https://github.com/amanmani07)

---

*Built with Python, mathematics, and procedural computer graphics.* 🌸
