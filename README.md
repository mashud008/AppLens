# AppLens
Visual GUI program inspector, drag-and-drop installer, and deep uninstaller for Ubuntu (APT, Snap, Flatpak &amp; AppImage).

## Key Features

- **Unified Software View:** Scans and lists installed applications from **APT (.deb)**, **Snap**, **Flatpak**, **AppImage**, and **Manual** tools in one place.
- **Visual Logo Grid & Inspector:** Browse apps by icon (with optional app name labels), resize icons smoothly (`36px`–`96px`), and view package ID, version, disk size, and file location in the side inspector.
- **Fast Local Caching:** Saves scanned metadata locally (`~/.cache/ubuntu_program_inspector/apps_cache.json`) for instant startup without re-scanning every time.
- **Smart Filtering & Sorting:** Search by name or package ID, filter by repository source, toggle system packages, and sort alphabetically or by disk size.
- **Multi-Select Uninstall & Deep Cleanup:** Select one or multiple apps to uninstall at once, with an interactive cleanup popup to remove leftover `~/.config`, `~/.cache`, and `~/.local/share` folders alongside `apt-get purge` and `autoclean -y`.
- **Drag-and-Drop Installer:** Drag `.deb`, `.AppImage`, or `.rpm` (via `alien`) files directly onto the app grid to install and register them automatically.

## Requirements

- **OS:** Ubuntu / Debian-based Linux distributions
- **Python:** Python 3.10+
- **Dependencies:** `PyQt6`, `policykit-1` (`pkexec`), and optionally `alien` (for `.rpm` conversion)
