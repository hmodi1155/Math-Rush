# Math Rush

**Math Rush** is a fast-paced, browser-based arcade math challenge game built entirely with HTML, CSS, and vanilla JavaScript. Solve questions before the countdown runs out, chain combos for higher multipliers, unlock all 20 levels, and earn achievements—all running 100% locally with zero external dependencies.

## Features

- **3 Difficulty Modes**:
  - **Easy**: 12s starting timer, 10 base points, `-2.0s` wrong-answer penalty.
  - **Normal**: 9s starting timer, 15 base points, `-2.5s` wrong-answer penalty.
  - **Hard**: 6.5s starting timer, 20 base points, `-3.0s` wrong-answer penalty.
- **5 Math Operations**:
  - Addition (`+`)
  - Subtraction (`−`)
  - Multiplication (`×`)
  - Division (`÷`, always guaranteed whole-number answers)
  - Mixed Operations (randomized mix of all four)
- **Fast-Paced Arcade Gameplay**:
  - 3-second animated pre-game countdown (`3 → 2 → 1 → GO!`).
  - One large readable question at a time with 4 unique multiple-choice answers.
  - Per-question countdown timer that scales with difficulty and level.
  - Combo multiplier system (`1x`, `1.5x`, `2x`, `2.5x`, `3x`, `4x`) and fast-answer speed bonuses.
  - Wrong answers immediately reduce remaining time and reset the combo; the run ends when time reaches zero.
  - Input locking prevents clicking multiple answers on the same question.
  - Pause, Resume, Restart, and Sound Mute toggle (synthesized Web Audio API sound effects).
- **20-Level Progression**:
  - Unlock Levels 1 through 20 by reaching score milestones.
  - Live level progress bar, level-up banners, and confetti bursts.
  - Replay from any unlocked level via the Levels modal.
- **6 Achievements**:
  - **First 10 Correct** — Answer 10 questions correctly.
  - **10-Answer Combo** — Chain 10 consecutive correct answers.
  - **Score 500** — Reach 500 points in a single run.
  - **Score 1000** — Reach 1,000 points in a single run.
  - **Level 10 Master** — Complete Level 10.
  - **Level 20 Champion** — Complete Level 20.
- **Local Persistence (`localStorage`)**:
  - Saves best scores separately for Easy, Normal, and Hard.
  - Saves unlocked/completed levels, achievements, selected mode, and mute preference locally in your browser.
- **Responsive Design & Keyboard Controls**:
  - Adapts smoothly between desktop and mobile screens.
  - Keyboard shortcuts: `1`–`4` to select answers, `P` or `Esc` to pause/resume, `M` to mute/unmute.

## Project Files

- `index.html` — Game markup, screens (Start, Gameplay, Game Over), countdown overlay, pause overlay, levels modal, and achievements modal.
- `style.css` — Arcade visual design, animations, transitions, and responsive desktop/mobile layouts.
- `game.js` — Question generator, timer loop, scoring/combo engine, 20-level progression, achievements, Web Audio sound effects, particle effects, and `localStorage` persistence.
- `README.md` — Project overview and local usage instructions.

## Running Locally

Open `index.html` directly in any modern desktop or mobile browser, or serve the folder with a local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.
