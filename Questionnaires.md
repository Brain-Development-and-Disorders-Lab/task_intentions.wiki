| Questionnaire  | `display`        | When                                                          | Version setting          |
| -------------- | ---------------- | ------------------------------------------------------------- | ------------------------ |
| Social status  | `status`         | Before the first game, with `enableSocialStatusQuestionnaire` | –                        |
| Inference      | `inference`      | After stage two                                               | –                        |
| Classification | `classification` | After Inference                                               | –                        |
| Agency         | `agency`         | After the Summary screen                                      | –                        |
| Screentime     | `screentime`     | After Agency, with `enableEndingQuestionnaires`               | –                        |
| DASS-21        | `dass`           | After Screentime                                              | `useAdultQuestionnaires` |
| Demographics   | `demographics`   | After DASS-21                                                 | `useAdultQuestionnaires` |

Each questionnaire is one row in the data. Column names are listed under each questionnaire.

## Social status

Two pages. Every answer is required.

| Question                                                                 | Input                          | Column                                      |
| ------------------------------------------------------------------------ | ------------------------------ | ------------------------------------------- |
| How many close friends do you have?                                      | Number                         | `questionnaireResponseCloseFriends`         |
| How often do you get invited to parties?                                 | 0–7, "Never" to "All the Time" | `questionnaireResponsePartyInvitations`     |
| How often are people mean to you at school or work?                      | 0–7, "Never" to "All the Time" | `questionnaireResponseMeanPeople`           |
| Across all social media accounts, how many **followers** do you have?    | Number                         | `questionnaireResponseSocialMediaFollowers` |
| Across all social media accounts, how many people are you **following**? | Number                         | `questionnaireResponseSocialMediaFollowing` |

Numbers that cannot be read as integers are recorded as 0.

## Inference

Two sliders, 0 ("Not at all") to 100 ("Totally"), starting at 50. Both must be moved before Continue is enabled.

| Question                                                                                                                                                       | Column                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| Please use the slider below to indicate the extent to which you believe your partner's decisions are driven by their desire to earn points in this game.       | `questionnaireResponseInferenceSelfish` |
| Please use the slider below to indicate the extent to which you believe your partner's decisions are driven by their desire to reduce your bonus in this game. | `questionnaireResponseInferenceHarm`    |

## Classification

"Overall, what do you think your partner was trying to do?" One of:

- To earn as much money for themselves as possible
- To stop me from earning money
- To share the money between us evenly

The answer text is recorded in `questionnaireResponseClassification`.

## Agency

"Some labs use deception. For our own purposes, it is helpful to know to what extent you believed that the other partners really existed." followed by "I believe I played with real partners." A slider from 0 ("Disagree") to 100 ("Agree"), starting at 50, which must be moved before Continue is enabled. Recorded in `questionnaireResponseAgency`.

## Screentime

"Social Media Usage Questionnaire". Both answers are required.

1. When you use social media sites or apps, how much time do you spend using them on a typically school day [weekday]?
2. When you use social media sites or apps, how much time in total do you spend using them on a typical weekend or holiday day?

| Value | Meaning                                    |
| ----- | ------------------------------------------ |
| 1     | Less than 30 minutes                       |
| 2     | More than 30 minutes but less than an hour |
| 3     | One to two hours                           |
| 4     | Two to three hours                         |
| 5     | Three to four hours                        |
| 6     | Four to five hours                         |
| 7     | Five to six hours                          |
| 8     | Six to seven hours                         |
| 9     | More than seven hours                      |

Recorded in `questionnaireResponsesScreentime` as `[weekday, weekend]`.

## DASS-21

Four pages: instructions and the scale, then three pages of seven items. Each item is answered 0–3:

| Value | Meaning                                                       |
| ----- | ------------------------------------------------------------- |
| 0     | Did not apply to me at all                                    |
| 1     | Applied to me to some degree, or some of the time             |
| 2     | Applied to me to a considerable degree or a good part of time |
| 3     | Applied to me very much or most of the time                   |

Items can be left unanswered. On Submit, a dialog lists the unanswered item numbers; the participant can go back or confirm.

Recorded in `questionnaireResponsesDASS` as an array of 21 values in item order, with `-1` for unanswered items.

The adult items (`useAdultQuestionnaires: true`) and adolescent items (`false`) are in `ADULT_QUESTIONS` and `ADOLESCENT_QUESTIONS` in `src/view/screens/Questionnaires/DASS/index.tsx`.

## Demographics

Four pages. Every question is required except the social media platforms.

| Question                                                                                                                                 | Input                                                     | Column                                                                     |
| ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------- |
| How old are you?                                                                                                                         | Number (0 if it cannot be read)                           | `questionnaireResponsesDemographicsAge`                                    |
| How do you describe your gender identity?                                                                                                | Options below, or free text for "Prefer to self-describe" | `questionnaireResponsesDemographicsGender`                                 |
| How would you describe your ethnicity?                                                                                                   | Options below, or free text for "Other ethnic group"      | `questionnaireResponsesDemographicsEthnicity`                              |
| What was your total household income before taxes during the past 12 months?                                                             | Options below                                             | `questionnaireResponsesDemographicsHouseholdIncome`                        |
| Adult: What is your highest level of education? Adolescent: What is the highest level of education held by at least one of your parents? | Options below                                             | `questionnaireResponsesDemographicsEducation`                              |
| Do you use social media platforms every day or on most days of the week?                                                                 | Yes / No (`true` / `false`)                               | `questionnaireResponsesDemographicsSocialMediaDaily`                       |
| Which social media platforms do you use? (Check all that apply)                                                                          | Checkboxes and an "Other platforms" text box              | `questionnaireResponsesDemographicsSocialMediaPlatforms` (comma-separated) |

Self-described gender, other ethnicity and other platforms are recorded as the text entered.

**Gender identity**

- Adult: Man, Woman, Trans man, Trans woman, Non-binary, Prefer not to say, Prefer to self-describe
- Adolescent: Boy, Girl, Trans boy, Trans girl, Non-binary, Prefer not to say, Prefer to self-describe

**Ethnicity:** Asian or Asian British; Black, Black British, Caribbean or African; Mixed or multiple ethnic groups; White; Other ethnic group

**Household income:** Less than 20,000 pounds or dollars; 20,000 - 39,999 pounds or dollars; 40,000 - 59,999 pounds or dollars; 60,000 - 99,999 pounds or dollars; More than 100,000 pounds or dollars; Prefer not to answer; Don't know

**Education**

- Adult: High school or less, Some college, Associate's degree, Bachelor's degree, Master's degree, Doctoral degree, Other
- Adolescent: Less than high school, High school, Some college, College degree, Graduate degree, Other

**Platforms:** Facebook, Instagram, YouTube, WhatsApp, TikTok, Snapchat, X (formerly Twitter), Pinterest, LinkedIn, Reddit, Discord, Telegram, WeChat, Threads
