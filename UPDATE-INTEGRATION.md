# Obsidian Mecha Chameleon releases

This is a modified, unofficial build of [Meccha Camouflage](https://github.com/acentrist/MecchaCamouflage), copyright 2026 Acentrist. The original GPL-3.0-or-later license and notices are retained.

## Version and artifacts

`VERSION` contains the semantic version. GitHub releases use the corresponding `v` tag, starting with `v1.0.0`, in `ObsidianDeveloper/Obsidian-Mecha-Chameleon`.

- `Obsidian.MechaChameleon.exe`: portable Windows x64 app, including .NET, WebView2, the native bridge, profiles and skins.
- `Obsidian.MechaChameleon.source.zip`: corresponding modified source, assets, build scripts and MinHook source.
- `release.json`: Ed25519-signed update metadata using the existing Obsidian release signing key.
- `SHA256SUMS.txt`: download checksums.
- `Third-party-notices.zip`: component licenses and notices.

Starting with 1.0.1, the application opens only through Obsidian Launcher 2.1.3 or later. Enter and activate the license in that launcher, then select Launch. The app receives a one-use, DPAPI-protected handoff, verifies its actual parent's signed executable, and validates the key with the existing Chamo licensing service before opening. There is no license-entry field in the app. Periodic license checks remain enabled. License files, private signing keys, caches and personal settings are never release assets.

## Build

Install .NET SDK 10 and Visual Studio C++ build tools, then run from the extracted source directory:

```powershell
$version = (Get-Content VERSION -Raw).Trim()
.\scripts\build.ps1 -Version $version -WebView2Mode Bundled -SkipObfuscation -OutDir .build\release-stage
```

Version 1.0.0 uses the unobfuscated single-file publish path. `-SkipObfuscation` avoids the optional Obfuscar assembly-rewrite failure; licensing remains enabled. The fixed WebView2 runtime is downloaded from Microsoft's pinned URL and hash in `resources/webview2-fixed-runtime.json`.

After a successful build, `scripts/prepare-obsidian-release.ps1` creates the source archive and calls the production `ReleasePublisher` with its `publish-mecha-chameleon` mode. Pass the production signing project's root locally. The private DPAPI key stays in that project and is never copied into this repository or the release.

For every update, increase `VERSION` and the signed `sequence`, use a new output directory and GitHub tag, and upload all assets before publishing the release. Do not replace an executable under an existing sequence.

## Launcher integration

Stable manifest URL:

```text
https://github.com/ObsidianDeveloper/Obsidian-Mecha-Chameleon/releases/latest/download/release.json
```

The envelope has `payload` (the exact signed UTF-8 JSON string) and a hexadecimal Ed25519 `signature`. Verify the signature with the existing Obsidian release public key before using any payload field. The payload includes `schema: 1`, `product: "Obsidian Mecha Chameleon"`, `architecture: "x64"`, `version`, monotonic `sequence`, Unix `expires`, `url`, `size`, `sha256`, and corresponding `sourceUrl`, `sourceSize`, `sourceSha256`.

A launcher integration must register this product separately, isolate its installation and license state, retain signature/expiry/hash/rollback checks, and explicitly permit the portable binary size (up to 1 GiB). The existing production launcher's 256 MiB default is retained for its other products.

From 1.0.1, signed metadata also requires `launcherProtocol: 1`, `launcherUiProtocol: 1` and `mechaLauncherProtocol: 1`. Launcher 2.1.3 registers `mecha-chameleon`, installs into `%LOCALAPPDATA%\Obsidian\MechaChameleon`, and supports a package up to 1 GiB. Other products retain their existing bounds and licensing. Do not register the older standalone 1.0.0 package for this handoff.

The launcher stores a remembered key only when requested. The app uses its received key in memory and never falls back to a stored key to bypass the launcher. The bundle-verification command remains available for release checks; it does not open the UI or authorize game actions.
