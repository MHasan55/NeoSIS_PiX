<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/Logo_Dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/branding/Logo_White.png">
    <img alt="NeoSIS_PiX Logo" src="assets/branding/Logo_Dark.png" width="220">
  </picture>
</p>

<h1 align="center">NeoSIS_PiX</h1>
<p align="center">
  <strong>Background Remover, Passport Studio, and Image Utility for Windows</strong>
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-0078D6?style=flat-square&logo=windows">
  <a href="https://github.com/MHasan55/NeoSIS_PiX/releases"><img alt="Version" src="https://img.shields.io/badge/Version-1.0.0-10B981?style=flat-square"></a>
  <img alt="Language" src="https://img.shields.io/badge/C%2B%2B-20-00599C?style=flat-square&logo=cplusplus">
  <a href="https://github.com/MHasan55/NeoSIS_PiX/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/License-MIT-F43F5E?style=flat-square"></a>
</p>

---

## Why NeoSIS_PiX?

If you just need to quickly remove a background or prepare a passport photo, you shouldn't have to upload your personal portrait (or your family's photos) to a random website that may never delete them and could reuse them who knows where.

**NeoSIS_PiX was built with privacy first:**
- **Your photos never leave your computer.** Every cutout, crop, compression, and print sheet is processed 100% locally on your own PC.
- **Zero uploads, zero accounts, zero watermarks, zero tracking.**
- **Completely self-contained.** No Python, no .NET runtime, no Visual C++ Redistributables, and no extra downloads required. Just install or extract and run.

---

## Features

NeoSIS_PiX separates its tools into three dedicated, uncluttered workspaces so you can get straight to what you need.

### 1. Background Remover
- **Supported Formats:** `JPG`, `JPEG`, `PNG`, `WEBP`, `BMP`, `TIFF`.
- **Clean Cutouts:** Automatic foreground extraction with smooth hair and edge handling.
- **Before / After Preview:** Interactive split-slider over a transparency checkerboard.
- **Manual Touch-Up Brush:** Restore and erase brushes with adjustable size, softness, and edge refinement (feather, choke/expand, color decontamination).
- **Custom Backgrounds:** Export as transparent PNG, fill with a solid color, or place on a custom background image.
- **Batch Processing:** Process multiple images or an entire folder in one go.

### 2. Passport & ID Photo Studio
- **One-Click Studio Backgrounds:** Pure White (`#FFFFFF`), Off-White, Light Studio Blue, Royal Blue, or any custom color.
- **Smart Face Alignment:** Automatic face and eye detection with toggleable head-crown and eye-line guide overlays.
- **Built-In 300 DPI Presets:**
  - **35×45 mm** (UK, Schengen, EU, Australia)
  - **2×2 in / 51×51 mm** (US, India)
  - **45×55 mm** (Bangladesh Passport)
  - **40×50 mm** & **35×45 mm** (NID / Visa)
  - **Custom** dimensions (`mm`, `inch`, or `px`)
- **Fine Controls:** Zoom, pan, straighten/rotate, brightness, contrast, exposure, warmth, and sharpness.
- **Print-Ready Export:**
  - Single digital photo at exact **300 DPI** with proper DPI metadata.
  - Auto-tiled print sheets (**4×6 in / 4R**, **5×7 in / 5R**, **A4**) with configurable copy count, margins, spacing, and optional cut-lines.
  - Export sheets as `JPG`, `PNG`, or `PDF`, or print directly using the Windows Print dialog.

### 3. Image Editor & Converter
- **Crop & Transform:** Freeform crop, locked aspect ratios (`1:1`, `4:3`, `3:2`, `16:9`, `4:5`, custom px), rotate (`90°` or arbitrary angle), and flip.
- **Resize:** Resize by pixels or percentage with aspect-ratio lock and high-quality resampling.
- **Format Converter:** Convert between `JPG`, `PNG`, `WEBP`, `BMP`, `TIFF`, and `ICO`.
- **Smart Compression:**
  - Quality slider with **live estimated file size** preview before saving.
  - **Target File Size (KB)** mode to automatically hit strict upload limits on government, visa, and job portals.
  - Optional EXIF metadata stripping for extra privacy.

### Interface & Experience
- **Dark Mode** by default with a one-click **Light (White) Mode** toggle.
- Native Win32 + Direct3D 11 + Dear ImGui interface with automatic software rendering fallback, Per-Monitor DPI scaling, drag-and-drop support, and full Undo/Redo (`Ctrl+Z` / `Ctrl+Y`).
- Hardware-accelerated via DirectML on Windows 10/11 with automatic CPU fallback.

---

## Download & Installation

Grab the latest release from the [Releases](https://github.com/MHasan55/NeoSIS_PiX/releases) page:

| Package | File | Description |
| :--- | :--- | :--- |
| **Windows Installer** | `NeoSIS_PiX-1.0.0-win64-setup.exe` | Standard Windows installer with Start Menu / Desktop shortcuts and clean uninstaller. |
| **Portable ZIP** | `NeoSIS_PiX-1.0.0-win64-portable.zip` | Extract anywhere and run `NeoSIS_PiX.exe`, no installation needed. |

**System Requirements:** Windows 10 (1809 or later) or Windows 11 (64-bit).

---

## Building from Source

### Prerequisites
- Windows 10/11 (x64)
- Visual Studio 2022 (Desktop development with C++)
- CMake 3.24+ & Ninja
- vcpkg (for static image codec dependencies)
- Inno Setup 6 (for building the Windows installer)

### Build Steps
```powershell
# 1. Clone the repository
git clone [https://github.com/MHasan55/NeoSIS_PiX.git](https://github.com/MHasan55/NeoSIS_PiX.git)
cd NeoSIS_PiX

# 2. Fetch and bundle local runtime models
.\scripts\fetch_models.ps1

# 3. Build Release binary, Portable ZIP, and Windows Installer
.\scripts\build_release.ps1
