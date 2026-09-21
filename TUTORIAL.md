# Tutorial: preparing a game for Free Launcher Builder

This tutorial explains what kind of game project the generated launcher expects, and how the embedded JSON configuration is structured.

## 1. The expected game project

The launcher does not install a game, it **runs an existing executable**. Your game must therefore respect a few rules.

### A game folder containing an executable

- Your game must be a **folder containing an executable** (`.exe`) that can be launched directly.
- In the builder, you select that executable. The **entire folder is copied automatically** next to the generated launcher.
- The executable must be **self-contained**: every file the game needs at runtime (DLLs, assets, saves, data folders) must live inside the game folder.
- The game must **run without an installer and without extra setup** on the target machine.

### Unsupported cases

- Games distributed as a single installer or archive to extract manually are not handled automatically; extract them first so the executable is reachable directly.
- Games that require **additional software installed globally** (external runtimes, drivers, launchers) will not work unless that software is already present on the target machine.

### Example of a valid game folder

```
YourGame/
  YourGame.exe
  YourGame.dll
  Data/
    levels.bin
  Assets/
    sprites.png
```

After generation, the launcher folder looks like this:

```
Launcher.exe
Assets/
  background.png
  icon.ico
YourGame/
  YourGame.exe
  YourGame.dll
  ...
```

### Portable relative paths

All paths are stored **relative to `Launcher.exe`**. For example, `gameExecutable` is `YourGame/YourGame.exe`, not an absolute path. This is what makes the whole folder portable: zip it, move it, share it, it still works.

## 2. The JSON configuration structure

When you click **Generate Launcher**, the builder serializes a `LauncherConfig` object to JSON. Property names are serialized in **camelCase**.

### Example JSON

```json
{
  "launcherName": "My Launcher",
  "gameName": "My Game",
  "gameNameFontFamily": "Segoe UI",
  "gameExecutable": "YourGame/YourGame.exe",
  "backgroundPath": "Assets/background.png",
  "iconPath": "Assets/icon.ico",
  "playButtonText": "PLAY",
  "playButtonBackground": "#99000000",
  "playButtonForeground": "#FFFF0000",
  "playButtonBorder": "#FFFF0000",
  "playButtonHoverBackground": "#CCAA0000",
  "playButtonHoverForeground": "#FFFFFFFF",
  "playButtonPressedBackground": "#FFFF0000"
}
```

### Field reference

| Field | Default | Description |
| --- | --- | --- |
| `launcherName` | `Launcher` | Text shown in the launcher title bar |
| `gameName` | `My Game` | Game name displayed in the launcher |
| `gameNameFontFamily` | `Segoe UI` | Font used for the game name |
| `gameExecutable` | *(empty)* | **Relative** path to the game executable (required) |
| `backgroundPath` | *(empty)* | Relative path to the background image |
| `iconPath` | *(empty)* | Relative path to the launcher icon |
| `playButtonText` | `PLAY` | Text inside the Play button |
| `playButtonBackground` | `#99000000` | Normal button background color |
| `playButtonForeground` | `#FFFF0000` | Normal button text color |
| `playButtonBorder` | `#FFFF0000` | Button border color |
| `playButtonHoverBackground` | `#CCAA0000` | Background color on hover |
| `playButtonHoverForeground` | `#FFFFFFFF` | Text color on hover |
| `playButtonPressedBackground` | `#FFFF0000` | Background color while pressed |

Colors are **ARGB hex values** in `#AARRGGBB` format.

### Mandatory fields

Only two fields are required to generate a launcher:

- `launcherName` (the launcher name cannot be empty);
- `gameExecutable` (you must select a game executable).

All other fields have defaults and can be left empty.

## 3. How the JSON is embedded in the EXE

The configuration is not stored in a separate file. It is **appended directly to the end of the generated executable**:

```
[FreeLauncher.exe] [JSON] [JSON length (8 bytes)] [marker]
```

- `JSON` is the serialized configuration, as UTF-8 bytes;
- `JSON length` is the number of JSON bytes, stored as a `long` (8 bytes);
- `marker` is the constant string `LAUNCHER_CONFIG_V1`, which lets the launcher detect where the embedded configuration ends.

Because everything is inside the EXE, the launcher is a **single portable file** that carries its own configuration.

---

For general usage instructions, see the [README](README.md).

🇫🇷 Lire le tutoriel en français : [TUTORIAL.fr.md](TUTORIAL.fr.md)