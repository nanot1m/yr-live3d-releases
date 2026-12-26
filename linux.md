# Iron Tempest on Linux with Proton 10

A community test of v0.4.4 passed `Live3D.exe --check` and displayed fresh DX12 frames in a clean stock Proton 10 prefix. The test used the Windows installer with no JSON or compression shims. This Bash launcher is new. Its command handoff has been tested with stand-ins for Steam Linux Runtime and Proton. A live Linux test of the launcher is still pending.

Use desktop Steam with Proton 10 and Steam Linux Runtime 3.0 (sniper) installed. Keep Steam running. Install the Steam edition of Yuri’s Revenge 1.001, start it once and close the game. Allow about 10 GB of free space for the separate copy and cache. This beta is for offline single-player. Flatpak permissions and Steam Deck gaming mode have not been tested.

## Download and verify

Download the [Linux launcher](https://github.com/nanot1m/yr-live3d-releases/releases/download/v0.4.4/Iron-Tempest-Proton-10.tar.gz) and [launcher checksum](https://github.com/nanot1m/yr-live3d-releases/releases/download/v0.4.4/Iron-Tempest-Proton-10.tar.gz.sha256) into the same folder. For a fresh install, also download [Windows Setup](https://github.com/nanot1m/yr-live3d-releases/releases/download/v0.4.4/Iron-Tempest-Setup.exe) and [its checksum](https://github.com/nanot1m/yr-live3d-releases/releases/download/v0.4.4/SHA256SUMS.txt) there. The launcher runs the Windows mod through Proton.

Open a terminal in the download folder. Verify the archive before extracting it. Stop if the checksum fails.

```bash
sha256sum -c Iron-Tempest-Proton-10.tar.gz.sha256 &&
tar -xzf Iron-Tempest-Proton-10.tar.gz
```

Install the launcher in a permanent location. Keep this terminal open for the next steps.

```bash
mkdir -p "$HOME/.local/bin"
install -m 755 iron-tempest-linux/iron-tempest.sh "$HOME/.local/bin/iron-tempest.sh"
launcher="$HOME/.local/bin/iron-tempest.sh"
```

Choose **one** of the following installation paths. If Steam or Proton is in another library, see [Other Steam libraries](#other-steam-libraries) before continuing.

## Use an existing installation

Replace the example prefix path with your existing Proton data directory.

```bash
prefix="/path/to/test-prefix-044"
"$launcher" --prefix "$prefix" --save --check
```

The prefix path should contain `pfx/drive_c`. You can also pass the existing `pfx` folder. The script recognizes both `C:\Games\Live3D-044` and the default installation under the steamuser profile. For another location, include `--mod "$prefix/pfx/drive_c/Games/Iron Tempest"` in the check command. Use the directory containing `Live3D.exe`.

Check `startup-check.log` in the mod folder for a PASS result. To inspect the launch command without running it, add `--dry-run` to any invocation.

## Install into a new prefix

Verify the Windows installer in the same terminal. The command strips Windows carriage returns from the checksum file before reading it. Stop if the checksum fails.

```bash
tr -d '\r' < SHA256SUMS.txt | sha256sum -c -
```

After verification, run Setup. If detection fails, browse through the Z drive to the Steam folder containing `gamemd.exe`, usually under `steamapps/common/Command & Conquer Red Alert II`. Keep the default mod folder. Close Setup without launching the game, then run the check.

```bash
prefix="$HOME/.local/share/iron-tempest/compatdata"
"$launcher" --prefix "$prefix" --setup "$PWD/Iron-Tempest-Setup.exe"
"$launcher" --prefix "$prefix" --save --check
```

Look for PASS in `$prefix/pfx/drive_c/users/steamuser/AppData/Local/YR Live 3D/startup-check.log`. For updates, run `"$launcher" --setup "/path/to/Iron-Tempest-Setup.exe"` and select the existing installation. The saved prefix is reused.

## Add Iron Tempest to Steam

1. Run `"$launcher" --desktop` to register the launcher in your Linux applications menu.
2. In Steam, open **Games → Add a Non-Steam Game to My Library**, select **Iron Tempest** and add it. If the entry is missing, choose **Browse** and select the executable `~/.local/bin/iron-tempest.sh` directly.
3. In the shortcut's **Properties → Compatibility**, leave **Force the use of a specific Steam Play compatibility tool** unchecked. Leave launch options empty. The script starts Proton itself.
4. Launch the shortcut. For troubleshooting, run `"$launcher"` in a terminal and check `Live3D.log` and `cache/field-pacing.log` in the mod folder.

The wrapper sets the working directory to the mod folder, uses the selected Proton prefix and sets `WINEDLLOVERRIDES=ddraw=n,b`. It keeps your Steam shortcut database untouched. A desktop entry created by the Windows installer inside Wine is unnecessary.

## Other Steam libraries

Add `--steam`, `--proton` or `--sniper` to both the Setup and check commands when the tools live elsewhere. Put these options before `--check`. The check saves the paths for future launches. Pass Linux directory names, including quotes around spaces.

```bash
"$launcher" --prefix "$prefix" --steam "$HOME/.local/share/Steam" \
    --proton "/mnt/Games/steamapps/common/Proton 10.0" \
    --sniper "/mnt/Games/steamapps/common/SteamLinuxRuntime_sniper" --save --check
```

Paths are saved as plain text in `$XDG_CONFIG_HOME/iron-tempest/proton-paths` (normally `~/.config/iron-tempest/proton-paths`). To reset the launcher, remove that file. To unregister the application, remove `~/.local/share/applications/iron-tempest.desktop` or its equivalent under `$XDG_DATA_HOME`. Neither action removes your prefix, saves or Steam library.
