# Kinesis Advantage360 Configuration

This directory contains the optimized SmartSet configuration for the wired Kinesis Advantage360 USB-C, tailored specifically for Neovim and Hyprland workflows.

## Layout Overview

![Advantage360 Configuration Map](./advantage360_config_map.png)

### Core Philosophy
- **QWERTY Base:** The alphanumeric keys remain standard QWERTY to eliminate cognitive context-switching when transitioning to unconfigured laptops or remote servers.
- **Thumb Cluster Modifiers:** Heavy modifiers have been entirely removed from the weaker pinky fingers.
  - **Left Thumb:** `SUPER` (for Hyprland window management) and `CTRL` (for Neovim chords).
  - **Right Thumb:** `SUPER` (for ambidextrous use) and `ALT`.
- **No Home Row Mods:** Tap-and-Hold functionality on alphanumeric keys is avoided to prevent misfires during rapid typing, mitigating a known limitation of the SmartSet engine's static timer.

### Layers

1. **Base Layer (`<base>`)**
   - Standard QWERTY alphanumeric layout.
   - Dedicated `BACKSPACE`, `SPACE`, and `ENTER` on the primary thumb keys.
   - Directional arrows relocated to a tighter, more intuitive physical cluster.

2. **Keypad Layer (`<keypad>`)**
   - *Toggled via the `kp` key.*
   - **Left Hand:** The `A`, `S`, `D`, `F` keys become Vim-style directional arrows (`Left`, `Down`, `Up`, `Right`). This provides intuitive navigation across GUI applications that lack native Vim support, without ever leaving the home row.
   - **Right Hand:** Includes a dense numeric cluster and optimized macros to output complex programming symbols (like `(`, `)`, `{`, `}`) without needing to hold the Shift key.

3. **Function Layer (`<function1>`)**
   - *Accessed momentarily by holding the `fn` key.*
   - **Media Controls:** Integrated directly onto the arrow cluster for fast volume and playback management.
   - **Hyprland Macros:** Features a maximum-speed macro mapped to `Hotkey 1` that instantly spawns your terminal emulator (executing a rapid `SUPER + Enter` sequence).

## Installation Instructions

1. Mount the keyboard's internal `v-Drive` by pressing `SmartSet + Hotkey 3`. The drive will mount to your operating system.
2. Ensure you are operating on a programmable profile (e.g., press `SmartSet + 1` for Profile 1).
3. Always backup your factory default `layouts/layout1.txt`.
4. Copy the `layout1.txt` provided in this directory directly to the `layouts/` folder on your keyboard's mounted drive, replacing the existing file.
5. **Critically Important:** Safely unmount/eject the drive from your OS file manager or terminal.
6. Close the hardware connection by pressing `SmartSet + Hotkey 3` again.
