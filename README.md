# Gym Buddy

An offline-first workout companion for Android, with a web version from the same code (iOS later). It logs every
set, shows a demo for each exercise (a drawn figure, line drawings, photos, videos and an interactive 3D muscle
figure), swaps exercises when a machine isn't free, fits plans to your goal, place, days a week, gender, age and
diet, and nudges you to keep going. Nothing needs an account: all data stays on the phone.

- **Android app:** download `gym-buddy.apk` from the [latest release](https://github.com/mahikshith/workout/releases/tag/latest)
  and open it on your phone (allow installs from your browser when Android asks). Every push to `main` rebuilds it.
- **Web version:** https://mahikshith.github.io/workout/ (rebuilt from `main` too).

## Quick start for developers

You need Node.js 22 (the version CI uses) and git.

```bash
git clone https://github.com/<you>/workout.git   # your fork, see CONTRIBUTING.md
cd workout
npm install --legacy-peer-deps
npm run web                                       # opens the web version at http://localhost:8081
```

Before you push: `npx tsc --noEmit`, `npm run check` and `node --experimental-strip-types --no-warnings scripts/selfcheck.mjs`
(CI runs the same three).

| Guide | What it covers |
|---|---|
| [docs/WEB.md](docs/WEB.md) | Run the web version, build it, deploy it to GitHub Pages |
| [docs/ANDROID.md](docs/ANDROID.md) | Run on a phone, build a debug or release APK, signing, install, CI builds |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Fork, clone, branches, pull requests, checks, house rules |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How the code is laid out: screens, store, engines, exercise data, 3D figure, watches |
| [docs/guide](docs/guide/README.md) | How the app works for a user, screen by screen, with screenshots |

## Tech stack

- [Expo](https://docs.expo.dev) SDK 54, React Native 0.81 (new architecture), React 19, TypeScript
- [Expo Router](https://docs.expo.dev/router/introduction/) for screens (files in `app/`)
- [Zustand](https://github.com/pmndrs/zustand) with AsyncStorage for all saved data (no backend)
- react-native-svg and Reanimated for the drawn exercise figure, charts and motion
- three.js inside a web view for the live 3D muscle figure (packed into one offline page)
- Health Connect (`react-native-health-connect`) and Bluetooth (`react-native-ble-plx`) for watches, rings and straps
- expo-notifications for local reminders
- GitHub Actions for checks, the APK and the web deploy

## Folder structure

```
app/                 Screens (Expo Router). app/(tabs)/ = the bottom tabs; app/_layout.tsx = root layout
src/                 Everything that is not a screen
  store.ts           The saved state (Zustand + AsyncStorage)
  engine.ts          Rule engine: safety filters, level locks, reasons for every suggestion
  planner.ts         Picks the plan for a profile and says why
  reco/              Recommendation engine (today's workout, plan ranking, best exercises)
  health/            Health Connect, Bluetooth heart rate, smart rings, file import
  challenges/        Challenge screens' shared parts
  data/              Exercises, plans, challenges, foods, poses for the demos, line drawings (data/art)
  figure.tsx         The drawn, animated exercise figure
  live3d.tsx         The live 3D muscle figure (web view)
  ui.tsx, kit.tsx    Shared UI pieces; theme.ts = colours and type
assets/              App icon, splash, and assets/anatomy (3D clips and the packed 3D page)
scripts/             Data builders and checks; scripts/anatomy3d = the 3D figure generator
docs/                Guides, design notes from each round of work (docs/round13, round14, round15)
.github/workflows/   build.yml (checks, APK, web), verify.yml (checks only), media.yml (videos)
```

## What's inside

- **Setup in about a minute**: a welcome, then goal, where you train, days a week, your plan (with why it fits) and an
  optional name. Age, weight and diet are optional extras for food targets. No permission prompts during setup.
- **Today**: the next workout with Start, a **+ Log** sheet (food, water, weight, supplements, how you feel), a Get
  started card for new users, rings (training, protein, readiness / sleep / steps / water), your challenge, your watch's
  numbers, and the week (opens the calendar).
- **Live workout**: opens ready; **Done · log set** logs the set and starts the rest; the rest panel offers Pause, Next
  exercise and Next set and says what's next; **Next exercise · logs set N** with Undo; Go heavier when you hit every
  rep last time; a plate calculator for bar lifts; swap with a reason, edit or change the workout; a mini bar when you
  leave; a summary that points at the next workout.
- **27 challenges** (14 to 30 days, beginner to advanced: kickstart, squat, plank, walk to run, 55+, after birth, muscle
  gain, HIIT, Zone 2, Soft 30…) with make-up days, free misses, milestone stars, badges and a guilt-free break.
- **1,043 exercises** with drawn animated demos, line drawings, photos and videos, and gym and home alternatives.
- **28 plans** fitted to exactly your days a week, from Full Body Foundations to 5x5, PHUL, home, pregnancy-safe and
  after-birth plans.
- **Fuel**: calorie and protein targets (Mifflin-St Jeor), a food logger with servings, yesterday and edits, a describe-a-
  meal estimate, protein suggestions, water in ml with your own glass size and goal, and supplements with reminder times.
- **Progress and Calendar**: this week, a month calendar with workout, watch, rest, excused and missed days, calories
  burned by source, strength, body weight, body and watch trends, recovery and achievements.
- **Watches**: Fitbit / Pixel, WHOOP, Samsung, Garmin, Oura and more through Health Connect, with a clear data-path connect
  flow and a **Tracker** screen; live heart rate from straps and broadcasting watches over Bluetooth; Colmi rings; file
  import (FIT, Google Takeout, GPX, TCX, Strong, Hevy, FitNotes).
- **Reminders**: workouts, missed-workout and streak nudges, weekly recap, meals, water, supplements, desk breaks, quiet
  hours.
- **Safety**: a Safety and disclaimer page and short notes where you commit to a plan, a challenge or a supplement.

The original plan and what was borrowed from each reference repo: [docs/PLAN.md](docs/PLAN.md).

## Licence

Gym Buddy uses two licences, plus the licences of the material it borrows.

**Code: MIT** ([LICENSE](LICENSE)). All source code: `app/`, `src/` (except the files listed below), `scripts/` (except
the files listed below), config files and workflows.

**Our own assets: CC BY-NC 4.0** ([LICENSE-ASSETS](LICENSE-ASSETS)). Free to share and adapt for non-commercial use with
credit; commercial use needs permission. Covered:

| Files | What they are |
|---|---|
| `assets/anatomy/` | The 3D muscle figure clips and the packed live 3D page |
| `scripts/anatomy3d/own3.py`, `muscles3_upper.py`, `muscles3_lower.py`, `extremities.py` | The 3D muscle figure model itself (written as code, licensed as an asset) |
| `src/data/poses.ts`, `scripts/anatomy3d/web/moves.js` | Authored movement and pose data for the drawn and 3D demos |
| `assets/icon.png`, `adaptive-icon.png`, `splash-icon.png`, `favicon.png` | App icon and splash art |
| `docs/guide/img/` | Screenshots of the app used in the guide |

**Third-party material keeps its own licence:**

| Material | Where | Licence |
|---|---|---|
| Exercise data and photos: [free-exercise-db](https://github.com/yuhonas/free-exercise-db) | `src/data/exercises.json`, photos loaded from the web | Public domain (Unlicense) |
| Line-art demos: [workout-guide](https://github.com/bryllim/workout-guide) by Bryl Lim, adapted from [Everkinetic](https://github.com/everkinetic/data) | `src/data/art/` (normalised by `scripts/art.mjs`) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (code MIT) |
| Exercise videos: [wger.de](https://wger.de), authors listed in `src/data/videos.json` and under each video in the app | `media` release, re-encoded by `.github/workflows/media.yml` | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Body outlines: [MuscleMap](https://github.com/melihcolpan/MuscleMap) by Melih Colpan | `src/data/bodyPaths.ts` | MIT |
| [three.js](https://threejs.org) | Bundled inside `assets/anatomy/live.html` | MIT |
| Fonts: Outfit, Anton (Google Fonts via `@expo-google-fonts`) | npm packages | SIL Open Font License 1.1 |
| Anatomy reference: [BodyParts3D](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/) | Read only by the study scripts in `scripts/anatomy3d/reference/`; nothing from it ships | CC BY 4.0 |
| npm packages | `node_modules/` | Their own licences |

Not sure who made them, so check before relying on the CC BY-NC terms: the app icon and splash images (treated as ours
here), and the hand-written exercise steps in `src/data/guide.json` and the food list in `src/data/foods.ts` (code
files, so MIT). The figure measurements in `scripts/anatomy3d/reference/reference.md` are our own coarse numbers taken
from BodyParts3D, not its geometry.
