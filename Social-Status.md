The task can show participants their "social standing" relative to their partner, as a horizontal bar from **Low** to **High** with a marker for each player.

## Generated values

At the start of each run, `generateStatuses` (`src/util.ts`) draws these values from uniform distributions and rounds them to one decimal place:

| State key                    | Range | Used for                                                      |
| ---------------------------- | ----- | ------------------------------------------------------------- |
| `participantDefaultStatus`   | 40–60 | The participant, on every status bar                          |
| `partnerCyberballLowStatus`  | 10–25 | Cyberball partner A (low); also the status introduction trial |
| `partnerCyberballHighStatus` | 75–90 | Cyberball partner A (high)                                    |
| `partnerOneLowStatus`        | 10–25 | Stage-one partner (low)                                       |
| `partnerOneHighStatus`       | 75–90 | Stage-one partner (high)                                      |
| `partnerTwoLowStatus`        | 10–25 | Stage-two partner (low)                                       |
| `partnerTwoHighStatus`       | 75–90 | Stage-two partner (high)                                      |
| `partnerThreeLowStatus`      | 10–25 | Stage-three partner (low)                                     |
| `partnerThreeHighStatus`     | 75–90 | Stage-three partner (high)                                    |

Each value is a position along the bar, as a percentage of its width. The values do not depend on the participant's answers to the social status questionnaire. All nine are recorded in the data (see [Data Output](Data-Output)).

## Where the bar appears

| Where                          | Shown when                                                   | Partner position                                       |
| ------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------ |
| Social standing screen         | `enableSocialStatusQuestionnaire`                            | Participant only                                       |
| Status introduction trial      | Any of `enableStatusPhaseOne/Two/Three` or `enableCyberball` | `partnerCyberballLowStatus`                            |
| Cyberball, above partner A     | `enableCyberball`                                            | High or low by `cyberballIsPartnerHighStatus`          |
| Status preview, before a stage | `enableStatusPhaseOne/Two/Three` for that stage              | High or low by `isPartnerHighStatusPhaseOne/Two/Three` |
| Above every trial of a stage   | `enableStatusPhaseOne/Two/Three` for that stage              | High or low by `isPartnerHighStatusPhaseOne/Two/Three` |

Practice trials do not show the bar, except the status introduction trial.

## Social status questionnaire

With `enableSocialStatusQuestionnaire`, the participant answers five questions (see [Questionnaires](Questionnaires#social-status)). They are told their standing will be calculated from their answers, see a 2–5 s loading screen, and are then shown their position (`participantDefaultStatus`) on the bar.

## Status introduction trial

Shown before the first game when any of `enableStatusPhaseOne/Two/Three` or `enableCyberball` is on. It is a stage-one practice trial (5/9 vs 9/9) with the status bar highlighted and the rest of the screen dimmed, with the message: "During some stages, you will be able to see your social standing in relation to your partner, based on the information you just provided. This example shows your partner with a lower standing." The participant presses **Continue**; no option is chosen.
