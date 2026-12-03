## Libraries

| Library                                                                          | Use                                                                                                       |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| [jsPsych 6.3](https://www.jspsych.org/6.3/)                                      | Timeline, trial sequencing, data collection, standard plugins                                             |
| [neurocog](https://github.com/Brain-Development-and-Disorders-Lab/Neurocog.js)   | Wraps jsPsych: detects Gorilla, applies manipulations, saves data, global state, seeded RNG, error screen |
| [jspsych-attention-check](https://www.npmjs.com/package/jspsych-attention-check) | Attention check plugin                                                                                    |
| React 18 and [Grommet](https://v2.grommet.io/)                                   | Screens and components                                                                                    |
| [WebR](https://docs.r-wasm.org/webr/)                                            | Runs the R partner model in the browser                                                                   |
| [boring-neutral-avatars](https://www.npmjs.com/package/boring-neutral-avatars)   | Avatars generated from a name                                                                             |
| consola                                                                          | Console logging                                                                                           |
| Electron                                                                         | Offline desktop app                                                                                       |

## Start-up (`src/index.tsx`)

1. In Electron, copy `window.electron.config` into `Configuration.manipulations`, `Configuration.features` and `BINDINGS` (`src/bindings.ts`).
2. Create the neurocog `Experiment`. On Gorilla, this replaces the manipulations with the Gorilla values. The instance is available as `window.Experiment`.
3. Register a key listener that records MRI trigger timestamps (the `SIGNAL` key).
4. Create the experiment ID, start the [local backup](Data-Output#local-backup), and in Electron save the configuration file.
5. Generate the social status values and store them in the experiment state.
6. Register an error listener that, in Electron, saves the data collected so far.
7. Create `window.Compute` and start the WebR setup.
8. Make the partner avatar names unique for this run.
9. Build the timeline from the configuration, and call `experiment.start()`.

## Running a custom screen

Every custom screen is a trial of the plugin registered in `src/plugin.ts` under the name `intentions-game`. For each trial:

```
timeline node { type: "intentions-game", display, ...parameters }
  └─ plugin.trial()
       ├─ create the dataframe (all columns, with empty values)
       ├─ set participantID
       ├─ new Handler(dataframe, finish)
       ├─ new ScreenPropFactory(trial, handler).generate()  →  { props, duration, callback }
       └─ new View(displayElement).display(display, props)
            ├─ renders Wrapper, which picks the screen for `display`
            └─ if duration > 0, calls callback after duration ms

screen calls props.handler(...)  →  Handler method writes into the dataframe  →  finish()
  ├─ set trialDuration
  ├─ unmount React
  ├─ on `end`, copy signalTimestamps from the state
  ├─ append the dataframe to the local backup (and mark the run completed on `end`)
  └─ jsPsych.finishTrial(dataframe)
```

- **`ScreenPropFactory`** maps the trial's parameters to the screen's props, and chooses which `Handler` method the screen calls. Screens that end on a timer get a `duration` and use `handler.callback` (which is `finish`).
- **`Handler`** has one method per kind of response. Each method writes its values into the dataframe and calls `finish`.
- **`View`** creates a React root in the jsPsych display element for each trial and unmounts it when the trial ends.

## State

neurocog's experiment state (`window.Experiment.getState()`) holds values shared between trials:

| Key                                                | Set by                       | Read by                                                     |
| -------------------------------------------------- | ---------------------------- | ----------------------------------------------------------- |
| `experimentID`                                     | `index.tsx`                  | `plugin.ts`                                                 |
| `participantID`                                    | `plugin.ts`                  | `plugin.ts`                                                 |
| `participantAvatar`                                | Avatar selection             | Trial, Summary, Status component                            |
| `partnerAvatar`                                    | Matching Loading screens     | Loaded, Trial, Status preview, Status component             |
| `partnerChoices`                                   | Loading (stage-two matching) | Trial (stage two)                                           |
| `signalTimestamps`                                 | `index.tsx` key listener     | `plugin.ts` (`end` row)                                     |
| `cyberballPartnerAID`, `cyberballPartnerBID`       | Loaded (`matchingCyberball`) | Cyberball                                                   |
| Status values (see [Social Status](Social-Status)) | `index.tsx`                  | Trial, Status preview, Loaded, Cyberball, `Handler.loading` |

`partnerAvatar` is the index of the current partner in `Configuration.avatars.names.partner`. The `matchingIntentions` Loading screen before each stage sets it to `0`, `1` or `2` when it starts (`matching()` in `src/index.tsx`).

## WebR

`Compute` (`src/classes/Compute.ts`) owns the WebR instance:

- `setup()` starts WebR, installs and checks the packages, and evaluates the R script. Called in `src/index.tsx` when the page loads. The first Loading screen (`runComputeSetup: true`) waits for it.
- `runModel(choices)` waits for the setup, runs `model_wrapper()` on the stage-one choices, and returns the checked result. Called when the stage-two instructions start. The stage-two Loading screen (`runComputeOperation: true`) waits for it.

Each method runs once and returns the same promise to every caller. A step that fails or exceeds its time limit rejects with a `ComputeError` naming the step, and `endWithError` (`src/util.ts`) saves the data in Electron and shows the error screen.

WebR runs R in a web worker. In Electron, `dist/` is served from a custom `app://` protocol, because the worker cannot be started from `file://` pages.

See [Partner Model](Partner-Model).

## Electron

`electron/main.js`:

1. On macOS, quits with instructions if the app is running from App Translocation.
2. Finds `config.json` (beside the `.exe` or `.app`; the repository root when not packaged), creates it from `config.default.json` if missing, and validates it with `loadConfig` (`electron/config.js`): sections and settings must exist in `config.default.json` with the same types, `partner` must be `"default"` or `"test"`, and each key binding must be a single character not used by another binding. `loadConfig` returns `{ manipulations, features, bindings }`, with defaults for missing settings. If the file is not valid, the app shows the error and quits.
3. Serves `dist/` from `app://task/`.
4. Saves `<experimentID>_config.json` to Downloads when the task sends `save-configuration`. It contains `experimentID`, `appVersion`, `configPath`, `savedAt`, `manipulations`, `features` and `bindings`.
5. Saves every download to Downloads without a dialog, renaming the task CSV to `<experimentID>_data.csv`.
6. Opens a maximised window, passing the configuration to the preload script as a command-line argument.

`electron/preload.js` exposes `window.electron` with `config` and `saveConfiguration(experimentID)`. The task checks `window.electron` to know it is running in Electron.
