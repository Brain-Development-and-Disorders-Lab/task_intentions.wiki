Settings are in three groups:

- **Manipulations** change the experiment design. On Gorilla they are read from the Gorilla manipulations; in the Electron app they are read from `config.json`.
- **Features** change how the task is presented. They are set at build time, and the Electron app can override them in `config.json`. On Gorilla they keep their build-time values.
- **Key bindings** are the keys used for button-box input, the MRI trigger and the facilitator. They are set at build time in `src/bindings.ts`, and the Electron app can override them in `config.json`. On Gorilla they keep their build-time values.

The values in `src/configuration.ts` and `src/bindings.ts` are the defaults for a build. `electron/config.default.json` holds the defaults the Electron app writes to a new `config.json`. Tests check that it lists every manipulation with the same type, and the same key bindings as `src/bindings.ts`.

## Where to set them

| Context                           | Manipulations                                                           | Features                    | Key bindings           |
| --------------------------------- | ----------------------------------------------------------------------- | --------------------------- | ---------------------- |
| Gorilla                           | Gorilla manipulations with the same names ([details](Running-Online))   | Build-time values only      | Build-time values only |
| Electron app                      | `config.json` beside the app ([details](Running-Offline#configuration)) | `config.json`               | `config.json`          |
| `pnpm start` (development server) | Edit `src/configuration.ts`                                             | Edit `src/configuration.ts` | Edit `src/bindings.ts` |

## Manipulations

| Name                              | Type    | Default     | Description                                                                                                                                                                                                     |
| --------------------------------- | ------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `partner`                         | string  | `"default"` | `"default"` uses every trial in `data/default.csv` (36, 54 and 36 trials). `"test"` uses the first 10 trials of each stage, for testing.                                                                        |
| `requireID`                       | boolean | `false`     | Ask for an 8-digit participant ID at the start. When off, an ID is generated. See [Data Output](Data-Output#participant-id).                                                                                    |
| `useButtonInput`                  | boolean | `false`     | Button-box input for MRI: three keys (1, 2 and 3 by default) control the task, selection outlines are shown, and waiting screens are added before each stage. See [Button Input and MRI](Button-Input-and-MRI). |
| `enableSocialStatusQuestionnaire` | boolean | `false`     | Show the social status questionnaire, then the participant's standing, before the first game.                                                                                                                   |
| `enableEndingQuestionnaires`      | boolean | `false`     | After the Agency question, show the Screentime, DASS-21 and Demographics questionnaires and the mental health resources page.                                                                                   |
| `useAdultQuestionnaires`          | boolean | `false`     | Use the adult versions of DASS-21 and Demographics. When `false`, the adolescent versions are used. Only has an effect when `enableEndingQuestionnaires` is on.                                                 |
| `enableStatusPhaseOne`            | boolean | `false`     | Show the status bar during stage one, preceded by the status preview screen.                                                                                                                                    |
| `enableStatusPhaseTwo`            | boolean | `false`     | Same, for stage two.                                                                                                                                                                                            |
| `enableStatusPhaseThree`          | boolean | `false`     | Same, for stage three.                                                                                                                                                                                          |
| `isPartnerHighStatusPhaseOne`     | boolean | `false`     | Give the stage-one partner a high standing. When `false`, the partner has a low standing. Only has an effect when `enableStatusPhaseOne` is on.                                                                 |
| `isPartnerHighStatusPhaseTwo`     | boolean | `false`     | Same, for stage two and `enableStatusPhaseTwo`.                                                                                                                                                                 |
| `isPartnerHighStatusPhaseThree`   | boolean | `false`     | Same, for stage three and `enableStatusPhaseThree`.                                                                                                                                                             |
| `enableCyberball`                 | boolean | `false`     | Add the Cyberball game before stage one. See [Cyberball](Cyberball).                                                                                                                                            |
| `cyberballIsInclusive`            | boolean | `true`      | Run Cyberball in inclusion mode. When `false`, it runs in exclusion mode.                                                                                                                                       |
| `cyberballIsPartnerHighStatus`    | boolean | `true`      | Give Cyberball partner A a high standing. When `false`, partner A has a low standing.                                                                                                                           |

Turning on any of `enableStatusPhaseOne`, `enableStatusPhaseTwo`, `enableStatusPhaseThree` or `enableCyberball` also adds the status introduction trial before the first game. The status introduction and the status bar do not require `enableSocialStatusQuestionnaire`; see [Social Status](Social-Status).

## Features

| Name                             | Type    | Default                                                | Description                                                                                                                               |
| -------------------------------- | ------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `enableFullscreen`               | boolean | `true` in production builds, `false` with `pnpm start` | Show the fullscreen prompt at the start.                                                                                                  |
| `enablePreviousExperimentPrompt` | boolean | `false`                                                | At start-up, if the previous run in this browser did not finish, offer to download its data. See [Data Output](Data-Output#local-backup). |
| `enableTutorialOverlay`          | boolean | `true`                                                 | Show the outcome dialog after each practice trial.                                                                                        |

## Other settings in `src/configuration.ts`

These are changed in the source and need a rebuild.

| Setting                              | Description                                                                                                                       |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| `name`, `studyName`                  | Task name. `studyName` (`intentions-game`) is the jsPsych plugin name, the local storage key and the prefix of the experiment ID. |
| `allowParticipantContact`, `contact` | Whether the error screen shows a contact email, and the address.                                                                  |
| `seed`                               | Seed for neurocog's random number generator, used when generating participant IDs.                                                |
| `state`                              | Initial values of the experiment state.                                                                                           |
| `logging`                            | Console log level: verbose in development, errors only in production.                                                             |
| `avatars`                            | Avatar names (6 participant, 3 partner), colours and style.                                                                       |
| `cyberball`                          | Cyberball timings, sizes, positions and throw probabilities. See [Cyberball](Cyberball#settings).                                 |
| `stimuli`, `resources`               | Required by neurocog; empty.                                                                                                      |

Status ranges are set in `generateStatuses` in `src/util.ts` (see [Social Status](Social-Status)).

## Key bindings

| Name       | Default | Use                                               |
| ---------- | ------- | ------------------------------------------------- |
| `PREVIOUS` | `"1"`   | Previous element, or previous instructions page   |
| `NEXT`     | `"2"`   | Next element, or next instructions page           |
| `SELECT`   | `"3"`   | Activate the selected element                     |
| `SIGNAL`   | `"5"`   | MRI trigger, timestamped in every run             |
| `CONTINUE` | `"c"`   | Facilitator key on the facilitator waiting screen |

In `config.json`, each must be a single character, letters are case-sensitive, and no two may share a key. See [Button Input and MRI](Button-Input-and-MRI#changing-the-keys).

## Adding a manipulation

1. Add it to `manipulations` in `src/configuration.ts`.
2. Add it, with the same type, to `manipulations` in `electron/config.default.json`. `pnpm test` fails if the two do not match.
3. On Gorilla, define a manipulation with the same name.
