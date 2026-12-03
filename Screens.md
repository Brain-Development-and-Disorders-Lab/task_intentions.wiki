Screens are rendered by the custom jsPsych plugin (`src/plugin.ts`) based on the trial's `display` value, except instructions, attention checks, the ID form and the fullscreen prompt, which use standard jsPsych plugins. The data each screen records is listed in [Data Output](Data-Output).

Some screens advance on a timer. The others wait for the participant.

Keys named on this page are the defaults; see [Button Input and MRI](Button-Input-and-MRI).

## Standard jsPsych screens

| Screen          | Plugin             | Notes                                                                                            |
| --------------- | ------------------ | ------------------------------------------------------------------------------------------------ |
| Participant ID  | `survey-html-form` | Asks for the 8-digit participant LUID. Shown when `requireID` is on.                             |
| Fullscreen      | `fullscreen`       | "Click 'Continue' to enter fullscreen mode." Shown when `enableFullscreen` is on.                |
| Instructions    | `instructions`     | Pages with **< Previous** / **Next >** buttons. Buttons 1 and 2 also work with `useButtonInput`. |
| Attention check | `attention-check`  | Radio-button question with feedback. See [Task Overview](Task-Overview#attention-checks).        |

## Custom screens

| `display`                                                                                     | Screen                       | Advances                                         |
| --------------------------------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------ |
| `loading`                                                                                     | Loading                      | Timer, or when WebR work finishes                |
| `loaded`                                                                                      | Loaded                       | After 2 s; the `social` state waits for Continue |
| `selection`                                                                                   | Avatar selection             | Continue                                         |
| `status`                                                                                      | Social status questionnaire  | Submit                                           |
| `statusPreview`                                                                               | Status preview               | Continue                                         |
| `cyberball`                                                                                   | Cyberball                    | 3 s after the last toss                          |
| `waiting`                                                                                     | Waiting                      | Key press (`c` or `5`)                           |
| `playerChoice`, `playerChoicePractice`, `playerGuess`, `playerGuessPractice`, `playerChoice2` | Trial                        | After selection                                  |
| `inference`                                                                                   | Inference questionnaire      | Continue                                         |
| `classification`                                                                              | Classification questionnaire | Continue                                         |
| `summary`                                                                                     | Summary                      | Continue                                         |
| `agency`                                                                                      | Agency question              | Continue                                         |
| `screentime`                                                                                  | Screentime questionnaire     | Continue                                         |
| `dass`                                                                                        | DASS-21                      | Submit                                           |
| `demographics`                                                                                | Demographics                 | Submit                                           |
| `resources`                                                                                   | Mental health resources      | Continue                                         |
| `end`                                                                                         | End                          | After 5 s                                        |

### Loading

Shows a world map, a spinner and a message that depends on the `state` parameter:

| `state`              | Message                                | Duration                                                                                          |
| -------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `default`            | Experiment Loading...                  | Until WebR setup finishes                                                                         |
| `social`             | Generating relative social standing... | Random, 2 to 5 s                                                                                  |
| `matchingCyberball`  | Finding you partners...                | Random, 11 to 16 s                                                                                |
| `matchingIntentions` | Finding you a partner...               | Random, 11 to 16 s. Before stage two, also waits for the [Partner Model](Partner-Model) to finish |

### Loaded

| `state`              | Content                                                                                  |
| -------------------- | ---------------------------------------------------------------------------------------- |
| `matchingIntentions` | "Partner found!" with the new partner's avatar                                           |
| `matchingCyberball`  | "Partners found!" with the two Cyberball partners' avatars. Generates the partners' IDs. |
| `social`             | The participant's position on the status bar, with a Continue button                     |

### Avatar selection

"Choose your Avatar!" with six avatars. The participant clicks one, then **Continue** (disabled until an avatar is chosen). With `useButtonInput`, buttons 1 and 2 move the selection and 3 confirms; there is no Continue button.

### Status preview

Shown before a stage when its status display is enabled. Shows the partner's avatar, the status bar with both players, "In this phase you will be able to see your partner's social standing." and "Their ID has been hidden to preserve anonymity." See [Social Status](Social-Status).

### Waiting

Shown before each stage's trials when `useButtonInput` is on. See [Button Input and MRI](Button-Input-and-MRI).

| `mode`        | Text                                                                | Continues on |
| ------------- | ------------------------------------------------------------------- | ------------ |
| `facilitator` | "Pausing for a brief break" / `Facilitator: Press "c" to continue.` | `c`          |
| `mri`         | "The next section will begin soon"                                  | `5`          |

### Trial

Layout, top to bottom:

- The status bar, when enabled for the stage (see [Social Status](Social-Status)).
- A header: "How will you split the points?" (stages one and three) or "How will your partner split the points?" (stage two), prefixed with "Practice: " in practice trials.
- The participant's card ("You"), the two options, and the partner's card ("Partner"). Each option shows "Points for you" and "Points for your partner".
- In stage two, a "Correct guesses" counter.

After a selection:

- **Stages one and three:** the other option fades out after 250 ms, the chosen option fades 1.5 s later, and the next trial starts 2.25 s after the selection. The cards show the points each player received.
- **Stage two:** the header changes to "You chose correctly!" or "You chose incorrectly.", the chosen option turns green or red, then both options fade and the next trial starts 2.25 s after the selection. The cards show the points from the partner's actual choice.
- **Practice trials with `enableTutorialOverlay`:** a "Practice" dialog shows the outcome. The transition starts when the participant presses **Continue**.

The status introduction trial (timeline step 8 in [Task Overview](Task-Overview#timeline)) is a practice trial with the status bar highlighted and a message beside it. Pressing **Continue** ends it.

### Summary

"Summary" with the participant's avatar card and total points (see [Task Overview](Task-Overview#scoring)), with confetti. **Continue**, or button 3 with `useButtonInput`.

### Resources

Two pages of mental health resources (UK, then US) with links. Shown last when `enableEndingQuestionnaires` is on.

### End

"Game finished!" and "Thank you for participating in this research.", plus "You will be redirected in 5 seconds." except in the desktop app. After 5 seconds the trial ends and the data is saved.

### Questionnaires

See [Questionnaires](Questionnaires) for the Inference, Classification, Agency, Social Status, Screentime, DASS-21 and Demographics screens.

## Error screen

If the task stops because of an error (for example, an R package did not install, the partner model returned output that is not valid, or a WebR step did not finish within 3 minutes), [neurocog](https://github.com/Brain-Development-and-Disorders-Lab/Neurocog.js) replaces the page with "Oh no!", "It looks like an error has occurred.", the error message, and a contact email address (`contact` in `src/configuration.ts`).
