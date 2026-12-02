# Cyber Escape Room

**An interactive, browser-based cybersecurity learning game built with HTML, CSS and JavaScript.**

Cyber Escape Room turns introductory security concepts into short, timed missions. Players explore a cyber-themed interface, inspect clues, solve challenges and unlock the next stage.

![HTML](https://img.shields.io/badge/HTML5-Frontend-orange)
![CSS](https://img.shields.io/badge/CSS3-Styling-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-Interactions-yellow)
![Mode](https://img.shields.io/badge/Mode-Local%20Browser-success)

## Learning objectives

- Understand basic Caesar-cipher decoding and brute-force enumeration.
- Explore why weak passwords are vulnerable to dictionary guessing.
- Practise navigating a simulated command-line environment.
- Follow a sequence of challenges with timers and browser-side progress state.

## Technology

- HTML5 for page structure.
- CSS3 for the dark cyber dashboard, grid effects and responsive layout.
- Vanilla JavaScript for challenge logic, timers, terminal output and user interaction.
- Browser `localStorage` for local game progress.

No backend or account service is required.

## Run locally

1. Clone this repository.
2. Open the folder in VS Code.
3. Launch `index.html` in a browser, preferably with the VS Code Live Server extension.
4. Follow the on-screen instructions.

Keep the supplied HTML files in the same directory because the game uses relative page navigation.

## Repository map

| File | Purpose |
| --- | --- |
| `index.html` | Animated entry / landing page |
| `story.html` | Story page |
| `dashboard.html` | Mission selection dashboard |
| `level01.html` | Caesar-cipher challenge |
| `level02.html` | Password-guessing simulation |
| `level03.html` | Simulated terminal challenge |
| `finalLevel.html` | Final challenge page |
| `game complete.html` | Completion screen |
| `login.html` | Login-screen prototype |

## Safety note

All activities are simulated locally in the browser. The password exercise uses a hard-coded toy word list and is intended only to explain weak-password risk. It does not connect to real systems, crack real accounts, or perform network attacks.

## Known limitations

- Progress is stored in the current browser's `localStorage`; it is not synchronised across devices.
- This is a front-end learning prototype, not a production authentication system.
- Some page-navigation references are legacy filenames and should be checked when running the full game flow. The repository is being cleaned up incrementally.

## Future improvements

- Consolidate duplicate prototype pages and standardise page filenames.
- Add a single shared stylesheet and JavaScript module.
- Add accessible keyboard navigation and mobile layouts.
- Add automated browser tests and a reset-progress control.

## Author

**Anshita Nautiyal** · [GitHub](https://github.com/anshita27789)
