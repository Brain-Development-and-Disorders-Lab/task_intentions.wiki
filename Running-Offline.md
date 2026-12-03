The Electron app wraps the `dist/` build in a desktop window. It includes the WebR runtime and R packages and always loads them from the app, so it runs without an internet connection.

## Get the app

Download the zip for your platform from the latest [GitHub release](https://github.com/Brain-Development-and-Disorders-Lab/task_intentions/releases), or build it (both commands work on a Mac):

```sh
pnpm install
pnpm build:macos     # release/*.zip, universal (Apple Silicon and Intel)
pnpm build:windows   # release/*.zip, x64
```

## Install

Unzip the app into a folder where you can write files. `config.json` is created in the same folder.

The apps are not signed, so the first launch needs one extra step:

- **Windows:** open `Intentions Game.exe`. If SmartScreen appears, click _More info_, then _Run anyway_.
- **macOS:** in Terminal, from the folder containing the app, run:

  ```sh
  xattr -dr com.apple.quarantine "Intentions Game.app"
  ```

  Then open the app. Without this, macOS runs the app from a temporary read-only location ("App Translocation"), and the app shows an error with this command and quits.

The window opens maximised. Closing it quits the app.

## Configuration

Settings are read from `config.json`:

| Platform                            | Location                         |
| ----------------------------------- | -------------------------------- |
| Windows                             | Beside `Intentions Game.exe`     |
| macOS                               | Beside `Intentions Game.app`     |
| Development (`pnpm start:electron`) | Repository root (ignored by git) |

If the file does not exist, the app creates it from `electron/config.default.json` on launch. Edit it and restart the app to apply changes; no rebuild is needed.

The file has three sections, `manipulations`, `features` and `bindings`, with the settings listed in [Configuration](Configuration). Any section or setting can be left out, and missing settings use the defaults from `electron/config.default.json`. For example:

```json
{
  "manipulations": { "partner": "default", "useButtonInput": true },
  "features": { "enablePreviousExperimentPrompt": true },
  "bindings": { "SIGNAL": "t" }
}
```

`bindings` changes the button-box, MRI trigger and facilitator keys. See [Button Input and MRI](Button-Input-and-MRI#changing-the-keys).

The app shows a configuration error, with the file path, and quits if:

- the file is not valid JSON,
- it has a section other than `manipulations`, `features` or `bindings`,
- it has a setting that is not in `electron/config.default.json`,
- a value has the wrong type (for example `"true"` instead of `true`),
- `partner` is not `"default"` or `"test"`,
- a key binding is not a single character, or
- two key bindings share a key.

## Data

Each run saves two files to the user's Downloads folder, without a save dialog:

| File                         | Saved                        | Contents                                                                                                                       |
| ---------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `<experimentID>_config.json` | When the task loads          | `experimentID`, `appVersion`, `configPath`, `savedAt` (ISO time), and the `manipulations`, `features` and `bindings` in effect |
| `<experimentID>_data.csv`    | When the End screen finishes | The task data. See [Data Output](Data-Output).                                                                                 |

The experiment ID has the form `intentions-game-<uuid>`, and links the two files. If the task is closed before the End screen finishes, only the configuration file is saved; the trial data remains in the [local backup](Data-Output#local-backup).

Any other file the task downloads (for example the previous-run backup) keeps its own name and is also saved to Downloads.
