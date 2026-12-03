## Deployment contexts

All contexts use the same webpack build. [neurocog](https://github.com/Brain-Development-and-Disorders-Lab/Neurocog.js) detects whether the task is running on Gorilla and switches how manipulations are read and data is saved.

| Context            | How it runs                                         | Manipulations from     | Data saved to                | Internet needed |
| ------------------ | --------------------------------------------------- | ---------------------- | ---------------------------- | --------------- |
| Gorilla            | `dist/index.js` uploaded to a Gorilla task          | Gorilla manipulations  | Gorilla, after each trial    | Yes             |
| Electron app       | Desktop app for Windows (x64) and macOS (universal) | `config.json`          | Downloads folder, at the end | No              |
| Development server | `pnpm start`, http://localhost:8080                 | `src/configuration.ts` | Browser download at the end  | No              |

See [Running Online](Running-Online) and [Running Offline](Running-Offline).

### Development server

`pnpm start` serves a development build with hot reloading. In this mode:

- `enableFullscreen` defaults to `false`.
- Logging is verbose (open the browser console to see trial data, model output and generated statuses).
- At the end, the browser downloads `experiment_complete_<timestamp>.csv`.

`pnpm start:electron` builds the production bundle and opens it in Electron, reading `config.json` from the repository root.

## Input modes

| Mode            | Setting                 | Controls                                                                                                                                       |
| --------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Mouse (default) | `useButtonInput: false` | Click options, buttons and inputs                                                                                                              |
| Button input    | `useButtonInput: true`  | Three keys from a button box (1, 2 and 3 by default), plus MRI trigger and facilitator keys. See [Button Input and MRI](Button-Input-and-MRI). |

## Trial sets

| `partner`   | Trials                                    | Trials per stage |
| ----------- | ----------------------------------------- | ---------------- |
| `"default"` | Every trial in `data/default.csv`         | 36, 54, 36       |
| `"test"`    | First 10 trials of each stage in the file | 10, 10, 10       |

The instruction text does not change with the trial set.

## R package source

The task chooses where to load the WebR runtime and R packages from (`shouldUseOfflinePackages` in `src/classes/Compute.ts`):

| Context                          | WebR runtime and R packages loaded from                          |
| -------------------------------- | ---------------------------------------------------------------- |
| Electron app, development server | `webr/` and `packages/` in the build, served beside `index.html` |
| Gorilla                          | The public WebR servers (r-wasm CDN)                             |

Only `dist/index.js` is uploaded to Gorilla, so it does not have `webr/` or `packages/`. The Electron app and the development server serve the whole `dist/` folder. No setting is needed.
