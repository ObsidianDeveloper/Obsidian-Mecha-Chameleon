# Obsidian Mecha Chameleon

A modified, unofficial [Meccha Camouflage](https://github.com/acentrist/MecchaCamouflage) build for MECCHA CHAMELEON, with Obsidian styling, character skins and a portable Windows x64 package.

## Download

Open [Obsidian Launcher](https://github.com/ObsidianDeveloper/Obsidian-OW/releases/latest/download/Obsidian.Launcher.exe), which updates to launcher 2.1.3 or later, then select **Mecha Chameleon**. The launcher installs and updates the [latest app release](https://github.com/ObsidianDeveloper/Obsidian-Mecha-Chameleon/releases/latest).

- One EXE includes .NET, WebView2, the native bridge, mesh profiles and skins. It extracts its bundled components on first launch.
- Enter your valid license in the launcher and select Activate, then Launch. The app validates the received key before opening and continues checking it while you play. It has no license-entry screen.
- Start MECCHA CHAMELEON and launch the painter from Obsidian Launcher. Opening the app EXE directly is blocked.

Version **1.0.1** adds a verified, one-use launcher handoff. It retains the Obsidian menu and taskbar icon, responsive window dragging, updated painter bridge handling, and six character presets: Santa, Muscle Man, Dancer, Astronaut, Robot and Lego Man.

## Updates

Each release has a semantic version tag (`v1.0.0`, `v1.0.1`, etc.) and signed `release.json` with the version, sequence, executable hash/size and download URL. The stable feed is:

```text
https://github.com/ObsidianDeveloper/Obsidian-Mecha-Chameleon/releases/latest/download/release.json
```

See [launcher integration](UPDATE-INTEGRATION.md). Launcher 2.1.3 includes a separate Mecha Chameleon entry, game artwork, wallpaper, a package size limit of 1 GiB, and isolated licensing and installation state.

## Source and credits

The matching **Obsidian.MechaChameleon.source.zip** release asset contains the modified source, assets and build scripts. GitHub's automatically generated source archives contain only this distribution repository's documentation.

Meccha Camouflage is copyright 2026 Acentrist and licensed under [GPL-3.0-or-later](LICENSE.txt). This is an unofficial modified build. Original notices are preserved; third-party notices are included with each release.
