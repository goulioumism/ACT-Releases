# AssettoTools

Desktop tool for Assetto Corsa by Mr. G. It installs car mods (launch control, DCT gearbox, nitrous, rev limiter, turbo controller, air ride, wastegate and supercharger sound, pops and flames) and edits car physics (suspension presets, drivetrain, gearing, steering, tyres). Every file it changes is backed up and can be restored.

This repository only hosts the released program. Download the latest version from **[Releases](../../releases/latest)**.

## Requirements

- Windows with .NET Framework 4 (included with Windows 10 and 11)
- Assetto Corsa with a recent Custom Shaders Patch (CSP) and Content Manager
- Unpacked car data (Content Manager > select the car > Unpack data)

## Install

1. Download `AssettoTools-<version>.zip` from the latest release and extract it into its own folder.
2. Close Assetto Corsa and run `AssettoTools.exe`.
3. In the sidebar, open **Licence key**, paste the key you received after purchase and click **Activate**.

Without a key AssettoTools is read-only: you can browse cars and physics, remove mods and restore backups, but not install or change anything.

## Updates

AssettoTools checks this repository when it starts and asks before installing a newer version. Your backups and settings are kept.

Each release has a `.sha256` file; the updater refuses a download that does not match it.
