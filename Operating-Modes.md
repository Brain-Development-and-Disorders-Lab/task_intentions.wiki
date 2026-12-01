## Deployment contexts

All contexts use the same webpack build. [neurocog](https://github.com/Brain-Development-and-Disorders-Lab/Neurocog.js) detects whether the task is running on Gorilla and switches how manipulations are read and data is saved.

| Context            | How it runs                                         | Manipulations from     | Data saved to                | Internet needed                      |
| ------------------ | --------------------------------------------------- | ---------------------- | ---------------------------- | ------------------------------------ |
| Gorilla            | `dist/index.js` uploaded to a Gorilla task          | Gorilla manipulations  | Gorilla, after each trial    | Yes                                  |
| Electron app       | Desktop app for Windows (x64) and macOS (universal) | `config.json`          | Downloads folder, at the end | No (with `useOfflinePackages: true`) |
| Development server | `pnpm start`, http://localhost:8080                 | `src/configuration.ts` | Browser download at the end  | No (with `useOfflinePackages: true`) |

See [Running on Gorilla](Running-on-Gorilla) and [Running Offline (Electron)](Running-Offline-Electron).

### Development server

`pnpm start` serves a development build with hot reloading. In this mode:

- `enableFullscreen` defaults to `false`.
- Logging is verbose (open the browser console to see trial data, model output and generated statuses).
- At the end, the browser downloads `experiment_complete_<timestamp>.csv`.

`pnpm start:electron` builds the production bundle and opens it in Electron, reading `config.json` from the repository root.

## Input modes

| Mode            | Setting                 | Controls                                                                                                                    |
| --------------- | ----------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Mouse (default) | `useButtonInput: false` | Click options, buttons and inputs                                                                                           |
| Button input    | `useButtonInput: true`  | Keys 1, 2 and 3 from a button box, plus MRI trigger and facilitator keys. See [Button Input and MRI](Button-Input-and-MRI). |

## Trial sets

| `partner`   | Trial file         | Trials per stage |
| ----------- | ------------------ | ---------------- |
| `"default"` | `data/default.csv` | 36, 54, 36       |
| `"test"`    | `data/test.csv`    | 24, 24, 24       |

The instruction text does not change with the trial set.

## R package source

| `useOfflinePackages` | WebR runtime and R packages loaded from                          |
| -------------------- | ---------------------------------------------------------------- |
| `true`               | `webr/` and `packages/` in the build, served beside `index.html` |
| `false`              | The public WebR servers                                          |

`dist/index.js` alone does not contain `webr/` or `packages/`, so Gorilla needs `useOfflinePackages: false`. The Electron app and the development server serve the whole `dist/` folder, so they can use `true`.
