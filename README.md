# CultOfLamb-Trainer

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-7c3aed?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-16a34a?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-db2777?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-9333ea?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0284c7?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

Cult of Lamb Trainer is a lightweight, user‑friendly utility that enhances the gameplay experience of *Cult of Lamb* by providing a suite of in‑game adjustments. The tool is designed to work seamlessly with the official game on Windows, allowing players to tweak character statistics, item properties, and gameplay mechanics without modifying the original game files. The trainer runs in the background, intercepting the game's memory and presenting a clean graphical interface for real‑time configuration.

> **Note** – The trainer is intended for personal use and is distributed under the MIT License. It is provided for educational and entertainment purposes only and should not be used to compromise the integrity of any multiplayer or online component.

---

## Overview

*Cult of Lamb* is an action‑adventure roguelike that blends dark humor with challenging combat. The trainer adds a layer of flexibility, letting you:

- Increase or decrease the player’s health, stamina, and damage.
- Toggle invincibility and god‑mode features.
- Modify loot drop rates, enemy spawn frequencies, and AI aggressiveness.
- Adjust environmental parameters such as gravity, movement speed, and camera zoom.
- Fine‑tune the behavior of specific items or abilities.

All changes are applied in real time, so you can see the effects immediately without restarting the game. The trainer also supports a configuration file that allows you to save and load preset setups for different play styles or testing scenarios.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Real‑Time Stat Editing** | Adjust core combat stats (health, damage, stamina) while the game is running. |
| **God‑Mode & Invincibility** | Toggle invincibility for the player or for all enemies with a single click. |
| **Loot & Enemy Tweaks** | Set loot drop percentages, enemy spawn rates, and AI difficulty sliders. |
| **Movement & Physics** | Modify player speed, jump height, gravity, and camera zoom for a customized feel. |
| **Item & Ability Overrides** | Override the properties of specific items, such as increasing the damage of a particular weapon. |
| **Preset Management** | Save, load, and delete presets via a simple GUI or JSON file. |
| **Auto‑Start on Game Launch** | Automatically attach to the game process when it starts, eliminating manual steps. |
| **Minimal Footprint** | The trainer runs as a lightweight background process, consuming less than 20 MB of RAM. |
| **Cross‑Platform Compatibility** | Works on Windows 10/11 and Windows Server 2016+. No additional dependencies required. |

---

## Configuration

The trainer uses a JSON configuration file to store user preferences and presets. The default configuration file is located at:

```
%APPDATA%\CultOfLambTrainer\config.json
```

Below is the structure of the configuration file and the purpose of each field:

```json
{
 "autoAttach": true,
 "windowPosition": { "x": 100, "y": 100 },
 "windowSize": { "width": 400, "height": 600 },
 "presets": [
    {
      "name": "Easy Mode",
      "stats": {
        "health": 150,
        "damage": 30,
        "stamina": 200
      },
      "loot": { "dropRate": 0.75 },
      "enemies": { "spawnRate": 0.5, "difficulty": "low" }
    },
    {
      "name": "Hardcore Mode",
      "stats": {
        "health": 80,
        "damage": 120,
        "stamina": 50
      },
      "loot": { "dropRate": 0.3 },
      "enemies": { "spawnRate": 1.5, "difficulty": "high" }
    }
 ],
 "debugMode": false
}
```

### Field Explanations

| Field | Type | Description |
|-------|------|-------------|
| `autoAttach` | `bool` | When `true`, the trainer automatically looks for the game process and attaches upon launch. |
| `windowPosition` | `object` | The X/Y pixel coordinates of the trainer window. |
| `windowSize` | `object` | The width and height of the trainer window in pixels. |
| `presets` | `array` | A list of named presets. Each preset contains `stats`, `loot`, and `enemies` sections. |
| `debugMode` | `bool` | Enables verbose logging to the console, useful for troubleshooting. |

> **Tip** – You can manually edit this file to add or modify presets. The trainer will detect changes on the next launch.

---

## Usage Steps

1. **Install the Trainer**
 Download the latest release from the GitHub releases page (the installer will be provided automatically by the repository). Run the installer and follow the on‑screen instructions. The installer creates the required folder structure in `%APPDATA%`.

2. **Launch the Game**
 Start *Cult of Lamb* through Steam or the official launcher. The trainer will detect the running process and attach automatically (if `autoAttach` is enabled). A small notification will appear once the trainer is active.

3. **Open the Trainer Interface**
 The trainer window appears as a floating overlay. It contains tabs for **Stats**, **Loot**, **Enemies**, **Physics**, **Items**, and **Presets**.

4. **Adjust Parameters**
 - **Stats**: Use the sliders or numeric fields to set health, damage, and stamina.
 - **Loot**: Set the drop rate multiplier (0.0–1.0).
 - **Enemies**: Adjust spawn frequency, AI aggressiveness, and difficulty level.
 - **Physics**: Change gravity, movement speed, and camera zoom.
 - **Items**: Select an item from the dropdown and modify its properties (e.g., increase damage).

5. **Save a Preset**
 Click **Save Preset** in the Presets tab, give it a descriptive name, and confirm. The preset is added to the configuration file and will be available in the dropdown for quick loading.

6. **Load a Preset**
 Select a preset from the list and click **Load**. All corresponding values are applied instantly.

7. **Detach and Close**
 When you want to stop the trainer, simply click the **Detach** button or close the window. The trainer will release the memory hooks and exit cleanly.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Trainer cannot find the game process | The game is not running or has a different executable name | Ensure *Cult of Lamb* is launched and check the process name (`CultOfLamb.exe`). |
| Changes are not applied | Memory addresses have shifted due to a game update | Rebuild the trainer using the latest source code or apply the new memory offsets provided in the release notes. |
| Trainer crashes on launch | Incompatible Windows version or missing Visual C++ runtime | Install the latest Microsoft Visual C++ Redistributable or run the trainer as administrator. |
| Presets do not load | Corrupted `config.json` | Rename the current file to `config_backup.json` and launch the trainer to generate a fresh file, then re‑import presets. |
| No visual feedback after changing a value | The trainer is in debug mode off and logging is disabled | Enable `debugMode` in the config to view detailed logs and ensure the change is being applied. |

**Common Error Messages**

- *“Access Denied”* – Run the trainer with elevated privileges (right‑click → “Run as administrator”).
- *“Memory Hook Failed”* – Verify that the game is not running in a sandboxed environment (e.g., Steam Overlay disabled).
- *“Process Not Found”* – Confirm that the game is running under the same user account as the trainer.

---
