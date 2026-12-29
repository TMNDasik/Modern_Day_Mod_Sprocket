<p align="center">
  <b>Language / Язык</b><br>
  <a href="./README.md">English</a> | <a href="./README_RU.md">Русский</a>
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
  <img src="https://img.shields.io/badge/Loader-BepInEx%206-5b5bd6" alt="BepInEx 6">
  <img src="https://img.shields.io/badge/Update-1.2.1-blue" alt="Update 1.2.1">
  <img src="https://img.shields.io/badge/Release-Bug%20Fix-success" alt="Bug Fix">
  <img src="https://img.shields.io/badge/Experimental-Supported-success" alt="Experimental Supported">
  <img src="https://img.shields.io/badge/Status-Maintenance-orange" alt="Maintenance">
</p>

<p align="center">
  <a href="https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/tag/v1.2.1"><b>Download v1.2.1</b></a>
  &nbsp; | &nbsp;
  <a href="https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/tag/Bug-Fix"><b>Standalone mods v1.2</b></a>
  &nbsp; | &nbsp;
  <a href="#installation"><b>Installation</b></a>
  &nbsp; | &nbsp;
  <a href="#controls"><b>Controls</b></a>
  &nbsp; | &nbsp;
  <a href="#troubleshooting"><b>Troubleshooting</b></a>
  &nbsp; | &nbsp;
  <a href="https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/issues"><b>Report a Bug</b></a>
</p>

---

> [!IMPORTANT]
> **Modern Day Mod v1.2.1 is now available!**
>
> Full and Lite now include a fix for turret rotation on the vehicle silhouette in the lower-left corner of the HUD.

> [!CAUTION]
> **Always attach your `LogOutput.log` file when reporting issues.**
>
> You can find it in `Sprocket\BepInEx\LogOutput.log`.
>
> This applies to reports submitted through both GitHub and Discord. Without this file, identifying the exact cause of an issue can be significantly more difficult.

> [!WARNING]
> **The Wheels system is still experimental.**
>
> You may experience FPS drops, unexpected behavior, or stability issues, particularly on maps containing large numbers of wheeled vehicles.
>
> If you experience significant performance issues, try disabling tire physics.

---

## About

**Modern Day Mod** is a large-scale gameplay expansion for **Sprocket** focused on modern armored warfare.

It expands the game with modern vehicle systems, weapons, ammunition, protection technologies, powertrain mechanics, visual effects, sounds, and quality-of-life improvements.

The goal is to give builders more freedom when creating modern armored vehicles while adding more depth to how those vehicles behave and fight in combat.

Modern Day Mod includes individual components that allow players to customize their experience, from standalone wheeled vehicle systems to a complete modern warfare expansion.

---

## What's New in Update 1.2.1

**Munitions 1.27.5** fixes issue #6. On some vehicles, including the RETRA-47-EVO-3-A, the turret in the top-down view could freeze or appear as part of the hull.

The silhouette now tracks the main turret even when it carries a second rotating mount. If turret data is temporarily unavailable during a refresh, the panel keeps the working turret layer.

<details>
<summary><b>Previous Update — v1.2</b></summary>

## What's New in Update 1.2

### Bug Fix & Compatibility Update

**Update 1.2** focuses primarily on resolving existing issues, improving stability, and maintaining compatibility with recent Sprocket updates.

### Game Compatibility

- Updated support for Sprocket v0.2.56.3 (Release).
- Updated support for Sprocket v0.2.57.1 (Experimental).
- Updated internal game references and API integrations.
- Addressed compatibility issues introduced by recent game updates.
- Updated vehicle drivetrain and editor compatibility.
- Replaced several unavailable Unity rendering and audio methods.

### Gun Stabilizer

- Fixed camera drift when switching between stabilization and thermal sight modes.
- Improved camera rotation handling.
- Fixed conflicts between independent camera controls.

### Thermal Sight

- Fixed compatibility issues with older vehicle blueprints.
- Improved handling of legacy sight configurations.
- Fixed camera rotation restrictions when stabilization is active.
- Improved compatibility with existing thermal sight presets.

### Sound Overhaul

- Fixed firing sounds sometimes remaining active after firing stopped.
- Fixed sound playback issues during rapid firing sequences.
- Improved audio playback and interruption handling.
- Updated audio compatibility with recent game versions.

### Combat Effects

- Addressed missing explosion sounds.
- Improved integration between visual effects and audio systems.

### Wheels

- Added tire cleanliness settings.
- Updated compatibility with recent drivetrain changes.
- Updated integration with the vehicle movement system.

### Additional Changes

- Updated shared audio handling across multiple mods.
- Improved compatibility between individual mod components.
- Updated internal references for both supported game branches.
- Performed additional compatibility and regression checks.

**[View the complete v1.2 release](https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/tag/Bug-Fix)**

</details>

---

<details>
<summary><b>Previous Update — v1.1</b></summary>

### Update 1.1

Update 1.1 brought back two highly requested systems and introduced new options for vehicle design, aiming, and combat effects.

- **Gun stabilizer** — stabilization was restored.
- **Thermal vision** — the thermal imaging system returned with improvements.
- **Wheels** — new possibilities for wheeled vehicle designs.
- **Hydraulic suspension** — additional suspension options for vehicle designs.
- **Cartridge case ejection** — autocannons and machine guns can eject spent casings.
- **Panoramic sight** — an additional sighting option for modern vehicles.
- Various bug fixes and gameplay improvements.

</details>

---

## Downloads

Modern Day Mod is available in five different packages, allowing you to choose between the complete experience and individual components.

| Package | Description | Download |
|---|---|---|
| **Full Edition** | All main features, Wheels, Combat Effects, and Sound Overhaul | [MDFull.zip](https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/download/v1.2.1/MDFull.zip) |
| **Lite Edition** | Main gameplay features and Wheels without additional combat effects and sounds | [MDLite.zip](https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/download/v1.2.1/MDLite.zip) |
| **Wheels** | Standalone wheeled vehicle system | [MDWheels.zip](https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/download/Bug-Fix/MDWheels.zip) |
| **Sound Overhaul** | Standalone sound replacement package | [MDSoundOverhaul.zip](https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/download/Bug-Fix/MDSoundOverhaul.zip) |
| **Combat Effects** | Standalone visual effects replacement package | [MDCombatEffects.zip](https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/download/Bug-Fix/MDCombatEffects.zip) |

### Additional Files

| File | Description | Download |
|---|---|---|
| **SprocketInteropFix** | Compatibility patch for certain startup and main menu crashes | [SprocketInteropFix.dll](https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/download/Bug-Fix/SprocketInteropFix.dll) |

### Which Edition Should I Download?

| Feature | Full Edition | Lite Edition |
|---|:---:|:---:|
| Modern Day gameplay systems | Yes | Yes |
| Active Protection System | Yes | Yes |
| Modern ammunition | Yes | Yes |
| Gun stabilizer | Yes | Yes |
| Thermal vision | Yes | Yes |
| Panoramic sight | Yes | Yes |
| Wheels | Yes | Yes |
| Hydraulic suspension | Yes | Yes |
| Gas turbine engines | Yes | Yes |
| Transmission improvements | Yes | Yes |
| Vehicle materials | Yes | Yes |
| In-game Mod Manager | Yes | Yes |
| Combat Effects | Yes | No |
| Sound Overhaul | Yes | No |

> [!NOTE]
> Wheels are already included in both Full and Lite editions.
>
> Combat Effects and Sound Overhaul are already included in Full Edition and can be installed separately alongside Lite Edition.

> [!IMPORTANT]
> Do not install Full Edition and Lite Edition simultaneously.

---

## Features

### Combat Systems

- **APS — Active Protection System**
- **Electro-optical countermeasure system**
- **ATGMs**
- **Unguided rockets**
- **Autoloaders**
- Loading mechanisms
- Loading belts and ammunition feed systems
- Smoke deployment
- Fire suppression
- Additional combat-related mechanics

### Sights & Fire Control

- **Gun stabilizer**
- **Thermal imaging**
- **Panoramic sight**
- Night vision
- Laser rangefinder
- Adjustable sight configurations
- Customizable zoom settings
- Additional fire control functionality

### Ammunition

Modern Day Mod expands Sprocket with additional modern ammunition types and projectile concepts.

- **HE** — High Explosive
- **HEAT** — High Explosive Anti-Tank
- **APFSDS** — Armor-Piercing Fin-Stabilized Discarding Sabot
- Long-rod penetrators
- Sub-caliber ammunition

### Powertrain & Vehicle Systems

- **Gas turbine engines**
- **Gear shifting system**
- **Wheeled vehicle system**
- **Hydraulic suspension**
- Additional drivetrain behavior
- Adjustable vehicle handling
- Custom vehicle materials
- Tire physics and customization
- Additional vehicle-system improvements

### Effects & Audio

- **Cartridge case ejection for autocannons and machine guns**
- Custom fire effects
- Custom explosion effects
- Custom combat sounds
- Additional particle effects
- Improved combat feedback
- Additional visual and audio effects

### Interface & Quality of Life

- Redesigned main menu
- In-game Mod Manager
- Configurable mod settings
- Customizable controls
- Additional vehicle designer categories
- Gameplay improvements
- Quality-of-life improvements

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

| Requirement | Recommended Version |
|---|---|
| Sprocket Release | v0.2.56.3 |
| Sprocket Experimental | v0.2.57.1 |
| Mod Loader | BepInEx 6.0.0-be.788 |
| Architecture | Windows x64 |
| Runtime | Unity IL2CPP |

**[Download BepInEx 6.0.0-be.788](https://builds.bepinex.dev/projects/bepinex_be/788/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.788%2B5b766a3.zip)**

> [!NOTE]
> We recommend using this exact BepInEx build because Modern Day Mod is developed and tested around it.

### 1. Install BepInEx

1. Download the recommended BepInEx build linked above.
2. Open your Steam Library.
3. Right-click Sprocket.
4. Select **Properties → Installed Files → Browse**.
5. Extract all files from the BepInEx archive directly into the root Sprocket folder.
6. Launch Sprocket and wait until the main menu appears.
7. Close the game.

On first launch, BepInEx automatically creates the required folders and files.

### 2. Install Modern Day Mod

1. Download your preferred edition from the [Downloads](#downloads) section.
2. Open the downloaded ZIP archive.
3. Extract its contents directly into the root Sprocket installation folder.
4. Merge the `BepInEx` folders when prompted.
5. Launch Sprocket normally.

The mod files should be located inside:

```text
Sprocket/BepInEx/plugins/
```

Your installation should look similar to this:

```text
Sprocket/
├── BepInEx/
│   ├── config/
│   ├── core/
│   ├── interop/
│   ├── patchers/
│   │   └── SprocketInteropFix.dll
│   └── plugins/
│       ├── MDActiveProtection.dll
│       ├── MDCombatEffects.dll
│       ├── MDDriveTuning.dll
│       ├── MDGunStabilizer.dll
│       ├── MDHydropneumatic.dll
│       ├── MDModMenu.dll
│       ├── MDMunitions.dll
│       ├── MDPowertrain.dll
│       ├── MDShowroomMenu.dll
│       ├── MDSoundOverhaul.dll
│       ├── MDThermalSight.dll
│       ├── MDVehicleMaterials.dll
│       ├── MDWheels.dll
│       ├── ModernDay.dll
│       └── Associated asset folders
├── Sprocket_Data/
└── Sprocket.exe
```

The example above shows Full Edition with the additional compatibility patch installed.

> [!IMPORTANT]
> Always extract the associated asset folders alongside the DLL files.
>
> Missing asset bundles, sound files, or other resources may prevent individual mod components from functioning correctly.

### 3. Install SprocketInteropFix

If Sprocket crashes during startup or while loading the main menu, install the compatibility patch.

1. [Download SprocketInteropFix.dll](https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/download/Bug-Fix/SprocketInteropFix.dll).
2. Open your Sprocket installation directory.
3. Navigate to `BepInEx/patchers/`.
4. Place the downloaded DLL file inside the folder.
5. Restart the game.

```text
Sprocket/BepInEx/patchers/SprocketInteropFix.dll
```

> [!WARNING]
> SprocketInteropFix must be placed inside the `patchers` folder. Placing it inside `plugins` will prevent it from working correctly.

---

## Updating from Previous Versions

**Already using v1.2?** Close Sprocket and replace only `Sprocket/BepInEx/plugins/MDMunitions.dll` with the file from either **v1.2.1** archive. All other files are unchanged.

For versions older than v1.2, we recommend a clean installation.

1. Close Sprocket completely.
2. Open your Sprocket installation directory.
3. Navigate to `BepInEx/plugins/`.
4. Remove previous Modern Day Mod DLLs and their associated asset folders.
5. Download the latest version of your preferred edition.
6. Extract the new archive into the root Sprocket directory.
7. Update SprocketInteropFix if necessary.
8. Launch the game.

> [!CAUTION]
> Outdated DLLs, duplicate plugins, and leftover asset bundles may cause crashes, missing functionality, or unexpected behavior.
>
> When removing previous versions, make sure you preserve unrelated mods, personal blueprints, and any configuration files you wish to keep.

---

## Controls

| Key | Action |
|---|---|
| `F11` | Open or close Mod Manager |
| `G` | Smoke |
| `R` | Reload |
| `E` | Up |
| `Q` | Down |
| `H` | TDA |
| `6` | Fire Suppression |

> [!NOTE]
> Some controls depend on the currently selected vehicle, installed components, and individual mod settings.
>
> Additional controls and configuration options are available through the in-game settings and Mod Manager.

---

## Compatibility

### Supported Game Versions

| Sprocket Version | Branch | Status |
|---|---|---|
| v0.2.56.3 | Release | Supported |
| v0.2.57.1 | Experimental | Supported |

All five downloadable packages use the same files for both supported branches.

You do not need to download a separate edition when switching between these supported game versions.

> [!NOTE]
> Compatibility checks have been performed against both supported versions.
>
> Future Sprocket updates may introduce changes that require additional mod updates.

### Compatibility with Other Mods

> [!CAUTION]
> **Modern Day Mod is currently incompatible with the Cold War mod.**

Using both mods simultaneously may cause errors, broken functionality, or crashes.

Compatibility with other third-party mods is not guaranteed.

When reporting an issue, always mention any additional mods you have installed.

---

## Experimental Wheels System

The Wheels system allows players to create wheeled vehicles within Sprocket, expanding vehicle design possibilities beyond traditional tracked vehicles.

The system is still experimental and may contain unresolved issues.

### Known Limitations

- **Performance** — Large numbers of wheeled vehicles may cause significant FPS drops.
- **Tire Physics** — Tire simulation may increase CPU usage.
- **Vehicle Handling** — Some vehicle configurations may exhibit unexpected handling behavior.
- **Stability** — Certain wheel-related issues are still being investigated.
- **Game Updates** — Changes to Sprocket's vehicle physics may affect existing functionality.

### Performance Recommendations

If you experience significant FPS drops, try the following:

- Disable tire physics in the Wheels settings.
- Reduce the number of wheeled vehicles on the map.
- Test the same scenario using fewer vehicles.
- Temporarily disable other performance-intensive mods.
- Try Lite Edition if additional visual and audio effects are affecting performance.

Results may vary depending on your hardware, vehicle designs, and scenario complexity.

We plan to continue improving the performance, stability, and overall functionality of the Wheels system.

---

## Troubleshooting

<details>
<summary><b>Game crashes during startup or while loading the main menu</b></summary>

1. Make sure you are using the recommended BepInEx version.
2. Remove outdated Modern Day Mod files.
3. Install the latest SprocketInteropFix patch.
4. Check for conflicting third-party mods.
5. Verify your Sprocket installation through Steam if necessary.

**[Download SprocketInteropFix.dll](https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/download/Bug-Fix/SprocketInteropFix.dll)**

Installation directory:

```text
Sprocket/BepInEx/patchers/
```

</details>

<details>
<summary><b>Mods are missing or do not load</b></summary>

- Make sure BepInEx is installed correctly.
- Verify that you are using BepInEx Unity IL2CPP x64.
- Launch Sprocket at least once after installing BepInEx.
- Verify that the mod DLLs are inside `BepInEx/plugins/`.
- Check that you have extracted all required asset folders.
- Make sure the required components are enabled in Mod Manager.
- Check `LogOutput.log` for errors.

</details>

<details>
<summary><b>Missing sounds or visual effects</b></summary>

- Make sure you have installed Full Edition or the corresponding standalone package.
- Verify that the Sound Overhaul and Combat Effects asset folders are present.
- Check that all sound files and asset bundles were extracted correctly.
- Make sure the corresponding mods are enabled.
- Remove any outdated versions of the affected components.

Lite Edition does not include Sound Overhaul or Combat Effects by default.

</details>

<details>
<summary><b>Low FPS or performance issues</b></summary>

- Try disabling tire physics.
- Reduce the number of wheeled vehicles.
- Test the game using Lite Edition.
- Temporarily disable other third-party mods.
- Check whether the issue occurs on multiple maps and scenarios.

When reporting performance issues, include your hardware specifications and approximate FPS.

</details>

<details>
<summary><b>Problems after updating</b></summary>

Completely remove the previous Modern Day Mod DLLs and associated asset folders before reinstalling the latest version.

Old files may cause unexpected behavior, compatibility issues, and crashes.

Make sure you have downloaded the correct release and that your current Sprocket version is supported.

</details>

<details>
<summary><b>Where can I find LogOutput.log?</b></summary>

Open your Sprocket installation directory through Steam and navigate to:

```text
Sprocket/BepInEx/LogOutput.log
```

Reproduce the issue, close the game, and attach the resulting log file to your bug report.

</details>

---

## Bug Reports & Support

Found a bug, experienced a crash, or encountered unexpected behavior?

**[Report an issue on GitHub](https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/issues)**

You can also contact **@simen72** when reporting an issue.

> [!CAUTION]
> **Always include your `LogOutput.log` file when reporting problems.**
>
> Log file location:
>
> ```text
> Sprocket/BepInEx/LogOutput.log
> ```
>
> Please attach the log from the session in which the issue occurred.

### What Should a Bug Report Include?

- A clear description of the problem.
- What you were doing when the issue occurred.
- Steps to reproduce the problem.
- Whether the issue happens consistently.
- Your Sprocket version.
- Your current game branch.
- Your Modern Day Mod version.
- Your installed edition or standalone packages.
- Any additional third-party mods.
- Your `LogOutput.log` file.
- Screenshots or video recordings, if possible.

### Bug Report Template

```text
Sprocket Version:
Game Branch:
Modern Day Mod Version:
Installed Edition:
Additional Mods:

Issue Description:

Steps to Reproduce:
1.
2.
3.

Expected Behavior:

Actual Behavior:

Does the issue occur consistently?

Additional Information:

Screenshots / Video:

LogOutput.log:
```

The more information you provide, the easier it is for us to reproduce, investigate, and resolve the issue.

---

## Development Status

**Modern Day Mod development is currently in a maintenance phase.**

Update 1.2.1 fixes turret rotation on the vehicle panel.

Development of major new features remains temporarily on hold while we address existing technical difficulties and improve the stability of current systems.

The project has not been abandoned.

We still intend to continue developing Modern Day Mod, improving existing features, and introducing additional functionality in future updates.

### Future Plans

Potential future updates may include:

- New weapons and ammunition.
- Additional vehicle systems.
- Improvements to existing gameplay mechanics.
- Expanded modern combat systems.
- Additional visual effects and sounds.
- Improvements to wheeled vehicle physics.
- Performance optimizations.
- Reworked existing features.
- Additional customization options.
- Further quality-of-life improvements.

These plans are subject to change depending on development progress, technical limitations, and future Sprocket updates.

Thank you for your patience, feedback, bug reports, and continued support.

**Modern Day Mod Development Team**

---

<p align="center">
  <img width="520" alt="Modern Day Mod" src="https://github.com/user-attachments/assets/38312c41-0d80-407f-acee-629da19647ce" />
</p>

<p align="center">
  <b>Modern Day Mod</b><br>
  Expanding Sprocket into modern armored warfare.
</p>

<p align="center">
  <a href="https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/tag/v1.2.1">Latest Release</a>
  &nbsp; | &nbsp;
  <a href="https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/releases/tag/Bug-Fix">v1.2</a>
  &nbsp; | &nbsp;
  <a href="https://github.com/TMNDasik/Modern_Day_Mod_Sprocket/issues">Bug Reports</a>
  &nbsp; | &nbsp;
  <a href="#modern-day-mod">Back to Top</a>
</p>
