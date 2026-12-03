## Build

Download `index.js` from the latest [GitHub release](https://github.com/Brain-Development-and-Disorders-Lab/task_intentions/releases), or build it:

```sh
pnpm install
pnpm build:gorilla
```

The file is `dist/index.js`.

## Set up the task

1. Upload `index.js` to the Gorilla task as a resource.
2. Load it from the task's `<head>`, as described in the [neurocog README](https://github.com/Brain-Development-and-Disorders-Lab/Neurocog.js#readme):

   ```html
   <script src="{{ resource 'index.js' }}" defer></script>
   ```

3. Define the manipulations listed in [Configuration](Configuration#manipulations), using the same names.

## Manipulations

neurocog replaces each value in `manipulations` with the Gorilla manipulation of the same name:

- Boolean manipulations are `true` only when the Gorilla value is the text `true`. Any other value is `false`.
- `partner` is used as given (`default` or `test`).

The WebR runtime and the R packages are downloaded from the r-wasm CDN when the task loads, as only `index.js` is uploaded. No manipulation is needed for this, and a `useOfflinePackages` manipulation left over from earlier versions is ignored. See [Partner Model](Partner-Model#setup).

Features (`enableFullscreen`, `enablePreviousExperimentPrompt`, `enableTutorialOverlay`) and key bindings cannot be set from Gorilla. They keep the values from `src/configuration.ts` and `src/bindings.ts` at build time. See [Button Input and MRI](Button-Input-and-MRI).

## Data

neurocog sends each trial's data to Gorilla as it is recorded (`gorilla.metric`) and calls `gorilla.finish()` when the task ends. The columns are described in [Data Output](Data-Output).

The task also keeps a backup in the browser's local storage. With the default `enablePreviousExperimentPrompt: false`, the backup is never offered for download. See [Data Output](Data-Output#local-backup).
