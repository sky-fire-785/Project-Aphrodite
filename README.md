# About Project-Aphrodite
This is a project for my Arch Linux KDE Plasma 6 ricing setup, distributed via shell scripts and theme archives.

# Installing the configs
Run the interactive installer (`tools/installv2.sh`), which lets you **Install**, **Update/Fix**, or **Remove** Project-Aphrodite with a single `sudo` prompt.

Via `curl` (recommended):
```bash
bash -c "$(curl -fsSL "https://raw.githubusercontent.com/sky-fire-785/Project-Aphrodite/refs/heads/Main-PC/tools/installv2.sh")"
```

Via `wget`:
```bash
bash -c "$(wget -qO- "https://raw.githubusercontent.com/sky-fire-785/Project-Aphrodite/refs/heads/Main-PC/tools/installv2.sh")"
```

Via `fetch`:
```bash
bash -c "$(fetch -o - "https://raw.githubusercontent.com/sky-fire-785/Project-Aphrodite/refs/heads/Main-PC/tools/installv2.sh")"
```

> **Note:** The legacy root `install.sh` script is discontinued in favor of `tools/installv2.sh`.

For full architecture notes, theme layouts, Rofi mouse controls, Wayland blur tips, troubleshooting, and the changelog, see [`docs/DOCUMENTATION.md`](docs/DOCUMENTATION.md).
