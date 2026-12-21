MTX Mototrax PRO

A community mod for MTX Mototrax with restored content, new riders and bikes, and an updated launcher that downloads game data updates.

## Download and install

1. Open the [MTXPRO release](https://github.com/Boj34/MTX-Mototrax-PRO-Launcher/releases/tag/MTXPRO).
2. Download **MTX-Launcher.zip** from the release assets.
3. Extract its contents into your MTX Mototrax PRO game folder, beside `MTX.exe` and the `data` folder.
4. Open **MTXPRO Update Launcher.cmd**.
5. Select **Check updates** to see the latest data version. Select **Play Game** to install an available update and launch the game.

The launcher ZIP contains the launcher files. The full game data package is hosted separately as **data.zip**. Allow enough free disk space for the download, staging and backups.

## What’s in MTXPRO

- Restored cut riders Mike LaRocco, James Stewart and Ghost Rider.
- Added riders including Brian Deegan and Ricky Carmichael.
- Overhauled bike textures and added bikes, gear, helmets and goggles.
- Added a 500cc career series and 500cc bikes, with riding physics tweaks.
- Restored Ghost Town objectives, Baltimore Supercross and a cut outdoor track found in the Tony Hawk game files.
- Added free roam on any map and a dedicated free roam intro.
- Restored paddock animations, added animated and cinematic cameras, and reworked the game intro.
- Added outfit swaps for restored THUG demo skins.

## Launcher features

- Retro MTX laptop interface with installed and latest data versions.
- Download progress, speed and estimated time remaining.
- Incremental packages when the release provides a patch for your version.
- SHA-256 verification and download resume when the manifest and server support them.
- Repair, release notes, activity log and update history.
- Staged installation and rollback records for interrupted updates.

## Troubleshooting

**The launcher says an update is available again**  
Make sure you are opening the launcher beside `MTX.exe`. The installed version is recorded in `version.json` in that folder. The launcher ZIP does not include this file, so extracting it again should preserve your version record.

**What is .mtx-update?**  
This folder holds downloaded packages, staged files and recovery records. Leave it in place while an update is running or recovery is pending.

**An update fails**  
Check `launcher.log` beside the launcher. Close the launcher before reopening it to retry. Keep a copy of the log if you report a problem.

**Will Repair change my mods?**  
Repair can replace modified files inside `data` with files from the full package. Back up any custom edits first. The updater targets `data`; the separate `Save` folder is outside its update scope.

## Publishing updates

The release contains `latest.json` and `data.zip`. The launcher reads the manifest URL from `launcher-config.json`. Release notes shown in the launcher come from the manifest’s `notes` field.

Use `Publish-MTXUpdate.ps1` from the launcher ZIP to generate a full package and manifest. Supply `-PreviousDataDirectory` and `-PreviousVersion` to generate a patch for a specific previous version. Upload the generated patch ZIP alongside the full package and manifest. Patches include new and changed files; obsolete files are left in place.

Example from PowerShell, with paths adjusted to your machine

```powershell
.\Publish-MTXUpdate.ps1 `
  -DataDirectory "C:\Game\data" `
  -Version "1.0.2" `
  -ReleaseBaseUrl "https://github.com/Boj34/MTX-Mototrax-PRO-Launcher/releases/download/MTXPRO" `
  -OutputDirectory "C:\MTX-Publish\1.0.2" `
  -Notes "Describe the changes in this update."
```

Use a fresh output folder for each version. Upload the generated files to the configured release, keeping the manifest and package URLs consistent.

## Credits and feedback

Special thanks to EzAlmnat, Shaalek and Abraao Borges for their contributions to MTXPRO plus many others in the MTX Modding discord server.

Thanks for playing MTXPRO. Please include your launcher version, installed data version and relevant log lines when reporting an issue.
