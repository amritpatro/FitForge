# FitForge — Premium Workout Planner & Tracker

<div align="center">

![FitForge Banner](https://img.shields.io/badge/FitForge-Premium%20Workout%20Intelligence-C4541A?style=for-the-badge&labelColor=111110)

[![HTML](https://img.shields.io/badge/HTML5-Single%20File-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-Vanilla-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![No Backend](https://img.shields.io/badge/Backend-None-red?style=flat-square)](#)
[![localStorage](https://img.shields.io/badge/Storage-localStorage-blue?style=flat-square)](#)

**A single-file, premium, editorial-style workout planner and tracker.**  
No backend. No login. No dependencies. Just open and train.

[Live Demo](#) · [Documentation](#documentation) · [Report Bug](#) · [Request Feature](#)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Quick Start](#quick-start)
- [Architecture](#architecture)
- [Data Model](#data-model)
- [User Flow](#user-flow)
- [File Structure](#file-structure)
- [Exercise Database](#exercise-database)
- [localStorage Schema](#localstorage-schema)
- [Customization](#customization)
- [Browser Compatibility](#browser-compatibility)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

FitForge is a **zero-dependency, single-HTML-file** fitness application built with a premium editorial aesthetic. It generates personalized weekly workout plans based on your goal, equipment, and experience level — then tracks your daily progress, streaks, and history — entirely on-device using `localStorage`.

```
┌─────────────────────────────────────────────────────────────┐
│                        FITFORGE                             │
│                                                             │
│  Goal + Equipment + Frequency + Level                       │
│              ↓                                              │
│       Weekly Plan Generator                                 │
│              ↓                                              │
│   Day-by-Day Exercise Cards  ←→  Exercise Library          │
│              ↓                                              │
│      Daily Tracker (Checklist)                              │
│              ↓                                              │
│   Progress Ring + Streak + History + Recommendations        │
└─────────────────────────────────────────────────────────────┘
```

---

## Features

| Section | Feature | Status |
|---------|---------|--------|
| 🎯 Setup | Goal, Equipment, Frequency, Difficulty selectors | ✅ |
| 📋 Planner | AI-style weekly plan with day-by-day split | ✅ |
| 📚 Library | 67-exercise searchable, filterable database | ✅ |
| ✅ Tracker | Daily checklist with live progress bar | ✅ |
| 📊 Progress | SVG ring chart, streak counter, weekly stats | ✅ |
| 💡 Recs | Context-aware smart recommendations | ✅ |
| 📅 History | 14-day activity heatmap grid | ✅ |
| 🧘 Recovery | Mobility, hydration, sleep, nutrition cards | ✅ |
| 🌙 Theme | Dark / Light mode toggle with persistence | ✅ |
| 💾 Storage | Full `localStorage` persistence | ✅ |

---

## Quick Start

### Option 1 — Direct Open
```bash
# Clone the repository
git clone https://github.com/yourusername/fitforge.git

# Open in any modern browser — no server needed
open FitForge.html
```

### Option 2 — GitHub Pages
1. Fork this repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, root `/`
4. Your app is live at `https://yourusername.github.io/fitforge/FitForge.html`

### Option 3 — Local Server (optional)
```bash
# Python
python -m http.server 8080

# Node.js
npx serve .

# Then visit http://localhost:8080/FitForge.html
```

> **No installation required.** The app is entirely self-contained in `FitForge.html`.

---

## Architecture

### Technology Stack

```
FitForge.html
├── <head>
│   ├── Google Fonts CDN
│   │   ├── Cormorant Garamond (display headings)
│   │   └── DM Sans (body text)
│   └── <style> — Full CSS (CSS variables, layout, components)
│
├── <body>
│   ├── <nav>        — Fixed navigation bar
│   ├── #hero        — Landing section
│   ├── #setup       — Configuration form
│   ├── #planner     — Weekly plan view
│   ├── #library     — Exercise search & filter
│   ├── #tracker     — Daily workout checklist
│   ├── #progress    — Ring chart + stats
│   ├── #recommendations — Smart suggestions
│   ├── #history     — Activity heatmap
│   ├── #recovery    — Wellness guidance
│   ├── <footer>
│   └── .modal-overlay  — Confirm dialogs
│
└── <script>
    ├── EXERCISES[]      — Hardcoded database (67 items)
    ├── State (S)        — App-level state object
    ├── localStorage (LS)— Persistence helpers
    ├── Setup Logic      — Option selection & summary
    ├── Plan Generator   — buildWeeklyPlan()
    ├── Render Functions — One per section
    └── init()           — App bootstrap
```

### Design System

```
CSS Variables
├── --bg          Background
├── --surface     Card surface
├── --surface2    Hover surface
├── --border      Default border
├── --border2     Stronger border
├── --text        Primary text
├── --text2       Secondary text
├── --text3       Muted/label text
├── --accent      Brand orange (#C4541A / #D4631E)
├── --accent-dim  Accent background tint
└── --accent-light Accent highlight
```

---

## Data Model

### Exercise Object

```javascript
{
  id:          Number,   // Unique integer
  name:        String,   // Display name
  muscleGroup: String,   // "chest" | "back" | "shoulders" | "biceps" |
                         // "triceps" | "legs" | "hamstrings" | "glutes" |
                         // "quads" | "core" | "cardio" | "hips" | "full body"
  equipment:   String,   // "bodyweight" | "dumbbells" | "gym"
  difficulty:  String,   // "beginner" | "intermediate" | "advanced"
  sets:        Number,   // Default number of sets
  reps:        String,   // e.g. "10-12", "30s", "60-90s each"
  rest:        Number,   // Rest in seconds
  calories:    Number,   // Estimated calories per set
  tip:         String    // Short technique cue
}
```

### Settings Object (stored in `ff_settings`)

```javascript
{
  goal:      "muscle_gain" | "fat_loss" | "endurance" | "general",
  equipment: "bodyweight" | "dumbbells" | "gym",
  frequency: 3 | 4 | 5 | 6,
  difficulty:"beginner" | "intermediate" | "advanced"
}
```

### Plan Object (stored in `ff_plan`)

```javascript
[
  {
    dayIdx:    Number,    // 0 = Monday … 6 = Sunday
    dayName:   String,    // "Monday"
    dayShort:  String,    // "Mon"
    type:      String,    // "Push" | "Pull" | "Legs" | "Full Body" | "Rest" | …
    isRest:    Boolean,
    exercises: Exercise[] // Filtered & goal-adjusted subset
  },
  // × 7 (one per day of week)
]
```

### History Object (stored in `ff_history`)

```javascript
{
  "2025-07-04": {
    done:   Number,  // Exercises completed
    total:  Number,  // Total exercises in plan that day
    isRest: Boolean
  }
}
```

---

## User Flow

### First-Time Setup Flow

```
[Open App]
    │
    ▼
[Hero Section]
    │  Click "Start Building"
    ▼
[Setup Section]
    ├── Select Goal       → muscle_gain / fat_loss / endurance / general
    ├── Select Equipment  → bodyweight / dumbbells / gym
    ├── Select Frequency  → 3 / 4 / 5 / 6 days
    └── Select Difficulty → beginner / intermediate / advanced
    │
    │  Summary panel updates live
    │  Click "Generate My Plan"
    ▼
[buildWeeklyPlan() called]
    │
    ├── Determine training days  (WORKOUT_DAYS[freq])
    ├── Assign split types       (SPLIT_DAYS[freq])
    ├── For each workout day:
    │     ├── Get target muscles (SPLIT_MUSCLES[dayType])
    │     ├── Filter EXERCISES by equipment + difficulty
    │     ├── Apply goal-specific logic
    │     │     ├── fat_loss  → add cardio/full body exercises
    │     │     ├── muscle_gain (non-bw) → sort by compound priority
    │     │     └── endurance → higher reps, shorter rest
    │     └── Select 4–6 exercises per day
    │
    ▼
[Plan saved to localStorage]
    │
    ▼
[Scroll to Planner Section]
```

### Daily Training Flow

```
[Open App (returning user)]
    │
    ├── Load settings, plan, streak from localStorage
    │
    ▼
[Navigate to "Today" / #tracker]
    │
    ├── Determine today's day-of-week (0=Mon … 6=Sun)
    ├── Find matching plan day
    │
    ├── [REST DAY] → Show rest card
    │
    └── [WORKOUT DAY]
            │
            ▼
        [Checklist rendered]
            │
            ├── Click exercise → toggleExercise(id)
            │       ├── Update localStorage: ff_tracker_YYYY-MM-DD
            │       ├── updateStreak()
            │       ├── renderTracker()
            │       ├── renderProgress()
            │       └── renderHeroStats()
            │
            ├── Progress bar updates live (% complete)
            ├── Calorie counter updates live
            │
            └── All exercises done → streak incremented
```

### Plan Generation Logic

```
buildWeeklyPlan(settings)
│
├── frequency = 3 → Training days: Mon, Wed, Fri
│                   Split: Full Body × 3
│
├── frequency = 4 → Training days: Mon, Tue, Thu, Fri
│                   Split: Upper, Lower, Upper, Lower
│
├── frequency = 5 → Training days: Mon–Fri
│                   Split: Push, Pull, Legs, Core+Cardio, Full Body
│
└── frequency = 6 → Training days: Mon–Sat
                    Split: Push, Pull, Legs × 2

Equipment Filter:
  bodyweight → EXERCISES where equipment = "bodyweight"
  dumbbells  → EXERCISES where equipment IN ["bodyweight","dumbbells"]
  gym        → All EXERCISES

Difficulty Filter:
  beginner     → ["beginner"]
  intermediate → ["beginner","intermediate"]
  advanced     → ["beginner","intermediate","advanced"]
```

---

## localStorage Schema

| Key | Type | Description |
|-----|------|-------------|
| `ff_theme` | `"dark"` \| `"light"` | User theme preference |
| `ff_settings` | JSON Object | Goal, equipment, frequency, difficulty |
| `ff_plan` | JSON Array | Full 7-day plan with exercises |
| `ff_streak` | Number | Current streak count |
| `ff_history` | JSON Object | Date-keyed workout history |
| `ff_tracker_YYYY-MM-DD` | JSON Object | `{ exerciseId: boolean }` for each day |

---

## Exercise Database

67 exercises across 6 categories:

| Category | Count | Equipment |
|----------|-------|-----------|
| Bodyweight | 20 | None |
| Dumbbell | 17 | Dumbbells |
| Gym / Barbell | 18 | Full Gym |
| Core | 4 | Bodyweight |
| Cardio | 4 | Bodyweight / Gym |
| Mobility | 5 | Bodyweight |

**Muscle groups covered:** Chest · Back · Shoulders · Biceps · Triceps · Legs · Hamstrings · Glutes · Quads · Core · Cardio · Hips · Full Body

---

## Customization

### Adding Exercises

Add objects to the `EXERCISES` array in `<script>`:

```javascript
{
  id: 68,                    // Must be unique
  name: "Cable Lateral Raise",
  muscleGroup: "shoulders",  // Must match existing groups
  equipment: "gym",          // "bodyweight" | "dumbbells" | "gym"
  difficulty: "intermediate",
  sets: 3,
  reps: "12-15",
  rest: 60,                  // Seconds
  calories: 6,               // Per set estimate
  tip: "Slight forward lean; pinky higher than thumb at top."
}
```

### Changing the Accent Color

In the `:root` CSS block, update:
```css
:root {
  --accent: #C4541A;      /* light mode */
}
[data-theme="dark"] {
  --accent: #D4631E;      /* dark mode */
}
```

### Adding Training Splits

Extend the constants at the top of the `<script>`:

```javascript
// Add a new frequency option
WORKOUT_DAYS[7] = [0,1,2,3,4,5,6];
SPLIT_DAYS[7]   = ['Push','Pull','Legs','Push','Pull','Legs','Core'];

// Add new split muscles
SPLIT_MUSCLES['Chest & Tri'] = ['chest','triceps'];
```

---

## Browser Compatibility

| Browser | Support |
|---------|---------|
| Chrome 90+ | ✅ Full |
| Firefox 88+ | ✅ Full |
| Safari 14+ | ✅ Full |
| Edge 90+ | ✅ Full |
| Mobile Chrome | ✅ Full |
| Mobile Safari | ✅ Full |

> Requires `localStorage` support (available in all modern browsers).  
> Google Fonts CDN required for typography. Falls back to system-sans gracefully.

---

## Project Structure

```
fitforge/
├── FitForge.html          ← The entire application (single file)
├── README.md              ← This file
├── FitForge_Docs.docx     ← Full technical documentation
└── LICENSE                ← MIT License
```

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes in `FitForge.html`
4. Test in at least two browsers
5. Commit: `git commit -m 'feat: add your feature'`
6. Push: `git push origin feature/your-feature`
7. Open a Pull Request

### Commit Convention

```
feat:     New feature
fix:      Bug fix
style:    CSS/design changes
refactor: Code restructure (no behavior change)
docs:     Documentation updates
data:     Exercise database changes
```

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

Built with vanilla HTML, CSS, and JavaScript.  
No frameworks. No build tools. No nonsense.

**FitForge** — *Build the body you design.*

</div>
