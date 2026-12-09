# BattleShapersProfile-Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-b45309?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-2563eb?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-9333ea?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0369a1?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0d9488?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

**BattleShapersProfile-Manager** is a cross‑platform tool designed to streamline the management of BattleShapers game profiles. Whether you are a casual player looking to keep your settings organized or a power user wanting to automate configuration changes, this repository contains everything you need to install, configure, and extend the profile manager. The project is written in Python 3.9+ and uses a modular architecture that separates the core logic from the user interface, allowing developers to plug in new UI frameworks or command‑line options with minimal effort.

---

## Overview

BattleShapers is a popular multiplayer shooter that relies heavily on user‑generated configuration files for graphics, controls, and custom maps. Over time, these files can become fragmented, duplicated, or corrupted, especially when multiple game updates or mods are installed. **BattleShapersProfile-Manager** provides a single, intuitive interface for:

- Importing, exporting, and backing up profile files
- Detecting and resolving conflicts between profiles
- Synchronizing settings across multiple devices
- Applying preset configurations for performance or aesthetics
- Monitoring file changes and automatically reloading the game

The tool is designed to be lightweight, requiring only a handful of dependencies, and it includes a comprehensive set of unit tests to guarantee reliability. Because the source code is fully open source, you can audit, modify, or redistribute the project under the terms of the MIT license.

---

## Key Features

- **Cross‑Platform Compatibility**
 Works on Windows, macOS, and Linux with the same command‑line interface and GUI.

- **Profile Import/Export**
 Supports importing profiles from ZIP archives, exporting current settings to JSON, and generating backups with timestamps.

- **Conflict Detection**
 Scans the profile directory for duplicate keys or incompatible values and highlights them for user review.

- **Preset Management**
 Includes a library of pre‑configured presets (e.g., “High‑Performance”, “Ultra‑Graphics”) that can be applied with a single command.

- **Real‑Time Monitoring**
 Uses the `watchdog` library to watch the configuration folder and automatically reload settings when changes occur.

- **Synchronization**
 Integrates with cloud storage services (Dropbox, Google Drive, OneDrive) to keep profiles in sync across multiple machines.

- **CLI & GUI**
 Offers a robust command‑line interface for scripting and a Tkinter‑based GUI for interactive use.

- **Extensible Architecture**
 The core logic is exposed as a Python package (`bspm.core`) that developers can import and extend in their own projects.

- **Automated Testing**
 A full suite of unit tests and integration tests run on every commit via GitHub Actions.

---

## Configuration

The profile manager is highly configurable through a single YAML file located at:

```
~/.bspm/config.yaml
```

If the file does not exist, the application will generate a default template. Below is a detailed description of each configuration option:

| Section | Option | Description | Default |
|---------|--------|-------------|---------|
| `paths` | `profile_dir` | Directory where BattleShapers stores its configuration files. | `C:\BattleShapers\Profiles` on Windows, `~/BattleShapers/Profiles` on other OSes |
| | `backup_dir` | Destination for automatic backups. | `~/.bspm/backups` |
| | `cloud_sync` | Enable or disable cloud synchronization. | `false` |
| | `cloud_provider` | Cloud service to use (`dropbox`, `gdrive`, `onedrive`). | `dropbox` |
| | `cloud_token_path` | Path to OAuth token file for cloud provider. | `~/.bspm/cloud_token.json` |
| `presets` | `default` | Name of the preset to load on startup. | `default` |
| | `list` | List of available preset names. | `["default", "high_performance", "ultra_graphics"]` |
| `logging` | `level` | Log verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`). | `INFO` |
| | `file` | Path to log file. | `~/.bspm/bspm.log` |
| `watchdog` | `enabled` | Whether real‑time monitoring is active. | `true` |
| | `interval` | Polling interval in seconds (only for polling mode). | `5` |

### Customizing the Config File

1. Open the file in a text editor of your choice.
2. Modify any of the paths or options as needed.
3. Save the file and restart the application to apply changes.

> **Tip:** Use environment variables to override specific settings at runtime. For example, `BSPM_PROFILE_DIR` will replace the `profile_dir` entry.

---

## Usage

The BattleShapersProfile-Manager can be used in two primary modes: **Command‑Line Interface (CLI)** and **Graphical User Interface (GUI)**. Both modes share the same underlying logic, so you can switch between them without any loss of functionality.

### 1. Installing the Tool

```bash
# Clone the repository
git clone https://github.com/yourusername/BattleShapersProfile-Manager.git
cd BattleShapersProfile-Manager

# Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate # On Windows use .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

> The package is also available on PyPI under the name `bspm`. If you prefer to install via pip, run `pip install bspm`.

### 2. Running the CLI

```bash
# View the help menu
bspm --help

# Import a profile from a ZIP file
bspm import /path/to/profile.zip

# Export the current configuration to JSON
bspm export --output /path/to/profile.json

# Apply a preset
bspm preset apply high_performance

# Backup all profiles
bspm backup

# Start real‑time monitoring
bspm watch
```

### 3. Running the GUI

```bash
# Launch the GUI
bspm gui
```

The GUI provides the following panels:

- **Profile List** – Shows all available profiles with status indicators.
- **Conflict Resolver** – Highlights conflicts and offers quick‑fix options.
- **Preset Selector** – Allows you to apply or create custom presets.
- **Backup Manager** – Lets you view, restore, or delete backups.
- **Sync Status** – Displays the current cloud sync state and any pending uploads/downloads.

### 4. Automating Tasks

You can create simple scripts that call the CLI commands. For example, a nightly backup can be scheduled using cron (Linux/macOS) or Task Scheduler (Windows):

```bash
0 3 * * * /path/to/.venv/bin/bspm backup >> /var/log/bspm_backup.log 2>&1
```

---

## Troubleshooting

Below are common issues and their recommended solutions.

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| **Profile import fails with “File not found”** | Wrong path or missing ZIP file | Double‑check the file path and ensure it ends with `.zip`. |
| **Presets do not apply** | Preset file corrupted or missing keys | Re‑download the preset or edit the JSON manually to match the schema. |
| **Cloud sync stops working** | OAuth token expired or revoked | Re‑run `bspm sync init` to generate a new token. |
| **GUI crashes on launch** | Missing Tkinter or incompatible Python version | Ensure Python 3.9+ is installed and that Tkinter is available (`sudo apt-get install python3-tk` on Debian). |
| **Real‑time monitoring not detecting changes** | Watchdog not installed or permission denied | Install watchdog via `pip install watchdog` and verify the program has write access to the profile directory. |
| **Backup folder full** | Old backups not cleaned up | Run `bspm backup --clean` to remove backups older than 30 days. |
| **CLI prints “Permission denied”** | Running as non‑admin on Windows or insufficient Linux permissions | Run the terminal as administrator or change ownership of the profile directory. |

If none of the above solutions resolve your issue, please open an issue on GitHub and include the following information:

- OS and version
- Python version (`python --version`)
- Exact command run
- Full traceback (if any)
- Relevant sections of the configuration file

---
