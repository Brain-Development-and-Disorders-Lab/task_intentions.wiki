The Intentions Game is a browser-based social decision-making task built with jsPsych 6.3, React and Grommet. Participants split points with three anonymous partners across three stages. In stage two, the partner's choices are generated in the browser by a computational model (R, run with WebR) fitted to the participant's stage-one choices. Optional components add social status displays, a Cyberball ball-tossing game, questionnaires, and button-box input for MRI.

The same build runs in two contexts:

- **Online** on [Gorilla](https://gorilla.sc), using `dist/index.js`.
- **Offline** as a desktop app for Windows and macOS, built with Electron.

## Pages

### Running the task

- [Task Overview](Task-Overview): stages, trial types, timeline order and scoring
- [Screens](Screens): every screen and what it records
- [Configuration](Configuration): manipulations and features, and where to set them
- [Operating Modes](Operating-Modes): online, offline, development, test partner, button input
- [Running on Gorilla](Running-on-Gorilla)
- [Running Offline (Electron)](Running-Offline-Electron)
- [Button Input and MRI](Button-Input-and-MRI)

### Task components

- [Partner Model](Partner-Model): how the stage-two partner is generated
- [Social Status](Social-Status)
- [Cyberball](Cyberball)
- [Questionnaires](Questionnaires)

### Data

- [Data Output](Data-Output): files, columns and the local backup

### Development

- [Developer Guide](Developer-Guide): setup, commands, project layout
- [Architecture](Architecture): how a trial is run, from timeline to data
- [Releases](Releases): versioning and the release workflow
