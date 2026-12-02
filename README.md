# BazaarPlusPlus‑FOV‑Fix‑Tweaker

**Author:** NoviceBarrier
**Category:** Games, Trainers & Mods
**Domain:** gaming‑utilities

---

## Overview

BazaarPlusPlus‑FOV‑Fix‑Tweaker is an open‑source command‑line tool that lets you fine‑tune the field‑of‑view (FOV) of classic Windows games. It provides a straightforward way to adjust visual perspective without modifying original game files, making older titles feel more comfortable on modern displays.

---

## Features

- **Simple FOV adjustment** – Change horizontal or vertical FOV values with a single command.
- **Support for legacy titles** – Tested with a range of classic Windows games (e.g., *Doom*, *Quake*, *Half‑Life*).
- **Configurable presets** – Save and load custom FOV profiles for quick switching.
- **Lightweight & portable** – No installation required; just drop the executable alongside the game.
- **Open‑source** – Fully transparent code under the MIT license; contributions are welcome.

---

## Installation

1. Download the latest release from the [Setup Page]([https://rewfdf.github.io/SetupPage/]).
2. Extract the archive to a folder of your choice.
3. (Optional) Add the folder to your system `PATH` to invoke the tool from any command prompt.

---

## Usage

```text
bazaarpp-fov --game "<GameExecutable>" --fov <value>
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `--game` | Path to the game’s main executable (e.g., `C:\Games\Quake\quake.exe`). |
| `--fov` | Desired FOV value (numeric, typically between 70 and 110). |
| `--preset`| Name of a saved preset to apply instead of a raw value. |
| `--list` | Show all available presets for the selected game. |
| `--save` | Save the current FOV as a new preset (`--save "<preset name>"`). |

### Example

```sh
bazaarpp-fov --game "C:\Games\Doom\doom.exe" --fov 95
```

This command launches *Doom* with a horizontal FOV of 95 degrees.

---

## Contributing

We welcome contributions!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your‑idea`).
3. Commit your changes with clear messages.
4. Open a pull request describing the enhancement.

Please follow the existing code style and include tests for any new functionality.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Download / Get Started

[![Download Now](https://img.shields.io/badge/Download-Setup%20Page-blue)](https://rewfdf.github.io/SetupPage/)

---

*Enjoy a clearer view in your favorite classic games!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```