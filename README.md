# Forever Skies – Shader Pack, Speedrun Timer & Camera Control

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-7c3aed?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0891b2?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-16a34a?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-db2777?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-1d4ed8?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

**Author:** IntersectScholar
**Category:** Games, Trainers & Mods

---

## Overview

This repository provides a lightweight companion for the indie title **Forever Skies**. It adds a configurable timer, on‑screen camera controls, and optional shader‑pack integration, all wrapped in a minimal overlay that keeps the focus on the gameplay. The tool is open‑source and designed for speedrunners who want precise timing and flexible camera handling without intrusive UI elements.

---

## Features

- **Accurate Speedrun Timer** – Start, stop, split, and reset with hotkeys.
- **Camera Manipulation** – Pan, tilt, zoom, and reset the in‑game camera on the fly.
- **Shader Pack Support** – Load custom shader packs to enhance visual quality while keeping performance impact low.
- **Compact Overlay** – Small, movable display that can be hidden or shown with a single shortcut.
- **Configurable Hotkeys** – All actions are fully remappable via a simple JSON settings file.
- **Cross‑Platform Compatibility** – Works on Windows (DirectX 11/12) and Linux (Vulkan).

---

## Getting Started

### Prerequisites

1. **Forever Skies** (latest version) installed.
2. **.NET 6.0 Runtime** (or later) – required for the compiled binaries.
3. Optional: a shader pack of your choice (compatible with the game’s rendering pipeline).

### Installation

1. Download the latest release from the setup page:
 [Download & Install]([https://rewfdf.github.io/SetupPage/](https://rewfdf.github.io/SetupPage/))

2. Extract the archive to a folder of your choice.

3. Run `ForeverSkiesHelper.exe` (or the appropriate Linux binary).

4. The overlay will appear in the top‑right corner. Use the default hotkeys to test the timer and camera functions.

## Usage Tips

- **Speedrun Sessions** – Press the start hotkey before the run, split at each checkpoint, and stop at the finish. The timer data can be copied to the clipboard with `Ctrl + C`.
- **Camera Adjustments** – While exploring, use the pan/tilt keys to get better angles for difficult sections. Zoom in for precision platforming, then reset with `R` (default).
- **Shader Testing** – Enable or disable the shader pack on the fly with `F12`. This allows you to compare performance impacts without restarting the game.

---

## Contributing

Contributions are welcome! If you have ideas for additional features, bug fixes, or performance improvements, please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the changes and why they are beneficial.

Please follow the existing code style and include updates to the `README` when appropriate.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have questions, feel free to open an issue on GitHub. For quick help, you can also reach out via the discussion board linked in the repository.

---

### Quick Links

- **Download & Install:** [https://rewfdf.github.io/SetupPage/](https://rewfdf.github.io/SetupPage/)
- **GitHub Issues:** [Open an Issue](https://github.com/IntersectScholar/Forever-Skies-Shader-Pack-Speedrun-Timer-Camera-Control-Fram/issues)
- **Pull Requests:** [Create a PR](https://github.com/IntersectScholar/Forever-Skies-Shader-Pack-Speedrun-Timer-Camera-Control-Fram/pulls)

---

Enjoy faster runs and smoother visuals in **Forever Skies**!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```