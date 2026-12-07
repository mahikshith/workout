# Web version: run, build, deploy

The web version is the same Expo app rendered with react-native-web. It is the fastest way to work on screens.
Phone-only features do nothing on the web: Health Connect, Bluetooth heart rate, notifications and haptics.

Checked on 2026-12-07 with Node 22.23 and npm 10.9: install, typecheck, checks, dev server and web build all worked.

## Prerequisites

- Node.js 22 (CI uses 22; other versions may work but are not tested)
- git

## Install

```bash
npm install --legacy-peer-deps
```

`--legacy-peer-deps` matches CI (`.github/workflows/build.yml`). To add a package, use `npx expo install <package>`,
which picks the version that fits Expo SDK 54.

## Dev server

```bash
npm run web          # same as: npx expo start --web
```

Open http://localhost:8081. Edits reload in the browser. Use the browser's device toolbar at about 393 x 851 to see
the phone layout. `npx expo start` (without `--web`) starts the same server and shows a menu: press `w` for web.

First launch opens setup. To skip it while working on other screens, run this in the browser console and reload:

```js
localStorage.setItem('gym-buddy', JSON.stringify({ state: { setupSkipped: true, planStart: new Date().toISOString().slice(0, 10) }, version: 6 }));
```

All saved data lives in `localStorage` under `gym-buddy` on the web (AsyncStorage on the phone). Clear it to start over.

## Checks

Run these before every push; CI runs the first three and fails the build if any fails.

```bash
npx tsc --noEmit                                                    # typecheck
npm run check                                                       # every plan, quick session and challenge uses a real exercise id
node --experimental-strip-types --no-warnings scripts/selfcheck.mjs # self-checks of the pure logic (streaks, targets, engine, importers...)
npm run lint                                                        # ESLint: 0 errors expected; about 100 warnings are known
```

## Production build

```bash
npx expo export -p web
```

This writes a static site to `dist/` (about 37 MB, mostly the 3D page and clips; took about 30 s here). Try it locally:

```bash
npx serve -s dist -l 5055     # then open http://localhost:5055
```

To serve it from a sub-path (as on GitHub Pages), set the base URL when you build:

```bash
EXPO_BASE_URL=/workout npx expo export -p web
```

`app.config.js` reads `EXPO_BASE_URL`. Use your repository's name as the path.

## Deploy (GitHub Pages)

`.github/workflows/build.yml` does it on every push to `main`: the `web` job exports with `EXPO_BASE_URL=/workout`,
copies `index.html` to `404.html` (so deep links work), mirrors the exercise photos and videos into `dist/media`
(`scripts/media.mjs`), and publishes to Pages. The live site is https://mahikshith.github.io/workout/.

In a fork:

1. Settings, Pages, Source: **GitHub Actions**.
2. If your repository is not called `workout`, change `EXPO_BASE_URL: /workout` in `build.yml` to `/<your-repo-name>`.
3. The app loads exercise photos and videos from `MEDIA` in `src/data/exercises.ts`
   (`https://mahikshith.github.io/workout/media/`) and videos from this repository's `media` release
   (`src/data/videos.json`). They keep working from the original site; point them at your own Pages site if you want
   your fork to stand alone, and run the **Media** workflow once (Actions, Media, Run workflow) to make your own
   `media` release.

Any static host works too: upload `dist/` and send unknown paths to `index.html`.
