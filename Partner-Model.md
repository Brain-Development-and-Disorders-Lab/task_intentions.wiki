The stage-two partner's choices are generated in the browser from the participant's stage-one choices. The model is the inequality aversion model from Barnby (2022), written in R by Joe Barnby, and run with [WebR](https://docs.r-wasm.org/webr/) 0.4.4. No server is involved.

The R code, the trial values it uses (`MODEL_DATA`) and the WebR setup are in `src/classes/Compute.ts`.

## When it runs

| Step               | Starts                                                 | Waited for by                                         |
| ------------------ | ------------------------------------------------------ | ----------------------------------------------------- |
| Setup              | When the page loads (`src/index.tsx`)                  | First Loading screen ("Experiment Loading...")        |
| Partner generation | When the stage-two instructions start, after stage one | Stage-two Loading screen ("Finding you a partner...") |

Both steps usually finish before their Loading screen is shown. The first Loading screen ends as soon as the setup is complete. The stage-two Loading screen ends when both the partner generation and the 11-16 s matching time have finished.

The setup duration and the partner generation duration are recorded in `setupDuration` and `operationDuration` (see [Data Output](Data-Output)).

## Setup

1. WebR is started. In the Electron app and the development server (`pnpm start`), it loads from `webr/` in the build. Otherwise, as on Gorilla where only `index.js` is uploaded, it loads from the r-wasm CDN (`shouldUseOfflinePackages` in `src/classes/Compute.ts`).
2. R packages are installed:
   - Electron and development server: 23 packages (`matlab`, `jsonlite`, `doParallel`, `dplyr`, `logger` and their dependencies) from the repository in `packages/` in the build, which is copied from `data/packages/bin`.
   - Otherwise: `matlab`, `jsonlite`, `doParallel`, `dplyr` and `logger` from the r-wasm package repository.
3. Each of `matlab`, `jsonlite`, `doParallel`, `dplyr` and `logger` is checked to load. A package that did not install is an error.
4. The R script is evaluated. This defines the model functions and pre-computes the decisions of a set of possible partners (`precan_partners`): each partner is a pair of parameters, alpha from 0 to 16 and beta from -16 to 16 in steps of 2, with some pairs excluded, simulated on the 54 stage-two trials in `MODEL_DATA`.

## Partner generation

1. The stage-one trials (`display` = `playerChoice`, practice excluded) are sent to R. Each row has the trial number, the four option values, and the chosen option (1 or 2).
2. The participant's alpha and beta are estimated by updating a belief grid over the parameters with each choice, then taking the marginal estimate (`set_up_beliefs`, `incremental_fit`, `marginalise`).
3. The participant's own choices on the 54 stage-two trials are simulated with these parameters.
4. Each pre-computed partner is compared with the simulated participant. A partner is chosen at random from those who make the same choice on more than 30% and less than 50% of the trials.
5. The chosen partner's 54 decisions are shuffled with a fixed seed (156) and returned, along with the participant's and partner's parameters.

The task stores the decisions in the experiment state (`partnerChoices`). Stage-two trial _n_ shows the option values of decision _n_, and the partner's choice on that trial is the decision's chosen option. With `partner: "test"` (10 stage-two trials), only the first 10 decisions are used.

## Errors

If a step fails, the task stops with the [error screen](Screens#error-screen), showing a message that names the step, for example "The partner model failed while installing the R packages: ...". Steps:

- Setup: starting WebR, installing the R packages, checking the R packages, loading the model script. The whole setup must finish within 3 minutes.
- Partner generation: running the model, which must finish within 3 minutes, and reading the model result. The result is checked: both parameter pairs must be finite numbers, there must be at least one partner decision, and each decision must have finite option values and a chosen option of 1 or 2.

A setup error is shown when the first Loading screen is reached. A partner generation error is shown as soon as it occurs. In the Electron app, the data collected so far is saved to Downloads before the error screen is shown (see [Data Output](Data-Output#where-data-is-saved)).

## Recorded values

On the stage-two Loading row:

| Column              | Value                                                                                            |
| ------------------- | ------------------------------------------------------------------------------------------------ |
| `server_alpha_ppt`  | Participant alpha                                                                                |
| `server_beta_ppt`   | Participant beta                                                                                 |
| `server_alpha_par`  | Partner alpha                                                                                    |
| `server_beta_par`   | Partner beta                                                                                     |
| `operationDuration` | Time taken by partner generation (ms), not including the matching time or any wait for the setup |

The `server_` prefix is kept from earlier versions, where the model ran on a server.

## Updating the R packages

The package repository in `data/packages` was prepared with [rwasm](https://r-wasm.github.io/rwasm/articles/rwasm.html) and is built for R 4.4. The WebR runtime is copied from the `webr` npm package at build time, so its version is set by `webr` in `package.json`. When updating `webr`, check that the packages still install: run the task with `pnpm start` and check that the first Loading screen ends without an error. The console logs when the setup starts and how long it took.
