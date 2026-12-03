## Stages

The task has three stages. Before each stage the participant is matched with a new partner.

| Stage | `display` value | Who chooses                                        | Trials (`partner: "default"`) | Trials (`partner: "test"`) |
| ----- | --------------- | -------------------------------------------------- | ----------------------------- | -------------------------- |
| One   | `playerChoice`  | The participant splits the points                  | 36                            | 10                         |
| Two   | `playerGuess`   | The partner splits the points; participant guesses | 54                            | 10                         |
| Three | `playerChoice2` | The participant splits the points                  | 36                            | 10                         |

Each trial shows two options. Each option gives a number of points to the participant and a number to the partner.

- **Stages one and three:** the participant picks the option they want. The points for that option are added to each player.
- **Stage two:** the participant guesses which option the partner will pick. The points for the partner's actual choice are added, and each correct guess adds 10 bonus points for the participant. A "Correct guesses" counter is shown below the options.

Trials come from `data/default.csv`, filtered by the `display` column and shuffled. With `partner: "test"`, only the first 10 rows of each stage are used. Stages one and three use the option values in the file. In stage two, the option values and the partner's choice on each trial come from the [Partner Model](Partner-Model), which is fitted to the participant's stage-one choices.

## Practice trials

Stages one and two start with three practice trials each. Practice trials use a sample partner avatar, and their points do not count toward the totals.

| Stage | Option values (participant / partner) |
| ----- | ------------------------------------- |
| One   | 10/8 vs 8/8, 7/2 vs 8/6, 7/7 vs 10/7  |
| Two   | 5/9 vs 9/9, 6/6 vs 10/6, 8/8 vs 10/8  |

In stage-two practice trials the partner's choice is set at random (50% each option).

When the `enableTutorialOverlay` feature is on, a dialog appears after each practice selection. It shows the outcome, and the participant presses **Continue**. When it is off, practice trials advance on their own, like main trials.

## Attention checks

Each stage has attention checks after its instructions. An incorrect answer shows feedback and then the stage instructions again. The participant then continues; the check is not repeated.

| Stage | Question                                                                                                      | Correct answer                                                            |
| ----- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| One   | In this stage of the game, who will be choosing the number of points that you and your partner get?           | Me                                                                        |
| One   | How many points do you need to earn across all three phases of the game to be entered into the bonus lottery? | 1000                                                                      |
| Two   | In Stage Two, who will be choosing the points you and your partner get?                                       | My partner                                                                |
| Two   | What multiplier will be added to your total correct predictions about your partner?                           | My total correct answers will be multiplied by 10 and added to my points. |
| Three | Who is going to be your interaction partner in Stage Three?                                                   | A new anonymous partner.                                                  |

## Timeline

Items in _italics_ depend on the [Configuration](Configuration). A jsPsych progress bar is shown at the top of the page.

1. _Participant ID entry_ (`requireID`)
2. _Fullscreen prompt_ (`enableFullscreen`)
3. Loading screen: "Experiment Loading...". WebR, the R packages and the model start loading when the page opens; this screen waits until they are ready.
4. _Controls instructions_ (`useButtonInput`)
5. Overview instructions. When `enableCyberball` is on, these also explain the ball-tossing game.
6. Avatar selection
7. _Social status questionnaire_ (`enableSocialStatusQuestionnaire`): instructions, questionnaire, a short loading screen ("Generating relative social standing..."), then the participant's standing on the status bar
8. _Status introduction_ (any `enableStatusPhase*` or `enableCyberball`): a practice trial with the status bar highlighted and an explanation
9. _Cyberball_ (`enableCyberball`): partner matching, the game, then a closing instructions page
10. **Stage one:** instructions, 3 practice trials, 2 attention checks, partner matching, _status preview_ (`enableStatusPhaseOne`), _waiting screens_ (`useButtonInput`), stage trials
11. **Stage two:** instructions, 3 practice trials, 2 attention checks, partner matching (waits for the partner model, which starts when the stage-two instructions open), _status preview_ (`enableStatusPhaseTwo`), _waiting screens_ (`useButtonInput`), stage trials, then the Inference and Classification questionnaires
12. **Stage three:** instructions, 1 attention check, partner matching, _status preview_ (`enableStatusPhaseThree`), _waiting screens_ (`useButtonInput`), stage trials, then the Summary screen and the Agency question
13. _Ending questionnaires_ (`enableEndingQuestionnaires`): Screentime, DASS-21, Demographics, then the mental health resources page
14. End screen (5 seconds), then the data is saved (see [Data Output](Data-Output))

## Scoring

The Summary screen shows the participant's total:

- Stages one and three: the participant's points from the option they chose.
- Stage two: the participant's points from the option the partner chose, plus 10 for each correct guess.

Practice trials are not counted. The instructions tell participants that earning over 1000 points across the three stages enters them into a lottery for an extra £10. The task does not run the lottery itself.

## Partners and avatars

- The participant chooses one of six avatars at the start.
- Each stage uses a new partner avatar. Partner avatar names are randomised on each run, so each run gets different partner avatars.
- Partners are described as anonymous. Their IDs are not shown.
