# CharliePlayground

## 📸 Visual Preview

> Add these images to your GitHub repo (place them in a folder named `media/`):
>
> *You can copy‑paste the full markdown image block below into your GitHub README once the images exist.*

### 🔥 Game Screenshots

```
![Title Screen](media/title_screen.png)
![Gameplay](media/gameplay.png)
![HUD](media/hud_display.png)
```

### 🌄 Sky / Environment Preview

```
![Skybox](media/skybox_preview.png)
![Ground](media/ground_overview.png)
```

### 🎨 Models Preview

```
![Weapon Model](media/pistol_model.png)
![Cube Model](media/cube_model.png)
```

### 🟦 RenderPipeline Showcase (future optional)

```
![RP Lighting](media/rp_lighting_demo.png)
![RP Materials](media/rp_materials_demo.png)
```

<p align="center">
  <img src="https://img.shields.io/badge/engine-Panda3D-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/status-Active-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/license-MIT-yellow?style=for-the-badge" />
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20Mac-lightgrey?style=for-the-badge" />
</p>

<p align="center">
  <strong>A Modular First-Person Sandbox Shooter Powered by Panda3D</strong>
</p>

CharliePlayground is a customizable FPS framework featuring a clean architecture, expandable gameplay systems, and procedural placeholder assets. It is designed for rapid prototyping, modding, and future RenderPipeline integration.

---

# 📘 Table of Contents

* [✨ Features](#-features)
* [📁 Project Structure](#-project-structure)
* [🕹️ Controls](#️-controls)
* [🚀 Installation](#-installation)
* [🎮 Running the Game](#-running-the-game)
* [🎨 Assets](#-assets)
* [🏗️ Creating Levels](#️-creating-levels)
* [🧱 Customization](#-customization)
* [📦 Releases](#-releases)
* [🛠️ Development Notes](#️-development-notes)
* [📜 License](#-license)
* [👤 Author](#-author)

---

# ✨ Features

* 🧭 **Full FPS movement** (WASD + mouse look)
* 🔫 **Shooting system** with bullet lifetime, spread & damage
* ❤️ **HUD system** for Health, Ammo, Score
* 🌍 **JSON level loader** with auto-discovery
* 🧩 **Modular codebase** (engine, ui, gameplay)
* 🎨 **Procedural 3D placeholders** (cube + pistol)
* 🔌 **Future-proof for RenderPipeline integration**
* 🖥️ **Simple UI menus** for title screen, start, quit
* 💥 **Basic collision logic** (expandable)

---

# 📁 Project Structure

```
CharliePlayground/
├── main.py
├── project/
│   ├── main_app.py
│   ├── engine/
│   │   └── renderer.py
│   ├── gameplay/
│   │   └── player.py
│   ├── ui/
│   │   └── hud.py
│   └── tools/
│       ├── asset_manifest.json
│       └── (optional: downloader utilities)
├── assets/
│   ├── models/
│   ├── textures/
│   ├── sfx/
│   ├── music/
│   ├── skybox/
│   ├── particles/
│   └── levels/
└── README.md
```

---

# 🕹️ Controls

| Action        | Key                |
| ------------- | ------------------ |
| Move Forward  | W                  |
| Move Backward | S                  |
| Strafe Left   | A                  |
| Strafe Right  | D                  |
| Shoot         | Left Mouse / Space |
| Reload        | R                  |
| Pause/Menu    | ESC                |

---

# 🚀 Installation

### 1. Install Panda3D

```
pip install panda3d
```

### 2. (Optional) Install RenderPipeline

Follow the official guide:
[https://github.com/tobspr/RenderPipeline/wiki](https://github.com/tobspr/RenderPipeline/wiki)

### 3. Ensure Assets Are Installed

If using GitHub Releases, download:

```
CharliePlayground_assets.zip
```

And extract to:

```
assets/
```

Or run your asset downloader once added.

---

# 🎮 Running the Game

```
python main.py
```

---

# 🎨 Assets

The project includes procedural placeholders:

* `cube.egg` – object model
* `pistol.egg` – basic weapon model
* `muzzle_flash.png` – simple FX
* `shoot.wav` – placeholder firing sound

Recommended CC0/free sources are stored in:

```
project/tools/asset_manifest.json
```

---

# 🏗️ Creating Levels

Add a new JSON file inside `assets/levels/`.

### Example:

```
{
  "name": "Training Field",
  "player_spawn": {"x": 0, "y": 0, "z": 2},
  "spawn_points": [
    {"x": 5, "y": 3},
    {"x": -2, "y": -6}
  ],
  "sky_color": [0.1, 0.1, 0.25, 1]
}
```

The file will be automatically detected and loadable.

---

# 🧱 Customization

### Add new weapons

Place models in:

```
assets/models/
```

Create weapon logic in:

```
project/gameplay/
```

### Add textures / SFX

```
assets/textures/
assets/sfx/
```

### UI modifications

```
project/ui/hud.py
```

---

# 📦 Releases

Upload **asset packs**, **models**, or **builds** as GitHub Releases.

Use the provided publish scripts to automate:

* Repository creation
* Release creation
* Asset upload

---

# 🛠️ Development Notes

* Code intentionally kept modular for expansion
* Designed to be RenderPipeline-ready
* Procedural assets allow the game to run without downloads
* A good foundation for FPS modding, RPG shooter, or sandbox games

---

# 📜 License

MIT License — free for personal and commercial use.

---

# 👤 Author

**GitHub:** [https://github.com/Mr-RexBennett](https://github.com/Mr-RexBennett)

If you'd like animations, GIFs, banners, or screenshots added to the README, say **"add visuals"**.
