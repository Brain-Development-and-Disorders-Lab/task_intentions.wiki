With `enableCyberball`, a ball-tossing game is played with two partners before stage one.

## Sequence

1. Overview instructions say there are two games, then two pages explain the ball-tossing game.
2. Avatar selection.
3. _(If enabled)_ Social status questionnaire, then the status introduction trial (always shown with Cyberball; see [Social Status](Social-Status#status-introduction-trial)).
4. Loading: "Finding you partners..." (11–16 s).
5. "Partners found!" with both partners' avatars (2 s). Each partner gets a random 8-character ID, which also sets their avatar.
6. The game.
7. "That concludes the ball-tossing game! You will now continue with the next social game."

## Game

The participant is at the bottom, partner A at the top left and partner B at the top right. Each partner shows "Prolific ID: hidden for anonymity" and their internal ID. Above partner A is a status bar with the participant and partner A (see [Social Status](Social-Status)).

- The participant starts with the ball. When they have it, they click a partner to throw it.
- When a partner has the ball, they throw it after 2 s. The target is chosen at random:

  | Mode                                      | Partner A throws to participant | Partner B throws to participant |
  | ----------------------------------------- | ------------------------------- | ------------------------------- |
  | Inclusion (`cyberballIsInclusive: true`)  | 50%                             | 50%                             |
  | Exclusion (`cyberballIsInclusive: false`) | 0%                              | 10%                             |

  Otherwise the partner throws to the other partner.

- The game ends after 20 throws in total. "Finished!" is shown, and the next screen starts 3 s later.

## Data

On the `cyberball` row:

| Column                           | Value                              |
| -------------------------------- | ---------------------------------- |
| `cyberballTossCount`             | Total throws (20)                  |
| `cyberballParticipantTossCount`  | Throws made by the participant     |
| `cyberballParticipantCatchCount` | Throws received by the participant |

## Settings

`cyberball` in `src/configuration.ts` (requires a rebuild):

| Setting                                      | Default       | Description                                               |
| -------------------------------------------- | ------------- | --------------------------------------------------------- |
| `tossInterval`                               | 2000          | Delay before a partner throws (ms)                        |
| `totalTosses`                                | 20            | Throws before the game ends                               |
| `probabilities.inclusion`                    | 0.5           | Chance each partner throws to the participant (inclusion) |
| `probabilities.exclusion.partnerA`           | 0.0           | Chance partner A throws to the participant (exclusion)    |
| `probabilities.exclusion.partnerB`           | 0.1           | Chance partner B throws to the participant (exclusion)    |
| `ballSize`, `ballColor`                      | 40, `#FF6B6B` | Ball appearance                                           |
| `viewWidth`, `viewHeight`                    | 800, 600      | Game area size (px)                                       |
| `participantAvatarSize`, `partnerAvatarSize` | 100, 120      | Avatar sizes (px)                                         |
| `positions`, `ballPositions`                 |               | Avatar and ball target coordinates (px)                   |

Each throw animation takes 600 ms.
