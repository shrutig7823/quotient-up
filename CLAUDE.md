# Quotient Up: notes for any AI assistant or developer picking this up

Read README.md (what it is) and ARCHITECTURE.md (decisions log) first. This file is the hand-off.

## What this is
A gamified aptitude-practice app: six worlds (Quant, Logic, Data, Verbal, Spatial, Applied), 20 levels each, a Learn tab with mastery, retries of missed questions and a progress dashboard. Guest-first (no accounts), progress saved on the device only. Owner: Shruti Gaikwad (not a developer; wants short, simple explanations).

## Where things live
- Live site: https://quotient-up.netlify.app (Netlify project `quotient-up`, owned by the owner's personal Google account)
- Code: https://github.com/shrutig7823/quotient-up (branch `main`)
- Deploys: every push to `main` rebuilds and publishes automatically (Netlify config in `netlify.toml`: `npm run build:web`, publish `dist`, Node 22)

## Run it
```
npm install
npm run web        # dev server
npm test           # 38 tests, must stay green
npm run build:web  # static site in dist/
```

## Tech
Expo SDK 58, React Native 0.88, expo-router, TypeScript (strict), Zustand persist (storage key `summit-game`, state version 2, `src/state/migrate.ts`), Reanimated 4, react-native-svg.

## Map of the code
- `src/app/`: screens (welcome `index.tsx`, `onboarding.tsx`, `profile.tsx`, `(tabs)/journey|arena|learn`, `genre/[slug].tsx`, `level/[id].tsx`)
- `src/content/`: question bank (`bank.json`, `bank.ts`), generators in `src/content/gen/*` (27 generators, ids `GEN-<genre>-<level>-<slot>`, retry variants `RTY-<orig>-v<n>`)
- `src/engine/`: scoring, mastery, progress, profile (pure functions, unit tested)
- `src/questions/`: renderers and exact answer validation (fractions as exact rationals, no eval)
- `src/scene/`: SVG worlds, trails, landmarks
- `scripts/postbuild.mjs`: renames `assets/node_modules` to `assets/vendor` (hosts strip node_modules folders) and writes 404.html

## Rules to keep
- No fake data. Mastery shows "not enough data" under 2 distinct questions.
- Every generated question must pass its independent cross-check (`verified`); keep the 300-seed stress test passing.
- Lives apply only to Survival Rooms; Summit needs levels plus a Mastery Trial (not built yet).
- Virtual coins only. Replays must not farm coins.
- If saved-state shape changes, bump the state version and add a migration.

## Not built yet
Accounts and sync, Mastery Trial, Daily Challenge, Survival Rooms, Summit mixed mode, App Store and Play Store release.

## Small known leftovers
- Profile page says accounts are "coming soon"; after 5 levels a "Save your progress?" card appears (`SIGNUP_PROMPT_AFTER_LEVELS` in `src/config/economy.ts`). The owner may want these removed.
- The shuffle tooltip can overlap the Data card at desktop width.
