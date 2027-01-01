# Iron Tempest · v0.4.16 public beta

**EA has not endorsed and does not support this product.**

A free, unofficial 3D graphics mod for **Yuri’s Revenge 1.001 on Steam**. Rotate the camera, zoom from ground detail to a battlefield overview and watch the light change as the match unfolds. The original game still controls movement, combat, AI, pathfinding and the economy.

**[Download the Windows installer](https://github.com/nanot1m/yr-live3d-releases/releases/download/v0.4.16/Iron-Tempest-Setup.exe)** · [Release notes and checksum](https://github.com/nanot1m/yr-live3d-releases/releases/tag/v0.4.16) · [Yuri Prime · DX12 video](https://github.com/nanot1m/yr-live3d-releases/releases/download/v0.4.16/Iron-Tempest-Yuri-Prime.mp4)

**Updating from Iron Tempest or Live 3D?** Close the game and run the new installer over your existing mod folder to keep saves and settings.

**New in v0.4.16** · Seven reworked infantry units for Yuri. Zoom in to see Yuri Prime cast from his hover platform, the Clone levitate, and the Slave dig with a two-handed shovel grip. At close range, exposed faces have a rectangular mosaic.

| Tesla reactor | Winter patrol |
| --- | --- |
| ![A Soviet reactor lit by electrical arcs](images/dx12-reactor.webp) | ![Infantry and dogs crossing the snow](images/dx12-patrol.webp) |

## Linux with Proton 10

[Download the launcher](https://github.com/nanot1m/yr-live3d-releases/releases/download/v0.4.16/Iron-Tempest-Proton-10.tar.gz) · [Launcher SHA-256](https://github.com/nanot1m/yr-live3d-releases/releases/download/v0.4.16/Iron-Tempest-Proton-10.tar.gz.sha256) · [Linux installation and Steam shortcut guide](https://github.com/nanot1m/yr-live3d-releases/blob/main/linux.md)

The launcher can reuse an existing prefix. For a new installation, download the Windows installer too. A community tester confirmed v0.4.4 on stock Proton 10. The new build has not yet been verified on Linux. The launcher itself has only been tested with simulated Steam and Proton commands.

## Before installing on Windows

- Have **Windows x64**, a DirectX 12 graphics card with current drivers and about 10 GB of free space for the separate game copy, cache and updates.
- Install Command & Conquer Red Alert II with Yuri’s Revenge in Steam. Run Yuri’s Revenge once, then close it and leave Steam running.
- Use this build for **offline single-player**. Launch the original game through Steam for multiplayer.

The installer and mod run natively. No Python, Godot, compiler or separate model download is needed. This repository distributes binaries through GitHub Releases. GitHub’s automatic source archives contain only the public documentation and images.

## Install and play

1. Download `Iron-Tempest-Setup.exe` above. This early build is unsigned. To check the download, compare the output of `Get-FileHash .\Iron-Tempest-Setup.exe -Algorithm SHA256` in PowerShell with `SHA256SUMS.txt` from the same release.
2. Run the installer and check the detected Steam folder. Setup verifies the supported game executables and creates a separate copy in `%LOCALAPPDATA%\YR Live 3D`. The game files come from your own Steam library. Setup leaves that library unchanged.
3. Launch **Iron Tempest** from the desktop or open `Live3D.exe` in the installation folder. Choose **Single Player → Skirmish** or start a campaign. Only the opening of each campaign has been tested. The original main menu and sidebar remain in use. The 3D view starts when a map loads.

If Steam detection fails, select the folder containing `gamemd.exe`. The older `/steam` flag is still accepted as an alias for `/game`. You can also specify both paths in PowerShell.

```powershell
.\Iron-Tempest-Setup.exe /game "D:\SteamLibrary\steamapps\common\Command & Conquer Red Alert II" /dir "D:\Games\YR Live 3D"
```

Choose an empty destination outside Steam. For unattended installs, `/quiet` skips confirmation and launch prompts and `/nolink` skips the desktop shortcut.

## Check a different edition

**Steam Yuri’s Revenge 1.001 is the only verified playable profile in v0.4.16.** Setup searches Steam libraries and common EA app, Origin and Westwood locations. It also checks for CnCNet files in the selected folder. These clues help identify an installation. A folder name or a matching version number alone cannot enable play.

1. Open Setup. If needed, use **Choose a different game folder** and select the directory containing `gamemd.exe`.
2. Expand **Review diagnostics** to see the result and any missing files. Choose **Compatibility report** to save a text file without installing or launching the game. Unverified builds only have diagnostic and folder selection options.
3. Find the file in `%LOCALAPPDATA%\YR Live 3D Reports`. To help verify another edition, review the file and optionally [submit a compatibility report](https://github.com/nanot1m/yr-live3d-releases/issues/new?template=compatibility.md) with the edition name.

Reports contain the result, build hints, known executable names, versions, sizes and SHA-256 hashes when available, and required file checks. They exclude installation paths, account names, settings and saves. Nothing is uploaded automatically. GitHub issues are public.

To check a folder from PowerShell, use the following command. Omit `/report` for the default location or choose a **new** .txt file outside the game folder.

```powershell
.\Iron-Tempest-Setup.exe /quiet /diagnose /game "D:\Games\RA2" /report "$env:TEMP\yr-compatibility.txt"
```

Setup exits with code `0` for a supported build, `3` for diagnostic only, `2` for an error and `1` for cancellation. To check the mod’s installed copy, run `.\Live3D.exe --diagnose` in the Iron Tempest installation folder.

## Camera and display

| Action | Control |
| --- | --- |
| Zoom | Mouse wheel, up to 12× |
| Pan | Right mouse drag |
| Rotate and tilt | Middle mouse drag · horizontal for rotation, vertical for tilt (15–85°) |
| Reset | Home |
| Fold or expand campaign objectives | Ctrl+O |
| Switch objective language | Ctrl+Shift+O |

Use **Options → Display** for output resolution, window mode, anti-aliasing, weather and time of day. Leave the game’s internal profile at 1920 × 1080, including on 4K monitors. The Low preset disables weather and MSAA. Medium enables automatic weather. High adds 2× MSAA and Ultra uses 4×. Select **Apply → Keep** within 15 seconds. The extra HUD labels default to English. For Russian, set `$env:YR_LANGUAGE='ru'` before launching from PowerShell.

## Updates and removal

Close the game. Download the installer for the desired version and run it again with the same destination. It preserves saved games and display settings. `Live3D.exe --updates` opens the latest release page in your browser. You can also subscribe to releases under **Watch → Custom → Releases**.

To uninstall, first back up the `.SAV` files you want from the mod’s `Game` subfolder. Remove the separate Iron Tempest installation folder and its desktop shortcut. Your Steam installation remains available.

## Troubleshooting

- **Test startup without opening the game** — Run `.\Live3D.exe --check` from the installation folder with the game closed. Look for `PASS` in `startup-check.log`. This checks the native reader, model index and renderer interface.

- **Check installed files** — Open the same version of Setup and select **Verify installed files**. For unattended checks use `/quiet /verify /dir "D:\Games\Live3D"` with your actual folder. Exit code 4 means files are missing, different or unreadable. Use **Install or update Iron Tempest** to repair them. Code 2 means the check could not complete.
- **Startup errors** — Check for a local `Live3D-fault-*.txt` file in the mod folder. It records the error code, stage and last tick when available. No reports are sent automatically. If Windows short paths are unavailable, try a short destination with only English letters such as `D:\Games\Live3D`.

- **Unsupported Steam build** — Verify the installed files in Steam, run Yuri’s Revenge once and close all game instances before retrying.
- **No 3D battlefield** — Launch through the mod shortcut, start an offline match and check the internal resolution in `Game\RA2MD.ini`.
- **Report a problem** — [Open an issue](https://github.com/nanot1m/yr-live3d-releases/issues) with the release version, map, GPU, Windows version and steps to reproduce. Review any excerpts from `Live3D.log` and `DX12.log` for personal details before sharing. Please keep game files and private saves out of public reports.

[Support @nanot1m’s open source work on GitHub Sponsors](https://github.com/sponsors/nanot1m)

Iron Tempest reads the local offline game state to draw the battlefield. This fan project is independent of Electronic Arts. The original game, music and movies are not included. See `Credits.txt` and `LICENSE.cnc-ddraw` in the installation folder for third-party credits and licenses.
