## Where data is saved

| Context                | When                                                           | Output                                                                                                                                                                  |
| ---------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Gorilla                | After each trial                                               | Sent to Gorilla by neurocog (`gorilla.metric`)                                                                                                                          |
| Electron app           | At load (configuration); end of the task or first error (data) | `<experimentID>_config.json` (`manipulations`, `features` and `bindings` used) and `<experimentID>_data.csv` in Downloads. See [Running Offline](Running-Offline#data). |
| Browser (`pnpm start`) | End screen                                                     | Browser download `experiment_complete_<timestamp>.csv`                                                                                                                  |

In every context, the task also keeps a [local backup](#local-backup).

## Rows

There is one row per jsPsych trial: instructions pages, attention checks, the ID form and fullscreen prompt, and every custom screen (`display` column). Rows from the custom plugin contain every column below; rows from standard jsPsych plugins contain that plugin's own data.

jsPsych adds `trial_type`, `trial_index`, `time_elapsed` and `internal_node_id` to every row. Custom-plugin rows have `trial_type` = `intentions-game`.

In the CSV, arrays are written as JSON (for example `[1,3]`), and values that were not set are written as `NaN` (numbers) or empty (text).

## Columns from the custom plugin

### Identification

| Column          | Description                                                                                        |
| --------------- | -------------------------------------------------------------------------------------------------- |
| `display`       | Screen type, for example `playerChoice`, `loading`, `dass`. See [Screens](Screens#custom-screens). |
| `trial_number`  | Position within the stage (1 to N) for stage trials, after shuffling. Empty for other screens.     |
| `participantID` | See [Participant ID](#participant-id).                                                             |

### Trials (`playerChoice`, `playerGuess`, `playerChoice2` and practice displays)

| Column                   | Description                                                                                                       |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| `playerPoints_option1`   | Points for the participant in option 1                                                                            |
| `partnerPoints_option1`  | Points for the partner in option 1                                                                                |
| `playerPoints_option2`   | Points for the participant in option 2                                                                            |
| `partnerPoints_option2`  | Points for the partner in option 2                                                                                |
| `selectedOption_player`  | Option the participant chose (stages one and three) or guessed (stage two): `1` or `2`                            |
| `playerPoints_selected`  | `playerPoints_option*` of the selected option                                                                     |
| `partnerPoints_selected` | `partnerPoints_option*` of the selected option                                                                    |
| `realAnswer`             | Stage two: the partner's choice (`Option 1` or `Option 2`). Other stages: the `ANSWER` value from the trial file. |
| `correctGuess`           | `1` if `selectedOption_player` matches `realAnswer`, else `0`. Meaningful for stage two only.                     |
| `trialDuration`          | Time from the screen appearing to the end of the trial (ms), minus the 2250 ms transition after a selection       |

In stage-two (`playerGuess`) rows, the option columns are recorded from the partner's side, because the partner is the one choosing: `playerPoints_option*` hold the partner's points, and `partnerPoints_option*` hold the participant's points. The Summary screen's total accounts for this.

The status introduction trial records `selectedOption_player` = 1, although the participant does not choose an option.

### WebR and partner model

Set on the first Loading row (WebR setup) and the stage-two matching Loading row (partner generation). See [Partner Model](Partner-Model).

| Column                                | Description                                                |
| ------------------------------------- | ---------------------------------------------------------- |
| `setupDuration`                       | WebR setup time (ms), on the first Loading row             |
| `operationDuration`                   | Partner generation time (ms), on the stage-two Loading row |
| `server_alpha_ppt`, `server_beta_ppt` | Participant model parameters                               |
| `server_alpha_par`, `server_beta_par` | Partner model parameters                                   |

### Social status

Set on the same two Loading rows. See [Social Status](Social-Status#generated-values).

`participantDefaultStatus`, `partnerCyberballLowStatus`, `partnerCyberballHighStatus`, `partnerOneLowStatus`, `partnerOneHighStatus`, `partnerTwoLowStatus`, `partnerTwoHighStatus`, `partnerThreeLowStatus`, `partnerThreeHighStatus`

### Cyberball

`cyberballTossCount`, `cyberballParticipantTossCount`, `cyberballParticipantCatchCount`. See [Cyberball](Cyberball#data).

### Questionnaires

| Column                                                                                                                                                                                                    | Questionnaire  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| `questionnaireResponseCloseFriends`, `questionnaireResponsePartyInvitations`, `questionnaireResponseMeanPeople`, `questionnaireResponseSocialMediaFollowers`, `questionnaireResponseSocialMediaFollowing` | Social status  |
| `questionnaireResponseInferenceSelfish`, `questionnaireResponseInferenceHarm`                                                                                                                             | Inference      |
| `questionnaireResponseClassification`                                                                                                                                                                     | Classification |
| `questionnaireResponseAgency`                                                                                                                                                                             | Agency         |
| `questionnaireResponsesScreentime`                                                                                                                                                                        | Screentime     |
| `questionnaireResponsesDASS`                                                                                                                                                                              | DASS-21        |
| `questionnaireResponsesDemographicsAge`, `...Gender`, `...Ethnicity`, `...HouseholdIncome`, `...Education`, `...SocialMediaDaily`, `...SocialMediaPlatforms`                                              | Demographics   |

Values are described in [Questionnaires](Questionnaires).

### MRI

| Column             | Description                                                                                                                                                                         |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `signalTimestamps` | On the `end` row: every press of the `SIGNAL` key, `5` by default, during the task (ms since the Unix epoch). `[]` on other rows. See [Button Input and MRI](Button-Input-and-MRI). |

## Columns from standard jsPsych plugins

| Row             | Columns                                                 |
| --------------- | ------------------------------------------------------- |
| Participant ID  | `response` (the entered `participantID`), `rt`          |
| Instructions    | `view_history`, `rt`                                    |
| Attention check | `attentionSelection`, `attentionCorrect`, `attentionRT` |
| Fullscreen      | `success`                                               |

## Participant ID

- With `requireID`, the ID entered on the first screen is used if it is exactly 8 digits. Otherwise `participantID` is `default`.
- Without `requireID`, an ID of up to 8 digits starting with `7000` is generated on the first custom screen.

## Experiment ID

Each run gets an experiment ID, `intentions-game-<uuid>`. It is used for the local backup and the Electron file names. It is not a CSV column.

## Local backup

The task stores a copy of the data in the browser's local storage, under the key `intentions-game`:

- At load, a new entry is added with the experiment ID, a timestamp and `completed: false`.
- After each custom-plugin screen, its row is appended to the entry. Rows from standard jsPsych plugins (instructions, attention checks) are not included.
- When the End screen finishes, `completed` is set to `true`.

Entries are not removed.

With `enablePreviousExperimentPrompt`, if the most recent entry is not completed when the task loads, the browser asks: "The previous experiment was not completed. Click OK to download the data from the previous experiment, or click Cancel to discard the data and continue." OK downloads the entry as `<experimentID>_data.json`. Cancel continues without downloading; the entry stays in storage.

In the Electron app, local storage persists between launches, so the prompt can recover a run that was closed early.
