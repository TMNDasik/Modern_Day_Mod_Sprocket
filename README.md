<p align="center">
  🌐 <b>Language / Язык</b><br>
  <a href="./README.md">🇬🇧 English</a> | <a href="./README_RU.md">🇷🇺 Русский</a>
</p>

---

<p align="center">
  <img width="100%" alt="Modern Day Mod banner" src="https://github.com/user-attachments/assets/15f5133e-c0b9-4a82-b09f-0fc32b96eca7" />
</p>

<h1 align="center">Modern Day Mod</h1>

<p align="center">
  <b>A large-scale modern warfare expansion for Sprocket.</b><br>
  Modern weapons, protection systems, ammunition, powertrains, effects, mechanics and more.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Game-Sprocket-2f3136" alt="Sprocket">
  <img src="https://img.shields.io/badge/Loader-BepInEx-5b5bd6" alt="BepInEx">
  <img src="https://img.shields.io/badge/Update-1.1-blue" alt="Update 1.1">
  <img src="https://img.shields.io/badge/Status-Active%20Development-orange" alt="Active Development">
</p>

---

!!**Guys**, when you report any issues with our **Modern Day Mod** in the Discord chat, please attach the **LogOutput.log** file from the **Sprocket\BepInEx** folder so we can identify the exact cause of the problem and fix it!!

The Wheels mod is currently in an experimental state. You may experience FPS drops on maps with a large number of wheeled vehicles.

If you notice significant FPS drops, try disabling tire physics. This might help, but we can't guarantee it.

There may also be bugs related to the wheels. We're working on improving the mod and bringing it to a fully playable state.

If you encounter any issues with our mods, please always attach the LogOutput.log file from Sprocket\BepInEx so we can identify and fix the problem.

---

## About

**Modern Day Mod** is a large-scale gameplay expansion for **Sprocket** focused on modern armored warfare.

It expands the game with modern vehicle systems, weapons, ammunition, protection technologies, powertrain mechanics, visual effects, sounds and quality-of-life improvements.

The goal is to give builders more freedom when creating modern armored vehicles while adding more depth to how those vehicles behave and fight in combat.

> [!IMPORTANT]
> Modern Day Mod is under active development. Features may be changed, reworked, temporarily disabled or replaced in future updates.

> [!WARNING]
> **Game crashes while loading the main menu?**
>
> Install `SprocketInteropFix.dll` into:
>
> ```text
> Sprocket/BepInEx/patchers
> ```

---

## What's New in Update 1.1

**Update 1.1** brings back two highly requested systems and adds new options for vehicle design, aiming and combat effects.

- **Gun stabilizer returns** - stabilization is available again.
- **Thermal vision returns, improved** - the thermal imaging system is back with improvements.
- **Wheels added** - new possibilities for wheeled vehicle builds.
- **Hydraulic suspension added** - another suspension system for vehicle designs.
- **Cartridge case ejection added** - autocannons and machine guns can now eject spent casings.
- **Panoramic sight added** - a new sighting option for modern vehicles.
- **Bug fixes** - various issues have been addressed.
- **And more** - additional improvements and refinements throughout the mod.

---

## Features

### Combat Systems

- **APS - Active Protection System**
- **EO countermeasure system**
- **ATGMs**
- **Unguided rockets**
- **Autoloaders**
- Loading mechanisms
- Loading belts / ammunition feed systems
- Smoke deployment
- Fire suppression
- Additional combat-related mechanics

### Sights & Fire Control

- **Gun stabilizer** - restored in Update 1.1
- **Improved thermal vision** - restored in Update 1.1
- **Panoramic sight** - added in Update 1.1

### Ammunition

Modern Day Mod expands Sprocket with additional modern ammunition types and projectile concepts.

- **HE** - High Explosive
- **HEAT** - High Explosive Anti-Tank
- **APFSDS** - Armor-Piercing Fin-Stabilized Discarding Sabot
- Long-rod penetrators
- Sub-caliber ammunition

### Powertrain & Vehicle Systems

- **Gas turbine engines**
- **Gear shifting system**
- **Wheels** - added in Update 1.1
- **Hydraulic suspension** - added in Update 1.1
- Additional drivetrain behavior
- New materials
- Various vehicle-system improvements

### Effects & Audio

- **Cartridge case ejection for autocannons and machine guns** - added in Update 1.1
- New fire effects
- New explosion effects
- New sounds
- Improved combat feedback
- Additional visual effects

### Interface & Quality of Life

- Redesigned main menu
- In-game mod manager
- Bug fixes and stability improvements
- Various gameplay improvements
- Quality-of-life tweaks

---

## Screenshots

<p align="center">
  <img width="90%" alt="Modern Day Mod screenshot 1" src="https://github.com/user-attachments/assets/41a72378-ae8a-4b35-bb2d-f9bdf45f744d" />
</p>

<p align="center">
  <img width="90%" alt="Modern Day Mod screenshot 2" src="https://github.com/user-attachments/assets/a097e2bb-b1e5-4ed6-85da-169121b7ef91" />
</p>

<p align="center">
  <img width="90%" alt="Modern Day Mod screenshot 3" src="https://github.com/user-attachments/assets/a1f0b965-46a9-4f8b-a315-db9e3a79fcf5" />
</p>

---

## Installation

### Requirements

Modern Day Mod requires **BepInEx Unity IL2CPP x64**.

Recommended build:

**BepInEx 6.0.0-be.788**

https://builds.bepinex.dev/projects/bepinex_be/788/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.788%2B5b766a3.zip

> [!NOTE]
> Using this exact BepInEx build is recommended because the mod is developed and tested around it.

### 1. Install BepInEx

1. Download the BepInEx build linked above.
2. Open the Sprocket installation directory through Steam:
   **Sprocket -> Properties -> Installed Files -> Browse**
3. Extract all files from the BepInEx archive directly into the root Sprocket folder.
4. Launch Sprocket and wait until the main menu appears.
5. Close the game.

On first launch, BepInEx automatically creates the required folders and files.

### 2. Install Modern Day Mod

Place the Modern Day Mod files inside:

```text
Sprocket/BepInEx/plugins
```

Then launch Sprocket normally.

If everything is installed correctly, Modern Day Mod should load automatically through BepInEx.

---

## Controls

| Key | Action |
|---|---|
| `F11` | Open Mod Manager |
| `G` | Smoke |
| `R` | Reload |
| `E` | Up |
| `Q` | Down |
| `H` | TDA |
| `6` | Fire Suppression |

> Controls and their behavior may change as development continues.

---

## Compatibility

> [!CAUTION]
> **Modern Day Mod is currently incompatible with the Cold War mod.**

Using both mods at the same time may cause errors, broken functionality or crashes.

Compatibility with other mods is not guaranteed. When reporting a bug, always mention any additional mods you have installed.

---

## Troubleshooting

Before reporting a problem, make sure that:

- BepInEx is installed correctly
- You are using the recommended BepInEx build
- Sprocket has been launched at least once after installing BepInEx
- Modern Day Mod files are located inside `BepInEx/plugins`
- Old files from previous Modern Day Mod versions have been removed
- Your current Sprocket version is compatible with the mod
- Conflicting mods are disabled

If the game crashes while loading the main menu, install:

```text
SprocketInteropFix.dll
```

into:

```text
Sprocket/BepInEx/patchers
```

### Problems after updating?

Completely remove the previous version of Modern Day Mod before installing the new version.

Old DLLs or other leftover files can cause unexpected behavior.

---

## Bug Reports

Found a bug?

Report it in the **Github** and tag:

**@simen72**

A useful bug report should include:

- A clear description of the problem
- What you were doing when it happened
- Steps to reproduce the bug
- Whether the issue happens consistently
- Your Sprocket version
- Any other installed mods
- BepInEx console logs
- Screenshots or video if possible

Reports such as *"it doesn't work"* without logs or additional information are extremely difficult to investigate.

The more information you provide, the easier it is to reproduce and fix the issue.

---

## Development

Modern Day Mod development is temporarily on hold due to a few technical issues that need to be addressed.

Please note that this does not mean the project has been abandoned. Development is simply being paused for the time being while we work through these issues.

We still intend to continue working on Modern Day Mod and bring you further updates in the future.

Thank you for your patience, understanding, and continued support.

Modern Day Mod Development Team

Future updates may include:

- New weapons
- New ammunition
- New vehicle systems
- Improvements to existing mechanics
- Expanded modern combat systems
- Additional effects and sounds
- Reworked features
- More quality-of-life improvements

<p align="center">
  <img width="520" alt="Modern Day Mod" src="https://github.com/user-attachments/assets/38312c41-0d80-407f-acee-629da19647ce" />
</p>

<p align="center">
  <b>Modern Day Mod</b><br>
  Expanding Sprocket into modern armored warfare.
</p>

By the way, I really love Coca-Cola, but the sugar-free one - Dobraya cola. I love it, mmm. But just so you know: the mod isn't abandoned, its development is just temporarily paused. I'll try to release an update closer to the New Year holidays. I really hope I won't be lazy again and will update the mod. Well, it's more about some problems than laziness. But don't be upset: I'll try to actively support the mod after the New Year. Happy upcoming holidays, everyone!!!
