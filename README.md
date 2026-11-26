# Toggle Both Sidebars

Toggles the left and right Obsidian sidebars together with one hotkey or a double-click in the note text area.

## Features

- Command **Toggle both sidebars** with default hotkey `Mod + Alt + T` (Cmd on macOS, Ctrl elsewhere).
- Each sidebar flips independently: open becomes closed and closed becomes open.
- Uses Obsidian's built-in sidebar commands, so animations, auto-hide behavior, and mobile drawers behave normally.
- Optional double-click on the Markdown content area (Live Preview or Reading View) toggles both sidebars.
- Setting to disable the double-click gesture while keeping the command/hotkey.

## Usage / Requirements

Run **Toggle both sidebars** from the Command Palette, press the configured hotkey, or double-click in the note text area. Rebind the hotkey under **Settings → Hotkeys**. Configure the double-click gesture under **Settings → Toggle Both Sidebars**. No desktop-only requirement.

## Installation

### Install with BRAT (recommended)

1. Install and enable **BRAT** (`Obsidian42 - BRAT`) from **Settings → Community plugins → Browse**.
2. Open the Command Palette (`Cmd/Ctrl + P`) and run **BRAT: Add a beta plugin for testing**.
3. Paste `https://github.com/ms3056/toggle-both-sidebars`.
4. Leave the version on **Latest version** and click **Add Plugin**.
5. Go to **Settings → Community plugins**, refresh if needed, and enable **Toggle Both Sidebars**.

### Manual installation

Download `main.js`, `manifest.json`, and `styles.css` (if present) from the [latest GitHub release](https://github.com/ms3056/toggle-both-sidebars/releases), copy them into `<Vault>/.obsidian/plugins/toggle-both-sidebars/`, then enable **Toggle Both Sidebars** in **Settings → Community plugins**.

## License

This plugin is licensed under the [MIT License](./LICENSE).
