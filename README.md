<div align="center">

<img src="./logo.png" alt="Simon Game Logo" width="88" />

# 🎮 Simon Game

**Retro Browser-Based Memory Sequence Game with Audio-Visual Tile Cues, Progressive Level Tracking, and Instant Game-Over Reset**

Built with **HTML5**, **CSS3**, **JavaScript**, and **jQuery** — press any key to begin, memorize each newly appended color flash and tone, repeat the full pattern step-by-step across increasing levels, and recover immediately on a wrong click.

### [Live Demo — Play Simon Game](https://sagarsen2003.github.io/Simon-Game/)

[![Live Site](https://img.shields.io/badge/LIVE_DEMO-Simon_Game-10B981?style=for-the-badge&logo=githubpages&logoColor=white)](https://sagarsen2003.github.io/Simon-Game/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![jQuery](https://img.shields.io/badge/jQuery-3.7.1-0769AD?style=for-the-badge&logo=jquery&logoColor=white)](https://jquery.com/)

Developed by **[Sagar Sengupta](https://github.com/Sagarsen2003)**

</div>

---

## Demo

### Live Working Site & Gameplay Walkthrough

> **Live Website:** https://sagarsen2003.github.io/Simon-Game/  
> Live browser capture showing starting the game with a keypress (`Press A Key to Start`), following the Level 1 and Level 2 sequence cues (`fadeOut`/`fadeIn`), clicking tiles with `.pressed` glow feedback, triggering the red `.game-over` alert on a wrong move at Level 3, and restarting cleanly at Level 1.

<div align="center">
  <img src="./docs/demo/simon-demo.gif" alt="Simon Game Gameplay Walkthrough Demo" width="100%" />
</div>

### Visual Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Start Screen</strong><br />
      <img src="./docs/screenshots/01-initial-state.png" alt="Initial Simon Game screen showing Press A Key to Start" />
    </td>
    <td width="50%" align="center">
      <strong>Sequence Flash (Level 1)</strong><br />
      <img src="./docs/screenshots/02-sequence-flash.png" alt="Level 1 sequence tile flashing during nextSequence" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Player Click Feedback (Level 2)</strong><br />
      <img src="./docs/screenshots/03-button-pressed.png" alt="Tile pressed state showing grey fill and white glow shadow" />
    </td>
    <td width="50%" align="center">
      <strong>Game Over Alert &amp; Restart Prompt</strong><br />
      <img src="./docs/screenshots/04-game-over.png" alt="Game Over state with red background flash and restart prompt" />
    </td>
  </tr>
</table>

---

## How It Works

The game runs completely client-side inside the browser using in-memory state (`gamePattern`, `userClickedPattern`, `started`, and `level`) managed in [`game.js`](./game.js) with jQuery event listeners bound to the four color pads (`#green`, `#red`, `#yellow`, `#blue`) in [`index.html`](./index.html).

### Step-by-Step Working

1. **Game Initialization (`$(document).keypress`)**
   - On page load, `started` is `false`, `level` is `0`, and `#level-title` displays `"Press A Key to Start"`.
   - Pressing any keyboard key when `!started` sets `#level-title`, calls `nextSequence()`, and flips `started = true` so subsequent keypresses during an active round do not restart the game.
2. **Sequence Generation & Audio-Visual Cue (`nextSequence()`)**
   - Clears `userClickedPattern = []` for the new round, increments `level++`, and updates `#level-title` to `"Level " + level`.
   - Picks a uniform random index (`Math.floor(Math.random() * 4)`) into `buttonColours` (`["red", "blue", "green", "yellow"]`) and pushes `randomChosenColour` onto `gamePattern`.
   - Flashes the newly appended tile via `$("#" + randomChosenColour).fadeIn(100).fadeOut(100).fadeIn(100)` and plays its matching audio file (`playSound(randomChosenColour)`).
3. **Player Input & Press Animation (`$(".btn").click`, `animatePress()`, `playSound()`)**
   - Clicking any `.btn` pad reads its `id` (`userChosenColour`) and pushes it into `userClickedPattern`.
   - Immediately calls `playSound(userChosenColour)` (`new Audio(name + ".mp3").play()`) and `animatePress(userChosenColour)`, which applies `.pressed` (`grey` fill + `0 0 20px white` box-shadow) for `100 ms`.
   - Calls `checkAnswer(userClickedPattern.length - 1)` to validate the latest click against `gamePattern`.
4. **Step-by-Step Pattern Validation (`checkAnswer(currentLevel)`)**
   - Checks `gamePattern[currentLevel] === userClickedPattern[currentLevel]` on every click:
     - **Correct & sequence complete** (`userClickedPattern.length === gamePattern.length`): waits `1000 ms`, then calls `nextSequence()` to advance to the next level.
     - **Correct & more clicks remaining**: keeps waiting for the player's next click in the current level.
     - **Mismatch**: plays `wrong.mp3`, flashes `.game-over` (`background-color: red; opacity: 0.8`) on `<body>` for `200 ms`, updates `#level-title` to `"Game Over, Press Any Key to Restart"`, and calls `startOver()`.
5. **State Reset (`startOver()`)**
   - Resets `level = 0`, clears `gamePattern = []`, and sets `started = false` so pressing any key immediately starts a fresh game from Level 1.

### Behavior Summary

| User / Game Event | Condition / Function | Visual, Audio &amp; State Result |
| :--- | :--- | :--- |
| Press any keyboard key | `!started` in `$(document).keypress` | Sets `started = true`, runs `nextSequence()`, updates title to `Level 1` |
| New level starts | `nextSequence()` | Clears `userClickedPattern`, increments `level`, appends random color to `gamePattern`, flashes tile (`100 ms` fade) + plays `<color>.mp3` |
| Click a color pad | `$(".btn").click` | Appends `id` to `userClickedPattern`, plays `<color>.mp3`, applies `.pressed` for `100 ms`, runs `checkAnswer()` |
| Click matches &amp; finishes pattern | `userClickedPattern.length === gamePattern.length` | Schedules `nextSequence()` after `1000 ms` to advance level |
| Click mismatches `gamePattern` | `gamePattern[i] !== userClickedPattern[i]` | Plays `wrong.mp3`, flashes `body.game-over` for `200 ms`, sets `"Game Over, Press Any Key to Restart"`, runs `startOver()` |

### Logic Flow

```mermaid
flowchart TD
    A["Page loads: 'Press A Key to Start' (started = false)"] --> B["User presses any key"]
    B --> C["nextSequence(): reset userClickedPattern, level++, push random color"]
    C --> D["Flash new tile (fadeIn/fadeOut/fadeIn) & play <color>.mp3"]
    D --> E["Player clicks a color tile (.btn)"]
    E --> F["Play <color>.mp3, apply .pressed (100 ms), run checkAnswer()"]
    F --> G{"gamePattern[i] === userClickedPattern[i]?"}
    G -- "No (Wrong tile)" --> H["Play wrong.mp3 & flash body.game-over (200 ms)"]
    H --> I["Show 'Game Over, Press Any Key to Restart' & run startOver()"]
    I --> B
    G -- "Yes, sequence incomplete" --> E
    G -- "Yes, full pattern matched" --> J["Wait 1000 ms -> advance to next level"]
    J --> C
```

---

## Key Features

- **Classic 4-Tile Simon Gameplay**: Green, Red, Yellow, and Blue rounded arcade pads styled with thick black borders (`border-radius: 20%`) over a deep navy (`#011F3F`) backdrop.
- **Dedicated Audio Cues**: Separate sound effects for each pad (`green.mp3`, `red.mp3`, `yellow.mp3`, `blue.mp3`) plus an error buzz (`wrong.mp3`).
- **Retro Arcade Typography**: Uses Google Fonts `'Press Start 2P'` in warm cream (`#FEF2BF`) for level headers and prompts.
- **Immediate Visual Feedback**: `100 ms` `.pressed` glow (`box-shadow: 0 0 20px white`) on clicks, `fadeOut`/`fadeIn` cue flashes for new steps, and a `200 ms` red `.game-over` screen flash on mistakes.
- **Zero-Reload Restart Loop**: `startOver()` resets `level`, `gamePattern`, and `started` in memory so a single keypress starts a new run.

---

## Project Structure

```text
Simon-Game/
├── .github/
│   └── workflows/
│       └── deploy.yml               # GitHub Pages CI/CD deploy workflow
├── docs/
│   ├── demo/
│   │   └── simon-demo.gif           # Animated gameplay walkthrough (Start -> Level 1-3 -> Game Over -> Restart)
│   └── screenshots/
│       ├── 01-initial-state.png     # Start screen ('Press A Key to Start')
│       ├── 02-sequence-flash.png    # Level 1 tile cue mid-flash
│       ├── 03-button-pressed.png    # Level 2 button click with .pressed glow
│       └── 04-game-over.png         # Game Over red flash & restart prompt
├── favicon.svg                      # Scalable vector browser tab icon (4-pad Simon badge)
├── favicon.ico                      # Multi-resolution browser tab icon (16×16 & 32×32 ICO)
├── favicon-32x32.png                # Browser tab icon (32×32 PNG)
├── logo.png                         # Simon Game 256×256 emblem & Apple touch icon
├── index.html                       # Game markup, favicon links, 4 color pads, Google Font & jQuery 3.7.1 CDN
├── styles.css                       # Navy theme, Press Start 2P heading, pad styling & flash states
├── game.js                          # Sequence generator, click handler, sound/animation & checkAnswer() logic
├── green.mp3                        # Audio cue for green pad
├── red.mp3                          # Audio cue for red pad
├── yellow.mp3                       # Audio cue for yellow pad
├── blue.mp3                         # Audio cue for blue pad
├── wrong.mp3                        # Error audio cue on wrong move
└── README.md                        # Project documentation, demo & working guide
```

---

## Getting Started

### Live Deployment

- **Live URL**: [https://sagarsen2003.github.io/Simon-Game/](https://sagarsen2003.github.io/Simon-Game/) (deployed automatically on push to `main` via [deploy.yml](./.github/workflows/deploy.yml))

### Prerequisites

- A modern desktop web browser (Chrome, Edge, Firefox, or Safari) with keyboard input and sound enabled
- Internet connection (to load Google Fonts `'Press Start 2P'` and jQuery `3.7.1` from CDN)

### Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Sagarsen2003/Simon-Game.git
cd Simon-Game

# 2. Serve locally over HTTP (recommended for consistent audio playback)
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser (or open `index.html` directly), press any key to start Level 1, and click the color pads to repeat the sequence.

---

## Author

**Sagar Sengupta**
- GitHub: [@Sagarsen2003](https://github.com/Sagarsen2003)
- Live App: [sagarsen2003.github.io/Simon-Game](https://sagarsen2003.github.io/Simon-Game/)

*Built with HTML5, CSS3, JavaScript, and jQuery.*
