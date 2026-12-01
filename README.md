<div align="center">

# Gradient Studio

**A minimalist, interactive gradient and mesh wallpaper studio in a single HTML file.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-gradientstudio.pages.dev-000000?style=for-the-badge&logo=cloudflarepages&logoColor=white)](https://gradientstudio.pages.dev/)
[![GitHub](https://img.shields.io/badge/GitHub-akshdeepsingh7%2Fgradient--studio-181717?style=for-the-badge&logo=github)](https://github.com/akshdeepsingh7/gradient-studio)

[Launch Gradient Studio →](https://gradientstudio.pages.dev/)

</div>

---

## Overview

**Gradient Studio** is a zero-build, client-side design tool for crafting high-resolution gradients, organic mesh compositions, and textured wallpapers right in your browser. It combines an interactive HTML5 Canvas preview stage with a precision inspector panel—supporting multi-stop gradients, draggable mesh nodes, film grain, curated & custom presets, and instant PNG/SVG/CSS export.

## Features

- **Dual Modes**
  - **Gradient Mode:** Create **Linear**, **Radial**, and **Conic** gradients with full `0°–360°` angle control and an interactive multi-stop gradient bar.
  - **Mesh Mode:** Drag color nodes directly on the canvas preview and fine-tune **Softness** (`10%–150%`) for organic, fluid color blends.
- **Custom Color Picker:** Built-in HSV/Hex color picker popover with live preview.
- **Film Grain Texture:** Toggleable film grain overlay with adjustable intensity (`0%–100%`).
- **Quick Transforms:** One-click **Reverse**, **Invert**, **Space** (even stop distribution), **Rotate** (`180°`), **Shuffle**, **Shift Hue**, and **Randomize**.
- **Flexible Canvas & Resolution:**
  - **Aspect Ratios:** `1:1`, `16:9`, `9:16`, `4:3`, `3:2`, `21:9`
  - **Resolution Multipliers:** `Low (0.5x)`, `Med (1x)`, `High (2x)`, `Ultra (3x)`
- **Curated & Custom Presets:** Browse built-in presets or save your own presets locally via `localStorage`.
- **Multi-Format Export:**
  - **PNG** download at your chosen aspect ratio and resolution
  - **SVG** vector export (for Linear and Radial gradients)
  - **Copy CSS** for instant `linear-gradient`, `radial-gradient`, or `conic-gradient` snippets
- **Light & Dark Themes:** Persistent studio theme toggle (`T`).
- **Responsive Design:** Works across desktop and mobile viewports with touch support for canvas mesh points and color stops.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `R` | Randomize colors & composition |
| `M` | Switch between **Gradient** and **Mesh** mode |
| `D` | Download **PNG** |
| `C` | Copy **CSS** to clipboard |
| `T` | Toggle **Light / Dark** theme |
| `S` | Shuffle color order |
| `V` | Reverse color order |
| `I` | Invert colors |
| `1` / `2` / `3` | Switch to **Linear** / **Radial** / **Conic** (Gradient mode) |
| `Esc` | Close color picker |

## Getting Started

No dependencies, bundlers, or build steps required.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/akshdeepsingh7/gradient-studio.git
   cd gradient-studio
   ```
2. **Open in your browser:**
   Open `index.html` directly in any modern browser, or serve it with any static file server:
   ```bash
   npx serve .
   ```

## Tech Stack

- **HTML5 Canvas** for real-time rendering and high-DPI PNG export
- **Vanilla JavaScript** for state management, color math, mesh interpolation, and SVG/CSS generation
- **Tailwind CSS** (CDN) for responsive styling and dark/light theming
- **Google Fonts** (`Instrument Serif`, `Space Grotesk`, `JetBrains Mono`)
- **Cloudflare Pages** for static hosting at [gradientstudio.pages.dev](https://gradientstudio.pages.dev/)

## Author

Designed and developed by **[Akshdeep Singh](https://github.com/akshdeepsingh7)**.
