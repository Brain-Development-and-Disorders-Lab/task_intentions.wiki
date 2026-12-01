# Button Input and MRI

Set `useButtonInput: true` to run the task with a button box, for example in an MRI scanner. Key bindings are defined in `src/bindings.ts`.

| Key | Name       | Use                                                              |
| --- | ---------- | ---------------------------------------------------------------- |
| `1` | `PREVIOUS` | Move the selection back, or go to the previous instructions page |
| `2` | `NEXT`     | Move the selection forward, or go to the next instructions page  |
| `3` | `SELECT`   | Activate the selected element                                    |
| `5` | `SIGNAL`   | MRI trigger                                                      |
| `c` | `CONTINUE` | Facilitator key on the facilitator waiting screen                |

The selected element has a light grey outline. A "Controls" instructions page explaining the buttons is shown before the overview.

## Waiting screens

Before the trials of each stage, two screens are added:

1. **Facilitator:** "Pausing for a brief break". The facilitator presses `c` to continue.
2. **MRI:** "The next section will begin soon". Continues when the scanner sends `5`.

## MRI trigger timestamps

Every `5` key press during the task is timestamped (`Date.now()`, milliseconds since the Unix epoch), whether or not a waiting screen is shown. The list is saved in the `signalTimestamps` column of the `end` row. Held keys (auto-repeat) are ignored.

## Controls by screen

| Screen            | Controls                                                                                                                                                                                              |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Instructions      | `1` previous page, `2` next page                                                                                                                                                                      |
| Attention checks  | `1` and `2` move between answers, `3` selects (handled by the `jspsych-attention-check` plugin)                                                                                                       |
| Avatar selection  | `1` and `2` cycle through avatars, `3` confirms. No Continue button is shown.                                                                                                                         |
| Trials            | `1` or `2` switches between the options, `3` chooses. In practice trials with the outcome dialog, `3` again continues. Input is ignored during the transition.                                        |
| Inference, Agency | `1` and `2` move between the sliders and Continue. `3` on a slider starts editing it; `1` and `2` then move it by 1, and `3` stops editing. `3` on Continue submits once every slider has been moved. |
| Classification    | `1` and `2` move between the answer list and Continue. `3` on the list starts choosing; `1` and `2` then move through the answers, and `3` stops. `3` on Continue submits.                            |
| Summary           | `3` continues                                                                                                                                                                                         |
| Waiting           | `c` (facilitator) or `5` (MRI)                                                                                                                                                                        |

The status introduction trial, Status preview, social standing (Loaded), Cyberball, and the questionnaires not listed above (Social Status, Screentime, DASS-21, Demographics) and the Resources page have no key controls and need a mouse.
