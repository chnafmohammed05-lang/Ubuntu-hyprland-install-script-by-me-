# Ubuntu Hyprland Install Script

This repository contains an install script to set up Hyprland and related packages on Ubuntu-based systems. The script is a work-in-progress and was created as part of the "Hyprbuntu" OS/dev effort.

> WARNING: This script runs system-level commands and may modify your system (install/remove packages, change configuration). Review the script before running and use it at your own risk. Prefer testing in a VM or container.

## Contents
- install.sh — The main installation script (replace name if different)

## Requirements
- Ubuntu-based distribution (Ubuntu, Pop!_OS, Debian derivatives — compatibility not guaranteed)
- Debian package manager (apt)
- An account with sudo privileges
- Internet connection
- cpu power (because there is compiling)
## Quick start
1. Clone this repository:
   git clone https://github.com/chnafmohammed05-lang/Ubuntu-hyprland-install-script-by-me-.git
   cd Ubuntu-hyprland-install-script-by-me-

2. Inspect the script before running:
   less install.sh

3. Make the script executable and run it (example):
   chmod +x install.sh
   sudo ./install.sh

4. Follow any on-screen prompts. Reboot or log out as instructed to start Hyprland.

## What this script does (typical steps)
- Adds any required PPAs or package repositories
- Installs Hyprland and dependencies
- Installs a Wayland compositor toolchain and a terminal emulator
- Optionally installs a minimal desktop environment or essential apps
- Configures basic Hyprland config files (user may need to customize)
- and places it as a separate desktop session 
Adjust these steps to match the actual script behaviour.

## Customization
- Review variables at the top of the script to change package lists, usernames, or paths.
- Backup any existing configuration files before running.

## Troubleshooting
- If package installation fails, run `sudo apt update` and retry.
- Check logs at `/var/log/apt/` or review the script output for errors.
- Use a VM snapshot to revert the system if something breaks.

## Contributing
- Please open an issue or submit a pull request with improvements, fixes, or documentation.
- Include the Ubuntu version you tested on and any steps to reproduce issues.

## License
If you want to open-source this script, consider adding an MIT license. If you want me to add a LICENSE file with MIT text, tell me and I’ll commit it.

## Notes
- If the script filename is different than `install.sh`, tell me the correct filename and I will update the README accordingly.
- I can also add an example config, an uninstall script, or a small VM-tested checklist if you want.

Maintainer: chnafmohammed05-lang
Description: this is a install script that you can try Before i finish My Hyprbuntu os dev
Languages: Shell (95.9%), Scheme (4.1%)

preview:
<img width="957" height="572" alt="2026-06-03-164022_hyprshot" src="https://github.com/user-attachments/assets/3d35bd5c-d337-4429-b42f-b32b42a14d20" />

<img width="1920" height="1080" alt="2026-06-29-004239_hyprshot" src="https://github.com/user-attachments/assets/ad723d10-0323-4876-aef3-7ed86c8f4e06" />

<img width="1920" height="1069" alt="2026-06-28-140425_hyprshot" src="https://github.com/user-attachments/assets/6aad8f81-5e8c-44a1-b02f-3a109c585bcd" />

<img width="1920" height="1080" alt="2026-06-03-121855_hyprshot" src="https://github.com/user-attachments/assets/f9cba556-62ee-42ea-b628-459a85e84bb5" />

<img width="1920" height="1075" alt="2026-06-03-121652_hyprshot" src="https://github.com/user-attachments/assets/96b26681-d14b-4d1a-b05e-60bdb9f82e7f" />

<img width="1609" height="845" alt="image" src="https://github.com/user-attachments/assets/ad15f9e6-8ef0-4eaa-9f63-5e7ecc46633f" />








