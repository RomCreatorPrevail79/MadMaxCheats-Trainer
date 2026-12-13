# MadMaxCheats‑Trainer

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-db2777?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-16a34a?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-7c3aed?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-ea580c?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Capabilities](#key-capabilities)
3. [Getting Started Quickly](#getting-started-quickly)
4. [Configuration & Customisation](#configuration--customisation)
5. [Supported Platforms & Compatibility](#supported-platforms--compatibility)
6. [Frequently Asked Questions](#frequently-asked-questions)
7. [How to Contribute](#how-to-contribute)
8. [License Information](#license-information)

---

## Project Overview

**MadMaxCheats‑Trainer** is an open‑source utility designed to give players a flexible, in‑game assistance experience for a variety of single‑player titles. The repository hosts a modular code‑base written in modern C++/C# (depending on the target game) that interacts with the game’s memory space in a safe, non‑intrusive manner.

The primary goal of the project is to provide a **clean, well‑documented, and extensible** framework that developers and enthusiasts can adapt to new games, extend with additional features, or embed into personal tooling pipelines. All operations are performed through documented APIs, and the source is released under a permissive license to encourage community‑driven growth.

### Why this repository exists

- **Learning Platform** – The code demonstrates best practices for memory inspection, UI integration, and cross‑platform development.
- **Community Hub** – By centralising common patterns, contributors can share improvements without reinventing the wheel for each new title.
- **Transparency** – The entire logic is openly available, making it easy for users to audit, verify, and adapt the behaviour to their own needs.

---

## Key Capabilities

| Capability | Description | Typical Use‑Case |
|------------|-------------|------------------|
| **Real‑time Variable Monitoring** | Reads and displays selected memory addresses (e.g., health, ammo, score) while the game runs. | Keep an eye on in‑game statistics without pausing. |
| **Dynamic Value Modification** | Allows safe, on‑the‑fly changes to numeric variables (increase health, grant resources, etc.). | Test balance scenarios or create a “sandbox” mode for exploration. |
| **Hotkey‑Driven Actions** | Bind any supported operation to a keyboard shortcut for instant activation. | Quickly toggle “God‑mode” or enable “Unlimited Ammo” without opening menus. |
| **Custom Script Engine** | A lightweight Lua interpreter lets users write small scripts that interact with the trainer’s API. | Automate repetitive tasks, create complex condition‑based triggers. |
| **Overlay UI** | Optional on‑screen overlay built with ImGui that shows live data and provides toggleable controls. | Visual feedback directly inside the game window. |
| **Multi‑Process Handling** | Detects and attaches to multiple instances of the same game, each with its own configuration set. | Useful for testing or for players who run several copies simultaneously. |
| **Extensible Plugin System** | Core functionality is split into plugins that can be added, removed, or swapped at runtime. | Add support for a new title by dropping a compiled plugin into the `plugins/` folder. |
| **Cross‑Platform Build System** | CMake scripts generate binaries for Windows (x86/x64) and Linux (x86_64) out of the box. | Developers can compile on their preferred OS without manual tweaking. |

---

## Getting Started Quickly

Below is a step‑by‑step guide that takes you from a fresh clone to a running trainer with a basic configuration for a sample game called **“MadMax Racing”**. The instructions assume a Windows development environment; Linux users can follow analogous steps using the provided CMake configuration.

### 1. Prerequisites

| Tool | Minimum Version | Why it’s needed |
|------|------------------|-----------------|
| **Git** | 2.30+ | To clone the repository and manage future updates. |
| **CMake** | 3.18+ | Generates platform‑specific build files. |
| **Visual Studio 2022** (or **MSVC Build Tools**) | 17.0+ | Compiles the C++ components. |
| **.NET SDK** | 6.0+ | Required for the optional C# UI layer. |
| **Lua 5.4** (optional) | – | Enables the script engine; pre‑bundled headers are provided for convenience. |

> **Tip:** If you prefer a pure command‑line workflow, replace Visual Studio with the **MSVC** command prompt (`vcvarsall.bat`) and use `cmake --build .` directly.

### 2. Clone the repository

```bash
git clone https://github.com/YourUserName/MadMaxCheats-Trainer.git
cd MadMaxCheats-Trainer
```

### 3. Initialise sub‑modules

Some third‑party libraries (ImGui, spdlog, etc.) live as Git sub‑modules. Pull them in with:

```bash
git submodule update --init --recursive
```

### 4. Configure the build

Create a dedicated build directory to keep source files clean:

```bash
mkdir build && cd build
cmake .. -G "Visual Studio 17 2022" -A x64 -DCMAKE_BUILD_TYPE=Release
```

*If you are on Linux, replace the generator with `"Unix Makefiles"` and omit the `-A` flag.*

### 5. Compile

```bash
cmake --build . --config Release
```

After a successful compile you will find the executable `MadMaxTrainer.exe` (Windows) or `MadMaxTrainer` (Linux) inside `build/bin/Release`.

### 6. Run the trainer

1. Launch **MadMax Racing** (or any supported title).
2. Run the trainer binary. The overlay UI should appear on top of the game window.
3. Press **F1** (default hotkey) to open the configuration panel.
4. Choose a pre‑defined profile (e.g., “Unlimited Health”) and click **Apply**.

You should now see the health value stabilising at the maximum value while the game continues normally.

### 7. Verify operation

Open the built‑in console (press **~**) and type:

```lua
print("Current health:", trainer.get_value("player.health"))
```

If the console prints a numeric value that matches the on‑screen overlay, the trainer is correctly attached.

---

## Configuration & Customisation

The trainer reads its settings from a JSON file located at `config/default.json`. This file is deliberately human‑readable, allowing users to tailor the experience without recompiling. Below is an excerpt that demonstrates the structure:

```json
{
 "global": {
    "overlay_enabled": true,
    "hotkey_prefix": "Ctrl+Alt",
    "log_level": "info"
 },
 "profiles": {
    "unlimited_health": {
      "description": "Keeps player health at maximum.",
      "targets": [
        {
          "module": "MadMaxRacing.exe",
          "address": "0x00A1B2C3",
          "type": "int32",
          "write_value": 9999,
          "freeze": true
        }
      ],
      "hotkey": "H"
    },
    "infinite_ammo": {
      "description": "Never runs out of ammunition.",
      "targets": [
        {
          "module": "MadMaxRacing.exe",
          "address": "0x00D4E5F6",
          "type": "int32",
          "write_value": 999,
          "freeze": true
        }
      ],
      "hotkey": "J"
    }
 }
}
```

### Editing a profile

1. **Open** the file in any text editor.
2. **Locate** the profile you wish to modify (e.g., `unlimited_health`).
3. **Change** the `write_value` to suit the game’s internal scaling (some games use a 0‑255 range, others use larger integers).
4. **Save** the file and press **F5** inside the trainer UI to reload the configuration.

### Adding a new game

To support a brand‑new title, create a folder under `plugins/` named after the game (e.g., `plugins/SpaceAdventure`). Inside, place a small C++ plugin that implements the required interface (`ITrainerPlugin`). The plugin must expose:

- `bool Initialize(const json& config)`: Called once on load.
- `void Update(float deltaTime)`: Called each frame to apply any frozen values.
- `void Shutdown()`: Clean‑up resources.

A minimal template is provided in `plugins/template/`. Copy it, rename the class, and adjust the address offsets and data types according to the new game’s memory layout.

### Script‑based extensions

The built‑in Lua interpreter can be used for quick prototyping. Scripts are stored in `scripts/` and loaded automatically at start‑up. An example script that toggles infinite stamina:

```lua
-- scripts/infinite_stamina.lua
local stamina_addr = trainer.resolve_address("SpaceAdventure.exe", 0x00B2C3D4)

function toggle_stamina()
    local current = trainer.read_int(stamina_addr)
    if current < 100 then
        trainer.write_int(stamina_addr, 100)
        trainer.freeze(stamina_addr, true)
    else
        trainer.freeze(stamina_addr, false)
    end
end

trainer.register_hotkey("Ctrl+Alt+S", toggle_stamina)
```

Place the file in the `scripts/` directory, restart the trainer, and press **Ctrl+Alt+S** to switch stamina on or off.

---
