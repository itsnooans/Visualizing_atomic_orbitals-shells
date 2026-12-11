# Atomic Shells & Orbitals: 2D vs. 3D Explorer

An interactive browser-based visualization comparing 3D quantum probability clouds with 2D cross-sections and Bohr-style shell schematics used in medical physics and radiation therapy.

**[Launch Live Demo](https://itsnooans.github.io/Visualizing_atomic_orbitals-shells/)**

## Features
- **3D Quantum Probability Cloud:** Interactive Three.js visualization of hydrogenic wavefunctions across the K (`1s`), L (`2s`, `2p`, Full L-Shell), and M (`3s`, `3p`, `3d`, Full M-Shell) shells.
- **Wavefunction Controls:** Toggle between wavefunction phase (`+`/`−`) and probability density heatmap coloring, adjust point density, and enable a **3D Cutaway** slice to inspect internal radial nodes.
- **2D Dual-Mode Viewer:** Switch between a 2D probability cross-section (`xz` or `xy` plane) and a 2D K/L/M energy-level schematic relevant to photoelectric absorption and characteristic X-rays.
- **Physics Readout:** Displays quantum numbers ($n, l, m_l$), shell capacity, 3D geometry, and radial/angular node counts.

## Usage
No build step or installation is required:
1. Open the live demo link above, or
2. Download `index.html` and open it directly in any modern web browser.

## Tech Stack
- Single-file HTML, CSS, and JavaScript
- [Three.js](https://threejs.org/) (loaded via CDN, MIT License)
