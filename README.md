# Obsidian Mecha Chameleon

A modified, unofficial [Meccha Camouflage](https://github.com/acentrist/MecchaCamouflage) build for MECCHA CHAMELEON, with Obsidian styling, character skins and a portable Windows x64 package.

## Download

Get **Obsidian.MechaChameleon.exe** from the [latest release](https://github.com/ObsidianDeveloper/Obsidian-Mecha-Chameleon/releases/latest).

- One EXE includes .NET, WebView2, the native bridge, mesh profiles and skins. It extracts its bundled components on first launch.
- Activate your own valid license through the separate activation application first. This app checks the saved license and has no license-entry screen.
- Start MECCHA CHAMELEON, then open the EXE.

Version **1.0.0** includes the Obsidian menu and taskbar icon, responsive window dragging, updated painter bridge handling, and six character presets: Santa, Muscle Man, Dancer, Astronaut, Robot and Lego Man.

## Updates

Each release has a semantic version tag (`v1.0.0`, `v1.0.1`, etc.) and signed `release.json` with the version, sequence, executable hash/size and download URL. The stable feed is:

```text
https://github.com/ObsidianDeveloper/Obsidian-Mecha-Chameleon/releases/latest/download/release.json
```

See [launcher integration](UPDATE-INTEGRATION.md). The existing production launcher requires a separate product entry, support for this package's size and a compatible activation/start path before it can install this game automatically.

## Source and credits

The matching **Obsidian.MechaChameleon.source.zip** release asset contains the modified source, assets and build scripts. GitHub's automatically generated source archives contain only this distribution repository's documentation.

Meccha Camouflage is copyright 2026 Acentrist and licensed under [GPL-3.0-or-later](LICENSE.txt). This is an unofficial modified build. Original notices are preserved; third-party notices are included with each release.
