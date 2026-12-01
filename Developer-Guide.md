## Requirements

- Node.js 22 or later (`engines` in `package.json`; CI uses Node 22)
- pnpm (`npm i -g pnpm`). The version is set by `packageManager` in `package.json`.

## Setup

```sh
pnpm install
pnpm start
```

`pnpm start` serves the task at http://localhost:8080 with hot reloading.

`pnpm-workspace.yaml` lists the packages allowed to run install scripts (`allowBuilds`) and pins patched versions of vulnerable transitive dependencies (`overrides`).

## Commands

| Command                             | Description                                                                       |
| ----------------------------------- | --------------------------------------------------------------------------------- |
| `pnpm start`                        | Development server on http://localhost:8080                                       |
| `pnpm start:electron`               | Production build, opened in Electron. Reads `config.json` in the repository root. |
| `pnpm build:gorilla`                | Production build into `dist/`. Upload `dist/index.js` to Gorilla.                 |
| `pnpm build:macos`                  | Production build, packaged as a universal macOS app zip in `release/`             |
| `pnpm build:windows`                | Production build, packaged as a Windows x64 app zip in `release/`                 |
| `pnpm test`                         | Jest tests                                                                        |
| `pnpm lint:check` / `pnpm lint:fix` | Prettier and ESLint, check or fix                                                 |
| `pnpm exec tsc`                     | Type check (no output files)                                                      |
| `pnpm clean`                        | Remove `dist/` and `release/`                                                     |

CI (`.github/workflows/main.yml`) runs lint, type check, tests and `build:gorilla` on pushes and pull requests to `main`.

## Project layout

```
src/
  index.tsx                 Builds the jsPsych timeline and starts the experiment
  plugin.ts                 Custom jsPsych plugin that runs every React screen
  configuration.ts          Manipulations, features and other settings
  bindings.ts               Button-input and MRI key bindings
  theme.ts                  Grommet theme
  util.ts                   Points, local backup, status generation, React-to-HTML
  classes/
    Compute.ts              WebR setup and the R partner model
    Handler.ts              Writes each screen's responses into the trial data
    factories/
      ScreenPropFactory.ts  Builds each screen's props and timeout from the trial parameters
  view/
    index.tsx               Mounts and unmounts the React root for a trial
    components/             Shared components: Wrapper, Card, Option, Slider, Status, Character
    screens/                One folder per screen; questionnaires in screens/Questionnaires/
  scss/styles.scss          Global styles
types/                      Shared TypeScript types, and the *.csv module declaration
data/
  default.csv, test.csv     Trial values for each stage
  packages/                 R package repository for offline WebR
electron/
  main.js                   Electron main process: config.json, window, saving files
  preload.js                Exposes window.electron to the task
  config.default.json       Default config.json, and the list of allowed settings
  icon.png, icon.ico        App icons
test/                       Jest tests, mirroring src/
webpack.config.js           Build configuration
```

See [Architecture](Architecture) for how these fit together.

## Build output

`pnpm build:gorilla` produces `dist/`:

| Path         | Contents                                         |
| ------------ | ------------------------------------------------ |
| `index.js`   | The whole task, including the trial CSV files    |
| `index.html` | Page that loads `index.js`                       |
| `webr/`      | WebR runtime, copied from the `webr` npm package |
| `packages/`  | R packages, copied from `data/packages/bin`      |

All dependencies are bundled by webpack, so they are listed in `devDependencies`.

The Electron packages contain `electron/` (without the icon source files) and `dist/` (without source maps).

## Tests

Tests are in `test/`, using Jest, ts-jest and Testing Library with a jsdom environment (`jest.environment.js`). `jest.config.js` maps `src/` and `test/` imports and replaces styles and `d3-random` with mocks (`test/__mocks__/`).

`test/electron/config.test.ts` checks that `electron/config.default.json` matches the manipulations and features in `src/configuration.ts`.

`test/input_test.js` is not a Jest test. It is a script to paste into the browser console to send random button-input key presses to the task.

## Common changes

### Add or change a manipulation

See [Configuration](Configuration#adding-a-manipulation).

### Add a screen

1. Add the `display` value to the `Display` type in `types/index.d.ts`, and a props type in the `Screens` namespace.
2. Create `src/view/screens/<Name>/index.tsx`.
3. Render it in `src/view/components/Wrapper/index.tsx` for its `display` value.
4. Add a case to `ScreenPropFactory.generate()` that sets its props, its handler, and a `duration` if it should end on a timer.
5. If it records data, add a method to `Handler` and the columns to the `Dataframe` type and the initial dataframe in `src/plugin.ts`.
6. Add it to the timeline in `src/index.tsx` with `screen("<display>", { ...parameters })`. New trial parameters also need to be declared in the plugin's `info.parameters` and in `IntentionsNode`.

### Change the trial values

Edit `data/default.csv` or `data/test.csv`. Rows are selected by the `display` column (`playerChoice`, `playerGuess`, `playerChoice2`). Rows with other values are ignored. Stage-two values come from the partner model; see [Partner Model](Partner-Model).

### Change the instructions

Instruction pages are written in `src/index.tsx` with the `page()` helper and the `instructions()` and `attentionCheck()` timeline helpers.

### Update WebR

Update `webr` in `package.json`, then check the R packages in `data/packages` still install. See [Partner Model](Partner-Model#updating-the-r-packages).
