# Contributing

Thanks for working on Gym Buddy. This page covers getting the code, the branch and pull request flow, and the
house rules.

## Get the code

If you have write access to `mahikshith/workout`, clone it directly. Otherwise fork it first:

1. On https://github.com/mahikshith/workout press **Fork**.
2. Clone your fork and add the original as `upstream`:
   ```bash
   git clone https://github.com/<you>/workout.git
   cd workout
   git remote add upstream https://github.com/mahikshith/workout.git
   npm install --legacy-peer-deps
   ```
3. Keep your fork current:
   ```bash
   git fetch upstream
   git switch main
   git merge upstream/main
   git push origin main
   ```

In a fork, turn on Actions (Actions tab) so the checks and the APK build run, and see [docs/WEB.md](docs/WEB.md) for
GitHub Pages.

## Branches and pull requests

- `main` is the only long-lived branch. It must always build: every push to it publishes a new APK and web version.
- Work on a short branch from the latest `main`, named after the change: `feature/water-reminders`,
  `fix/rest-timer-sound`, `docs/android-signing`.
- Commit in small steps with messages that say what changed and why, in plain words.
- Push the branch and open a pull request into `main`. Say what changed, how you checked it (web, phone, which
  screens, light and dark) and anything you could not check.
- Merge once the checks pass and someone has looked at it. Prefer "Squash and merge" for small changes.
- Do not force-push `main` or delete other people's branches.
- Want an APK of your branch before merging? Actions, **Build**, Run workflow, pick the branch; the APK is attached to
  that run. To run only the checks, push to the `verify` branch.

Old branches named `claude/project-thread-*`, `redesign`, `pre-redesign` and `verify` are history; everything on them
is already in `main`.

## Before you push

```bash
npx tsc --noEmit
npm run check
node --experimental-strip-types --no-warnings scripts/selfcheck.mjs
npm run lint          # 0 errors; warnings are known and can be cleaned up over time
```

Then look at what you changed in the web version (`npm run web`), at phone size, in light **and** dark. For anything
that touches Health Connect, Bluetooth, notifications, haptics or the 3D view, also try a phone build
([docs/ANDROID.md](docs/ANDROID.md)).

## House rules

- **Never remove an existing feature or screen** without agreement. Improve it instead.
- **Keep the line drawings.** They are the original demo; other views can be added or replaced per exercise.
- **Keep logic pure** (no React Native imports) where you can, and add a check to `scripts/selfcheck.mjs` for new rules.
- **Add packages with `npx expo install <name>`** so the version fits Expo SDK 54. Native packages need a development
  build and a config plugin; never edit `android/` by hand.
- **Saved data:** if you change the shape of the store, bump its `version` in `src/store.ts` and migrate old data.
- **Exercise ids:** run `npm run check` after editing plans, quick sessions or challenges.
- **No secrets in the repo**: no keystores, passwords, API keys or `.env` files. Use GitHub Actions secrets.
- **Licences:** code is MIT; our own artwork and the 3D figure are CC BY-NC 4.0; borrowed material keeps its licence.
  If you add third-party data, images or videos, check that the licence allows it and list it in the Licence section
  of the README with credit.
- Keep the user guide in `docs/guide/` current when a screen or flow changes.

## Asking for help

Open an issue on GitHub with what you tried, what you expected and what happened (a screenshot helps).
